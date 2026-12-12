# Appendix C: Reference Architectures

This appendix collects six architectures that recur throughout the book, each reduced to one diagram, the components you have to own, the numbers you have to decide, and the ways it usually breaks. None of them is a product recommendation. They are starting sketches: copy one onto a whiteboard, cross out what your system does not need, and write a named owner beside every box that remains. A box without an owner is where the first incident will come from.

Each architecture lists the chapters that treat its parts in depth.

## C.1 The Training and Deployment Platform

This is the shape most teams converge on once a model is retrained more than a few times a year. Its defining property is that a model reaches production only by passing through a pipeline and a registry, never by someone copying a file.

```mermaid
%% Figure C.1: Training and deployment platform
flowchart TB
    SRC[(Source data)] --> FE[Validate and featurize]
    FE --> OFF[(Offline store)]
    FE --> ON[(Online store)]
    OFF --> TR[Training job]
    TR --> EV[Evaluation gate]
    EV --> REG[(Model registry)]
    REG --> SRV[Rollout and serving]
    ON --> SRV
    SRV --> MON[Monitoring]
    MON --> TR
```

| Component | Responsibility | Typical choices |
|---|---|---|
| Data validation | Reject or quarantine batches that break schema or distribution checks | Great Expectations, pandera, TFX Data Validation |
| Feature pipeline | One definition of each feature, written to both stores | Spark, SQL, Feast |
| Offline store | Columnar history for point-in-time correct training joins | Parquet in object storage, a warehouse |
| Online store | Key-value lookups in single-digit milliseconds | Redis, a managed key-value store |
| Training job | Deterministic function of code, data snapshot, and config | Orchestrated by Airflow, Dagster, Kubeflow Pipelines |
| Evaluation gate | Compare candidate with production on a frozen test set and slices | pytest plus a metrics report |
| Model registry | Versioned artifacts, stage labels, lineage metadata | MLflow, a cloud registry |
| Rollout controller | Shadow, canary, full, rollback | Argo Rollouts, a service mesh |
| Monitoring | Service health, input drift, prediction drift, delayed labels | Prometheus, Grafana, Evidently |

**Numbers to decide.** Retraining trigger (schedule, drift threshold, or both). The evaluation gate's tolerance per slice. Feature freshness for each online feature. Canary size and duration. How long prediction logs are retained for label joins.

**How it breaks.** Training and serving compute a feature differently, so offline accuracy does not transfer (training/serving skew). A training join reads feature values from after the label time (leakage). A retraining run is triggered by drift that the new data cannot fix. The registry holds an artifact nobody can reproduce because the data snapshot was not pinned.

See Chapters 12, 14, 18, and 25.

## C.2 The Online Inference Path

A single prediction request has a latency budget, and every hop spends part of it. The architecture below makes the budget and the fallback explicit.

```mermaid
%% Figure C.2: Online inference path with fallback
flowchart TB
    CL[Client] --> GW[API gateway]
    GW --> APP[Prediction service]
    APP --> FS[(Cache and features)]
    APP --> BQ[Batching queue]
    BQ --> MS[Model server]
    APP --> FB[Fallback rule]
    MS --> LOG[(Prediction log)]
    FB --> LOG
```

The prediction service owns the deadline. It checks the cache, fetches features with a timeout, enqueues the request for the model server, and, if the remaining budget runs out, answers from the fallback rule and records that it did so. A worked budget for a 300 ms end-to-end target:

| Hop | Budget (ms) |
|---|---|
| Gateway, authentication, routing | 15 |
| Cache lookup | 5 |
| Feature fetch (p99) | 30 |
| Queue wait for batching (maximum) | 10 |
| Model inference (p99) | 180 |
| Post-processing and logging hand-off | 10 |
| Network and slack | 50 |
| **Total** | **300** |

**Numbers to decide.** Maximum batch size and maximum queue delay. Per-hop timeouts, which must sum to less than the caller's deadline. Autoscaling signal: in-flight requests or queue depth track load on a model server better than CPU does, particularly on accelerators. Minimum replica count to survive the loss of one zone.

