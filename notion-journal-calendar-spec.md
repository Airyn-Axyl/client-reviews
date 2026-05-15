# Good Steward Health - Notion Journal + Calendar Spec

*Prepared by AxyL - 2026-05-08*
*HIPAA NOTE: Notion is NOT a HIPAA-covered system. Zero patient-identifiable data goes here. All content is business ops, patient education, and non-clinical wellness guidance only.*

---

## Part 1: 90-Day Wellness Journal Template

### Overview

This is a patient-facing Notion template that Dr. Martin shares with members. Patients duplicate it into their own Notion workspace and use it privately. It is NOT a medical record, NOT connected to Sigma MD, and contains no diagnoses, prescriptions, or clinical data.

The template reflects GSH's faith-inspired, functional medicine approach: whole-person stewardship of body, mind, and spirit over 90 days.

---

### Template Page Structure

**Top-level page title:** "My 90-Day Wellness Journal - Good Steward Health"

**Sub-pages and sections:**

```
My 90-Day Wellness Journal
|-- Start Here (Welcome + Instructions)
|-- My 90-Day Intentions
|-- Weekly Reflections (database)
|-- Daily Log (database)
|-- Habit Tracker (gallery view of Daily Log)
|-- Resources from Dr. Martin
```

---

### Section 1: Start Here

Static page. Sample content:

> Welcome. This journal is a tool for you - not your doctor. Nothing you write here is shared with anyone unless you choose to share it. It is not a medical record.
>
> The goal is simple: 90 days of paying attention. Energy, sleep, food, movement, stress, and spirit. When you notice patterns, you can bring them to your appointments and make better decisions together.
>
> Start at Day 1. Write a little or a lot. Come back daily if you can. Weekly if that's what works.
>
> "So whether you eat or drink or whatever you do, do it all for the glory of God." - 1 Corinthians 10:31

---

### Section 2: My 90-Day Intentions

Static page with prompt fields (typed directly into the page, not a database):

- What does feeling well look like for me at the end of 90 days?
- One habit I want to build:
- One habit I want to stop:
- My "why" - the real reason I'm doing this:
- A verse or phrase I want to anchor to:

---

### Section 3: Daily Log (Notion Database)

**Database name:** Daily Log
**View:** Table (default), Gallery (for habit tracker visual)

**Properties:**

| Property | Type | Notes |
|----------|------|-------|
| Date | Date | Primary identifier |
| Day # | Number | 1-90 |
| Morning Intention | Text | One sentence, set the tone |
| Energy (1-5) | Select | 1=Depleted, 3=Okay, 5=Strong |
| Sleep Quality (1-5) | Select | Same scale |
| Sleep Hours | Number | Approx hours |
| Movement Today | Checkbox | Did I move my body intentionally? |
| Movement Notes | Text | What I did (walk, weights, yoga, etc.) |
| Nutrition Focus | Select | Options: Protein focus, Low sugar, Lots of veggies, Hydration focus, Eating mindfully, No specific focus |
| Water (glasses) | Number | Rough count |
| Stress Level (1-5) | Select | 1=Calm, 5=Overwhelmed |
| Stress Source | Text | Optional - what's driving it |
| Grateful For | Text | One thing |
| Evening Reflection | Text | How did today go? What did I notice? |
| Faith/Spirit Note | Text | Prayer, verse, moment of peace - optional |
| Tag | Multi-select | Options: Good day, Hard day, Doctor appointment, Travel, Sick, Low energy, Big win |

**Template for each new entry:**

When patient clicks "New" in the Daily Log, they get a pre-filled template:

```
Date: [today]
Day #: [fill in]
Morning Intention: Today I want to...

--- check in ---
Energy: [select]
Sleep Quality: [select]
Sleep Hours: [fill]
Movement: [checkbox]
Nutrition Focus: [select]
Water: [fill]
Stress Level: [select]

--- reflect ---
Grateful For:
Evening Reflection:
Faith/Spirit Note: (optional)
```

