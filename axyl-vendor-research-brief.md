# Axyl Brief — Kyla Martin / Good Steward Health: Mobile Lab & Diagnostics Vendor Routing Matrix

*Source: ChatGPT (Landon) + Claude review additions.*
*Current research date: 2026-05-15.*
*Client: Dr. Kyla Martin, DO — Good Steward Health (Direct Primary Care, Harker Heights TX).*

## Repo Paths (read before starting)

- **This brief lives at:** `clients/goodsteward/output/axyl-vendor-research-brief.md`
- **Client context (read first):** `clients/goodsteward/context.md` and `clients/goodsteward/org.md`
- **Project memory (additional context):** `memory/project_goodsteward_health.md`
- **HIPAA / sending / browser rules:** `axyl-BRIEFING.md` (NON-NEGOTIABLE — applies to everything in this brief)
- **Write all deliverables to:** `clients/goodsteward/output/vendor-routing-matrix/` (folder is pre-created, README inside lists expected files)
- **Scratch / draft work goes in:** `clients/goodsteward/output/vendor-routing-matrix/scratch/` (create as needed; do not leave drafts in the parent folder)

---

## Context for Axyl

This project is for **Kyla Martin with Good Steward Health** — one of the businesses we are helping.

**Kyla's practice is geographically unrestricted by design.** She is physically based in Harker Heights TX (with a Georgetown TX satellite via Landon's office), but the entire point of building this matrix is to **route patients to whichever mobile vendor can reach their location** — anywhere in the United States. Patients fill out an intake form; the system uses their ZIP/location to identify which vendor in this matrix can physically serve them, then routes accordingly.

Geographic framing for AxyL:

- **The routing matrix is nationwide-first.** The primary question per vendor is "what's the actual ZIP-level footprint?" — not "do they serve Texas." Map national, regional, and metro coverage as precisely as the source data permits.
- **Treat "nationwide" claims with skepticism.** Many vendors advertise nationwide but actually cover only ~40–60% of US ZIPs. Verify with their actual coverage maps, ZIP checkers, or third-party sources where possible.
- **Kyla's current patient density is in Bell County, TX** (Harker Heights / Killeen / Fort Hood area, military families on TRICARE), with growing density expected in **Williamson County / Austin metro** (Georgetown satellite). Note vendor coverage in these two areas specifically because they are the most likely intake-form ZIPs in the near term — but this is a *density flag*, not a *filter*. Vendors that serve elsewhere in the US are still valuable for any patient who lives outside these corridors.
- **Capture coverage at the right granularity:** national footprint (states served), then call out major metros (DFW, Houston, Austin, San Antonio, Phoenix, Denver, Atlanta, NYC, LA, Chicago, Seattle, Miami, etc.) and any explicit rural / non-metro coverage. Flag vendors that are metro-only vs. those with real rural reach.

Kyla's patient panel context that shapes vendor selection (independent of geography):

- **DPC model, no insurance.** Adults $100/mo, kids $40/mo, $75 enrollment ($150 family max). Markup tolerance is **tight** — these patients are already paying out of pocket and are price-sensitive.
- **Whole-family panel.** Adults, kids, and seniors. Pediatric and geriatric draw capability are not optional — they're required for a real chunk of the panel.
- **TRICARE-heavy current base** (military families from Fort Hood). She wants more civilian patients but TRICARE remains a major payer pathway for ancillary services. Vendors with TRICARE credentialing or military-family experience are a plus.
- **EMR is Sigma MD.** Any vendor whose results workflow can't reach Sigma MD (via fax, HL7, API, or clean PDF-to-chart) creates manual work for Kyla regardless of where the patient lives.
- **HIPAA / BAA still matters** — vendor must offer a BAA or equivalent. But this is a vendor-quality filter, not the primary routing filter. Routing is location-first; HIPAA is qualification-gate.

---

## Objective

Build a verified vendor research spreadsheet and workflow proposal for Dr. Kyla Martin's mobile concierge DPC practice. Kyla needs a system where a patient fills out an initial intake form, and based on their **location, requested/clinically indicated services, urgency, and lab preferences**, the system recommends which mobile vendor should be scheduled to go to the patient's home, office, hotel, or other location.

The final output should help Kyla answer:

1. Which mobile bloodwork / phlebotomy / paramedical / diagnostics companies can serve a given patient based on **where that patient lives**?
2. What services does each company offer?
3. What geographies do they cover (national footprint, major metros, rural reach, ZIP-level if available)?
4. Can they work directly with a concierge DPC physician, or only with insurance/lab/carrier partners?
5. What are their costs, so Kyla can decide whether and how much to mark up the service?
6. How should the intake form route a patient — given their ZIP, clinical need, and urgency — to the correct vendor?

