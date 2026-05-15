# Good Steward Health — Mobile Lab & Diagnostics Routing Summary

*Client: Dr. Kyla Martin, DO — Good Steward Health (Harker Heights TX)*
*Generated: 2026-05-15 | Author: AxyL*
*For Landon review before sharing with Kyla.*

---

## What This Is

This document explains in plain English how the vendor routing system works — who gets routed to which vendor, when, and why. It is meant to be readable by Kyla's staff without needing to understand the full spreadsheet.

---

## The Core Idea

When a new patient fills out an intake form, the system asks three things:

1. **Where are you?** (ZIP code or city)
2. **What does Dr. Kyla need drawn or measured?** (routine labs, EKG, imaging, IV hydration)
3. **How urgent is it?** (routine, same-day, next-day)

The answers route the patient to the right vendor. Every vendor in the matrix has verified coverage for specific geographies — so the first filter is always "can this vendor physically reach this patient?" If a vendor can't reach the patient's ZIP, they're not even considered, regardless of price or other strengths.

---

## Routing Step by Step

### Step 1: Location Gate (non-negotiable)

Filter the vendor list to only vendors who verifiably serve the patient's ZIP code or metro area. If no vendor in the matrix covers the patient's location, the outcome is: "No mobile coverage available at this location — contact patient to discuss alternatives (in-office draw at a Quest/Labcorp PSC, or mail-in kit)."

### Step 2: Service Match

From the vendors that pass Step 1, filter to those who offer the specific service needed:
- Routine blood draw → Mobile Phlebotomy vendors
- EKG → TridentCare or vendors with EKG capability
- Portable X-ray/ultrasound → TridentCare (primary)
- IV hydration → Mobile IV vendors (Mobile IV Medics, Lone Star IV Medics, IV Texas)
- Paramedical exam → ExamOne / APPS-Portamedic (only if Kyla needs paramedical-style exam)

### Step 3: Apply Routing Priority

Among vendors that passed Steps 1 and 2, apply the Routing Priority from the matrix:
- **Priority 1** = schedule this vendor first (best coverage + physician results workflow)
- **Priority 2** = call only if Priority 1 is unavailable or doesn't cover this specific ZIP
- **Priority 3** = specialty use only (specific clinical need or coverage gap filler)

### Step 4: Urgency Override

If patient needs **same-day service**, filter further to vendors with confirmed same-day capability. If the Priority 1 vendor for this area cannot do same-day, move to the next vendor that can.

---

## Corridor-Specific Routing (Kyla's Current Patient Density)

### Bell County (Harker Heights / Killeen / Fort Hood / Copperas Cove)

**Priority 1 — Speedy Sticks**
Speedy Sticks lists Killeen as an explicit Texas coverage city. Nationwide infrastructure, physician ordering supported. Confirm BAA and Sigma MD results delivery via outreach.

**Priority 2 — Getlabs**
Getlabs covers Belton (Bell County) and Austin. Their Texas page lists Belton; Bell County coverage may extend to Killeen/Harker Heights but requires ZIP-level verification. Partners with Labcorp and Quest. $35+ collection fee. Results delivered to patient and physician.

**Priority 3 — Filos Health**
Filos Health's Austin service area includes Williamson County (Georgetown/Round Rock) but may not extend into Bell County. Verify directly. Strong concierge/physician partnership model. From $45 draw fee.

**Fort Hood On-Base:** Most mobile vendors cannot access closed military installations without base credentials. For on-base patients, the practical solution is either: (a) patient comes off-base to a nearby PSC, or (b) identify a vendor with current base credentialing. Mark "Requires outreach" for all vendors on this specific question.

### Williamson County (Georgetown / Round Rock / Cedar Park)

**Priority 1 — Filos Health**
Filos explicitly covers Williamson County as part of their Austin service area. Physician-friendly, multi-lab partner (Labcorp, Quest, Genova, Vibrant, SpectraCell, CPL). From $45 draw fee. Sends confirmation email to ordering physician.

**Priority 2 — Getlabs**
Austin coverage from Getlabs almost certainly includes Williamson County (Cedar Park, Round Rock are Austin suburbs). $35+ collection fee. Partners with Labcorp and Quest.

**Priority 3 — Speedy Sticks**
Nationwide coverage. Austin listed as Texas service city, so Williamson County likely covered.

### Austin Metro (Travis County)

