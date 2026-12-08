# Improvement Loop (Cadence)
Reconstructed from the pasted v0.3.0 file. Manual process; no automation.
Run after a failed test or overturned audit, every five runs, knowledge changes, and before publication (refresh sources at least monthly).
1. Capture input, output, expected result, model, skill version and attempt in evaluation log.
2. Classify failure (facts/source/safety/alignment/clarity/duration/feasibility/rubric/gap).
3. Locate root cause in instruction, rubric, knowledge, source or input.
4. Make smallest fix; patch for wording, minor for rule/field change; record changelog.
5. Retest failing case and regression suite; keep fix only if no regressions.
No silent weakening; human review overrides with both views logged; retain gaps; after three failures report UNRESOLVED.
Hook iteration: after actual publication record hook layers, platform, date and available metrics; vary one layer at a time, treat small samples as inconclusive. Minimum sample and success metric remain undefined. Update audience hypotheses only from evidence.
Refresh S01–S07 and AMFI S08–S09; read actual rules before publishing; resolve conflicts C-01–C-10; rerun tests. Backlog: measured read-aloud timing, independent human rubric review, alternative model comparison, remaining behavioral tests.
