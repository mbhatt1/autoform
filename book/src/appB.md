# Appendix B: Glossary

This glossary collects the terms used across the book. Where a term has more than one common meaning, the definition gives the sense used in this book. Terms that appear in bold within a definition are also defined here.

## A

**Accountability.** The obligation to explain and account for a system's decisions and their consequences, and to take corrective action. It is distinct from culpability, which concerns fault.

**Accuracy.** The proportion of predictions that are correct. It can mislead on imbalanced data, where a model that always predicts the majority class scores well while being useless.

**Active Learning.** A training strategy in which the model selects the unlabeled examples it would most benefit from having labeled, so that annotation effort goes where it helps most.

**Adversarial Example.** An input deliberately modified so that a model produces a wrong output, often with changes too small for a person to notice.

**Algorithmic Bias.** Systematic and unfair differences in a system's outcomes across groups, arising from data, design choices, or deployment context. The phrase is also used loosely for statistical bias, so context matters.

**Area Under the ROC Curve.** A summary of how well a scoring model ranks positive cases above negative cases across all thresholds. A value of 0.5 corresponds to random ranking.

**Automation Bias.** The tendency for people to give automated outputs more weight than their own judgment warrants, particularly when the output looks precise.

**A/B Test.** A controlled experiment that randomly assigns users or cases to two variants and compares an outcome measure between them.

## B

**Backtesting.** Evaluating a model or strategy on historical data as though it were running live, respecting the order in which information would have arrived.

**Baseline.** A simple reference method, such as a rule, a majority-class predictor, or the current process, against which a model's gains must be measured.

**Batch Inference.** Generating predictions for many inputs at once on a schedule, rather than one request at a time in response to users.

## C

**Calibration.** The degree to which predicted probabilities match observed frequencies. A well-calibrated model that predicts a 0.7 probability is right about seventy percent of the time across such predictions.

**Canary Deployment.** Releasing a new version to a small fraction of traffic first, watching its behavior, and expanding only if the results are acceptable.

**Champion-Challenger.** A setup in which the current production model, the champion, is compared against a candidate, the challenger, often on live traffic, before the candidate replaces it.

**CI/CD.** Continuous integration and continuous delivery, the practice of automatically building, testing, and releasing software changes in small, frequent steps.

**Concept Drift.** A change over time in the relationship between inputs and the target the model predicts, so that a model that once fit the world no longer does.

**Confidence Interval.** A range of values that, under stated assumptions, is expected to contain a parameter of interest with a specified frequency across repeated sampling. It is often reported around a metric.

**Confusion Matrix.** A table counting predictions by actual and predicted class. It shows true positives, false positives, false negatives, and true negatives, from which many metrics are derived.

**Continuous Training.** Automatically retraining a model on new data as it arrives, under a gate that checks the new model before it is promoted.

**Counterfactual Explanation.** A description of the smallest change to an input that would have produced a different output, such as the income that would have led to approval.

**Covariate Shift.** A change in the distribution of inputs while the relationship between inputs and outputs stays the same.

**Cross-Validation.** Splitting data into several folds, training on all but one fold and testing on the held-out fold in turn, to estimate performance more stably.

## D

**Data Drift.** A change in the statistical properties of input data over time, which may degrade a model even when the underlying relationship has not changed.

**Data Leakage.** Information from outside the training context, such as the target or future data, that inflates evaluation results and does not hold in production.

**Data Lineage.** A record of where data came from and each transformation applied to it on the way to a model or report.

**Datasheet.** A structured document describing a dataset's collection, contents, known gaps, and recommended uses, proposed as a counterpart to the model card.

**Decision Threshold.** The cutoff applied to a model's score to convert it into a decision, such as flagging a transaction. Changing it trades false positives against false negatives.

**Deployment.** Making a model or system available to produce predictions for real users or processes, including the configuration and operations that keep it running.

**Differential Privacy.** A formal framework that limits how much any single record can influence a computed result, giving a quantifiable guarantee about privacy loss.

**Disaggregated Evaluation.** Reporting performance separately for subgroups of the population, so that differences hidden by an overall average become visible.

**DevOps.** A set of practices that unites software development and operations through automation, shared responsibility, and fast feedback from production.

**Distributional Shift.** A general term for any change between the data a model was trained on and the data it encounters later. Covariate shift and concept drift are specific forms.

## E

**Embedding.** A dense numerical vector that represents an item, such as a word, image, or record, so that similar items lie close together in the vector space.

**Ensemble.** A model built by combining several models, such as by averaging their predictions or by voting, often to improve accuracy or stability.

**Error Budget.** The amount of unreliability a service can tolerate over a period while still meeting its service-level objective. Spending it quickly is a signal to slow changes.

**Evaluation Set.** Data used to compare models or tune choices during development. It must be kept separate from the training data and, ideally, from the final test set.

