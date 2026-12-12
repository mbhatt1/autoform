# Appendix B: Glossary

This glossary collects the terms used across the book. Where a term has more than one common meaning, the definition gives the sense used in this book.

## A

**A/B Test.** A controlled experiment that randomly assigns users or cases to two variants and compares an outcome measure between them.

**Accountability.** The obligation to explain and account for a system's decisions and their consequences, and to take corrective action. It is distinct from culpability, which concerns fault.

**Accuracy.** The proportion of predictions that are correct. It can mislead on imbalanced data, where a model that always predicts the majority class scores well while being useless.

**Adversarial Example.** An input deliberately modified so that a model produces a wrong output, often with changes too small for a person to notice.

**Agent.** A system in which a model, running in a loop, chooses which tools to call and when to stop, as opposed to a workflow whose steps are fixed in code.

**Agent Harness.** The software around a model that turns it into a working agent: the loop, tools, instructions, context assembly, permission policy, sandbox, checks, state, and telemetry.

**Algorithmic Bias.** Systematic and unfair differences in a system's outcomes across groups, arising from data, design choices, or deployment context. The phrase is also used loosely for statistical bias, so context matters.

**Approximate Nearest Neighbor Search.** Index structures, such as graph-based or clustered indexes, that find vectors close to a query vector much faster than exact search at the cost of occasionally missing a true neighbor.

**Area Under the ROC Curve (AUC).** A summary of how well a scoring model ranks positive cases above negative cases across all thresholds. A value of 0.5 corresponds to random ranking and 1.0 to perfect ranking.

**Automation Bias.** The tendency for people to give automated outputs more weight than their own judgment warrants, particularly when the output looks precise.

## B

**Backtesting.** Evaluating a model or strategy on historical data as though it were running live, respecting the order in which information would have arrived.

**Base Rate.** The proportion of cases in a population that belong to the positive class. When it is low, even an accurate detector produces mostly false alarms, and accuracy alone says little.

**Baseline.** A simple reference method, such as a rule, a majority-class predictor, or the current process, against which a model's gains must be measured.

**Batch Inference.** Generating predictions for many inputs at once on a schedule, rather than one request at a time in response to users.

## C

**Calibration.** The degree to which predicted probabilities match observed frequencies. A well-calibrated model that predicts a 0.7 probability is right about seventy percent of the time across such predictions.

**Canary Deployment.** Releasing a new version to a small fraction of traffic first, watching its behavior, and expanding only if the results are acceptable.

**Champion-Challenger.** A setup in which the current production model, the champion, is compared against a candidate, the challenger, often on live traffic, before the candidate replaces it.

**CI/CD.** Continuous integration and continuous delivery, the practice of automatically building, testing, and releasing software changes in small, frequent steps.

**Circuit Breaker.** A wrapper around a remote call that stops sending requests after repeated failures and fails fast until a trial request succeeds, protecting both caller and callee.

**Compaction.** Replacing older parts of an agent's conversation history with a summary so that work can continue within the context window.

**Concept Drift.** A change over time in the relationship between inputs and the target the model predicts, so that a model that once fit the world no longer does.

**Confidence Interval.** A range of values that, under stated assumptions, is expected to contain a parameter of interest with a specified frequency across repeated sampling. It is often reported around a metric.

**Confusion Matrix.** A table counting predictions by actual and predicted class. It shows true positives, false positives, false negatives, and true negatives, from which many metrics are derived.

**Context Engineering.** Deciding what information a model sees on each call, in what order and form, within its token budget.

**Context Window.** The maximum amount of text, measured in tokens, that a model can take as input on one call, including instructions, history, retrieved material, and tool output.

**Continuous Batching.** Scheduling for generative models in which requests join and leave the running batch between decoding steps instead of waiting for a whole batch to finish.

**Counterfactual Explanation.** A description of the smallest change to an input that would have produced a different output, such as the lower claims count that would have brought an insurance quote under a given premium.

**Cross-Validation.** Splitting data into several folds, training on all but one fold and testing on the held-out fold in turn, to estimate performance more stably.

**Culpability.** Fault or blameworthiness for a harmful outcome. It is distinct from accountability, which concerns who must explain an outcome and put it right.

## D

**Data Drift.** A change over time in the distribution of a model's inputs, also called covariate drift or covariate shift. It can degrade a model even when the relationship between inputs and target has not changed.

**Data Leakage.** The use, in training or evaluation, of information that will not be available at prediction time, such as the target itself or data from the future. It inflates evaluation results that then fail to hold in production.

**Data Lineage.** A record of where data came from and each transformation applied to it on the way to a model or report.

