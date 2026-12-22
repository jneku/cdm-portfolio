# Module 1, Day 4 Lab: Clinical Trial Software Systems
**Date:** 12/18/2026
**Hours Logged:** 2.5 hrs

---

## Part 1: Guided Practical Lab

### 1. "Which System Holds It?" Platform Matching Drill
*Read each real-world scenario and identify which clinical system (**EDC**, **RTSM/IRT**, **eCOA/ePRO**, **CTMS**, or **eTMF**) is the primary system involved, plus a 1-sentence explanation.*

* **Scenario 1:** A patient in a migraine trial uses a smartphone app every evening at home to rate their headache pain on a scale of 1 to 10.
  * **System:** eCOA / ePRO
  * **Why:** Patient diary data flows into the CDM's database 

* **Scenario 2:** An FDA inspector arrives for an audit and asks to see the signed Data Management Plan (DMP) and User Acceptance Testing (UAT) approval certificates.
  * **System:** eTMF
  * **Why:** The CDM files signed Data Management Plans (DMPs), UAT sign-offs, and Database Lock certificates here

* **Scenario 3:** A brand-new patient qualifies for the trial, and the clinic needs the computer to randomly assign them to either `Group A (Active Drug)` or `Group B (Placebo)` and assign bottle `#4082`.
  * **System:** RTSM/IRT
  * **Why:**   The CDM cross-checks RTSM drug-dispensing logs against EDC dosing forms to ensure patients got the right pills.

* **Scenario 4:** A Clinical Data Manager logs in to review 12 open queries on a patient's Week 2 Vital Signs and Blood Chemistry forms.
  * **System:** EDC
  * **Why:**  The CDM designs forms, builds edit checks, raises/closes queries, and locks the database here

* **Scenario 5:** A Clinical Trial Manager checks a dashboard to see how many total patients have been screened across 40 hospitals and when the next CRA site visit is scheduled.
  * **System:** CTMS
  * **Why:** Clinical Operations and CRAs, though CDMs check it to see which sites are actively enrolling patients.

---

### 2. Cross-System Reconciliation Scenario (EDC vs. RTSM)
*During a routine data check, a CDM compares the **RTSM (Drug Supply)** report against the **EDC (eCRF Dosing Page)** and finds two discrepancies:*
* **Discrepancy 1:** RTSM shows Patient `301-014` was assigned to `Placebo` at randomization, but the EDC Dosing page says the nurse gave them `Active Drug 50 mg`.
* **Discrepancy 2:** RTSM shows Bottle `#1109` was dispensed to Patient `301-019` on `Oct 12`, but the EDC Visit 2 form shows no record of the patient attending a visit on `Oct 12`.

* **Task:** Explain in 1–2 sentences why each discrepancy is dangerous for the clinical trial and what action the CDM should take.
  * **Discrepancy 1 Risk & Action:** It could result in Adverse result. Patient health could be put in joepady. CDM action: raise a data query to the clinical site (and notify the CRA/Drug Safety if unblinding or mis-dosing occurred) to confirm whether it was a data entry typo or a true protocol deviation.
  * **Discrepancy 2 Risk & Action:** Documentation could result in Disapproval. we need resolve 'oct 12' patient '301-019' medication dispence '#1109'. CDM raise a query.

---

### 3. Vendor Recognition Table
*Fill in two real-world software vendors/platforms for each system category:*

| System Category | Vendor / Platform 1 | Vendor / Platform 2 |
| :--- | :--- | :--- |
| **EDC (Electronic Data Capture)** | Veeva Vault EDC | Medidata Rave|
| **RTSM / IRT** | Medidata Rave RTSM | Veeva RTSM |
| **eTMF (Electronic Trial Master File)** | Veeva Vault eTMF | Wingspan |

---

## Part 2: Quick Check Questions

1. **What is the main difference between an EDC system and an eTMF system?**
   * *Answer:* eTMF is for Audit Readiness; the CDM files signed Data Management Plans (DMPs), UAT sign-offs, and Database Lock certificates while the EDC is used by the CDM to designs forms, builds edit checks, raises/closes queries, and locks the database.

2. **Why is it important for a CDM to reconcile RTSM (drug supply) data with EDC (clinical visit) data before Database Lock?**
   * *Answer:* To track and verify the medication and dosage

3. **If a patient reports side effects at home on an eCOA tablet, how does that data reach the Clinical Data Manager?**
   * *Answer:* I1. it is sent from the eCOA vendor to the CDM's database as an external data transfer (such as an automated API feed or scheduled CSV/SAS file upload) governed by a Data Transfer Agreement (DTA).
t is sent from the eCOA vendor to the CDM's database as an external data transfer (such as an automated API feed or scheduled CSV/SAS file upload) governed by a Data Transfer Agreement (DTA).

