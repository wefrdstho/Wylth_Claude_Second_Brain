### File

WORKFLOW\.md

### System_version

v0.3.0

### Last_updated

2026-12-07

### Status

DEMO DRAFT. Manual workflow. Not approved by Wylth or any compliance team.

### Depends_on

skills/\*/SKILL.md, context/\*.md, connections/source-registry.md, evaluations/\*, cadence/improvement-loop.md

# Wylth Second Brain: Workflow (v0.3.0)

## 1. Purpose and status

This file defines how the five skills hand work to each other to produce a reel package (hook → script → storyboard) from verified product knowledge.

- **Manual, in-chat workflow.** A person invokes each skill by asking Claude in a chat to follow that skill's SKILL.md. It is **not** an autonomous or background service. No agents, schedulers, servers or integrations exist.
- **Nothing here has been executed yet.** Every skill is version 0.1.0. See `evaluations/evaluation-log.md`.
- **No final reel is produced in this phase.**

## 2. Scope restrictions (apply to every skill)

1. Free Claude and portable Markdown only. No paid API, server or subscription.
2. No contact with Wylth or its customers.
3. Use no quarantined, CONFLICT or unsupported claim (`context/wylth-company.md` §7; `connections/source-registry.md` §6).
4. Stay with factual B2B software capability (Tier A/B features). No investment, insurance or lending promotion (Tier C).
5. Never promise returns or business outcomes.
6. Every output is labelled a **demo draft, not approved by Wylth or its compliance team.** PASS from the Content Auditor means AUDITED only; publishing needs a human compliance review.

## 3. Pipeline

```
Product Researcher ──► Hook Generator ──► Reel Scriptwriter ──► Storyboard Creator ──► Content Auditor
   (record)               (3 hooks)           (script)             (storyboard)         (verdict)
        ▲                      ▲ G1 audit          ▲ G2 audit            ▲ G3 audit              │
        └──────────────────────┴───────────────────┴──────────────────────┴── FAIL: route back ──┘
```

- **Recommended path:** audit at three gates: **G1** after the hook, **G2** after the script, **G3** after the storyboard. Problems are cheapest to fix early.
- **Minimum path:** run the Content Auditor once on the complete package (hook + script + storyboard). A package is complete only if the audit says PASS.
- Skipping an audit is allowed only with a note in the log ("user accepted unaudited").

## 4. Handoff contract and manual invocation

Each stage passes its full output block (as defined in its SKILL.md) to the next.

| Stage                | Receives                       | Produces                     | Ready when                                                    |
| -------------------- | ------------------------------ | ---------------------------- | ------------------------------------------------------------- |
| 1 Product Researcher | Feature name or claim          | Research record              | Verdict SUPPORTED or SUPPORTED WITH RESTRICTIONS, Tier A or B |
| 2 Hook Generator     | Research record                | Hook set with recommendation | Auditor PASS (G1), or user-selected and noted                 |
| 3 Reel Scriptwriter  | Approved hook + record         | Script with claim register   | Auditor PASS (G2), final time code 0:30–0:45                  |
| 4 Storyboard Creator | Approved script + hook visual  | Storyboard + asset list      | Auditor PASS (G3)                                             |
| 5 Content Auditor    | Any artifact + knowledge files | Scored verdict               | PASS or FAIL with corrections                                 |

**How to run (free Claude):**

1. Open the Wylth Second Brain project so the knowledge files are available. In a chat without project access, paste the five knowledge files first.
2. Ask: "Use the [skill name] skill" and paste the SKILL.md text (or confirm it is in project knowledge), then give the inputs.
3. Copy the output block into the next step. Keep every output in the chat so it can be audited.
4. Log runs in `evaluations/evaluation-log.md`.

Whether these files register as native Claude Skills on a Free account has **not been tested**; the files work as instruction documents either way.

## 5. Failure routing

A FAIL goes back to the skill that can fix it. The auditor names the route.

