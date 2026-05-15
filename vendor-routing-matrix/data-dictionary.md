# Data Dictionary — Good Steward Health Mobile Lab & Diagnostics Vendor Matrix

*Client: Dr. Kyla Martin, DO — Good Steward Health (Direct Primary Care, Harker Heights TX)*
*Generated: 2026-05-15 | Author: AxyL*
*Companion to: `kyla-mobile-lab-diagnostics-vendor-matrix.xlsx`*

---

## Purpose

Anyone who inherits this spreadsheet should be able to use it without prior context. This document defines every column in Tab 1 (Vendor Matrix), explains the scoring rubrics used in Tab 2 (Routing Logic), and spells out what "Markup Opportunity," "Confidence Level," and the Routing Scoring Rubric mean in practice.

---

## Tab 1: Vendor Matrix — Column Definitions

### Identification

| Column | Definition |
|--------|-----------|
| **Vendor Name** | Official company name. Use the name on their website / legal entity where known. |
| **Category** | Primary service type. Options: Mobile Phlebotomy, Paramedical Exam, Mobile Diagnostics, Concierge/House-Call Clinical, Lab Partner, Regional Vendor, Mobile IV/Hydration. A vendor may span multiple categories — pick the primary one; note others in Notes. |
| **Website** | Primary URL. |
| **Headquarters / Primary Location** | City, State where the company is headquartered or primary operations are based. |

### Geography

| Column | Definition |
|--------|-----------|
| **Service Area (free-text summary)** | Plain-English description of overall coverage — "Nationwide urban metro focus," "40-state coverage with rural gaps," "Texas-only," etc. |
| **National Footprint** | Verified US states where the vendor has confirmed active coverage. Format: state abbreviations comma-separated (TX, FL, CA…). If vendor claims "nationwide" but verification is incomplete, note "Claims nationwide — partial verification" and list only confirmed states. |
| **States Served** | Structured list of state abbreviations for filtering/lookup. |
| **Major Metros Served** | Structured list of major metros with confirmed coverage. Reference list: DFW, Houston, Austin, SA, Phoenix, Denver, Atlanta, NYC, LA, Chicago, Seattle, Miami, Boston, DC, Philly, Minneapolis, Detroit, Tampa, Orlando, Charlotte, Nashville, Portland, KC, Columbus, Cleveland, Salt Lake, Vegas, Indianapolis. Flag "Unknown" where not verified. |
| **Rural / Non-Metro Coverage** | Yes = vendor explicitly covers rural/non-metro ZIPs. Partial = some rural coverage but primary strength is metro. No = metro-only documented. Unknown = insufficient data. This is important because many vendors' "nationwide" claims apply only to metro areas. |
| **ZIP-Level Lookup Available** | Does the vendor publish a working ZIP-checker, coverage map with ZIP granularity, or coverage API? Enter "Yes + [URL]" or "No" or "Requires outreach." |
| **Bell County / Harker Heights / Killeen Coverage** | Explicit Yes/No based on vendor coverage data. Bell County is Kyla's primary patient density area (Fort Hood military families). Do not infer — verify. If unverified, enter "Requires outreach." |
| **Williamson County / Georgetown / Round Rock Coverage** | Explicit Yes/No. Kyla's Georgetown satellite. Williamson County includes Georgetown, Round Rock, Cedar Park, Pflugerville. Austin-coverage usually implies Williamson County but verify. |
| **Texas Coverage (summary)** | Brief summary of Texas-specific coverage — metros, rural reach, notable gaps. |

### Visit Types

| Column | Definition |
|--------|-----------|
| **Home Visits** | Yes/No — will vendor send staff to patient's private residence. |
| **Office / Workplace Visits** | Yes/No — will vendor serve patients at their employer's office or workplace. |
| **Hotel Visits** | Yes/No — will vendor serve patients at hotels. Important for concierge/travel cases. |
| **Assisted Living / Facility Visits** | Yes/No — will vendor serve patients in ALFs, SNFs, memory care, or similar congregate settings. |
| **On-Base / Fort Hood Visit Capability** | Yes/No/Requires outreach. Fort Hood (now Joint Base Fort Hood-Copperas Cove) is a closed military installation. Some vendors are barred from entry; others hold base credentials. This is a meaningful capability gap given Kyla's TRICARE patient base. |

### Clinical Capabilities