**How it breaks.** Retries from several layers multiply load during a partial outage. A cache keyed without the model version serves answers from the previous model after a rollout. Autoscaling reacts more slowly than a cold model takes to load, so a spike is over before capacity arrives. The fallback path is never exercised and fails the first time it is needed.

See Chapters 9, 10, 11, and 13.

## C.3 Retrieval-Augmented Generation

A retrieval-augmented system answers from documents it looks up at request time rather than from the model's parameters alone. It is two systems: an offline indexing pipeline and an online query path. Most quality problems are retrieval problems, so retrieval is measured separately from generation.

```mermaid
%% Figure C.3: Retrieval-augmented generation
flowchart TB
    DOC[(Documents)] --> CH[Chunk and embed]
    CH --> IDX[(Hybrid index)]
    Q[User question] --> RET[Retrieve candidates]
    IDX --> RET
    RET --> RR[Rerank]
    RR --> PR[Assemble prompt]
    PR --> LLM[Language model]
    LLM --> CHK[Output checks]
    CHK --> ANS[Answer with sources]
```

The hybrid index combines a keyword ranking (BM25) with a vector ranking. A simple and robust way to merge the two lists is reciprocal rank fusion: each document scores the sum of 1 / (k + rank) over the lists in which it appears, with k commonly set to 60. A cross-encoder reranker then reorders the fused top few dozen, and only the best handful go into the prompt.

```python
def rrf(rankings, k=60):
    """Fuse ranked lists of document ids."""
    scores = {}
    for ranking in rankings:
        for rank, doc in enumerate(ranking, start=1):
            scores[doc] = scores.get(doc, 0.0) + 1.0 / (k + rank)
    return sorted(scores, key=scores.get, reverse=True)

bm25 = ["d3", "d1", "d7", "d2"]
dense = ["d1", "d4", "d3", "d9"]
print(rrf([bm25, dense]))
# ['d1', 'd3', 'd4', 'd7', 'd2', 'd9']
```

Document d1 wins because it is near the top of both lists, although it tops only one of them.

**Numbers to decide.** Chunk size and overlap. Candidates retrieved (often 50 to 100) and passages kept after reranking (often 3 to 8). The token budget for retrieved text. Index freshness: how long after a document changes the old chunk can still be served.

**How it breaks.** The answer is in the corpus but not in the retrieved set (measure recall at k on a labeled question set). Stale chunks survive a document deletion. Retrieved text contains instructions and the model follows them (indirect prompt injection; treat retrieved text as data). Access control is applied to documents but not to the index, so a user retrieves chunks they may not read.

See Chapters 13, 15, 17, and 28.

## C.4 Serving a Large Language Model

Generative models change the serving problem because a request is not one forward pass. The prompt is processed once (prefill), then tokens are produced one step at a time (decode), and requests in the same batch finish at different steps.

```mermaid
%% Figure C.4: Language model serving
flowchart TB
    RQ[Requests] --> RT[Router]
    RT --> SCH[Scheduler]
    SCH --> PF[Prefill]
    PF --> DC[Decode step]
    DC --> DC
    DC --> ST[Token stream]
    KV[(KV cache blocks)] --> DC
    PF --> KV
```

Three mechanisms carry most of the efficiency. Continuous batching admits new requests into the running batch between decode steps and releases finished ones immediately, rather than waiting for the whole batch to complete. Paged key-value caching stores each sequence's attention cache in fixed-size blocks tracked by a block table, in the manner of virtual memory, so memory is not reserved for the maximum length and fragmentation stays low. Prefix caching reuses the computed cache for a shared prompt prefix, which is why stable system prompts are cheaper than ones that change on every call.

| Metric | What it measures | Dominated by |
|---|---|---|
| Time to first token | Responsiveness | Queue wait plus prefill |
| Tokens per second per request | Streaming speed | Decode step time, batch size |
| Total throughput | Cost efficiency | Batching, memory headroom |
| Goodput | Requests completed within their latency target | Scheduling and admission control |

**Numbers to decide.** Maximum context length admitted. Maximum concurrent sequences per replica, which is bounded by cache memory rather than compute. Latency targets for first token and for the full response. Whether a router sends requests with a shared prefix to the same replica to raise the cache hit rate.