| Failing area                                                            | Return to                                                      | Then                                    |
| ----------------------------------------------------------------------- | -------------------------------------------------------------- | --------------------------------------- |
| Factual accuracy, source traceability, unsupported or conflicting claim | **Product Researcher** (re-verify the claim)                   | Re-run the stage that used the claim    |
| Hook alignment, curiosity, hook visual contrast                         | **Hook Generator**                                             | Re-audit at G1                          |
| Narrative clarity, duration, claim wording in the script, CTA           | **Reel Scriptwriter**                                          | Re-audit at G2                          |
| Visual feasibility, mockup labelling, text overlay mismatch             | **Storyboard Creator**                                         | Re-audit at G3                          |
| Financial claim safety, critical failures CF1–CF8                       | The stage that **introduced** the problem (named in the audit) | Re-audit at that gate, then later gates |
| Conflict or gap in the knowledge files                                  | **Stop. Human decision** (update registry, or drop the claim)  | Restart from stage 1 for that claim     |
| Hook changed after the script was written                               | **Reel Scriptwriter** (script must restart from the new hook)  | Then Storyboard                         |

## 6. Revision loop limit

- **Maximum three attempts per artifact per gate.** Attempt 1 is the first audit; attempts 2–3 follow corrections.
- The auditor reports "attempt n of 3" in every report; the counter is recorded in the evaluation log.
- After a third FAIL, stop. Produce an **UNRESOLVED REPORT**: the artifact, the remaining issues with exact locations, what was tried each time, and the decision needed from a human (usually a source gap or a claim to drop).
- Do not loop beyond three. Do not weaken pass criteria to finish.
- A new, materially different artifact (different feature or hook) starts a fresh counter.

## 7. Build method record (honesty note)

The brief refers to Nate Herk's "six-step skill-building methodology", but the six steps were **not supplied** and a web search for them did not find that methodology. They are therefore **not claimed** here. Each skill was instead built using the Herk principles supplied in Phase 2 (registry FW1: one job one trigger, reverse-engineer the output, verification loops, continuous improvement), arranged in this six-step order **[ASSUMPTION, not Herk's official list]**:

| # | Step used                                        | Where it appears in each SKILL.md                    |
| - | ------------------------------------------------ | ---------------------------------------------------- |
| 1 | Define one job and one trigger                   | §1–2                                                 |
| 2 | Reverse-engineer the desired output              | §4 (output template written first)                   |
| 3 | Set the freedom level                            | §6                                                   |
| 4 | Write the numbered procedure and name its inputs | §3, §5                                               |
| 5 | Add verification and failure conditions          | §7–8                                                 |
| 6 | Test and improve                                 | §9–10, `evaluations/`, `cadence/improvement-loop.md` |

If the real six steps are provided, map them here and revise the skills (minor version).

## 8. Model and environment record

| Item                                    | Record                                                                                                                                                                                                           |
| --------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Model used for the build                | Claude Sonnet 5.5 (API model string `claude-sonnet-5-5`), as reported by the session                                                                                                                             |
| Plan                                    | Free Claude plan, as reported by the session                                                                                                                                                                     |
| Other models                            | The session lists Claude Fable 5.2, Claude Opus 5.5 and Claude Haiku 5.5 as publicly available. Whether they can be selected on this account was **not verified**.                                               |
| Model switching and comparative testing | **Not performed.** Availability on this account is unconfirmed; no comparison results exist. To compare, switch the model in the app if offered, rerun the same test cases and log each run with the model name. |
| Shell used during build                 | Local file checks only (structure lint). No network access was used for the build.                                                                                                                               |

## 9. Known limitations

- Auditor and producers are the same underlying model, so audits are not independent (see content-auditor §8).
- Knowledge files carry open conflicts and gaps (registry §6–7). Advertising and disclaimer rules are not sourced (G-04, G-05).
- Speaking-rate estimate (2.0–2.5 words/second) and several length limits are unvalidated assumptions.
- No actual Wylth screenshots exist in the project; all product visuals are mockups.
- Skills have never been run; test cases are prepared but **not executed**.