**Datasheet.** A structured document describing a dataset's collection, contents, known gaps, and recommended uses. It is the dataset counterpart of the model card.

**Decision Threshold.** The cutoff applied to a model's score to convert it into a decision, such as holding a parcel for inspection. Changing it trades false positives against false negatives.

**Deployment.** Making a model or system available to produce predictions for real users or processes, including the configuration and operations that keep it running.

**DevOps.** A set of practices that unites software development and operations through automation, shared responsibility, and fast feedback from production.

**Differential Privacy.** A formal framework that limits how much any single record can influence a computed result, giving a quantifiable guarantee about privacy loss.

**Distribution Shift.** A general term for any difference between the data a model was trained on and the data it encounters later. Data drift and concept drift are specific forms.

**Dynamic Batching.** Grouping requests that arrive close together into one model call, bounded by a maximum batch size and a maximum queue delay.

## E

**Embedding.** A dense numerical vector that represents an item, such as a word, image, or record, so that similar items lie close together in the vector space.

**Ensemble.** A model built by combining several models, such as by averaging their predictions or by voting, often to improve accuracy or stability.

**Error Budget.** The amount of unreliability a service can tolerate over a period while still meeting its service-level objective. Spending it quickly is a signal to slow changes.

**Evaluation Harness.** Software that runs a system under test over a dataset of cases and scores the results, commonly structured as dataset, solver, and scorer.

**Evaluation Set.** Any data kept out of training and used to measure a model. Validation sets and test sets are both evaluation sets, and the general term is used where the distinction does not matter.

**Explainability.** The ability to present the reasons behind a model's behavior in terms useful to a particular audience. Explanations can be global or local.

## F

**F1 Score.** The harmonic mean of precision and recall, summarizing them in one number. It can hide which of the two is weak.

**Fairness.** A set of criteria for judging whether a system treats people and groups equitably. Common criteria conflict with one another, so choosing among them is a value-laden decision.

**Fallback.** A documented process or simpler method that runs when the model is unavailable, disabled, or judged unsafe to use.

**False Negative.** A case where the true outcome is positive but the model predicts negative. Its cost depends on the decision the model supports.

**False Positive.** A case where the true outcome is negative but the model predicts positive.

**Feature.** An input variable used by a model, often derived from raw data through transformation or aggregation.

**Feature Engineering.** The work of constructing useful input variables from raw data, drawing on domain knowledge and careful checking for leakage.

**Feature Importance.** A measure of how much each feature contributes to a model's predictions, computed in one of several ways that can disagree with one another.

**Feature Store.** A shared service or repository that computes, stores, and serves features, so that training and serving use the same definitions and values.

**Feedback Loop.** A situation in which a system's outputs influence the data it later observes or is trained on, so that early errors or biases can reinforce themselves.

**Few-Shot Prompting.** Supplying a small number of worked examples within a prompt so that a language model follows a pattern without any change to its weights. Zero-shot prompting, by contrast, gives instructions alone.

**Fine-Tuning.** Continuing the training of a pretrained model on a narrower dataset, so that it performs better for a specific task or domain.

**Foundation Model.** A large model trained on broad data that can be adapted to many downstream tasks, through prompting, fine-tuning, or other methods.

## G

**Global Explanation.** A description of how a model behaves across its inputs as a whole, such as which features tend to matter most.

**Golden Dataset.** A carefully curated and trusted set of examples with verified answers, used to check that a system continues to behave correctly over time.

**Graceful Degradation.** Continuing to provide reduced but acceptable service when a component fails or its inputs are missing, rather than failing completely.

**Ground Truth.** The verified correct answer for an example, against which predictions are judged. In practice it is often approximate or delayed.

**Guardrail.** A check or constraint placed around a model's inputs or outputs to block categories of unsafe or out-of-scope behavior.

**Guide.** In harness engineering, a feedforward control that steers an agent before it acts, such as an instruction file, an example, or an architectural rule.

## H

**Hallucination.** A fluent output from a generative model that is false or unsupported by its inputs or sources. The term describes the output, not the mechanism that produced it.

**Harness Engineering.** The practice of designing, testing, and operating the software that surrounds a model, with attention to what the system should prevent, measure, and correct.

**Hazard Analysis.** A structured examination of how a system could cause harm, the conditions that lead to harm, and the controls that prevent or limit it.

**Hedged Request.** A duplicate request sent to a second replica after a short delay, using whichever response returns first, to cut tail latency.

**Held-Out Data.** Data withheld from training so that performance is measured on examples the model has not seen. Validation and test sets are both held out.

**Human-in-the-Loop.** A design in which a person must act on or approve each output before it takes effect. In a human-on-the-loop design, by contrast, the system acts by default and a person monitors it and can intervene.