---

### Section 4: Weekly Reflections (Database)

**Database name:** Weekly Reflections
**View:** Table

**Properties:**

| Property | Type | Notes |
|----------|------|-------|
| Week | Text | "Week 1", "Week 2", etc. |
| Dates | Text | e.g. "May 1 - May 7" |
| Overall Grade | Select | A, B, C, D - self-assessed |
| What went well | Text | Free-form |
| What was hard | Text | Free-form |
| Pattern I noticed | Text | Sleep + stress connection, energy on certain foods, etc. |
| Question for Dr. Martin | Text | Non-urgent things to mention at next visit |
| Intention for next week | Text | One focus |
| Scripture / Encouragement | Text | Optional |

---

### Section 5: Habit Tracker (Gallery View)

This is just a different view of the Daily Log database:

- **View type:** Gallery
- **Card preview:** Energy (1-5) and Movement checkbox
- **Filter:** Current month
- **Sort:** By Date, ascending
- **Purpose:** Quick visual scan - patients can see their energy and movement at a glance across the month

---

### Section 6: Resources from Dr. Martin

Static page. Dr. Martin fills this in with:

- Links to educational handouts she's shared
- Recommended books (non-medical, lifestyle/faith)
- Links to patient education content from the GSH website or YouTube
- Any seasonal wellness tips

This section stays generic and non-clinical. No prescriptions, no diagnoses, no treatment plans here.

---

### How to Share This Template

1. Dr. Martin (or Hazel) keeps the master template in the GSH Notion workspace
2. To share with a patient: click "Share" on the page, click "Copy link" - OR - make the page publicly accessible with "Share to web" and give patients the link
3. Patient opens the link, clicks "Duplicate" (top-right in Notion), and it copies to their own Notion workspace
4. Patient's data stays in their personal Notion - Dr. Martin never sees it unless the patient shares it intentionally

---

## Part 2: GSH Operations Calendar

### Overview

This is an internal practice calendar for Dr. Martin and Hazel. It tracks content publishing, events, and deadlines. No patient appointments go here (those stay in scheduling software).

---

### Calendar Database Structure

**Database name:** GSH Content & Operations Calendar
**Primary view:** Calendar (by due date)
**Secondary views:** Board (by type), Table (full list), Timeline (monthly planning)

---

### Database Properties

| Property | Type | Options / Notes |
|----------|------|-----------------|
| Title | Title | Name of the task or piece of content |
| Type | Select | Social Post, Blog Post, Email, Webinar/Event, Patient Education, Admin Task, Content Idea |
| Status | Select | Idea, In Draft, Ready to Publish, Published/Done, Cancelled |
| Assigned To | Person | Dr. Martin or Hazel |
| Due Date | Date | Deadline or publish date |
| Publish Date | Date | Actual live date (may differ from due date) |
| Platform | Multi-select | Instagram, Facebook, Email List, Website Blog, YouTube, In-Person, Zoom |
| Topic / Category | Select | Functional Medicine, DPC Education, Faith + Health, Nutrition, Movement, Sleep, Stress, Practice Updates, Seasonal |
| Notes | Text | Brief context, links to drafts, etc. |
| Canva Link | URL | Link to design asset if applicable |
| Content Draft | Text | Short copy draft or outline (not long-form) |
| Priority | Select | High, Normal, Low |

---

### Recommended Views

**View 1: Calendar - By Publish Date**
- Shows all content and tasks laid out by when they publish or are due
- Default view for day-to-day use

**View 2: Board - By Status**
Columns: Idea | In Draft | Ready to Publish | Published/Done
- Good for weekly content review - drag cards across as work progresses

**View 3: Table - All Items**
- Full spreadsheet view for batch editing and planning

**View 4: Social Media Only**
- Filtered to Type = "Social Post"
- Sorted by Publish Date
- Useful for Hazel's daily workflow

**View 5: This Month**
- Filtered to Publish Date = This Month
- Clean view for Dr. Martin to see what's coming up

