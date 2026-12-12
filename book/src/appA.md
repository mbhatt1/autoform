# Appendix A: Practical Checklists

These checklists are meant to be copied into a project's tracker, wiki, or review template and adapted. They are not exhaustive, and no team needs every item on every project. A checklist item that nobody can answer is usually more valuable than one that is easily ticked, because it points to where the team's understanding is thin.

## Requirements Checklist

Use this list before committing to a model-based approach, and revisit it whenever the decision the model influences changes.

- [ ] The decision the model supports is written as a single sentence, naming who decides and what they decide.
- [ ] The cost of a wrong prediction has been estimated for false positives and false negatives separately.
- [ ] A non-ML baseline has been described, including its expected performance and its cost.
- [ ] Each goal has a measure, a data source for that measure, and a target, and the model-level metric is linked in writing to the system-level goal it is supposed to serve.
- [ ] The stakeholders who will be affected by the output have been identified, including people who will not use the system directly.
- [ ] Quality attributes such as latency, fairness, explainability, and availability have numeric or observable targets.
- [ ] The list of out-of-scope uses is written down and has been agreed with product and legal stakeholders.
- [ ] Legal and policy constraints on data use, retention, and automated decisions have been identified and assigned an owner.
- [ ] Assumptions about the environment, such as who uses the system, on what inputs, and under what conditions, are written down so that they can be monitored after launch.
- [ ] For each foreseeable kind of mistake, the team has written down what the user sees and how the user can notice, correct, or undo it.
- [ ] A hazard analysis proportionate to the stakes has been done, and each identified hazard has a mitigation or a recorded decision to accept it.
- [ ] Someone has been named to decide when the model should be stopped, and what the fallback process is.
- [ ] The required level of human oversight is stated and justified by the reversibility of the decision.
- [ ] The team has agreed on what success looks like after six months, not only at launch.

## Data Checklist

Use this list for every dataset that feeds training, evaluation, or live inference.

- [ ] Each data source has a named owner and a documented collection method.
- [ ] The data's provenance, including transformations applied since collection, is recorded.
- [ ] A datasheet or equivalent describes what the data contains, what it omits, and its known gaps.
- [ ] Consent, licensing, and purpose limitations have been checked against the intended use.
- [ ] Personal and sensitive fields are identified, minimized, and protected according to policy.
- [ ] Schema, types, ranges, and null rates are validated automatically at ingestion.
- [ ] Label definitions are written down, and the process for producing labels is documented.
- [ ] Label quality has been estimated, for example by double annotation on a sample.
- [ ] Known sampling biases are recorded, including which groups are underrepresented.
- [ ] Training, validation, and test splits respect time order and entity boundaries where needed.
- [ ] Duplicate and near-duplicate records have been checked for, both within the training data and across the splits.
- [ ] Every feature uses only information that will be available at prediction time, and this has been checked against event timestamps rather than assumed.
- [ ] Feature computation is identical in training and serving, or the differences are documented and tested.
- [ ] Retention periods are set, enforced, and tested.
- [ ] A request to delete or correct one person's data can be carried out, including in derived datasets and feature stores.
- [ ] Each dataset used for training is versioned, so that any model can be traced to the exact data that produced it.

## Model Evaluation Checklist

Use this list before a model is proposed for deployment, and again whenever the model, its data, or its population changes.

- [ ] The evaluation metric matches the decision cost, not only what is convenient to compute.
- [ ] A baseline comparison is reported on the same held-out data.
- [ ] Uncertainty is reported, for example through confidence intervals or repeated runs.
- [ ] The test set was not used for model selection or threshold tuning.
- [ ] Acceptance thresholds were fixed before the final test results were seen.
- [ ] The base rate of the positive class in the test data matches what production will see, or the metrics have been adjusted for the difference.
- [ ] Performance is broken down by relevant subgroups, with the minimum group size stated.
- [ ] Calibration has been checked, so that predicted probabilities mean what users will take them to mean.
- [ ] Error analysis has examined a sample of failures and grouped them into patterns.
- [ ] The model has been tested on data from a period later than its training data.
- [ ] Behavior on rare but important cases has been tested directly, with examples written down.
- [ ] Robustness to missing values, out-of-range inputs, and input-format changes has been checked.
- [ ] For prompted or generative components, the prompt is versioned and every change to it is run against a fixed evaluation set before release.
- [ ] Explanation methods have been applied and their outputs reviewed by someone who knows the domain.
- [ ] A model card has been drafted and reviewed, including the out-of-scope section.
- [ ] The threshold and its rationale are recorded alongside the model version.