**Hyperparameter.** A setting chosen before training, such as the learning rate or tree depth, rather than learned from the data.

## I

**Idempotence.** The property that performing an operation twice has the same effect as performing it once. It makes retries after a failure safe.

**Incident Postmortem.** A written review of an incident that describes what happened, why, how it was corrected, and what will change. A blameless postmortem looks for causes in the system and its processes rather than faulting individuals.

**Inference.** Using a trained model to produce an output from new input. It is distinct from training, and it is usually where latency and cost concerns arise.

**Infrastructure as Code.** Defining servers, networks, and services in version-controlled files that can be reviewed, tested, and reproduced automatically.

**Input Validation.** Checks on incoming data for type, range, format, and completeness, performed before the data reaches a model.

**Interpretability.** The degree to which a human can understand the mechanism by which a model produces its output. It is often used interchangeably with explainability, though the two are not identical.

## K

**Key-Value Cache (KV Cache).** In transformer inference, the stored attention keys and values for tokens already processed, reused at each decoding step so earlier tokens are not recomputed.

**Kill Switch.** A mechanism that immediately disables a model or feature and returns the process to a safe state, operated by someone with clear authority to use it.

## L

**Label.** The target value attached to an example in supervised learning, produced by people, measurement, or later outcomes. Label quality often limits model quality.

**Lagging Indicator.** A measure of outcomes that becomes visible only after the fact, such as confirmed errors or completed appeals.

**Large Language Model.** A neural network trained on very large text corpora to predict and generate language. Its behavior depends heavily on prompts and on the data used in its training.

**Latency.** The time between a request and its response. For models, it includes preprocessing, inference, and any network or queuing delay.

**Leading Indicator.** A measure that changes early and tends to predict a later outcome, such as input drift ahead of a drop in accuracy. It is used to anticipate problems before a lagging indicator shows them.

**Local Explanation.** A description of why a model produced a particular output for one specific input.

## M

**Machine-Learning Pipeline.** A sequence of automated stages that ingests data, prepares features, trains and evaluates models, and publishes artifacts for deployment.

**MLOps.** The practices and tooling that support building, deploying, and operating machine-learning systems reliably, drawing on DevOps principles.

**Model Card.** A structured document describing a trained model's intended use, evaluation, limitations, and maintenance, kept alongside the model.

**Model Inventory.** A register of every model used in an organization, including its owner, the decisions it influences, and its review history.

**Model Registry.** A system that stores model versions with their metadata, lineage, and approval status, so that deployments can refer to specific versions.

**Model Serving.** The infrastructure and interface that receive requests, run a model on them, and return predictions.

**Monitoring.** Continuous observation of a system's inputs, outputs, performance, and operation, with alerts when values leave expected ranges.

## N

**Nondeterminism.** Variation in outputs for the same input, caused by randomness in training, parallel computation, or sampling during generation. It complicates reproducibility and testing.

## O

**Observability.** The ability to understand a system's internal state from the data it emits, typically through logs, metrics, and traces.

**Offline Evaluation.** Assessing a model using historical data before it is exposed to live users. It is cheap and fast, but it may not predict live behavior.

**Out-of-Distribution Input.** An input unlike anything the model saw during training. Models often produce confident outputs for such inputs, which is a reason to detect them.

**Overfitting.** Fitting the training data, including its noise, so closely that the model generalizes poorly to new data. The opposite problem, underfitting, is a model too simple to capture the structure in the data at all.

**Oversight.** Human supervision of automated decisions, including the ability to review, override, and stop them. Its effectiveness depends on design, not only on presence.

## P

**Parameter.** A value learned from data during training, such as a weight in a neural network or a coefficient in a linear model.

**Point-in-Time Join.** A join that attaches to each training example only the feature values that were known at that example's timestamp, preventing leakage from the future.

**Population Stability Index (PSI).** A drift statistic that sums, over bins, the difference between actual and expected proportions multiplied by the logarithm of their ratio.

**Precision.** The proportion of positive predictions that are correct. It matters most when false positives are costly.

**Prediction.** An output of a model for a given input, such as a score, a class label, or a generated value.

**Prompt.** The input text, instructions, and context supplied to a language model to shape its output.

**Prompt Injection.** An attack in which text inside an input or retrieved document tries to override the instructions a language model was given.

**Provenance.** The recorded origin and history of an artifact such as a dataset or model: where it came from, who or what produced it, and from which inputs. Data lineage is the provenance of data.

**Proxy.** A measurable quantity used in place of one that cannot be observed directly, such as clicks standing in for satisfaction. In fairness work, a proxy is also a feature that correlates with a protected attribute and can carry its influence into a model.

