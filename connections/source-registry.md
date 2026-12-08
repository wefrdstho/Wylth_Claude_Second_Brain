### File

connections/source-registry.md

### System_version

v0.2.0

### Last_updated

2026-12-07

### Review_status

Unreviewed by Wylth. Compiled from public web pages; not company-approved.

### Role

Single source of truth for where every claim in the Second Brain comes from

# Source Registry

## 1. How to use this file

- Every material claim in `context/*.md` carries a source ID (S01–S09) and a status tag from §2.
- Before using any claim in content, look up its source here and check its status and restrictions.
- A URL being listed here does **not** mean it is verified. Status is earned only by reading the content (§2).

## 2. Status vocabulary

| Tag            | Meaning                                                                                                                                                   |
| -------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **SV**         | Source-verified: the content was read and the source states this. This does not prove the statement is true in the real world.                            |
| **CS**         | Company-stated, not independently verified: a self-reported metric, comparison, rating or outcome claim from Wylth. Always attribute ("Wylth states..."). |
| **CONFLICT**   | Two sources, or two parts of one source, disagree. Do not use in content until resolved (see §6).                                                         |
| **GAP**        | Needed information is absent from every accessed source.                                                                                                  |
| **ASSUMPTION** | Working hypothesis or proposed rule with no source. Never present as fact.                                                                                |

Authority levels:

| Level  | Meaning                                                     |
| ------ | ----------------------------------------------------------- |
| **A1** | Regulator or self-regulatory-organisation (SRO) publication |
| **A2** | Company legal or contractual document                       |
| **A3** | Company marketing or self-description                       |
| **A4** | User-supplied methodology (not fetched, not fact-checked)   |

## 3. Access method and its limits (read this)

- All nine URLs were requested on **2026-12-07** with a fetch tool that returns an **AI-generated extraction of the page**, not raw HTML or the original PDF.
- Consequences:&#x20;
  - Wording is paraphrased. Do **not** treat any phrase in these files as a verbatim quotation.
  - Details on the page may have been omitted by the extraction.
  - Some results were served from a **stored copy** with an earlier timestamp (see "Snapshot" below). Pages may have changed since.
- No linked PDFs (AMFI circulars, Wylth legal pages other than Platform Terms) were opened.
- Before any claim is used in published content, a human should confirm it against the live page.

## 4. Source register

