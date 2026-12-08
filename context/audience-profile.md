### File

context/audience-profile.md

### System_version

v0.2.0

### Last_updated

2026-12-07

### Review_status

Unreviewed by Wylth. No independent audience research has been done.

### Depends_on

connections/source-registry.md, context/wylth-company.md

# Audience Profile: Mutual Fund Distributors

## 1. Evidence levels (read first)

| Label     | Meaning                                                                                                                                              | Use in content                                                                 |
| --------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------ |
| **[SRC]** | Stated on a Wylth or AMFI page (S01–S09). This shows what Wylth says about distributors. It is **not** independent research and **not** survey data. | Usable as context, attributed to Wylth where it is a pain-point claim.         |
| **[HYP]** | Hypothesis. Plausible, but no source.                                                                                                                | Test through content iteration. Never state as fact or as "distributors say…". |
| **[GAP]** | Needed knowledge is unavailable.                                                                                                                     | Collect through research (§9).                                                 |

Honest summary: **no primary audience research exists in this project.** Everything labelled [SRC] comes from the vendor's own website. Everything else is [HYP].

## 2. Primary audience [SRC]

- **Mutual fund distributors (MFDs) in India**, with IFAs as a close second and RIAs as a stated secondary segment (S01; S04 FAQ 3).
- Sub-roles named in S05: the distributor entity/firm and its **authorised users** (employees, sub-brokers).
- Wylth's own scale emphasis is on **mid-sized to large MFDs** (S02 goal 2).
- **Not the audience:** end investors. Content addresses distributors. If a script could be shown to investors, apply the investor-facing safeguards in `brand-and-compliance.md` §6.

Regulatory context of the audience [SRC, S05]\: MFDs hold an ARN; staff hold NISM Series V-A and an EUIN; other products need other registrations (see `wylth-products.md` §6). The audience is therefore regulated and compliance-aware.

## 3. Daily workflows [SRC]

Steps below are how Wylth's pages describe the distributor workflow (S01, S03, S04). They are the vendor's framing, not observed behaviour.

1. Onboard clients (KYC, mandate setup) (S04 FAQ 2, 13)
2. Research and compare funds (S04 FAQ 10)
3. Place purchase, SIP, STP, SWP, switch and redemption orders, often for several clients (S04 FAQ 2, 12)
4. Review the client book and portfolios (S03 dashboard, Client 360; S04 FAQ 4, 11)
5. Consolidate holdings held on other platforms (S04 FAQ 14)
6. Track brokerage and generate invoices (S04 FAQ 6, 15)
7. Produce client reports and communicate (S04 FAQ 15; S03 communication grouping)
8. Maintain compliance and audit records (S04 FAQ 16)
9. Manage a team and, for some, multiple ARNs/RIA codes (S07)

Workflow timing, volume and tool stack: **[GAP]**.

## 4. Pain points

### 4.1 Company-stated challenges [SRC, S01], attribute to Wylth

- Hard to stay independent: no platform combines MF software, multi-asset expansion and client engagement.
- Competition from banks and large wealth firms that can offer lending.
- Narrow product range; Wylth says MFDs may hold under 10% of client wallet share (statement, no data given).
- Time-consuming consolidated reporting from third-party systems.
- Switching between multiple platforms.
- No single portfolio view for families.

### 4.2 Pain points implied by feature descriptions [HYP]

- Manual order entry for many clients
- Not noticing at-risk clients early
- Heavy compliance paperwork and audit preparation
- Migration effort when changing software
- Turning statements into client-ready presentations
- Keeping the distributor's own brand visible to clients

These are inferred from what Wylth chose to build. They have not been confirmed with distributors.

## 5. Needs

| Need                                                            | Basis                                                           |
| --------------------------------------------------------------- | --------------------------------------------------------------- |
| One system for onboarding, research, transactions and reporting | [SRC] S04 FAQ 2, 9                                              |
| Ability to serve more clients without proportionally more staff | [SRC] S04 FAQ 1, 20 (vendor framing)                            |
| Own-brand client experience                                     | [SRC] S01, S04                                                  |
| Audit readiness and compliance records                          | [SRC] S04 FAQ 16                                                |
| Product breadth beyond mutual funds                             | [SRC] S01                                                       |
| Time savings on routine work                                    | [HYP]                                                           |
| Credible, non-hype communication from vendors                   | [HYP]                                                           |
| Reassurance on data security                                    | [HYP]. FAQ 18 on security suggests vendors expect the question. |

## 6. Objections