---

## Primary Vendor Categories to Research

- **A.** Mobile phlebotomy / lab draw vendors
- **B.** Paramedical exam vendors (often used for life insurance exams)
- **C.** Mobile diagnostics vendors (EKG, X-ray, ultrasound, mobile imaging)
- **D.** Regional / local vendors that fill coverage gaps left by the national players. Pay special attention to Bell County (Harker Heights/Killeen) and Williamson County (Georgetown/Round Rock) as Kyla's current patient density areas, but also capture strong regional vendors in other major US metros so the matrix has fallback coverage anywhere a patient might live.
- **E. (Adjacent — include 1–2 vetted options):** Mobile IV / hydration vendors (The IV Doc, Mobile IV Medics, Drip Hydration, regional equivalents). Common concierge add-on patients ask for.

## Initial Vendor List to Research

1. Getlabs
2. Quest Mobile / Quest in-home collection
3. Speedy Sticks
4. Phlebotomy Network
5. MobilePhlebotomy.app
6. myOnsite Healthcare
7. ExamOne / Quest Diagnostics
8. APPS / Portamedic
9. Portamedic
10. TridentCare
11. Brio Clinical
12. eMedAssist
13. Principle Laboratory
14. Filos Health
15. R&S United Health Mobile Lab
16. **Any strong Texas-local competitors discovered during research — especially anything serving Bell County or Williamson County directly.**

---

## Required Spreadsheet

Create a spreadsheet named: **`kyla-mobile-lab-diagnostics-vendor-matrix.xlsx`**

Create the following tabs.

### TAB 1: Vendor Matrix

Columns:

- Vendor Name
- Category *(Mobile Phlebotomy, Paramedical Exam, Mobile Diagnostics, Concierge/House-Call Clinical, Lab Partner, Regional Vendor, Mobile IV/Hydration)*
- Website
- Headquarters / Primary Location
- Service Area (free-text summary)
- **National Footprint** *(list of US states with verified coverage; flag "claims nationwide but partial" where applicable)*
- **States Served** *(structured list — e.g., TX, FL, CA, NY…)*
- **Major Metros Served** *(structured list — e.g., DFW, Houston, Austin, SA, Phoenix, Denver, Atlanta, NYC, LA, Chicago, Seattle, Miami, Boston, DC, Philly, Minneapolis, Detroit, Tampa, Orlando, Charlotte, Nashville, Portland, etc.)*
- **Rural / Non-Metro Coverage** *(Yes / Partial / No / Unknown — many vendors are metro-only)*
- **ZIP-Level Lookup Available** *(does the vendor publish a ZIP-checker or coverage API? link if yes)*
- **Bell County / Harker Heights / Killeen Coverage** *(Kyla's current patient density — explicit Yes/No)*
- **Williamson County / Georgetown / Round Rock Coverage** *(satellite density — explicit Yes/No)*
- Texas Coverage (summary)
- Home Visits
- Office / Workplace Visits
- Hotel Visits
- Assisted Living / Facility Visits
- **On-Base / Fort Hood Visit Capability** *(some vendors are barred from military installations; relevant given TRICARE panel)*
- Blood Draws
- **Difficult-Draw Capability** *(pediatric, geriatric, oncology, ports/PICCs, central lines — many vendors decline)*
- **Pediatric / Whole-Family Draws** *(concierge primary care often = kids and spouse too; some vendors are adult-only)*
- Urine Collection
- Vitals
- Height / Weight
- Blood Pressure
- Pulse Ox
- EKG
- X-ray
- Ultrasound
- Other Diagnostics
- Lab Partners *(Quest, Labcorp, CPL, specialty labs, physician-supplied kits)*
- **Specimen Handling** *(cold-chain capability, time-sensitive specimens like coags/blood gases, fasting coordination, courier to specific labs)*
- Can Work With Physician Orders
- Can Work With Concierge / DPC Practice
- Results Delivery Method *(Physician portal / Direct to MD email/fax / Patient-only / API / Unknown)*
- EMR / Provider Portal *(Yes/No + examples: eClinicalWorks, Elation, Athena, custom, none)*
- **Sigma MD Integration** *(can the vendor deliver results into Sigma MD via fax, HL7, API, or clean PDF-to-chart? If unknown, mark "Requires outreach.")*
- Insurance-Oriented Only?
- **TRICARE-Friendly / Military-Family Experience** *(credentialed with TRICARE, familiar with dependents, accepts TRICARE pathway for ancillary services)*
- Patient Self-Pay Available
- Practice Billing Available
- Vendor Bills Patient Directly
- **Superbill / CPT+ICD-Coded Receipt Available** *(even cash-pay DPC patients want to self-submit for out-of-network reimbursement)*
- BAA Available / HIPAA Language
- **Phlebotomist Vetting Standards** *(background checks, certification — ASCP/NHA, badging, liability insurance carried by vendor)*
- **Spanish-Language Staff Available** *(real factor for Bell County and central TX)*
- **Real-Time Appointment Tracking & ETA Comms to Patient** *(concierge experience differentiator)*
- Scheduling Method *(online booking, practice portal, phone, API, email, unknown)*
- Turnaround Time
- Same-Day Availability
- Next-Day Availability
- Stated Pricing
- Collection Fee
- Travel Fee
- After-Hours Fee
- EKG Fee
- Imaging Fee
- Cancellation Fee
- Minimum Volume Requirement
- Markup Opportunity *(High / Medium / Low / Unknown)*
- Suggested Airinn/Kyla Markup Model *(flat admin fee, percentage markup, bundled new-patient onboarding fee, no markup/pass-through)*
- Best Use Case
- Routing Priority *(1 = best/default, 2 = backup, 3 = specialty/conditional)*
- **Routing Score** *(weighted score per rubric below — see "Routing Scoring Rubric")*
- Confidence Level *(High / Medium / Low)*
- Source Links
- **Source Recency** *(date of most recent verifiable update on vendor's site or third-party source — flag any source older than ~12 months as stale)*
- Notes
- Open Questions
- Last Verified Date *(format: YYYY-MM-DD; baseline 2026-05-15)*

### TAB 2: Routing Logic

*(Keep all columns and routing rules exactly as previously written, with this overriding principle:)*

**Routing is location-first.** Step 1 of any routing decision is "filter the vendor list to those who verifiably serve the patient's ZIP / metro." Step 2 layers clinical need, urgency, Sigma MD compatibility, and pricing. A vendor with great pricing and Sigma integration who doesn't cover the patient's ZIP is not a candidate — drop them and move down the list. If no vendor in the matrix covers the patient's ZIP, surface a "no coverage available, contact patient to discuss alternatives" outcome rather than forcing a bad match.

### TAB 3: Intake Form Fields

*(Keep all columns and fields exactly as previously written.)*

### TAB 4: Pricing / Markup Model

*(Keep all columns as previously written, AND add this realism note at the top of the tab:*

> **DPC-pricing realism:** Kyla's membership is $100/mo for adults and $40/mo for kids. Patients are already paying out of pocket and are price-sensitive. Bias toward **pass-through pricing + a flat care-coordination/onboarding fee**, not percentage markup. High-markup models should only be recommended where the vendor explicitly permits markup AND the patient is paying for a clearly differentiated concierge experience (e.g., after-hours, hotel visit, specialty diagnostic).

*)*

### TAB 5: Vendor Outreach Tracker

*(Keep columns as previously written. Any field in Tab 1 marked "Requires outreach" must auto-populate as a row in this tab so nothing falls through.)*

### TAB 6: Summary Recommendation

*(Keep structure as previously written.)*

---

## Research Requirements

For every vendor, double-check items 1–28 as previously written, PLUS:

29. Whether the vendor can send results **directly to the ordering physician** (not just the patient) and whether they have a clean physician-result workflow or provider portal.
30. Whether the vendor can integrate with or deliver results into **Sigma MD** specifically.
31. Whether the vendor is **TRICARE-credentialed** or has documented experience with military-family patients.
32. Whether the vendor will service **on-base** at Fort Hood (some are barred; some require base credentialing).
33. Whether the vendor's phlebotomists/staff carry **individual liability insurance** in addition to the vendor's corporate coverage, and what **background-check / vetting standard** they apply (these people are walking into patients' homes).
34. Whether the vendor offers a **Spanish-speaking** staff option in central TX.
35. Whether the vendor provides a **CPT+ICD-coded superbill or receipt** so patients can self-submit for out-of-network reimbursement.
36. Whether the vendor offers **real-time appointment tracking / ETA notifications** to the patient.
37. Whether the vendor's site/source data is **current within the last ~12 months**. Mark stale sources.

### "Unknown" Handling Protocol

When information is not publicly verifiable, AxyL should:
- Mark the field **"Requires outreach"** (not blank).
- Auto-populate that question into Tab 5 (Vendor Outreach Tracker) so it gets asked when Kyla's admin contacts the vendor.
- Do NOT guess or infer — explicit gaps are more valuable than soft assumptions.

### Source Recency Rule

- Require sources dated within the last ~12 months.
- Flag any vendor whose pricing/coverage page hasn't been updated since 2024 as **stale** in the Source Recency column.
- Prefer the vendor's own current pages > recent third-party reviews > older third-party content.

### Routing Scoring Rubric (for Tab 2 tie-breakers)

**Gate (hard pass/fail, not weighted):** Vendor must verifiably serve the patient's ZIP / metro. If not, vendor is dropped from consideration for that patient regardless of other strengths.

For vendors that pass the location gate, score 0–10 per category, then weight:

- Physician-direct results workflow + Sigma MD compatibility — **30%**
- Coverage breadth / reliability *(does this vendor reduce the number of vendors Kyla has to manage? National + reliable beats regional + spotty when both pass the gate)* — **20%**
- Markup-permitted (or pass-through-friendly) — **20%**
- Pricing realism for DPC patient — **15%**
- Turnaround time / same-day capability — **15%**

Use the weighted score to populate the Routing Score column and break ties in Routing Priority. Routing Priority should be assigned **per coverage region** — a vendor may be Priority 1 for Bell County patients and Priority 3 for NYC patients (or not appear at all), depending on local strength.

---

## Pricing Research

*(Keep as previously written.)*

## Build Routing Logic

*(Keep as previously written, with corridor priority updated to Killeen → Georgetown → Austin metro → Waco/Temple, NOT DFW.)*

---

## Also Create an Email Draft to Kyla

*(Keep full email draft requirements and tone exactly as previously written. Update any geographic references to match the Killeen / Georgetown corridor.)*

---

## Things to Double-Check Hard

*(Keep the original eight bullets exactly as previously written, PLUS:)*

**9. Markup & billing compliance.** Confirm whether the vendor's contract allows the practice to add a coordination/admin fee or whether they prohibit any markup on their services. Many paramedical and mobile imaging vendors have anti-markup language that could create Stark/Anti-Kickback exposure even in a cash-pay concierge model.

**9a. Texas-specific overlay.** Layer Texas anti-markup statute (Tex. Occ. Code §102) on top of federal Stark/AKS analysis. Even cash-pay DPC isn't fully insulated from TX-specific exposure. Flag any vendor contract language AND note where TX-specific exposure is worse than the federal baseline. Default recommendation: **patient pays vendor directly + Kyla charges a separate care-coordination / onboarding fee** unless the vendor explicitly green-lights markup AND TX statute permits.

*(The "end goal is not just a vendor list…" paragraph remains exactly as previously written.)*

---

## Output Files

**All output files go in `clients/goodsteward/output/vendor-routing-matrix/`.** Folder is pre-created. Do not create them anywhere else.

1. `clients/goodsteward/output/vendor-routing-matrix/kyla-mobile-lab-diagnostics-vendor-matrix.xlsx` — six tabs fully populated
2. `clients/goodsteward/output/vendor-routing-matrix/kyla-email-draft.md`
3. `clients/goodsteward/output/vendor-routing-matrix/kyla-routing-summary.md`
4. `clients/goodsteward/output/vendor-routing-matrix/kyla-vendor-outreach-tracker.csv` *(hand-off-ready for Kyla's admin)*
5. `clients/goodsteward/output/vendor-routing-matrix/data-dictionary.md` — definitions for each column in Tab 1, scoring criteria for "Markup Opportunity," "Confidence Level," and the Routing Scoring Rubric. Whoever inherits the spreadsheet should be able to use it without context.

Commit with a clear message when the deliverables are written (e.g., `Add vendor routing matrix deliverables for Kyla / GSH`). Do not send anything to Kyla without Landon's explicit approval (per `axyl-BRIEFING.md` sending rule).

---

## Suggested First-Priority Vendors to Call/Contact

*(Keep as previously written. Prioritize:*

1. *National vendors with broadest verified US coverage AND clean physician-direct results workflow (these unlock the most intake-form ZIPs with the fewest vendor relationships to manage).*
2. *Vendors with verified Bell County / Williamson County coverage (Kyla's current patient density).*
3. *Strong regional vendors that fill known coverage gaps in other major US metros.*

*Any vendor that can't actually deliver results to a physician — only to the patient or only to an insurer — drops in priority regardless of footprint.)*

## Suggested Vendor Outreach Message

*(Keep as previously written. Update the practice description to: "Direct Primary Care practice based in Harker Heights TX with a Georgetown TX satellite. Patient panel includes adults, children, and seniors — including military families — and we accept patients anywhere in the United States where a mobile vendor can reach them. We're building a routing system to match each patient to the right mobile lab/diagnostics partner based on their location and clinical need.")*