---

### Suggested Recurring Content Cadence

*These are starting points - Dr. Martin adjusts based on capacity.*

| Frequency | Type | Example |
|-----------|------|---------|
| 3x/week | Social Post | Monday motivation, Wednesday wellness tip, Friday faith + health |
| 2x/month | Blog Post | 600-900 word educational piece |
| 2x/month | Email | Member newsletter or educational email |
| 1x/month | Webinar/Event | Patient education session (virtual or in-office) |
| As needed | Admin Task | Insurance forms, staff tasks, deadlines |

---

### Sample Database Entries

| Title | Type | Status | Platform | Due Date | Assigned |
|-------|------|--------|----------|----------|---------|
| "Why sleep is the #1 functional medicine tool" | Blog Post | In Draft | Website Blog | May 15 | Dr. Martin |
| "What is Direct Primary Care?" explainer reel | Social Post | Idea | Instagram, Facebook | May 10 | Hazel |
| May Member Newsletter | Email | In Draft | Email List | May 28 | Dr. Martin |
| Functional Medicine 101 Webinar | Webinar/Event | Ready to Publish | Zoom | June 3 | Dr. Martin |
| Summer wellness series - content plan | Content Idea | Idea | - | - | Hazel |

---

## Part 3: Plain-English Guide for Dr. Martin

### The 90-Day Wellness Journal

**What it is:** A Notion template your patients can copy into their own account and use as a private wellness tracker. It helps them pay attention to sleep, energy, stress, movement, food, and spirit over 90 days.

**What it is NOT:** A medical record. Not connected to your EHR. Not something you can see unless a patient shares it with you. No diagnoses, no clinical data.

**How to use it:**

1. When you onboard a new member, share the template link
2. Tell them: "Copy this to your own Notion, use it daily or weekly, bring your observations to your appointments"
3. The "Question for Dr. Martin" field in the weekly reflection is gold - patients accumulate non-urgent things to discuss instead of booking separate appointments for every thought
4. When a patient mentions a pattern ("I've been exhausted every Monday"), ask them to check their journal - they'll often have the data to explain it

**What Hazel does with it:** Nothing, unless you ask her to update the "Resources from Dr. Martin" section with new links or handouts.

---

### The Operations Calendar

**What it is:** Your content and task command center. Everything that has a deadline or a publish date lives here.

**How to use it (Dr. Martin):**

- Check the "This Month" view weekly for an overview of what's coming
- Open the Board view on Monday for your weekly content review - move cards from "In Draft" to "Ready to Publish" when you approve
- Add ideas to the "Idea" column whenever they come to you - even partial thoughts
- The "Question for Dr. Martin" on patient journals might inspire blog topics - jot those here immediately

**How to use it (Hazel):**

- Work from the "Social Media Only" view daily
- When a post is live, change Status to "Published/Done" and add the Publish Date
- If she needs Dr. Martin to review something, change Status to "Ready to Publish" and tag Dr. Martin in a Notion comment

**The 5-minute weekly ritual (highly recommended):**

Every Monday, Dr. Martin spends 5 minutes in the Board view:
1. Move anything that's done to "Published/Done"
2. Check what needs to be drafted this week
3. Add any new ideas that came up over the weekend
4. Tell Hazel what's high priority

---

### HIPAA Reminder (built into both tools)

Neither the journal template nor the operations calendar should ever contain:
- Patient names, dates of birth, contact information
- Diagnoses, symptoms, medications
- Anything from Sigma MD

If a patient shares their journal with Dr. Martin, Dr. Martin may read it but should not paste any clinical observations from it into a non-HIPAA system (including responding via Notion comments with clinical feedback). All clinical follow-up stays in Sigma MD.

---

*Output file: `/Users/axyl/airinn-ops/clients/goodsteward/output/notion-journal-calendar-spec.md`*
*Ready to implement in Notion workspace (ID: 4c829d71-423b-82cc-97f5-01c308ebed98)*