| Column | Definition |
|--------|-----------|
| **Blood Draws** | Yes/No — standard venipuncture. |
| **Difficult-Draw Capability** | Yes/No/Partial — includes: pediatric veins, geriatric fragile veins, oncology patients, PICC line access, port access, central line access. Many standard mobile phlebotomists will not do port/PICC. Note which sub-capabilities are confirmed. |
| **Pediatric / Whole-Family Draws** | Yes/No — will the vendor accept child patients. Some vendors are adults-only by policy. Critical for Kyla's whole-family DPC model. |
| **Urine Collection** | Yes/No — observed or unobserved urine specimen collection. |
| **Vitals** | Yes/No — vital signs (BP, HR, temperature, weight). |
| **Height / Weight** | Yes/No. |
| **Blood Pressure** | Yes/No. |
| **Pulse Ox** | Yes/No — SpO2 measurement. |
| **EKG** | Yes/No — 12-lead ECG. Premium service; fewer vendors offer it. |
| **X-ray** | Yes/No — portable digital X-ray. Primarily TridentCare and similar mobile imaging vendors. |
| **Ultrasound** | Yes/No — portable diagnostic ultrasound. |
| **Other Diagnostics** | Any additional services: hearing tests, vision screens, spirometry, DEXA, etc. |

### Lab & Results

| Column | Definition |
|--------|-----------|
| **Lab Partners** | Which reference labs the vendor delivers specimens to. Common: Quest Diagnostics, Labcorp, CPL Labs (Texas), Genova Diagnostics, Vibrant America, SpectraCell, physician-supplied kits. |
| **Specimen Handling** | Cold-chain (refrigerated/frozen specimens): Yes/No/Partial. Time-sensitive specimens (coagulation, blood gases, cold-agglutinins): Yes/No/Partial. Fasting coordination (does vendor confirm fasting with patient pre-draw): Yes/No. Courier to specific lab: Yes/No. |
| **Can Work With Physician Orders** | Yes/No — will the vendor execute draws based on a physician's lab requisition, or do they require the patient to set up independently. DPC model requires physician-order capability. |
| **Can Work With Concierge / DPC Practice** | Yes/No/Partial — has the vendor documented or established workflows for DPC or concierge medicine partnerships. Some vendors will accept physician orders but have no formal DPC program. |
| **Results Delivery Method** | How results reach the ordering physician. Options: Physician portal, Direct to MD email, Direct to MD fax, Patient-only (physician must contact patient), API, Lab portal (physician must have lab account), Unknown. "Patient-only" is a significant limitation for physician-directed care. |
| **EMR / Provider Portal** | Yes/No + examples of supported EMRs. Note: most smaller mobile vendors do not have native EMR integrations. |
| **Sigma MD Integration** | Can the vendor deliver results into Sigma MD? This is Kyla's clinical system. Options: Yes via fax, Yes via HL7, Yes via API, Yes via PDF-to-chart, No, Requires outreach. If unknown, always mark "Requires outreach" — do not assume. |

### Billing & Insurance

| Column | Definition |
|--------|-----------|
| **Insurance-Oriented Only?** | Yes = vendor only works through insurance/carrier billing. No = vendor accepts self-pay and/or physician-practice billing. Many life insurance paramedical vendors are carrier-only and cannot service DPC patients. |
| **TRICARE-Friendly / Military-Family Experience** | Yes/Partial/No/Unknown. TRICARE is a significant payer pathway for Kyla's Fort Hood panel. Look for: TRICARE credentialing, documented experience with military dependents, acceptance of TRICARE for ancillary services. |
| **Patient Self-Pay Available** | Yes/No — can patient pay the vendor directly at time of service. |
| **Practice Billing Available** | Yes/No — can Kyla's practice be billed directly for services ordered on behalf of patients. |
| **Vendor Bills Patient Directly** | Yes/No — vendor bills patient separately from any practice fee. |
| **Superbill / CPT+ICD-Coded Receipt Available** | Yes/No/Unknown. Even in a cash-pay DPC, patients may want to self-submit for out-of-network reimbursement. A superbill with CPT and ICD-10 codes enables this. This is a patient-experience differentiator. |

### Compliance & Quality

| Column | Definition |
|--------|-----------|
| **BAA Available / HIPAA Language** | Yes/No/Requires outreach. A Business Associate Agreement is required before sharing PHI with any vendor. This is a hard qualification gate — not optional. |
| **Phlebotomist Vetting Standards** | What standards does the vendor apply to staff who enter patients' homes? Look for: background check (Yes/No), ASCP certification (American Society for Clinical Pathology), NHA certification (National Healthcareer Association), vendor-level liability insurance, individual staff badging. These staff are entering patients' homes — vetting matters. |
| **Spanish-Language Staff Available** | Yes/No/Partial/Unknown. Bell County and central TX have a significant Spanish-speaking population. Having Spanish-speaking phlebotomists is a real service differentiator. |