**How it breaks.** A few very long prompts starve short interactive requests (chunk the prefill or schedule by class). Memory admission is optimistic and a replica runs out mid-generation. Autoscaling on CPU or utilization misses saturation; scale on queue depth or on time to first token.

See Chapters 10, 11, and 13.

## C.5 The Agent Harness

An agent is a model in a loop with tools. The harness is the software around the model that decides what it sees, what it may do, and how its work is checked. The model proposes; the harness disposes.

```mermaid
%% Figure C.5: Agent harness
flowchart TB
    T[Task] --> CTX[Context assembly]
    G[Guides and docs] --> CTX
    MEM[(Progress notes)] --> CTX
    CTX --> M[Model]
    M --> POL[Permission policy]
    POL --> SB[Sandboxed tools]
    SB --> SEN[Sensors]
    SEN --> CTX
    SB --> MEM
    M --> OUT[Result for review]
    SEN --> TR[(Trace store)]
```

| Component | Question it answers |
|---|---|
| Context assembly | What does the model see on this step, within the token budget? |
| Guides | What should it know before acting: conventions, maps, examples? |
| Permission policy | Is this tool call allowed, denied, or held for a person? |
| Sandbox | If the call is wrong or hostile, what is the worst it can do? |
| Sensors | Did the action work: tests, type checks, linters, a reviewing model? |
| Progress notes | What must survive a context reset or a new session? |
| Trace store | What happened, at what cost, and can a failure be replayed? |

**Numbers to decide.** Step and token budgets per task. Which actions are irreversible and therefore need approval. The egress allowlist. The pass threshold on the evaluation suite that a harness change must clear before rollout.

**How it breaks.** Tool output or a fetched page carries instructions the model obeys while holding real credentials. The agent reports success that no sensor verified. Context fills with stale tool output and the model loses the task. The same mistake recurs because each instance was corrected by hand instead of by adding a guide or a sensor.

See Chapter 15, with Chapters 17 and 28.

## C.6 The Evaluation and Experimentation Loop

Offline evaluation and online experimentation are one loop, joined by the production log. Offline tests decide whether a change is safe to expose; online experiments decide whether it is better; production failures become new offline cases.

```mermaid
%% Figure C.6: Evaluation and experimentation loop
flowchart TB
    CHG[Candidate change] --> OFF[Offline eval suite]
    OFF --> GATE{Gate passed}
    GATE -->|no| CHG
    GATE -->|yes| SH[Shadow or canary]
    SH --> AB[Controlled experiment]
    AB --> DEC[Ship or roll back]
    AB --> LOGS[(Production logs)]
    LOGS --> CASES[New test cases]
    CASES --> OFF
```

An offline suite has three parts whatever tool runs it: a dataset of cases, a solver (the model, pipeline, or harness under test), and a scorer. Scorers range from exact comparison through programmatic checks, such as a test suite that must pass, to a grading model with a rubric, which must itself be checked against human labels before its scores are trusted.

For the online half, assign users to arms by a deterministic hash of a stable identifier and the experiment name, log exposure at the moment the user could first be affected, and verify the observed split against the intended split before reading any metric. As a planning rule, detecting a difference of delta in a metric with standard deviation sigma at conventional error rates needs roughly 16 sigma^2 / delta^2 users per arm. For a conversion rate near 10 percent (sigma^2 = 0.1 x 0.9 = 0.09) and a minimum detectable difference of one percentage point (delta = 0.01), that is 16 x 0.09 / 0.0001 = 14,400 users per arm.

**Numbers to decide.** The gate tolerance per metric and slice. Runs per case for nondeterministic systems. Minimum detectable effect and therefore experiment duration. Guardrail metrics that stop an experiment early.

**How it breaks.** The offline set drifts away from production traffic and the gate stops predicting anything. A grading model is lenient toward the style of the model it grades. An experiment is stopped the first day it looks significant. The split is uneven because of a logging bug, and the result is read anyway.

See Chapters 16, 17, and 20.
