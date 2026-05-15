# Google Drive HIPAA Separation Plan
## Good Steward Health
**Prepared:** May 8, 2026
**Purpose:** Separate HIPAA-protected patient information from general business content in Google Drive. This protects the practice legally, reduces audit risk, and keeps the right people accessing the right files.

---

## The Core Problem

Right now, one shared Google Drive folder ("Good Steward Health") holds everything together - logos, SOPs, legal agreements, AND what appears to be patient files and clinical uploads. That is a HIPAA risk.

**The rule is simple:** Anything containing a patient's name, date of birth, diagnosis, treatment, medications, lab results, or any detail that could identify them as a patient is Protected Health Information (PHI). PHI must live in a HIPAA-covered system with a signed Business Associate Agreement (BAA) in place. Google Workspace for Business/Enterprise does offer a BAA - but it must be signed, and the shared drive holding PHI must be access-controlled as a clinical system, not shared broadly.

---

## What Is Currently in the Drive

### Confirmed PHI / Clinical - Must be Moved or Restricted

These folders were identified as likely containing PHI. **Do not open or share these. They should be reviewed by Dr. Martin only.**

| Folder | Why It's a Risk |
|---|---|
| `AtlasMD Uploads/` | Patient records uploaded from the AtlasMD EHR - almost certainly contains PHI |
| `Patient Files/` | Name says it all. Individual patient records, likely with diagnoses, notes, labs |

**Action required:** These two folders should either (a) be deleted from Google Drive once confirmed they are duplicates of what is in AtlasMD, or (b) moved to a tightly restricted folder accessible only to Dr. Martin, with Google Workspace BAA confirmed.

There are also a few loose files at the root level that could be PHI-adjacent:

| File | Notes |
|---|---|
| `HIPAA Authorization to Release Medical Information.gdoc` | Blank template = OK to keep. If any copy has a patient name on it, that copy is PHI. |
| `ROI/Completed/DH ROI.pdf`, `HS ROI.pdf`, etc. | "ROI" likely means Records of Immunization or similar. If patient-identifiable, these are PHI. Review each one. |
| `SBlue DC summary.pdf`, `SBlue PCP referral codes.pdf` | Insurance reference sheets - likely fine, but confirm no patient names appear inside. |
| `CCAP Form new.docx (1) (1).pdf` | CCAP is a medical form. If it has a patient's info filled in, it is PHI. If blank, it is fine. |
| `Account Application (1) (7) (6).pdf` | Review for patient identifiers. If it is a blank intake template, keep it. If it has a name, it is PHI. |

---

### Safe to Stay in Google Drive (Business Operations Content)

This content has no patient identifiers. It is the kind of thing you would share with an employee, contractor, or business partner:

| Folder / File | What It Is |
|---|---|
| `Business Documents/Agreement Forms/` | Membership agreements, employer agreements, sports physicals agreements - blank templates |
| `Business Documents/Business/` | Business plan, lease, CLIA certificate, EIN, W9, financial plan, certificate of formation |
| `Business Documents/Employees/` | HIPAA confidentiality agreement (blank), contractor agreement, onboarding checklist |
| `Business Documents/Legal/` | NPP (Notice of Privacy Practices), standard patient agreement templates, fee schedules |
| `Business Documents/Policies/` | Clinical and operational policies, OSHA, compliance docs - these are PROCEDURES, not patient records |
| `GSH Graphics/` | Logos, backgrounds, brand mockups, Dr. Kyla's headshot |
| `Operations/` | Operations manual, SOPs for scheduling, enrollment, lab ordering, medication refills, etc. |
| `Sports Physicals/` | Blank forms and agreements - fine as long as no completed patient forms are stored here |
| `VA Cheat Sheet.gdoc`, `VA Clinic Guide.gdoc` | Reference guides, no PHI |

---

## Recommended Folder Structure Going Forward

### Main Shared Drive: "Good Steward Health - Operations"
This is the clean, day-to-day business drive. Team members, contractors, and admin staff can have access here.