**Priority 1 — Filos Health** (explicit Austin coverage, physician-friendly)
**Priority 2 — Getlabs** (confirmed Austin coverage)
**Priority 3 — Speedy Sticks** (Austin listed)

### DFW / Dallas-Fort Worth

**Priority 1 — Filos Health** (explicit DFW coverage from Richardson base)
**Priority 2 — Speedy Sticks** (Dallas listed)
**Priority 3 — Getlabs** (DFW coverage confirmed — large Texas city list includes DFW suburbs)

### Houston

**Priority 1 — Filos Health** (explicit Houston coverage, multi-county)
**Priority 2 — Speedy Sticks** (Houston listed)
**Priority 3 — Getlabs** (Houston coverage confirmed)

### San Antonio

**Priority 1 — Filos Health** (explicit San Antonio coverage)
**Priority 2 — Speedy Sticks** (San Antonio listed)
**Priority 3 — Getlabs** (San Antonio coverage likely — confirm)

### Nationwide (outside Texas)

**Priority 1 — Getlabs** (available in Austin area with Labcorp/Quest integration; broad national footprint)
**Priority 2 — Speedy Sticks** (claims all 50 states for lab kit draws; metro service for in-person draws)
**Priority 3 — myOnsite Healthcare** (nationwide coordination network — confirm specific ZIP coverage)

For imaging / EKG needs nationwide: **TridentCare** (43-state active coverage, portable X-ray, ultrasound, EKG, phlebotomy).

---

## Special Routing Cases

### Patient Needs EKG + Blood Draw (Same Visit)
Route to **TridentCare** first — they offer phlebotomy, EKG, X-ray, and ultrasound in a single mobile visit. TridentCare is the most comprehensive mobile diagnostics vendor in the matrix. Verify Texas coverage for specific patient location.

### Patient Is a Child
Verify **Pediatric / Whole-Family Draws** capability before scheduling any vendor. Many standard mobile phlebotomists are adults-only. Filos Health and Speedy Sticks have not explicitly confirmed pediatric draws — mark as "Requires outreach." Do not assume.

### Patient Is Elderly / Difficult Draw
Route to vendors who explicitly list **difficult-draw capability** (geriatric, fragile veins). TridentCare and ExamOne (due to scale) are most likely to have experienced phlebotomists for this. Confirm before scheduling.

### Patient Wants IV Hydration
Route to: **Mobile IV Medics** (confirmed Austin, Round Rock, Waco, DFW, Houston, San Antonio coverage) or **Lone Star IV Medics** (Texas-focused). Pricing: $199–$749 depending on formulation. Note: IV hydration vendors are a separate category from lab vendors — do not route blood draw orders to IV vendors.

### Patient Has TRICARE
TRICARE credentialing is not standard for most mobile phlebotomy vendors. For TRICARE billing on ancillary services, the most likely pathway is: vendor bills patient directly → patient submits to TRICARE as out-of-network ancillary → patient is reimbursed per their TRICARE plan. Confirm with each vendor whether they issue a TRICARE-compatible receipt/superbill.

---

## Billing Model Recommendation (Important)

**Default model for all vendors: patient pays vendor directly. Kyla charges a separate flat care-coordination fee.**

Do not add a percentage markup on vendor services without:
1. Explicit vendor contract language permitting markup, AND
2. Legal review under Texas Occupations Code §102 (which restricts physician fee-splitting on referred services)

The flat care-coordination/onboarding fee is the clean model. It compensates Kyla for the service of routing, coordinating, and following up on the draw — without creating Stark/AKS or §102 exposure.

---

## What Still Needs Outreach

Before this routing system can go live, Kyla's admin needs to contact each Priority 1 and Priority 2 vendor to confirm:
- BAA availability (required before any PHI exchange)
- Sigma MD results delivery (fax number, HL7, or PDF workflow)
- Pediatric draw capability
- Bell County / ZIP-specific coverage confirmation
- Fort Hood on-base access (if relevant)
- Superbill / CPT+ICD-coded receipt availability

The full outreach list is in `kyla-vendor-outreach-tracker.csv`.

---

## What This Routing System Is Not

- It does not replace clinical judgment. Dr. Kyla decides what is ordered; the routing system decides who collects it.
- It does not handle billing. Billing to patients and any practice fee is managed separately.
- It does not store PHI. No patient data goes into this system. Only ZIP code, service type, and urgency are used for routing.