| Objection                                 | Basis                                                             | Safe response approach                                                                                                                          |
| ----------------------------------------- | ----------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| "How secure is my client data?"           | [SRC] S04 has an FAQ on this; the answer defers to the Wylth team | Use only what S05 states (encryption in transit, secure hosting in India) with attribution; route detail to Wylth. Do not claim certifications. |
| "Can I move my existing data?"            | [SRC] S04 FAQ 19 exists                                           | State that Wylth says its team handles migration. No timeline.                                                                                  |
| "Will you compete for my clients?"        | [SRC] S01/S02 address independence directly                       | Cite Wylth's stated no-in-house-distribution commitment, attributed.                                                                            |
| "Is it worth the price?"                  | [HYP]; pricing is only "from ₹10,000/yr" (G-02)                   | Do not discuss ROI. Send to Wylth for pricing.                                                                                                  |
| "Is AI trustworthy for client advice?"    | [HYP]                                                             | State that Wylth AI/Client Pulse perform specific tasks; the distributor stays responsible (S05).                                               |
| "I already use another platform."         | [HYP]                                                             | Mention only the consolidation feature (F-003). No competitor comparison.                                                                       |
| "Does it keep me compliant?"              | [HYP]                                                             | Say it provides compliance reports and tracking; responsibility stays with the distributor (S05).                                               |
| "Is a small practice too small for this?" | [HYP]; S02 emphasises mid-to-large MFDs                           | Do not guess at fit; send to Wylth.                                                                                                             |

## 7. Terminology

Use the audience's vocabulary. Items under "Used in sources" appear on S01–S09; the definitions are **general industry meanings, not taken from the sources, and should be confirmed** unless a source is cited.

| Term                             | Meaning                                                        | Note                                         |
| -------------------------------- | -------------------------------------------------------------- | -------------------------------------------- |
| MFD                              | Mutual fund distributor                                        | Used in sources                              |
| IFA                              | Independent financial advisor                                  | Used in sources                              |
| RIA                              | Registered investment adviser (fee-based)                      | S04 FAQ 3: earns fees rather than commission |
| AMC                              | Asset management company (fund house)                          | Used in sources                              |
| ARN                              | AMFI registration number for distributors                      | S05                                          |
| EUIN                             | Employee unique identification number                          | S05                                          |
| NISM                             | National Institute of Securities Markets (certification exams) | S05 lists exam series                        |
| AUM                              | Assets under management                                        | Used in sources                              |
| SIP / STP / SWP                  | Systematic investment / transfer / withdrawal plan             | S04                                          |
| XIRR, LTCG, STCG                 | Return metric; long-term and short-term capital gains          | S03 shows these before ordering              |
| CAS                              | Consolidated account statement                                 | S04 FAQ 5                                    |
| BSE Star MF, NSE MF, MFU         | Exchange platforms and the MF Utility used for MF transactions | S01, S06                                     |
| RTA                              | Registrar and transfer agent                                   | S05 lists RTAs as third-party providers      |
| Folio                            | An investor's account with a fund house                        | General                                      |
| Trail                            | Ongoing commission to distributors                             | General; S04 uses "higher-trail products"    |
| DICGC                            | Deposit insurance body                                         | S01, S06                                     |
| POSP                             | Point of sale person (insurance)                               | S05, S07                                     |
| IRDAI / RBI / SEBI / APMI / AMFI | Regulators and bodies                                          | S05, S08                                     |
| White-label                      | Product sold under the distributor's own brand                 | S01                                          |
| Churn                            | Clients reducing or withdrawing investments                    | S03, S04                                     |
| DDQ, Form A1                     | **Not defined in any source**                                  | G-10. Do not explain in content.             |

## 8. Content preferences

**No source describes what distributors prefer to watch or read.** Everything below is [HYP], to be tested.

- **Observed vendor channels [SRC]\:** Wylth is active on LinkedIn, X (@wylth_official), Facebook and YouTube (S02, S07), and publishes blog posts on distributor topics (S01). That shows Wylth's channels, not audience preference.
- **Working hypotheses [HYP]\:**&#x20;
  - Prefers concrete workflow scenarios to abstract feature lists.
  - Responds to time-saving and client-retention framing, within the limits in `brand-and-compliance.md`.
  - Values plain language and regulatory awareness.
  - Short vertical video suits discovery; longer formats suit evaluation.
- **Testing method (Kallaway-style iteration):** one subject per reel, one curiosity question, aligned visual/spoken/text hook. Record each hook variant and its result in the evaluation log. Treat each hypothesis above as unproven until results support it.

## 9. Hypothetical personas

**These are fictional archetypes for brainstorming, not real people, not research findings.** They carry no names, quotes or statistics on purpose.

| ID   | Archetype [HYP]                                            | Likely focus                                          | Validation questions                                                              |
| ---- | ---------------------------------------------------------- | ----------------------------------------------------- | --------------------------------------------------------------------------------- |
| H-P1 | Scaling mid-sized MFD with a small team                    | Team workflow, reporting time, multi-product offering | How many staff and clients? What tools today? What takes the most time each week? |
| H-P2 | Solo or very small MFD, spreadsheet-driven                 | Simplicity, switching effort, cost                    | What does the stack cost today? What would make switching worth it?               |
| H-P3 | IFA or RIA exploring multi-asset and fee-neutral reporting | Product breadth, reporting neutrality                 | Which assets matter? How are fees charged?                                        |

## 10. Research needed (G-08)

1. 5–8 short interviews with MFDs across the three archetypes (ask for permission to use findings).
2. A hook and content performance log from published reels (views, watch time, saves, comments, inquiries).
3. A review of distributor questions arriving through Wylth's channels, with Wylth's consent.
4. An approved glossary from Wylth for DDQ, Form A1 and any internal terms.