```
Good Steward Health - Operations/
├── 01 - Brand & Graphics/
│   ├── Logos/
│   ├── Backgrounds/
│   ├── Mockups/
│   └── Photos/
├── 02 - Business Documents/
│   ├── Formation & Licensing/  (EIN, CLIA, Certificate of Formation, PLLC)
│   ├── Leases & Insurance/
│   ├── Financial/
│   └── W9 & Tax/
├── 03 - Agreements & Templates/
│   ├── Standard Patient Agreement (blank templates only)
│   ├── Employer Agreements/
│   ├── Sports Physicals Agreement/
│   └── Non-Subscription / One-Time/
├── 04 - Legal & Compliance/
│   ├── Notice of Privacy Practices/
│   ├── HIPAA Policies (the policy DOCUMENTS, not patient records)
│   ├── OSHA Policies/
│   └── Other Legal/
├── 05 - HR & Employees/
│   ├── Onboarding Checklist
│   ├── HIPAA Confidentiality Agreement (blank)
│   └── Contractor Agreements/
├── 06 - Policies & SOPs/
│   ├── Office & Operational Policies/
│   ├── Clinical Procedures/
│   └── Compliance & Legal Policies/
├── 07 - Operations & Reference/
│   ├── VA Guides/
│   ├── Operations Manual/
│   ├── SOPs/
│   └── Insurance Reference/
└── 08 - Reporting/
    └── (Practice-level reports with NO patient names - only aggregate data)
```

### Restricted Drive or Folder: "GSH Clinical - RESTRICTED"
If Google Workspace BAA is confirmed signed, PHI can stay in Drive but must be locked down:

```
GSH Clinical - RESTRICTED/
├── [Access: Dr. Martin ONLY]
├── Patient Files/
├── AtlasMD Uploads/
└── Completed Authorization Forms/  (any signed HIPAA release forms with patient names)
```

**Alternatively and ideally:** Do not store PHI in Google Drive at all. AtlasMD already has HIPAA-compliant storage. Completed patient records belong in AtlasMD, not in Drive. If Drive is used as a backup, that is a risk unless the BAA is confirmed.

---

## Labeling and Access Rules

**Naming conventions to make the boundary obvious:**

- Anything in an "Operations" or "Business" drive: readable folder and file names, no patient references.
- If a document ever has a patient's name in it - even a fill-in form that got filled out - it must move to the Clinical/Restricted folder immediately.
- Blank templates stay in the Operations drive. Completed patient-facing forms with any identifying info do not.

**Who can access what:**

| Who | Operations Drive | Clinical / Restricted |
|---|---|---|
| Dr. Kyla Martin | Full access (Owner) | Full access (Owner) |
| Admin VA staff | View + Edit (as needed for their role) | No access |
| Contractors (marketing, billing, etc.) | Limited - grant folder-by-folder, not whole drive | No access |
| Employers / partners | Share individual documents only, never the full drive | No access |

**Setting access in Google Drive:**
- Shared drives: Manage via "Shared drive settings" - set to "Private" by default, add members explicitly.
- Never share a link as "Anyone with the link" for any folder in this drive.
- For the Clinical folder: restrict to "Specific people" only.

---

## Action Checklist (Do This Yourself)

Work through these in order. Should take about 2 hours total.

### Step 1 - Confirm Google Workspace BAA (15 min)
- [ ] Go to admin.google.com
- [ ] Navigate to Account > Legal > Agreements
- [ ] Confirm "Google Workspace Business Associate Amendment" is signed
- [ ] If it is NOT signed: sign it before doing anything else. Search "Google Workspace BAA" in Google Workspace Admin Help for instructions.

### Step 2 - Review the Flagged Files (30 min)
Do this yourself, not with a contractor.
- [ ] Open `Patient Files/` - confirm whether these duplicate what is in AtlasMD
- [ ] Open `AtlasMD Uploads/` - same check
- [ ] Open `ROI/Completed/` - check each PDF for patient names (DH, HS, MC, PC, SC are initials - these are likely patient ROI documents)
- [ ] Open `CCAP Form new.docx` - check if it has a patient name filled in
- [ ] Open `Account Application (1) (7) (6).pdf` - same check
- [ ] Open `HIPAA Authorization to Release Medical Information.gdoc` - is this a blank template or a completed form?