### Scheduling & Experience

| Column | Definition |
|--------|-----------|
| **Real-Time Appointment Tracking & ETA Comms to Patient** | Yes/No/Unknown. Does the vendor notify patients when the phlebotomist is en route, provide ETA updates, and send arrival notifications? This is a concierge-experience differentiator. |
| **Scheduling Method** | How appointments are booked: Online booking (patient-facing portal), Practice portal (provider-initiated), Phone, API (practice can integrate), Email, Unknown. |
| **Turnaround Time** | Standard result turnaround: hours/days. Note STAT option if available. |
| **Same-Day Availability** | Yes/No/Partial (metro only) — can patient schedule and receive service same day. |
| **Next-Day Availability** | Yes/No/Partial — can patient get next-day scheduling. |

### Pricing

| Column | Definition |
|--------|-----------|
| **Stated Pricing** | Any publicly documented pricing. If no public pricing, note "Contact for pricing." |
| **Collection Fee** | The base fee charged per mobile draw visit, separate from lab testing fees. This is the vendor's charge; lab testing is billed separately by the lab. |
| **Travel Fee** | Additional fee for distance or rural locations. Note if applicable beyond a certain radius. |
| **After-Hours Fee** | Additional charge for evening, weekend, or holiday appointments. |
| **EKG Fee** | Per-service fee for EKG, if offered. |
| **Imaging Fee** | Per-service fee for portable X-ray or ultrasound, if offered. |
| **Cancellation Fee** | Fee for late cancellations or no-shows. |
| **Minimum Volume Requirement** | Does the vendor require a minimum number of draws/month to maintain a practice account? Relevant for Kyla's current patient panel size. |

### Routing & Business Analysis

| Column | Definition |
|--------|-----------|
| **Markup Opportunity** | See full rubric below. High / Medium / Low / Unknown. |
| **Suggested Airinn/Kyla Markup Model** | Recommended billing approach: flat admin fee (patient pays vendor, Kyla charges a fixed care-coordination fee), percentage markup (vendor permits and Kyla bills patient a marked-up rate), bundled new-patient onboarding fee, no markup / pass-through only. Default recommendation is pass-through + flat care-coordination fee unless markup is explicitly permitted by vendor AND is legally clear under Texas Occ. Code §102. |
| **Best Use Case** | Plain-English description of when to route a patient to this vendor — e.g., "Default for Austin/Williamson County routine draws," "Fallback for rural Texas patients," "Specialty for EKG + blood draw same visit." |
| **Routing Priority** | 1 = Best/Default for this vendor's coverage area. 2 = Backup. 3 = Specialty or conditional. NOTE: Priority is relative to a coverage region, not absolute. A vendor may be Priority 1 for Bell County and Priority 3 for NYC. The Routing Logic tab handles per-region priority. |
| **Routing Score** | Weighted score (0–100) based on the Routing Scoring Rubric below. Used to break ties in Routing Priority. |
| **Confidence Level** | See rubric below. High / Medium / Low. |
| **Source Links** | URLs of primary sources used to populate this vendor's row. |
| **Source Recency** | Date of most recent verifiable update on vendor's site or authoritative third-party source (format: YYYY-MM-DD). Flag any source older than 2025-05-15 minus 12 months (i.e., before 2025-05-15) as STALE. |
| **Notes** | Any additional context, caveats, or observations not captured in other columns. |
| **Open Questions** | Specific questions that require direct outreach to the vendor to resolve. Any field marked "Requires outreach" in this row should have a corresponding entry in Tab 5. |
| **Last Verified Date** | Date this row was last actively reviewed/updated. Baseline: 2026-05-15. |

---

## Markup Opportunity — Scoring Rubric

**High** — Vendor explicitly permits practices to add a coordination/admin fee or percentage markup. Contract contains no anti-markup language. Texas Occ. Code §102 analysis is clear. Patient pays vendor directly AND practice charges a separate care-coordination fee without legal exposure.

**Medium** — Vendor is silent on markup in public documentation. Markup may be permitted but requires direct contract review and legal confirmation. Or vendor permits markup but pricing is close to market rate, leaving limited margin.

