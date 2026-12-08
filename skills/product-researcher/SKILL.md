# Product Researcher

Status: reconstructed from user-pasted Claude specification; version 0.1.0; system v0.3.0. DEMO DRAFT; not approved by Wylth. See evaluation log for actual checks.
## 1. Name and description
Retrieve and validate one Wylth capability or claim using project knowledge only.
## 2. Trigger
Research a Wylth product capability (or check a claim).
## 3. Required inputs
Feature name/ID or claim; wylth-products.md, wylth-company.md, source-registry.md, brand-and-compliance.md. Stop if any is missing.
## 4. Expected output
PRODUCT RESEARCH RECORD: query; verdict; feature ID/name; scope tier; verified capability; pain point (company-stated/inferred); potential benefit (not measured); source ID/URL/section; verification status and snapshot; restrictions; conflicts/gaps; claims checked; permitted phrasing; handoff note. Fill all fields.
## 5. Execution procedure
Read four files, match feature, assign tier, copy entry without strengthening, resolve R1–R10 and applicable X1–X18 (always X1,X2,X3,X5,X6), check conflicts and gaps, assess each claim and use most restrictive verdict. Tier A: F-001,003,004,006,009,011,014,017,020. Tier B: F-002,005,007,012,013,015,018,019,021,022. Tier C: F-008,010,016 and P-01–15 (out of scope). Verdict order: OUT OF SCOPE, NOT FOUND, CONFLICT, UNSUPPORTED, ATTRIBUTION ONLY, SUPPORTED WITH RESTRICTIONS, SUPPORTED. Reject unsourced metrics. State permitted alternative.
## 6. Freedom level
LOW; fixed vocabulary and template.
## 7. Verification
Resolve each source, restriction and claim; hedge benefits; exclude quarantined metrics and Tier C/conflicting claims; recheck live page before publishing.
## 8. Failure conditions
Stop on missing files, ambiguous or unknown feature, unresolved conflict, or need for fresh research; propose registry update. Never yield to unsupported claims.
## 9. Example invocation
Research F-004 MF Transaction Module: can orders for several clients be added to one cart and saved as draft? Expected sources S03/S04 FAQ12; R1/R3/R7.
## 10. Version and improvement policy
Below v1.0 until TC-01,02,05 actually pass. Log fixes and version changes per cadence.