### Step 3 - Move PHI to Restricted Folder (20 min)
- [ ] Create a new folder called "GSH Clinical - RESTRICTED" inside the shared drive
- [ ] Right-click and set access to ONLY your Google account (remove all other members)
- [ ] Move `Patient Files/` into it
- [ ] Move `AtlasMD Uploads/` into it
- [ ] Move any completed patient forms from Step 2 into it
- [ ] Add a note in the folder description: "Contains PHI - HIPAA Protected. Dr. Martin access only."

### Step 4 - Reorganize the Operations Drive (45 min)
- [ ] Create the new folder structure from the "Recommended Folder Structure" section above
- [ ] Move existing files into the right folders
- [ ] Delete duplicate files (there appear to be multiple versions of some agreements - keep the most recent one)
- [ ] Remove any completed/filled-in patient forms from SOPs or template folders

### Step 5 - Audit Drive Access (15 min)
- [ ] In the shared drive settings, click "Manage Members"
- [ ] Review who has access - remove anyone who no longer works with GSH
- [ ] For anyone still active, confirm their access level is appropriate for their role
- [ ] Remove any "Anyone with link" sharing from the drive-level settings

### Step 6 - Mark It Done
- [ ] Note today's date as your "last access audit" date
- [ ] Schedule a reminder to repeat Step 5 every 6 months

---

## Cybersecurity Basics (Google Workspace)

These are the minimum steps to protect the practice's accounts. A breach of your Google account is a breach of your patients' records.

### 2-Factor Authentication (2FA) - Top Priority
**Why it matters:** If someone gets your password (phishing, data leak, guessing), 2FA stops them from getting in.

- [ ] Go to admin.google.com > Security > 2-Step Verification
- [ ] Turn on "Allow users to turn on 2-Step Verification"
- [ ] Set "Enforcement" to "On" for your entire organization
- [ ] Best option: Use Google Prompt (phone notification) or a physical security key, NOT SMS codes (SMS can be intercepted)
- [ ] Make sure you have backup codes saved somewhere offline (printed and locked up)

### Suspicious Login Alerts
- [ ] Go to admin.google.com > Reporting > Audit and investigation > Login audit
- [ ] Set up an alert for: logins from new countries, logins from unfamiliar devices, failed login attempts
- [ ] Navigate to Security > Alert center and confirm "Suspicious login activity" alert is enabled
- [ ] Add your personal email as a secondary alert recipient so you get notified even if your Google account is compromised

### Shared Drive Access Audit
- [ ] Review who has access to the shared drive every 6 months (schedule it in your calendar)
- [ ] When someone stops working with GSH, remove their access the same day - do not wait
- [ ] Do not use personal Gmail accounts (like @gmail.com) as drive members for business files - only @goodsteward.health or @goodstewardhealth.com accounts

### Phishing Protection
- [ ] In Google Workspace admin > Apps > Google Workspace > Gmail > Safety, turn on enhanced phishing and malware protection
- [ ] Turn on "Protect against spoofing of employee names"
- [ ] Turn on "Automatically move phishing emails to spam"
- [ ] Train yourself to: never click links in unexpected emails asking you to log in. Always go directly to the website by typing the URL yourself.

### Password Practice
- [ ] Use a unique, strong password for your Google account (not reused from any other site)
- [ ] Consider a password manager (1Password, Bitwarden, or Apple's built-in Keychain)
- [ ] Never share your Google account password with anyone, including contractors

---

## Quick Reference Card

**If you find a file with a patient name on it:**
1. Do not share it
2. Move it to "GSH Clinical - RESTRICTED"
3. Do not put it in email unless absolutely required and encrypted

**If someone asks for access to the Drive:**
1. Only grant access to the Operations folders relevant to their role
2. Never grant access to the Clinical folder
3. Remove access when they stop working with you

**If you get a suspicious email asking for your Google password or drive access:**
1. Do not click anything
2. Forward it to yourself and delete it
3. Check admin.google.com > Security > Recent activity to confirm no unauthorized logins

---

*Last reviewed: May 8, 2026. Review again when: staff changes, new contractor onboarded, annual HIPAA review.*
