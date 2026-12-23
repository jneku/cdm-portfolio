# Module 2, Day 8 Lab: Patient Data Privacy (HIPAA, GDPR & De-identification)
**Date:** 12/24/2026
**Hours Logged:** 2.5 hrs

---

## Part 1: Guided Practical Lab

### 1. PII / PHI Leak Hunter Drill
*You are reviewing raw EDC text entries and external lab spreadsheets before Database Lock. Inspect each record below, identify whether it is **CLEAN** or a **PRIVACY VIOLATION**, and rewrite any violating text so it is 100% compliant.*

* **Record 1:** `Subject 108-022 | Age: 61 | Sex: Female | Adverse Event: Mild nausea after morning dose.`
  * **Status:** Clean
  * **Compliant Rewrite (if needed):** 

* **Record 2:** `Subject 108-025 | Comment: Patient Robert Miller called from 555-019-8372 to report a headache.`
  * **Status:** Privacy Violation
  * **Compliant Rewrite (if needed):** `Subject 108-025 | Comment: Headach`

* **Record 3:** `Subject 204-003 | Lab File Header: MRN #9948210 | Glucose: 104 mg/dL | Visit 2.`
  * **Status:** Privacy Violation
  * **Compliant Rewrite (if needed):** `Subject 204-003 | Glucose: 104 mg/dL | Visit 2.` 

* **Record 4:** `Subject 301-011 | Comment: Subject admitted to St. Jude Medical Center (Room 412B) with chest pain.`
  * **Status:** Privacy Violation
  * **Compliant Rewrite (if needed):** Subject 301-011 | Comment: Subject admitted to hospital with chest pain. 

---

### 2. HIPAA vs. GDPR Comparison & Scenario
* **Scenario:** A global Phase III oncology trial is enrolling patients in both **Dallas, Texas (US)** and **Berlin, Germany (EU)**. A database designer asks if they can add an optional field on the eCRF asking for the patient's **Full Home Street Address and Personal Email** *"just in case we need to mail them a thank-you card."*
* **Task:** Answer in 2–3 sentences why this violates **both HIPAA and GDPR** (mentioning **Data Minimization** and **PHI/Personal Data**).
  * **CDM Response:** Violation of HIPPA and GDPR because it violate both Personal Data & Special Category Health Data — any info that directly or indirectly identifies a living person and health data linked to 18 specific personal identifiers. Also  He explained the PHI/Personal Data violation well—have him add one short phrase explicitly connecting "mailing a thank-you card" to GDPR Data Minimization (e.g., "...and violates GDPR Data Minimization because home address and email are not required by the Protocol to answer the scientific research question.").

---

### 3. Incident Response: Handling a Privacy Breach in the EDC
*A site coordinator accidentally types `"Patient Sarah Jenkins (DOB 04/12/1968)"` into the Medical History free-text box in Medidata Rave.*
* **Task:** List the **3 steps** the Clinical Data Manager must take to fix the visible record, address the audit trail, and document the issue.
  1. **Step 1 (Site Action):** Raise an urgent Query instructing the site to remove the patient's name from the visible field immediately.
  2. **Step 2 (Audit Trail / Tech Action):** administrator performs a documented privacy redaction so PII isn't permanently stored in the audit log
  3. **Step 3 (Compliance Documentation):** Log a Privacy / Protocol Deviation if patient data was exported outside the EDC

---

## Part 2: Quick Check Questions

1. **What is the difference between a patient's Hospital Medical Record Number (MRN) and their Clinical Trial Subject ID?**
   * *Answer:* MRN contains personal information which results in violation while later contain a distint identifier like number

2. **Under GDPR, what does the principle of "Data Minimization" mean for a Clinical Data Manager designing an eCRF?**
   * *Answer:* Collect only the minimum data required by the Protocol

3. **Why are free-text "Comment" boxes on eCRFs the highest-risk fields for HIPAA/GDPR violations?**
   * *Answer:* Because it may contain violation such as patient name, hospital name, doctors name etc.

