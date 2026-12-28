# Module 3, Day 12: Case Report Form (CRF) Design & CDASH Standards

**Date:** 2026-12-28  
**Program:** 14-Week Clinical Data Management Training  
**Module:** Module 3 — EDC Build & CRF Design  
**Hours Logged:** 2.5 hrs (Cumulative: 30.0 / 175 hrs)

---

## 1. CDASH eCRF Specification: Vital Signs (`VS` Domain)
*Mapped from Protocol AURORA-201, Section 6.2 (Seated BP & HR after 5 minutes rest)*

| Field # | Question Prompt (eCRF Label) | CDASH Variable | Data Type / Control | Units / Codelist | Required / Conditional Logic |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Were Vital Signs performed at this visit? | `VSPERF` | Radio Button | `Yes`, `No` | **Required** at all scheduled visits. |
| 2 | Reason Not Performed | `VSREASND` | Dropdown | `Subject Refused`, `Equipment Failure`, `Missed Assessment`, `Other` | **Conditional:** Show & require if `VSPERF = No`. |
| 3 | Date of Vital Signs Assessment | `VSDAT` | Date | `DD-MMM-YYYY` | **Conditional:** Show & require if `VSPERF = Yes`. |
| 4 | Time of Vital Signs Assessment | `VSTIM` | Time (24-hr) | `HH:MM` | **Conditional:** Required at Day 1 (verify $\le 30$ min pre-dose). |
| 5 | Did subject rest seated for $\ge 5$ minutes? | `VSPOS` / Custom | Radio Button | `Yes`, `No` | **Conditional:** Show & require if `VSPERF = Yes`. |
| 6 | Systolic Blood Pressure | `SYSBP` | Integer (3 digits) | `mmHg` | **Conditional:** Show & require if `VSPERF = Yes`. |
| 7 | Diastolic Blood Pressure | `DIABP` | Integer (3 digits) | `mmHg` | **Conditional:** Show & require if `VSPERF = Yes`. |
| 8 | Heart Rate | `PULSE` | Integer (3 digits) | `beats/min` | **Conditional:** Show & require if `VSPERF = Yes`. |

---

## 2. CDASH eCRF Specification: Adverse Events (`AE` Domain)
*Mapped from Protocol AURORA-201, Footnote ^d (Continuous Log Form)*

| Field # | Question Prompt (eCRF Label) | CDASH Variable | Data Type / Control | Units / Codelist | Required / Conditional Logic |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Adverse Event Term (Diagnosis or Symptom) | `AETERM` | Free Text (200 chars) | Verbatim text (coded via MedDRA) | **Required** for every logged AE record. |
| 2 | Start Date | `AESTDAT` | Date | `DD-MMM-YYYY` | **Required** (partial date allowed if unknown day). |
| 3 | Is the Adverse Event ongoing? | `AEONGO` | Radio Button | `Yes`, `No` | **Required**. |
| 4 | Stop Date | `AEENDAT` | Date | `DD-MMM-YYYY` | **Conditional:** Show & require if `AEONGO = No`. |
| 5 | Severity | `AESEV` | Radio Button | `Mild`, `Moderate`, `Severe` | **Required**. |
| 6 | Is this a Serious Adverse Event (SAE)? | `AESER` | Radio Button | `Yes`, `No` | **Required** (triggers SAE form if `Yes`). |
| 7 | Relationship to Study Drug | `AEREL` | Dropdown | `Not Related`, `Unlikely`, `Possible`, `Probable`, `Definite` | **Required**. |
| 8 | Action Taken with Study Drug | `AEACN` | Dropdown | `Dose Not Changed`, `Dose Reduced`, `Drug Interrupted`, `Drug Withdrawn`, `Not Applicable` | **Required**. |

---

## 3. CRF Design Audit: Identifying & Fixing Flawed Questions

Below are 4 poorly designed CRF fields submitted by a junior builder, along with my CDM critique and corrected CDASH design:

1. **Flawed Field:** `Patient Age: [ ___ ]` (Free text on Demographics form)
   * **Why It Fails:** Sites may enter `45`, `45 yrs`, or miscalculate age from Date of Birth, and age changes over a multi-year trial.
   * **CDASH Fix:** Collect `Date of Birth (BRTHDAT)` in `DD-MMM-YYYY` format and derive Age programmatically at Screening/Baseline.

2. **Flawed Field:** `Blood Pressure: [ _______ ]` (Single free-text box)
   * **Why It Fails:** Sites will enter `120/80`, `120 / 80 mmHg`, or `120 over 80`, making numeric range checks and statistical analysis impossible without manual cleanup.
   * **CDASH Fix:** Split into two separate integer fields: `SYSBP` (`mmHg`) and `DIABP` (`mmHg`).

3. **Flawed Field:** `Concomitant Medication Dose: [ ____ ]` (Number field with no unit prompt)
   * **Why It Fails:** Entering `500` without units is ambiguous—is it `500 mg` or `500 mcg`?
   * **CDASH Fix:** Pair `CMDOSE` (Numeric) with `CMDOSU` (Controlled unit dropdown: `mg`, `g`, `mcg`, `mL`, `IU`, `Other`).

4. **Flawed Field:** `Was an ECG done?` -> *No "No" option; site simply leaves ECG fields blank if skipped.*
   * **Why It Fails:** Data management cannot tell whether the site forgot to enter the data (missing data) or the procedure was legitimately not performed.
   * **CDASH Fix:** Add `EGPERF` (`Yes` / `No`) gatekeeper field and `EGREASND` (`Reason Not Performed`) when `EGPERF = No`.

---

## 4. Key Takeaways (Module 3, Day 12)
* **CDASH standardizes data at capture:** Using standard variable names (`VSDAT`, `SYSBP`, `AETERM`) ensures smooth mapping to SDTM datasets later.
* **Control user input:** Use radio buttons, dropdowns, explicit units, and `DD-MMM-YYYY` dates instead of free text whenever possible.
* **Gatekeeper questions (`*PERF`) protect data integrity:** Explicitly distinguishing "Not Done" from "Blank" eliminates unnecessary missing-data queries.