**Explainability.** The ability to present the reasons behind a model's behavior in terms useful to a particular audience. Explanations can be global or local.

## F

**Fairness.** A set of criteria for judging whether a system treats people and groups equitably. Common criteria conflict with one another, so choosing among them is a value-laden decision.

**Fallback.** A documented process or simpler method that runs when the model is unavailable, disabled, or judged unsafe to use.

**False Negative.** A case where the true outcome is positive but the model predicts negative. Its cost depends on the decision the model supports.

**False Positive.** A case where the true outcome is negative but the model predicts positive.

**Feature.** An input variable used by a model, often derived from raw data through transformation or aggregation.

**Feature Engineering.** The work of constructing useful input variables from raw data, drawing on domain knowledge and careful checking for leakage.

**Feature Importance.** A measure of how much each feature contributes to a model's predictions, computed in one of several ways that can disagree with one another.

**Few-Shot Prompting.** Supplying a small number of worked examples within a prompt so that a language model follows a pattern without any change to its weights.

**Fine-Tuning.** Continuing the training of a pretrained model on a narrower dataset, so that it performs better for a specific task or domain.

**Foundation Model.** A large model trained on broad data that can be adapted to many downstream tasks, through prompting, fine-tuning, or other methods.

**F1 Score.** The harmonic mean of precision and recall, summarizing them in one number. It can hide which of the two is weak.

## G

**Global Explanation.** A description of how a model behaves across its inputs as a whole, such as which features tend to matter most.

**Golden Dataset.** A carefully curated and trusted set of examples with verified answers, used to check that a system continues to behave correctly over time.

**Ground Truth.** The verified correct answer for an example, against which predictions are judged. In practice it is often approximate or delayed.

**Guardrail.** A check or constraint placed around a model's inputs or outputs to block categories of unsafe or out-of-scope behavior.

## H

**Hallucination.** A fluent output from a generative model that is false or unsupported by its inputs or sources. The term describes the output, not the mechanism that produced it.

**Hazard Analysis.** A structured examination of how a system could cause harm, the conditions that lead to harm, and the controls that prevent or limit it.

**Holdout Set.** Data withheld from training and used for a final, unbiased estimate of performance. It should be used rarely, so that it does not become a tuning set in disguise.

**Human-in-the-Loop.** A design in which a person must act on or approve each output before it takes effect.

**Hyperparameter.** A setting chosen before training, such as the learning rate or tree depth, rather than learned from the data.

## I

**Incident Postmortem.** A written review of an incident that describes what happened, why, how it was corrected, and what will change, without assigning blame to individuals.

**Inference.** Using a trained model to produce an output from new input. It is distinct from training, and it is usually where latency and cost concerns arise.

**Infrastructure as Code.** Defining servers, networks, and services in version-controlled files that can be reviewed, tested, and reproduced automatically.

**Input Validation.** Checks on incoming data for type, range, format, and completeness, performed before the data reaches a model.

**Interpretability.** The degree to which a human can understand the mechanism by which a model produces its output. It is often used interchangeably with explainability, though the two are not identical.

## K

**Kill Switch.** A mechanism that immediately disables a model or feature and returns the process to a safe state, operated by someone with clear authority to use it.

## L

**Label.** The target value attached to an example in supervised learning, produced by people, measurement, or later outcomes. Label quality often limits model quality.

**Lagging Indicator.** A measure of outcomes that becomes visible only after the fact, such as realized losses or completed appeals.

**Latency.** The time between a request and its response. For models, it includes preprocessing, inference, and any network or queuing delay.

**Leading Indicator.** A measure that changes early and is correlated with a later outcome, such as data freshness or input drift, used to anticipate problems.

**Large Language Model.** A neural network trained on very large text corpora to predict and generate language. Its behavior depends heavily on prompts and on the data used in its training.

**Local Explanation.** A description of why a model produced a particular output for one specific input.

## M

**Machine-Learning Pipeline.** A sequence of automated stages that ingests data, prepares features, trains and evaluates models, and publishes artifacts for deployment.

**Model Card.** A structured document describing a trained model's intended use, evaluation, limitations, and maintenance, kept alongside the model.

**Model Drift.** A decline in a model's predictive performance over time, usually caused by data drift or concept drift.

**Model Inventory.** A register of every model used in an organization, including its owner, the decisions it influences, and its review history.

**Model Registry.** A system that stores model versions with their metadata, lineage, and approval status, so that deployments can refer to specific versions.

**Model Serving.** The infrastructure and interface that receive requests, run a model on them, and return predictions.

**MLOps.** The practices and tooling that support building, deploying, and operating machine-learning systems reliably, drawing on DevOps principles.

**Monitoring.** Continuous observation of a system's inputs, outputs, performance, and operation, with alerts when values leave expected ranges.

## N

**Nondeterminism.** Variation in outputs for the same input, caused by randomness in training, parallel computation, or sampling during generation. It complicates reproducibility and testing.