## Q

**Quality Attribute.** A property of a system, such as latency, accuracy, fairness, or maintainability, that the system must meet to be acceptable.

**Quantization.** Storing model weights, and sometimes activations, at lower numeric precision, for example 8-bit integers instead of 32-bit floats, to reduce memory and latency.

## R

**Recall.** The proportion of actual positive cases that the model identifies. It matters most when missing a positive case is costly.

**Reciprocal Rank Fusion.** A method for merging several ranked lists in which each item scores the sum of 1 / (k + rank) across the lists.

**Red Teaming.** Deliberate, adversarial testing by a dedicated group that tries to make a system fail or behave unsafely, in order to find weaknesses before users do.

**Reliability.** The probability that a system performs its intended function without failure over a stated period and under stated conditions.

**Reproducibility.** The ability to obtain the same results again from the same code, data, and configuration, which requires recorded versions of each.

**Reranker.** A slower, more accurate model that reorders a short list of candidates produced by a fast retrieval stage.

**Responsible Engineering.** The practice of treating safety, fairness, transparency, accountability, and privacy as requirements to be designed for throughout a project, rather than checked at the end.

**Retraining.** Training a model again, usually on newer data, to restore or improve performance.

**Retrieval-Augmented Generation.** A pattern in which a generative model is given passages retrieved from a trusted source at query time, so that its answers can draw on current or specific information.

**Robustness.** The degree to which a model's performance holds under perturbations, noise, missing data, or inputs unlike the training data.

**ROC Curve.** A plot of the true positive rate against the false positive rate across all decision thresholds. It shows the trade-off the threshold controls.

**Rollback.** Returning a system to a previous, known-good version after a release causes problems.

**Runbook.** A short written procedure for diagnosing and handling a specific kind of operational problem, kept where the on-call engineer can find it.

## S

**Safety.** Freedom from unacceptable harm. In machine-learning systems, it concerns harmful outputs and actions as well as the consequences of errors.

**Sandbox.** An isolated execution environment that limits what code or an agent can read, write, and reach on the network.

**Schema.** A formal description of the expected structure, types, and constraints of a dataset or message, used to validate data.

**Sensor.** In harness engineering, a feedback control that checks an agent's work after it acts, such as a test suite, a type checker, or a reviewing model.

**Service-Level Indicator.** A measured quantity that describes some aspect of a service's behavior, such as the fraction of requests answered within a time limit.

**Service-Level Objective.** A target value for a service-level indicator over a period, such as ninety-nine percent of requests succeeding within a given latency.

**Shadow Deployment.** Running a new model on live traffic without letting its outputs affect decisions, so that its behavior can be compared with the current system.

**Slice-Based Evaluation.** Evaluating a model separately on defined subsets of the data, chosen for their importance or their risk, to find failures that aggregate metrics conceal. Reporting results by demographic group in this way is also called disaggregated evaluation.

**Stakeholder.** Any person or group with an interest in, or affected by, a system's design or behavior, including people who never use it directly.

**Supervised Learning.** Learning a mapping from inputs to known target values from labeled examples.

## T

**Technical Debt.** The future cost created by choosing a quicker or simpler solution now. In machine-learning systems it accumulates in data dependencies, configuration, and glue code.

**Telemetry.** Data that a running system records about itself and its use, such as metrics, logs, traces, and user-interaction events. It is the raw material for monitoring and for measuring quality in production.

**Test Set.** Held-out data reserved for the final assessment of a model. It should be used sparingly, because every decision made by looking at it turns it a little more into a tuning set.

**Threat Model.** A structured description of who might attack a system, what they want, how they could do it, and what defenses apply.

**Time to First Token.** The delay between sending a request to a generative model and receiving the first piece of output.

**Tool Call.** A structured request from a model to run a named function with arguments, executed by the harness, which returns the result to the model.

**Trace.** A record of one request or agent run as a tree of timed steps, used for debugging, cost accounting, and evaluation.

**Training Set.** The data used to fit a model's parameters.

**Training-Serving Skew.** A mismatch between the way inputs are prepared for training and the way they are prepared at serving time, often caused by separate code paths. The model then receives data unlike what it learned from.

**Transparency.** Openness about a system's existence, purpose, data, and behavior, sufficient for affected people and oversight bodies to understand and challenge it.

## V

**Validation Set.** Held-out data used during development to compare configurations and tune hyperparameters, kept separate from both the training data and the test set.

**Versioning.** Assigning stable identifiers to code, data, models, and configurations so that any result can be traced to the exact inputs that produced it.