## Deployment Checklist

Use this list before a model begins influencing live decisions, and treat it as a release gate.

- [ ] The model artifact is versioned, stored immutably, and linked to its training code and data versions.
- [ ] The serving environment matches the evaluation environment in library versions and feature code.
- [ ] Input validation rejects or flags malformed requests, and the behavior is tested.
- [ ] The inference interface is documented: input schema, meaning and range of the output, expected latency, and what a version change may alter.
- [ ] The system's behavior when the model times out or returns an error is defined, such as a default, a cached answer, or a queue, and it is tested.
- [ ] Latency and throughput have been measured under realistic load, with headroom stated.
- [ ] Service-level objectives are written down, with the indicators that measure them and the action taken when the error budget runs out.
- [ ] A canary or shadow deployment has run on live traffic, and its outputs were compared against the current process.
- [ ] Rollback is documented, has an owner, and has been tested in a drill within the past quarter.
- [ ] The fallback process runs without the model and has been exercised.
- [ ] Feature flags or configuration switches can disable the model without a full redeploy.
- [ ] Access controls restrict who can change the model, its threshold, or its configuration.
- [ ] Decision records include model version, inputs or a faithful reference to them, output, and human action.
- [ ] Users and affected parties have been notified as the disclosure policy requires.
- [ ] Staff have been trained on what the model does, what it does not do, and how to disagree with it.
- [ ] The release record names who approved the deployment and what evidence they reviewed.

## Monitoring Checklist

Use this list for a model in production. Review it at least monthly, and wire the signals to alerts where that is practical.

- [ ] Input distributions are tracked against the training and evaluation baselines.
- [ ] Missing-value rates and out-of-range rates are monitored for each feature.
- [ ] Output distributions are tracked, including the rate of positive or high-score predictions.
- [ ] Where ground truth arrives later, delayed accuracy and calibration are computed on a schedule.
- [ ] Subgroup performance is monitored, with thresholds for investigation written down.
- [ ] Human override rates are tracked, and both unusually low and unusually high rates trigger review.
- [ ] Appeal volume and reversal rates are reported to the model owner.
- [ ] Latency, error rates, and resource use have dashboards and alerts.
- [ ] Upstream data pipelines have freshness checks, and stale data is detected rather than silently used.
- [ ] Changes to third-party models or APIs are detected, by pinning versions where possible and by rerunning a fixed set of examples on a schedule.
- [ ] Inference and training costs are tracked against a budget.
- [ ] Drift alerts have a named responder and a documented first step.
- [ ] Each alert links to a runbook, and alerts that nobody acts on are retuned or removed.
- [ ] Incidents are logged with root cause, affected decisions, and corrective action.
- [ ] Retraining criteria are written down, and each retrain goes through the same evaluation gate as the original release.
- [ ] Monitoring itself is tested, so that a broken dashboard does not look like a healthy model.

## Responsible-Engineering Review Checklist

Use this list as a structured review before launch and at each significant change. High-stakes systems should have a review group that includes people outside the immediate team. Lower-stakes systems can use a lighter version, but the questions remain the same.

- [ ] The affected populations have been named, including groups who are not customers.
- [ ] Fairness criteria have been chosen deliberately, and the trade-offs among them have been discussed in writing.
- [ ] Disaggregated results have been reviewed, and gaps have a decision and an owner.
- [ ] People affected by the model's decisions can tell that a model is involved.
- [ ] Explanations offered to affected people are accurate about what they can and cannot show.
- [ ] A clear, findable process exists for challenging a decision, and it is staffed with people who can change the outcome.
- [ ] Human oversight matches the cost and reversibility of errors, and the review design discourages rubber-stamping.
- [ ] Privacy risks, including the possibility of reconstructing training data, have been assessed.
- [ ] Feedback loops, in which the model's outputs shape the data it will later be trained on, have been identified and their effects considered.
- [ ] Security risks, including adversarial inputs and misuse, have been considered and mitigated or accepted in writing.
- [ ] Vendor components have documentation, contractual obligations, and tested behavior on the buyer's data.
- [ ] Each decision the model influences has a named owner, and decision rights are written down.
- [ ] The model has an entry in the organization's model inventory, with its owner, purpose, and next review date.
- [ ] Audit records allow decisions to be reconstructed, with retention periods set by policy.
- [ ] Incident response, including notification of affected people, has been rehearsed.
- [ ] The review's findings, accepted risks, and conditions for launch are recorded and signed by the accountable owner.
