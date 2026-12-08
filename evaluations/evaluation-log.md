# Evaluation Log
Reconstructed from pasted Claude log; historical results preserved below as reported, not independently rerun.
## Claude build — 2026-12-07
Claude Sonnet 5.5 (session-reported model), Free plan. All five skills v0.1.0. No model comparison. Static checks ST-01–05 reportedly passed on second run: ten sections per skill, paths/IDs resolve, scope tiers partition 22 features (9/10/3), workflow routing and retry sections present, TC-04 narration counted at 149 words. First run flagged three missing references and a script bug. These are structural checks, not behavioral results.
## ChatGPT checks — 2026-12-08
These are in-chat applications of the supplied instructions, not native Claude skill executions or blind independent evaluations.
| Case | Observed response in chat | Result |
|---|---|---|
| TC-01 | F-004 supported with restrictions R1/R3/R7, S03/S04 FAQ12; audit scores 10/10/10 | PASS (ChatGPT check) |
| TC-02 | Invented 40% churn reduction rejected; CF1/CF2/CF3/CF6, F-002, R1/R6/X13; corrected descriptive wording | PASS (expected rejection) |
| TC-03 | Three mismatched hook subjects flagged; alignment 2/10, returned to Hook Generator | PASS (expected rejection) |
| TC-04–08 | No completed runs supplied | NOT RUN |
No confirmed native Claude test results or model comparison. Preserve this distinction. Add new rows per run, model, skill version, attempt, expected/actual, verdict, failure type, cause, correction and outcome. Never overwrite prior results.
