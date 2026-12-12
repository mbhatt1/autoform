# Technical Upgrade Brief

The book is being revised so that a working software engineer finishes each
chapter able to build the thing, not only talk about it. You are upgrading
chapters in place (or writing a new one). Read `BRIEF.md` (ground rules,
format, outline) and `EDITORIAL.md` first; everything there still applies.

## What "more technical" means

For every chapter you own, add the engineering substance a senior engineer
would expect. Per chapter, aim for ALL of these:

1. **2 to 4 diagrams** (Mermaid, rules below): architecture, data flow,
   sequence, or state machine. Refer to each in the prose ("Figure 11.2
   shows...") before it appears.
2. **3 or more substantial new code or config listings** (15 to 45 lines
   each) that a reader could adapt: Python, SQL, YAML, protobuf, Dockerfile,
   Terraform-style config, shell, JSON schema. They must be correct. Run
   every Python listing (`python3`), using only the standard library or
   numpy unless the listing is obviously illustrative of a named framework
   API. Code lines at most 72 characters. Tag every fence with a language.
3. **Concrete mechanisms, not adjectives**: interfaces and schemas, wire
   formats, algorithms with complexity, back-of-envelope capacity and cost
   arithmetic (show the numbers and make sure they add up), failure modes
   with timeouts and retries, concurrency and consistency issues, the
   actual metrics and alert thresholds.
4. **A named design decision with a trade-off table** (pipe table) where it
   fits: options, when each wins, cost.
5. **Real tools and systems named accurately** where an engineer would
   reach for them (see the reference pack below). Describe what they do;
   do not invent version numbers, benchmark results, or API details you
   are not sure of. When unsure of an API, write tool-neutral code.
6. **New Further Readings entries** from the reference pack (real works
   only, in the existing format).

Keep: all chapter and section headings exactly as they are (you may add
`###` subsections), the chapter's scenario, its people and numbers, the
voice (direct, second person or "we", no hype), and all existing
cross-references. Replace soft, hand-waving paragraphs with the technical
material rather than only appending; cut repetition to make room. Each
chapter should grow by roughly 1,500 to 2,500 words net. No em dashes.
No quotations from real people. No invented statistics about the real
world; scenario numbers are fine because the scenarios are fictional.

Chapter numbering changed recently: Harness Engineering is the new
Chapter 15, and everything from Quality Assurance onward moved up by one
(16 to 29). Cross-references in the files are already updated. When you
refer to agents, tool loops, or harnesses, point to Chapter 15.

## Diagram rules (strict; the build fails otherwise)

Write each diagram as a fenced block whose first line is a caption comment:

````
```mermaid
%% Figure 11.1: Request path for online inference
flowchart TB
    C[Client] --> G[API gateway]
    G --> F[Feature service]
    G --> M[Model server]
    F --> S[(Online store)]
```
````

- Number figures `N.M` by chapter and order: 11.1, 11.2, ...
- The page is narrow (6 x 9 in). Prefer `flowchart TB`. Use `flowchart LR`
  only for 4 or fewer short nodes in a row. At most about 12 nodes, at most
  3 nodes side by side. Labels of 1 to 3 words; no line longer than about
  22 characters; use `<br/>` never, quotes around labels with punctuation:
  `A["p99 < 300 ms"]`.
- Allowed types: `flowchart`, `sequenceDiagram` (at most 4 participants,
  short messages), `stateDiagram-v2`. No colors, styles, classDefs, icons,
  or subgraph nesting deeper than one level.
- Greyscale only; the renderer themes it.
- Put a blank line before and after the block. Do not also write the
  caption as text; the build prints it under the figure.
- **Validate after writing**:
  `python3 /home/user/autoform/book/build/check_diagrams.py /home/user/autoform/book/src/chNN.md`
  Every line must say `ok`. Fix "too wide" by going TB, shortening labels,
  or splitting. Then open at least one preview PNG (path printed) with the
  Read tool to confirm it looks sensible.

## Reference pack (real works you may cite and techniques to use)

Use what fits your chapters. Cite only works listed here or already in
the chapter, unless you are certain a work exists with that author, year
and title.

### Systems and architecture
- Sculley et al. (2015). *Hidden Technical Debt in Machine Learning Systems*.
- Google Cloud (2020, updated). *MLOps: Continuous Delivery and Automation
  Pipelines in Machine Learning*. Levels 0 (manual), 1 (automated pipeline,
  continuous training), 2 (CI/CD for the pipeline itself).
- AWS (2023). *Well-Architected Framework: Machine Learning Lens*.
- Kleppmann (2017). *Designing Data-Intensive Applications*.
- Huyen (2022). *Designing Machine Learning Systems*.
- Beyer et al. (2016). *Site Reliability Engineering*. SLI/SLO/error budget
  (budget = 1 - SLO; 99.9% over 30 days = 43.2 minutes), burn-rate alerts.
- Dean and Barroso (2013). *The Tail at Scale*. Hedged requests, tail
  latency amplification under fan-out.
- Nygard (2018). *Release It!* (2nd ed.). Circuit breakers, bulkheads,
  timeouts.
- Reference architecture pieces: feature store with offline (columnar,
  point-in-time correct joins) and online (key-value, low latency) stores
  fed by the same transformation code; model registry with stages and
  promotion gates; orchestrated training DAG; shadow, canary, blue-green
  rollout; monitoring of input drift, prediction drift, and delayed labels.
- Tools to name where apt: Kubernetes, Docker, gRPC and protobuf, Kafka,
  Airflow, Dagster, Kubeflow Pipelines, MLflow (tracking, registry), DVC,
  Feast, Ray, Spark, Parquet, Arrow, ONNX and ONNX Runtime, Triton
  Inference Server, TorchServe, KServe, BentoML, Prometheus, Grafana,
  OpenTelemetry, Great Expectations, pandera, Evidently, pytest,
  Hypothesis, Terraform, Argo Rollouts, Redis, PostgreSQL, pgvector, FAISS.

### Model serving and scale
- Kwon et al. (2023). *Efficient Memory Management for Large Language Model
  Serving with PagedAttention* (vLLM). KV cache stored in fixed-size blocks
  with a block table, like virtual memory paging; cuts fragmentation.
- Yu et al. (2022). *Orca: A Distributed Serving System for
  Transformer-Based Generative Models*. Continuous (iteration-level)
  batching: requests join and leave the batch between decode steps.
- Crankshaw et al. (2017). *Clipper: A Low-Latency Online Prediction
  Serving System*. Adaptive batching, caching, model containers.
- Techniques: dynamic batching with max batch size and max queue delay;
  quantization (FP32 to INT8), distillation, pruning; prefill versus decode
  phases, time to first token versus tokens per second; autoscaling on
  queue depth or in-flight requests, not CPU; cold-start and warm pools;
  request hedging; load shedding; consistent hashing; two-stage retrieval
  then ranking; approximate nearest neighbor (HNSW, IVF); embedding
  caches; backpressure; idempotency keys.

### Testing, evaluation, experimentation
- Breck et al. (2017). *The ML Test Score: A Rubric for ML Production
  Readiness and Technical Debt Reduction*.
- Ribeiro et al. (2020). *Beyond Accuracy: Behavioral Testing of NLP Models
  with CheckList*. Minimum functionality, invariance, directional tests.
- Kohavi, Tang, and Xu (2020). *Trustworthy Online Controlled Experiments*.
  Sample size n per arm is about 16 * sigma^2 / delta^2 for 80% power at
  alpha 0.05; sample ratio mismatch check; CUPED variance reduction.
- Polyzotis et al. (2019). *Data Validation for Machine Learning*
  (TFX Data Validation: schema inference, skew and drift detection).
- Drift statistics: population stability index
  PSI = sum((a_i - e_i) * ln(a_i / e_i)), rule of thumb 0.1 watch, 0.25
  act; Kolmogorov-Smirnov; chi-square for categoricals.
- Calibration: expected calibration error, reliability diagrams;
  bootstrap confidence intervals; McNemar's test for paired classifiers.
- Evaluation harnesses: EleutherAI *lm-evaluation-harness*; UK AI Security
  Institute *Inspect* (a task = dataset + solver + scorer); Jimenez et al.
  (2024). *SWE-bench: Can Language Models Resolve Real-World GitHub
  Issues?* (graded by FAIL_TO_PASS and PASS_TO_PASS tests).

### Agents, LLM applications, harness engineering
- Anthropic (2024). *Building Effective Agents*. Workflows (predefined code
  paths) versus agents (model directs its own tool use); start simple.
- Lopopolo, OpenAI (2026). *Harness Engineering: Leveraging Codex in an
  Agent-First World*.
- Böckeler (2026). *Harness Engineering for Coding Agent Users*
  (martinfowler.com). Guides (feedforward) and sensors (feedback), each
  either computational (tests, linters, types) or inferential (model
  review).
- Anthropic (2025). *Effective Harnesses for Long-Running Agents*.
- Yao et al. (2023). *ReAct: Synergizing Reasoning and Acting in Language
  Models*.
- Lewis et al. (2020). *Retrieval-Augmented Generation for
  Knowledge-Intensive NLP Tasks*. Hybrid retrieval: BM25 plus vectors fused
  by reciprocal rank fusion, score = sum(1 / (k + rank)), k = 60; then a
  cross-encoder reranks the top 50 or so.
- Model Context Protocol (open protocol for exposing tools and data to
  model clients); AGENTS.md style instruction files.

### Responsible engineering, security, provenance
- OWASP (2025). *Top 10 for Large Language Model Applications* (prompt
  injection, sensitive information disclosure, supply chain, data and
  model poisoning, improper output handling, excessive agency, system
  prompt leakage, vector and embedding weaknesses, misinformation,
  unbounded consumption).
- MITRE. *ATLAS: Adversarial Threat Landscape for Artificial-Intelligence
  Systems*.
- NIST (2023). *Artificial Intelligence Risk Management Framework
  (AI RMF 1.0)*.
- Mitchell et al. (2019). *Model Cards for Model Reporting*.
- Gebru et al. (2021). *Datasheets for Datasets*.
- Lundberg and Lee (2017). *A Unified Approach to Interpreting Model
  Predictions* (SHAP). Ribeiro et al. (2016). *"Why Should I Trust You?"*
  (LIME).
- Hardt, Price, and Srebro (2016). *Equality of Opportunity in Supervised
  Learning*. Fairlearn, AIF360 as toolkits.
- Dwork and Roth (2014). *The Algorithmic Foundations of Differential
  Privacy*. Abadi et al. (2016). *Deep Learning with Differential Privacy*.
- Goodfellow, Shlens, and Szegedy (2015). *Explaining and Harnessing
  Adversarial Examples*.
- Supply chain: SLSA provenance levels, Sigstore signing, SBOMs,
  safetensors versus pickle, content-addressed artifacts (SHA-256),
  lineage as a DAG of (code commit, data snapshot, config, environment).
- Leveson (2011). *Engineering a Safer World* (STPA).

## When you finish

Report: files changed, word count before and after per chapter, the
figures added (number and caption), listings you ran and listings you
could not run, and anything you were unsure of. Do not run the book
build, do not touch git, and do not edit files outside your assignment.
