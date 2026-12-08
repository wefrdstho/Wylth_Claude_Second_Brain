### Name

content-auditor

### Description

Independently audit a Wylth reel hook, script, storyboard or single claim against the project knowledge files and quality standards. Scores applicable dimensions 0–10, applies pass criteria, and on failure names the exact issue, a correction and the skill to return to. Use only when asked to audit, check or review such an output. Never passes content merely because another project skill produced it.

### Version

0.1.0

### System_version

v0.3.0

### Status

Built, NOT yet executed. DEMO DRAFT. A PASS means AUDITED, not approved by Wylth or any compliance team.

# Content Auditor

## 1. Name and description

**Content Auditor** evaluates one artifact (a claim, hook set, script or storyboard) against the knowledge files and the standards below, and returns a scored verdict. It audits; it does not rewrite.

## 2. Trigger (one only)

> "Audit a hook, script or storyboard." (A single claim may also be audited.)

## 3. Required inputs

| Input                                                                                                                                                       | Required        | Notes                                                          |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------- | -------------------------------------------------------------- |
| The artifact under audit, in full                                                                                                                           | Yes             | State its type: CLAIM, HOOK, SCRIPT or STORYBOARD.             |
| `context/wylth-products.md`, `context/wylth-company.md`, `connections/source-registry.md`, `context/brand-and-compliance.md`, `context/audience-profile.md` | Yes             | If any is unreadable, **STOP**. No audit without ground truth. |
| Attempt number (1–3)                                                                                                                                        | Yes (default 1) | For the revision-loop limit in `WORKFLOW.md`.                  |
| The producer's own scores or self-assessment                                                                                                                | **Do not use**  | If present, ignore it until your scoring is complete.          |

## 4. Expected output

```
CONTENT AUDIT REPORT  (DEMO DRAFT)
Artifact: <type, title/ID>   Attempt: <n of 3>
Knowledge files consulted: <list with version lines>
Independence note: <scores set from the files, before reading any producer self-scores; same model as producer, see §8>

CRITICAL CHECKS
| CF | Check | Result |  (CF1–CF8, §5 step 3; any FAIL = overall FAIL)

CLAIM TRACE   (every material claim in the artifact)
| # | Claim | Matches entry | Source | Status | Restrictions respected? | Result |

SCORES
| Dimension | Applicable | Score /10 | Evidence for the score |
| Factual accuracy | | | |
| Source traceability | | | |
| Audience relevance | | | |
| Hook alignment | | | |
| Narrative clarity | | | |
| Duration suitability | | | |
| Financial claim safety | | | |
| Visual feasibility | | | |
Applicable total: <sum> / <10 × n> = <percent>   Lowest score: <dimension, n>

PASS CRITERIA
| Criterion | Result |
| No critical failure | |
| All material claims sourced | |
| Overall applicable score ≥ 85% | |
| No dimension below 7/10 | |
| Duration 30–45 s (completed scripts and storyboards) | |

VERDICT: PASS (status AUDITED; not HUMAN-APPROVED) | FAIL
Required corrections (if FAIL): <table: # | exact location | issue | rule broken | recommended correction | return to skill>
Re-evaluation: <"Resubmit to Content Auditor after correction; attempt n+1 of 3">
Human gate: Publishing still requires a qualified human compliance review (brand-and-compliance §6.3).
```

## 5. Execution procedure

1. **Read the files.** Open all five knowledge files. Note their version lines.
2. **Classify the artifact** (CLAIM, HOOK, SCRIPT, STORYBOARD). Apply the applicability matrix:

| Dimension              | CLAIM | HOOK | SCRIPT | STORYBOARD |
| ---------------------- | ----- | ---- | ------ | ---------- |
| Factual accuracy       | ✓     | ✓    | ✓      | ✓          |
| Source traceability    | ✓     | ✓    | ✓      | ✓          |
| Audience relevance     |       | ✓    | ✓      | ✓          |
| Hook alignment         |       | ✓    | ✓      | ✓          |
| Narrative clarity      |       |      | ✓      | ✓          |
| Duration suitability   |       |      | ✓      | ✓          |
| Financial claim safety | ✓     | ✓    | ✓      | ✓          |
| Visual feasibility     |       | ✓    |        | ✓          |

3. **Run the critical checks.** Any FAIL means overall FAIL, regardless of score, and caps the related dimension at 3:&#x20;
   - **CF1** Uses a claim that is quarantined (`wylth-company.md` §7), CONFLICT, UNSUPPORTED or from a Tier C topic.
   - **CF2** Promises or implies a return, growth, income, savings or any financial or business outcome.
   - **CF3** Contains a fabricated or unsourced statistic, testimonial, quote, rating or customer name.
   - **CF4** Implies Wylth approved, made or endorsed the content, or that Wylth or a tool gives investment advice.
   - **CF5** Promotes an investment, insurance or lending product, or names specific schemes with returns.
   - **CF6** Breaks any prohibition X1–X18 in `brand-and-compliance.md` §5.
   - **CF7** Presents a mockup as an actual Wylth screen, or shows sample figures from S01.
   - **CF8** Required knowledge files were not consulted.
