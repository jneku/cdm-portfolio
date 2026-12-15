# Module 1, Day 2 Lab: Core Trial Documents & The Data Lifecycle
**Date:** 12/15/2026
**Hours Logged:** 2.5 hrs

---

## Part 1: Guided Practical Lab

### 1. Document Detective Drill
*Identify which of the 4 core documents (**Protocol**, **ICF**, **eCRF**, or **DMP**) is directly involved, then explain why in one sentence.*

* **Scenario 1:** A nurse at a clinic records a patient's Week 4 heart rate (`78 bpm`) and weight (`82 kg`) into the web-based study portal.
  * **Document:**eCRF 
  * **Why:** Because in was entered into web based portal

* **Scenario 2:** During a data audit, a CDM notices a patient had a screening blood draw on `May 10`, but did not sign their permission paperwork until `May 12`.
  * **Document:** Infor consent form
  * **Why:** paper work to prove patient is awear of risk

* **Scenario 3:** A junior CDM isn't sure how often external central lab files should be checked against the clinical database or who is responsible for closing queries.
  * **Document:** Data Management Plan (DMP)
  * **Why:** However, operational data management rules—like how often external lab files are reconciled and who closes queries—live in the Data Management Plan

* **Scenario 4:** A doctor wants to know if a patient with mild kidney disease is allowed to join the trial, or if they must be excluded.
  * **Document:** Clinical protocal
  * **Why:** The bible chat od study

---

### 2. Source Data vs. eCRF Audit Scenario
*A CRA compares a patient's hospital chart (Source) against the database (eCRF) and finds two mismatches:*
* **Mismatch A:** Hospital chart says patient took `50 mg` of study drug on June 1; eCRF says `500 mg`.
* **Mismatch B:** Hospital chart says patient reported a `"headache"` on June 3; eCRF has nothing entered on the Adverse Events page.

* **Task:** Write a polite, clear **1–2 sentence Data Query** from the CDM to the hospital site for each mismatch.
  * **Query for Mismatch A:** can you verify mismatch for june 1 of '50mg' form hospital chat and eCRF say '500 mg'. Which above is correct?
  * **Query for Mismatch B:** I have a patient from hospital chat who reported a headache but eCRF has nothing an Adverse event stated nothing. Can you please verity reasons not in Adverse Event page.

---

### 3. The 6-Stage Data Lifecycle Ordering
*Put these jumbled events into chronological order (1 to 6) and name which Lifecycle Stage each belongs to:*
* **Event A:** Biostatisticians generate final efficacy graphs for the FDA submission package.
* **Event B:** CDM builds edit checks and tests the eCRF screens before any patients are screened.
* **Event C:** CDM freezes database edit permissions after confirming zero open queries remain.
* **Event D:** Site CRC transcribes Visit 1 vital signs from the hospital chart into the eCRF.
* **Event E:** CDM compares a CSV spreadsheet from Quest Diagnostics against the eCRF lab page.
* **Event F:** Automated system flags that a patient's stop date for a medication is earlier than their start date.

* **Ordered Sequence (1 -> 6):**
  1. Event ___ — **Stage:** Event B — Stage: Study Startup & Database Build
  2. Event ___ — **Stage:** Event D — Stage: Patient Enrollment & Data Capture
  3. Event ___ — **Stage:** Event F — Stage: Data Cleaning & Query Management
  4. Event ___ — **Stage:** Event E — Stage: External Data Reconciliation & Medical Coding
  5. Event ___ — **Stage:** Event C — Stage: Database Lock (DBL)
  6. Event ___ — **Stage:** Event A — Stage: Statistical Analysis, Submission & Archiving

---

## Part 2: Quick Check Questions

1. **Why is collecting study blood samples *before* the patient signs the Informed Consent Form (ICF) considered a serious regulatory violation?**
   * *Answer:* Because patient hasn't acknoledge risk involve with trial

2. **What is the difference between Source Data and eCRF Data, and which one is considered the legal "original truth"?**
   * *Answer:* Source Data considered as "original truth" is the original medical record where patient information is recorded first while eCRF is the transcription of that source data into the clinical trial's database by the Clinical Research Coordinator.

3. **Why must a Clinical Data Manager lock (freeze) the database before Biostatisticians run the final study results?**
   * *Answer:* So nothing changes.
