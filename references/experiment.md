# Single-Variable Controlled Evaluation

State the hypothesis, primary metric, and non-negotiable acceptance criteria first. Separate testing prompt/rule impact from testing architecture impact.

- **Testing rules**: Run the baseline rules and new rules from the exact same repository snapshot. Keep model version, tool permissions, budget, task prompt, and independent acceptance tests identical. If the control group accidentally loads the new rules, flag contamination and do not attribute results.
- **Testing architecture**: Hold prompts constant and run follow-up maintenance tasks on two behavior-equivalent implementations. Verify equivalence with the same black-box tests first. Never compare two different projects directly as a control.
- **Task coverage & isolation**: Cover local features, cross-module changes, bug fixes, and follow-up evolution. Run paired trials in isolated environments and fresh sessions, alternating execution order and repeating when feasible. Design only unless execution is explicitly authorized.
- **Required telemetry**: Record task, arm, snapshot, model, first-pass acceptance, final acceptance, regressions, manual interventions, wall time, input/output tokens, tool calls, modules touched, failure reason, and data source for every run. Record missing values as `NA`. Treat file count as diagnostic only.
- **Metrics & bias control**: Compute first-pass rate as first-attempt independent passes divided by all attempts. Keep timeouts and failures in the denominator; list environment faults separately. Report pass counts and regressions before comparing cost on tasks both arms passed, and also report total cost across all attempts to avoid survivor bias.
- **Bounded conclusions**: Qualify conclusions when quality drops, sample size is small, or cost telemetry is incomplete. State which task types benefit and which counterexamples require rule adjustments. Never claim experiment outcomes prove model training-data bias directly.