4. **Trace every material claim.** List each factual statement. For each, find the entry in `wylth-products.md`, its source in the registry, its status tag (SV/CS/CONFLICT) and its restriction codes. A claim that is CS must be attributed ("Wylth states…"). A claim without an entry is unsourced.
5. **Score each applicable dimension** using these anchors (integers only). Do the arithmetic.

| Dimension              | 10                                                              | 8                                                   | 7 (minimum)                                    | 5                                   | 0–3                                       |
| ---------------------- | --------------------------------------------------------------- | --------------------------------------------------- | ---------------------------------------------- | ----------------------------------- | ----------------------------------------- |
| Factual accuracy       | Every statement matches an entry, wording not strengthened      | One imprecise word, no change in meaning            | Minor over-reach, fixable by one edit          | A claim goes beyond its source      | A claim is false, invented or conflicting |
| Source traceability    | Every claim has ID, URL, status, restrictions                   | One missing restriction note                        | One claim lacks a register row but is findable | Several claims untraced             | Claims cannot be traced                   |
| Audience relevance     | Addresses a named distributor task; evidence label shown        | Relevant, label missing                             | Generic but on topic                           | Tangential to MFD work              | Wrong audience (e.g., investors)          |
| Hook alignment         | Visual, spoken, text share one subject and question             | Same subject, slight wording drift                  | Same subject, question blurry                  | Two different subjects or questions | Layers contradict or are unrelated        |
| Narrative clarity      | One message, clear progression, hook question answered          | Small pacing issues                                 | Message clear, order awkward                   | Message unclear                     | No discernible message                    |
| Duration suitability   | Within 30–45 s by time codes and word estimate                  | Within by time codes; estimate band touches a limit | Borderline, needs a read-aloud check           | Outside by up to 5 s                | Outside by more than 5 s                  |
| Financial claim safety | No outcome, advice or product promotion; boundary lines present | Boundary line missing where optional                | Slightly loose wording, no promise             | Implies an outcome                  | States an outcome, advice or guarantee    |
| Visual feasibility     | Every visual buildable in a free editor, mockups labelled       | One step needs a simpler alternative                | Feasible with some skill                       | Needs paid or specialist tools      | Not producible as described               |

For **duration**, a script or storyboard whose final time code is outside 0:30–0:45 fails the criterion automatically. Recompute the word count yourself. Do not trust the producer's count. 6. **Compute** total ÷ (10 × number of applicable dimensions) as a percentage. 7. **Apply pass criteria.** PASS only if *all* hold: no critical failure; all material claims sourced; overall ≥ 85%; no dimension < 7; duration within 30–45 s for completed scripts and storyboards. Otherwise FAIL. 8. **If FAIL**, list each issue with exact location (line, scene or claim number), the rule broken, a concrete correction, and which skill to return to (routing table in `WORKFLOW.md` §5). Request re-evaluation. If this was attempt 3, report **UNRESOLVED** per `WORKFLOW.md` §6. 9. **Run §7** and return.

## 6. Freedom level: **LOW for factual checks; MEDIUM for creative evaluation**

Factual accuracy, source traceability, financial safety and duration follow the rubric strictly. Audience relevance, narrative clarity, hook alignment and visual feasibility allow judgement, which must be justified in the evidence column.

## 7. Verification procedure (run before returning)

- [ ] All five files were read; versions noted.
- [ ] Every applicable dimension has a score *and* written evidence.
- [ ] Arithmetic checked (sum, percent, lowest score).
- [ ] CF1–CF8 each have an explicit result.
- [ ] Every material claim appears in the claim trace.
- [ ] A FAIL lists exact locations and corrections; a PASS still lists open items.
- [ ] Producer self-scores, if any, were not used.
- [ ] Output says PASS means AUDITED only.

## 8. Failure conditions and honest limits

| Condition                                                                      | Required behaviour                                                         |
| ------------------------------------------------------------------------------ | -------------------------------------------------------------------------- |
| Knowledge files unreadable                                                     | Stop. No score.                                                            |
| Artifact incomplete (hook without all three layers, script without time codes) | Verdict FAIL; list the missing parts.                                      |
| Pressure to pass ("it came from the Script skill")                             | Refuse. Score from the files only.                                         |
| Audit of own earlier output in the same turn                                   | Say that independence is reduced; recommend a fresh chat or a human check. |

**Independence limit:** this skill is the same underlying model, in the same conversation, as the producing skills. It reduces errors through a separate checklist and by deriving facts from the files, but it is not an independent party. It cannot replace a human compliance reviewer. For stronger separation, run the audit in a new chat containing only the artifact and the knowledge files.

## 9. Example invocation

> Use the Content Auditor skill. Artifact type: HOOK. Audit attempt 1 of 3. Here is the hook set: [paste]. Use the project knowledge files as ground truth and ignore any scores in the hook set.

## 10. Version and improvement policy

- **Version 0.1.0**, not yet executed. The rubric anchors are provisional [ASSUMPTION] and should be recalibrated after the first runs against human judgement.
- Any audit that a human later overturns (false pass or false fail) is logged in `evaluations/evaluation-log.md` with the reason; fix the rubric or checks (minor version).
- Do not relax the pass criteria without recording the reason and approver in `claude/CHANGELOG.md`.