**Low** — Vendor's contract contains anti-markup language, OR the vendor bills patient directly with no room for a separate practice fee, OR Texas §102 or federal Stark/AKS analysis flags elevated risk. The recommended model here is always: patient pays vendor directly + Kyla charges a flat care-coordination/onboarding fee (which is not a markup on the vendor's service).

**Unknown** — No public contract terms available. Mark "Requires outreach."

> **Default Recommendation (applies to ALL vendors unless overridden):** Patient pays vendor directly. Kyla charges a separate, flat care-coordination / new-patient onboarding fee. This is the safest model under Texas Occ. Code §102 and avoids any Stark/AKS exposure regardless of vendor contract terms. Do NOT recommend percentage markup without explicit vendor contract review + legal sign-off on TX §102.

---

## Confidence Level — Rubric

**High** — Information sourced from vendor's own current website (updated within 12 months), verified by ZIP-checker or direct coverage map, or confirmed by a third-party source that cites the vendor directly and was published in 2025 or later.

**Medium** — Information sourced from vendor's website but pricing/coverage may be outdated (12–24 months), or sourced from a reputable third party that summarizes the vendor (not direct-from-vendor confirmation). Key fields have been verified; others are inferred from corroborating sources.

**Low** — Information sourced from sources older than 24 months, or sourced from aggregator/review sites without direct vendor confirmation. Coverage claims are inferred, not verified. Multiple key fields are "Requires outreach." Use this vendor with caution until outreach confirms critical fields.

---

## Routing Scoring Rubric

Used in Tab 2 to produce the Routing Score (0–100) and break ties in Routing Priority. Applied only to vendors that pass the location gate (verified coverage for the patient's ZIP/metro).

**Location Gate (hard pass/fail — not weighted):**
A vendor must verifiably serve the patient's ZIP or metro. If this cannot be confirmed, the vendor is dropped from consideration for that patient regardless of other strengths. A vendor may be top-scored for Bell County patients and not appear at all for a Seattle patient.

**Scoring (for vendors that pass the location gate):**

| Category | Weight | Score 0–10 | What 10 Looks Like |
|----------|--------|-----------|-------------------|
| Physician-direct results + Sigma MD compatibility | 30% | 10 = Delivers directly to ordering physician via fax/HL7/API + confirmed Sigma MD compatibility. 5 = Delivers to physician but Sigma MD compatibility unconfirmed. 0 = Patient-only delivery. | Direct physician delivery + Sigma MD confirmed |
| Coverage breadth / reliability | 20% | 10 = National coverage with verified metro + rural reach; reduces total vendors Kyla must manage. 5 = Strong regional coverage in multiple metros. 0 = Single metro only. | 40+ state national with rural coverage |
| Markup permitted / pass-through friendly | 20% | 10 = Explicitly permits markup OR is fully pass-through with documented support for separate practice fee. 5 = Silent on markup, low legal risk inferred. 0 = Anti-markup language OR high TX §102 exposure. | Explicit permission + TX §102 clear |
| Pricing realism for DPC patient | 15% | 10 = Collection fee ≤$50, transparent, no surprise add-ons. 5 = $50–$100 collection fee, some variables. 0 = >$150 collection fee or opaque pricing. | ≤$50 flat collection fee |
| Turnaround time / same-day | 15% | 10 = Same-day availability + results <24hrs standard. 5 = Next-day scheduling + 24–48hr results. 0 = Multi-day scheduling + >48hr results. | Same-day booking + <24hr results |

**Final Score:** Sum of (score × weight) for each category × 10.
Example: (8×0.30) + (6×0.20) + (7×0.20) + (9×0.15) + (7×0.15) = 2.4 + 1.2 + 1.4 + 1.35 + 1.05 = 7.4 → Routing Score: 74/100.

---

## Notes on "Requires Outreach"

Any field marked "Requires outreach" must have a corresponding entry in Tab 5 (Vendor Outreach Tracker). The outreach tracker is the hand-off document for Kyla's admin team to contact vendors and fill in gaps. Do not leave gaps blank — "Requires outreach" is the required placeholder, not an empty cell.

---

## HIPAA Note

No PHI may be placed in this spreadsheet. This document contains vendor research only — no patient names, dates of service, clinical findings, or any other patient-identifiable data. If used in a practice workflow, the routing logic must be implemented in Sigma MD or another HIPAA-compliant system. This spreadsheet is a business planning document only.