| ID  | URL                                                                                                                                                                        | Purpose                                                                                                                 | Authority        | Access date | Snapshot                          | Verification status                                                                                                      |
| --- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- | ---------------- | ----------- | --------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| S01 | [https://www.wylth.com/](https://www.wylth.com/)                                                                                                                           | Homepage: positioning, challenge/solution framing, feature and product lists, self-reported metrics                     | A3               | 2026-12-07  | Not reported                      | Accessed. Content read. Claims SV or CS per §5.                                                                          |
| S02 | [https://www.wylth.com/about](https://www.wylth.com/about)                                                                                                                 | Company story, goals, principles, leadership, offices                                                                   | A3               | 2026-12-07  | Not reported                      | Accessed. Content read. Claims SV or CS.                                                                                 |
| S03 | [https://www.wylth.com/platform](https://www.wylth.com/platform)                                                                                                           | Platform features, system groupings, platform-level claims                                                              | A3               | 2026-12-07  | Not reported                      | Accessed. Content read. Claims SV or CS. Internal count conflict (C-03).                                                 |
| S04 | [https://www.wylth.com/faq](https://www.wylth.com/faq)                                                                                                                     | 20 FAQs: feature detail, coverage numbers, compliance tooling                                                           | A3               | 2026-12-07  | Stored copy, 2026-12-07 05:27 UTC | Accessed. Content read. Claims SV or CS.                                                                                 |
| S05 | [https://www.wylth.com/platform-terms](https://www.wylth.com/platform-terms)                                                                                               | Distributor-facing Platform Terms (last updated 12 Nov 2026 per page): roles, eligibility, fees, disclaimers, liability | A2               | 2026-12-07  | Not reported                      | Accessed. Content read. Strongest source for Wylth's legal role and regulatory gating. Entity-name conflict (C-01).      |
| S06 | [https://www.wylth.com/offerings](https://www.wylth.com/offerings)                                                                                                         | Product catalogue (15 products, 3 categories)                                                                           | A3               | 2026-12-07  | Stored copy, 2026-11-07 09:14 UTC | Accessed. Content read. Count label conflict (C-02). Product scope conflict (C-04).                                      |
| S07 | [https://www.wylth.com/support](https://www.wylth.com/support)                                                                                                             | Support routes, offices, support-topic answers                                                                          | A3               | 2026-12-07  | Not reported                      | Accessed. Content read. Product-list and licensing conflicts (C-04, C-05). No contact details or support hours on page.  |
| S08 | [https://www.amfiindia.com/distributor/amfi-circulars](https://www.amfiindia.com/distributor/amfi-circulars)                                                               | Index of AMFI circulars for distributors                                                                                | A1 (index only)  | 2026-12-07  | Stored copy, 2026-10-27 13:09 UTC | Accessed. Index read. **Circular contents not read.** Supports only the existence, date and subject of listed circulars. |
| S09 | [https://www.amfiindia.com/investor/knowledge-center-info?zoneName=riskInMutualFunds](https://www.amfiindia.com/investor/knowledge-center-info?zoneName=riskInMutualFunds) | AMFI investor education on mutual fund risk                                                                             | A1 (educational) | 2026-12-07  | Stored copy, 2026-10-13 05:00 UTC | Accessed. Content read. Riskometer content **not** present on page (G-04).                                               |
| FW1 | (none) Nate Herk framework: Four Cs, one job one trigger, reverse-engineer the output, verification loops                                                                  | Design method for the system                                                                                            | A4               | n/a         | n/a                               | **Not fetched.** Used as supplied by the user. No external claim relies on it.                                           |
| FW2 | (none) Kallaway hook principles: single subject and curiosity question, aligned hooks, distinctive opening, iteration                                                      | Hook standard for reels                                                                                                 | A4               | n/a         | n/a                               | **Not fetched.** Used as supplied by the user and in the project instructions.                                           |

Inaccessible sources: **none** of S01–S09. Only the extraction-based access limit in §3 applies.

## 5. Supported claims by source

| ID  | Supports                                                                                                                                                                                                                                  | Does NOT support                                                                                                                                                                                                              |
| --- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| S01 | Positioning (independent, MF-first, multi-asset); target users (MFDs, IFAs); six challenge/solution pairs; feature and product name lists; offices; footer entity name; existence of testimonials and media mentions                      | Truth of: 4.8/5 rating, "best" claim, 12,000+ schemes, 1.4% rate claim, DICGC claim, 100% paperless, dashboard figures (₹312.83 Cr AUM, 32 live SIPs, likely sample data). Testimonial text was not captured and is unusable. |
| S02 | Mission and four goals (aspirational); principles (no in-house distribution, distributor's brand in front); leadership roles; offices                                                                                                     | The $100 trillion wealth-economy claim (no cited source); 10X and 5,000+ distributor goals as achievable outcomes; any regulatory registration (none listed)                                                                  |
| S03 | Ten platform features and descriptions; four system groupings; exchanges (BSE, NSE, MFU)                                                                                                                                                  | Under-1-hour support response (no matching support SLA found, G-06); "8 core modules" (conflicts with 10 listed)                                                                                                              |
| S04 | Feature detail (Portfolio IQ, cart module, bulk scheduler, compliance suite, Wylth Studio, investor app, migration); RIA fee-neutral reporting; stated coverage numbers (40+ AMCs, 15+ insurers)                                          | Truth of coverage numbers and "disbursal in under a day"; data-security specifics (page defers to the Wylth team)                                                                                                             |
| S05 | Wylth's legal role (technology only; not distributor, adviser, broker, bank or lender); no AMC commission; distributor registration requirements per product; fee structure basics; disclaimers; DPDP roles; liability cap; governing law | Actual fee amounts (in Subscription Agreement, not public); any marketing claim                                                                                                                                               |
| S06 | List of 15 products in three categories and their one-line descriptions                                                                                                                                                                   | Prices (none shown); yield and rate comparisons; DICGC applicability beyond the stated line item                                                                                                                              |
| S07 | Office addresses; support channels (forms, links); support-topic answers (multi-ARN, team logins, POSP, no revenue share on MF/equity, apps, active-product list)                                                                         | Any phone, email or support hours (none listed)                                                                                                                                                                               |
| S08 | That specific AMFI circulars exist, with their listed dates and subjects                                                                                                                                                                  | What any circular requires. Contents were not read. No circular on the page is titled specifically for advertising.                                                                                                           |
| S09 | AMFI's stated standard risk factors, equity risks, debt and money-market risks                                                                                                                                                            | Riskometer rules; SEBI/AMFI mandated disclaimer wording; any advertising rule                                                                                                                                                 |

## 6. Conflicts and discrepancies register

| ID   | Conflict                                                                                                                                                                                                                                                                                                                           | Sources              | Status                                                     | Handling rule                                                                                                                         |
| ---- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------- | ---------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| C-01 | Legal entity written as "A3 Tech (India) Private Limited" in footers and as "A3 Tech India Pvt. Ltd." in Terms (CIN as given: U74999GJ2020FTC116642)                                                                                                                                                                               | S01, S02, S07 vs S05 | Likely a formatting variant; unresolved                    | Use the brand "Wylth" in content. For any legal reference, confirm the exact name against the company registry.                       |
| C-02 | Investments category is labelled "09" but only 8 products are listed; the total "15 products" matches 8+5+2                                                                                                                                                                                                                        | S01, S06             | Unresolved                                                 | Say "15 products listed" only with attribution. Do not say 16. Do not name a ninth investment product.                                |
| C-03 | Platform page says "8 core modules" but lists 10 features                                                                                                                                                                                                                                                                          | S03                  | Unresolved                                                 | Do not cite a module count. Name features individually.                                                                               |
| C-04 | Active-product list on Support differs from the Offerings catalogue (Equities, AIF, PMS, Personal Loans, Travel Insurance appear only on S07; Bank/Corporate Deposits, Unlisted, Bonds, Pre-IPO, Property and Custom insurance, Loan Against Securities appear only on S06). Terms also reference SIFs, AIFs, PMS, bonds and MLDs. | S06 vs S07 vs S05    | Unresolved                                                 | Treat product availability as unconfirmed. Use S06 names only as "listed on the Offerings page". Ask Wylth for the live product list. |
| C-05 | Support says insurance selling needs a short online POSP certificate with no other licences. Terms require an IRDAI licence as agent, POSP, corporate agent or broker.                                                                                                                                                             | S07 vs S05           | Possibly consistent (POSP is one listed route); unresolved | Never write "no licence needed". If mentioning insurance, say the distributor must hold the required IRDAI registration (S05).        |
| C-06 | Platform states a support response time under 1 hour, but the Support page lists no hours, phone or email                                                                                                                                                                                                                          | S03 vs S07           | Unverifiable (G-06)                                        | Do not use.                                                                                                                           |
| C-07 | "No revenue sharing on MF or Equity assets" (S07) and "receives no AMC commission" (S05) are different scopes                                                                                                                                                                                                                      | S05, S07             | Not a contradiction, but not interchangeable               | Quote each one separately with its own source. Do not merge them into "Wylth earns nothing from X".                                   |
| C-08 | App naming varies: "Wylth Pro" app and white-label versions (S05); "semi white-labelled" investor app and companion RM app (S07); "investor app" (S04)                                                                                                                                                                             | S04, S05, S07        | Naming unclear                                             | Use generic "investor app" until Wylth confirms product names.                                                                        |
| C-09 | AMFI index shows the latest circular dated 28 Jul 2026 while the footer reads 2025                                                                                                                                                                                                                                                 | S08                  | Informational                                              | No action. Re-check before relying on "latest".                                                                                       |
| C-10 | Two circulars are labelled FY "2023-24" but dated after March 2024 (CIR/ARN-26/2023-24 on 24 Jul 2024; CIR/ARN-27/2023-24 on 17 Sep 2024), as extracted                                                                                                                                                                            | S08                  | Possible extraction error or reference-numbering quirk     | Read the original circular before citing a date.                                                                                      |

## 7. Information gaps (nothing in S01–S09 covers these)

- **G-01** Wylth regulatory registrations (SEBI, AMFI, IRDAI etc.) as a company: none shown.
- **G-02** Actual pricing beyond "plans from ₹10,000 per year" (S01, S03; unit, tax treatment and plan contents unstated).
- **G-03** How Wylth earns revenue on non-MF products (insurance, loans, deposits, Pre-IPO).
- **G-04** Riskometer rules and the exact mandatory risk-disclaimer wording.
- **G-05** The advertising and sales-promotion rules that bind distributors (SEBI/AMFI). S08 lists a contest advisory and a Code of Conduct, neither read.
- **G-06** Support hours, contact route and any response-time commitment.
- **G-07** Independent evidence for any performance, rating or coverage claim.
- **G-08** Real distributor research (interviews, surveys, usage data).
- **G-09** Founder and leadership backgrounds. The About page does not provide them.
- **G-10** Definitions of DDQ and Form A1 (named on S01/S04 but not explained).
- **G-11** Exact fee amounts and the contents of the Subscription Agreement (S05 says they are in a separate agreement).

## 8. Re-verification rule

- Re-fetch S01–S07 before each content batch, and S08–S09 monthly or when a circular is cited.
- Update the access date, snapshot, status and this file's changelog entry.
- Any claim whose source changed returns to **CS** or **CONFLICT** until re-checked.