## O

**Observability.** The ability to understand a system's internal state from the data it emits, typically through logs, metrics, and traces.

**Offline Evaluation.** Assessing a model using historical data before it is exposed to live users. It is cheap and fast, but it may not predict live behavior.

**Out-of-Distribution Input.** An input unlike anything the model saw during training. Models often produce confident outputs for such inputs, which is a reason to detect them.

**Overfitting.** A model that fits the training data, including its noise, too closely and therefore generalizes poorly to new data.

**Oversight.** Human supervision of automated decisions, including the ability to review, override, and stop them. Its effectiveness depends on design, not only on presence.

## P

**Parameter.** A value learned from data during training, such as a weight in a neural network or a coefficient in a linear model.

**Precision.** The proportion of positive predictions that are correct. It matters most when false positives are costly.

**Prediction.** An output of a model for a given input, such as a score, a class label, or a generated value.

**Prompt.** The input text, instructions, and context supplied to a language model to shape its output.

**Prompt Injection.** An attack in which text inside an input or retrieved document tries to override the instructions a language model was given.

## Q

**Quality Attribute.** A property of a system, such as latency, accuracy, fairness, or maintainability, that the system must meet to be acceptable.

## R

**Recall.** The proportion of actual positive cases that the model identifies. It matters most when missing a positive case is costly.

**Red Teaming.** Deliberate, adversarial testing by a dedicated group that tries to make a system fail or behave unsafely, in order to find weaknesses before users do.

**Reliability.** The probability that a system performs its intended function without failure over a stated period and under stated conditions.

**Reproducibility.** The ability to obtain the same results again from the same code, data, and configuration, which requires recorded versions of each.

**Responsible AI.** An umbrella term for practices that make machine-learning systems safe, fair, transparent, accountable, and privacy-respecting. The term is used in many inconsistent ways.

**Retraining.** Training a model again, usually on newer data, to restore or improve performance.

**Retrieval-Augmented Generation.** A pattern in which a generative model is given passages retrieved from a trusted source at query time, so that its answers can draw on current or specific information.

**Robustness.** The degree to which a model's performance holds under perturbations, noise, missing data, or inputs unlike the training data.

**Rollback.** Returning a system to a previous, known-good version after a release causes problems.

**ROC Curve.** A plot of the true positive rate against the false positive rate across all decision thresholds. It shows the trade-off the threshold controls.

## S

**Safety.** Freedom from unacceptable harm. In machine-learning systems, it concerns harmful outputs and actions as well as the consequences of errors.

**Schema.** A formal description of the expected structure, types, and constraints of a dataset or message, used to validate data.

**Service-Level Indicator.** A measured quantity that describes some aspect of a service's behavior, such as the fraction of requests answered within a time limit.

**Service-Level Objective.** A target value for a service-level indicator over a period, such as ninety-nine percent of requests succeeding within a given latency.

**Serving Skew.** A mismatch between the features a model saw in training and those it receives in production, often caused by different code paths.

**Shadow Deployment.** Running a new model on live traffic without letting its outputs affect decisions, so that its behavior can be compared with the current system.

**Slice-Based Evaluation.** Evaluating a model on defined subsets of data, chosen for their importance or their risk, to find failures that aggregate metrics conceal.

**Stakeholder.** Any person or group with an interest in, or affected by, a system's design or behavior, including people who never use it directly.

**Supervised Learning.** Learning a mapping from inputs to known target values from labeled examples.

## T

**Technical Debt.** The future cost created by choosing a quicker or simpler solution now. In machine-learning systems it accumulates in data dependencies, configuration, and glue code.

**Test Set.** Data reserved for the final assessment of a model, used sparingly to avoid tuning to it.

**Threat Model.** A structured description of who might attack a system, what they want, how they could do it, and what defenses apply.

**Trade-off.** A situation in which improving one quality attribute worsens another, so that a choice must be made and justified.

**Training Set.** The data used to fit a model's parameters.

**Transparency.** Openness about a system's existence, purpose, data, and behavior, sufficient for affected people and oversight bodies to understand and challenge it.

## U

**Underfitting.** A model too simple to capture the real structure in the data, so that it performs poorly on both training and new data.

**Uncertainty Quantification.** Methods for estimating how confident a model is in its predictions, to support decisions about when to defer or seek review.

## V

**Validation Set.** Data used during development to compare configurations and tune hyperparameters, kept separate from the training and test data.

**Vendor Lock-in.** A dependence on a supplier's specific product or interface that makes switching costly, which can limit a buyer's ability to correct or replace a component.

**Versioning.** Assigning stable identifiers to code, data, models, and configurations so that any result can be traced to the exact inputs that produced it.

## Z

**Zero-Shot Prompting.** Asking a language model to perform a task with instructions alone, without worked examples in the prompt.
