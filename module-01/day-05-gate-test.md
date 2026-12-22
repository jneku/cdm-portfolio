# Module 1 Readiness Gate Test: Clinical Trial Basics
**Date:** 12/22/2026
**Hours Logged:** 2.5 hrs
**Passing Score:** 80%+ (16/20 points)

---

## Part 1: Multiple Choice Questions (1 Point Each)
*Type the letter (A, B, C, or D) next to `**Answer:**` for each question.*

1. **Which clinical trial phase typically enrolls 20–100 healthy volunteers to test safety and find the maximum tolerated dose?**
   * A) Phase I
   * B) Phase II
   * C) Phase III
   * D) Phase IV
   * **Answer:** A 

2. **What is the primary goal of a Phase III clinical trial?**
   * A) First-in-human safety testing
   * B) Post-market surveillance after FDA approval
   * C) Confirming efficacy and safety in hundreds/thousands of patients compared to standard treatment
   * D) Testing drug absorption in animals
   * **Answer:** C

3. **Which organization owns the investigational drug, funds the study, and submits the final data to the FDA?**
   * A) The Clinical Site
   * B) The Sponsor
   * C) The CRO
   * D) The Institutional Review Board
   * **Answer:** B

4. **Which document is considered the scientific rulebook defining patient eligibility, visit schedules, and study procedures?**
   * A) Data Management Plan (DMP)
   * B) Informed Consent Form (ICF)
   * C) Clinical Protocol
   * D) Statistical Analysis Plan (SAP)
   * **Answer:** C

5. **What is the "Golden Rule" regarding the Informed Consent Form (ICF)?**
   * A) It can be signed after the first blood draw as long as it is the same week
   * B) Zero study procedures or data collection can occur before the patient signs and dates the ICF
   * C) Only the Clinical Data Manager needs to sign it
   * D) It is only required for Phase IV studies
   * **Answer:** B

6. **Which document serves as the CDM's operational manual detailing how queries, external data reconciliation, and database lock will be managed?**
   * A) Clinical Protocol
   * B) Case Report Form (eCRF)
   * C) Data Management Plan (DMP)
   * D) Investigator's Brochure
   * **Answer:** C

7. **A hospital's original electronic medical record (EHR) or handwritten doctor's note is legally considered:**
   * A) eCRF Data
   * B) Source Data
   * C) SDTM Tabulation Data
   * D) Locked Data
   * **Answer:** B

8. **Which role visits hospitals (or checks remotely) to verify that eCRF entries match original hospital records (SDV)?**
   * A) Clinical Database Programmer
   * B) Medical Coder
   * C) Clinical Research Associate (CRA)
   * D) Biostatistician
   * **Answer:** C

9. **Who at the clinical site applies the final legal electronic signature confirming a patient's completed eCRF is accurate?**
   * A) Clinical Research Coordinator (CRC)
   * B) Principal Investigator (PI)
   * C) Clinical Data Manager (CDM)
   * D) Drug Safety Specialist
   * **Answer:** B

10. **Which team works with the CDM to ensure hospitalizations and life-threatening events match 100% between the safety and clinical databases?**
    * A) Biostatisticians
    * B) Pharmacovigilance / Drug Safety
    * C) Clinical Trial Supply
    * D) Regulatory Publishing
    * **Answer:** B

11. **Which software system is the CDM's primary workspace for designing forms, running edit checks, and locking clinical data?**
    * A) eTMF
    * B) CTMS
    * C) EDC
    * D) RTSM
    * **Answer:** C

12. **Which system randomly assigns patients to Active Drug vs. Placebo and tracks pill bottle inventory?**
    * A) eCOA / ePRO
    * B) RTSM / IRT
    * C) eTMF
    * D) CTMS
    * **Answer:** B

13. **Where must signed DMPs, UAT approval certificates, and Database Lock checklists be filed for FDA inspection readiness?**
    * A) eTMF
    * B) RTSM
    * C) eCOA
    * D) EDC Dosing Form
    * **Answer:** A

14. **How does patient symptom diary data from an eCOA mobile app reach the Clinical Data Manager?**
    * A) The site CRC manually re-types every diary entry into the EDC
    * B) Via an external data transfer (API or scheduled file transfer) from the eCOA vendor
    * C) Through the hospital's billing system
    * D) The FDA sends it to the Sponsor
    * **Answer:** B

15. **What happens immediately after the CDM executes a hard Database Lock (DBL)?**
    * A) Sites can continue editing data for 30 more days
    * B) Edit permissions are frozen so Biostatisticians can run final statistical analyses on a static dataset
    * C) Patient enrollment begins
    * D) Edit checks are deleted
    * **Answer:** B

---

## Part 2: Practical Scenarios (5 Points Total)

### Scenario A: End-to-End Bottleneck Resolution (3 Points)
*You are the CDM on a Phase III oncology trial. Three issues arise two weeks before Database Lock:*
1. *Site 105 has 22 open queries unanswered for 4 weeks, and the CRC is unresponsive.*
2. *A central blood lab CSV file shows a hemoglobin value for Patient `105-008`, but the EDC says the visit was missed.*
3. *The Drug Safety team reports a hospitalization date of `Nov 12`, while the eCRF Adverse Event page says `Nov 15`.*

* **Task:** For each of the 3 issues, state **which role or vendor** you contact first and **what specific action** you take (1 sentence each).
  1. **Issue 1:**Get with CRA to understand what is going on at site. Understand when next visit to resolve issues 
  2. **Issue 2:** Since lab result in an external result check EDC to understand if its misunderstanding. Query the Site CRC (to confirm if the patient actually came in for the blood draw or if the central lab mislabeled the sample ID) and/or check with the Central Lab Vendor.
  3. **Issue 3:** Get with site, CRA and CSM to undertand by raising a query. But before all this, contact the Drug Safety / Pharmacovigilance Specialist first to check the official SAE report date alongside raising a query to the site.

### Scenario B: Writing a Site Data Query (2 Points)
*During data review, you notice that Patient `204-011` has a systolic blood pressure recorded as `18` mmHg (while diastolic is `82` mmHg) on Visit 3.*
* **Task:** Write a clear, polite **1–2 sentence Data Query** to the clinical site to resolve this impossible value.
  * **Site Query:** I have a patient '204-011' that has a recorded blood pressure systolic of '18' mmHg and diasstolic it was recorded as '82' mmHg. Cuold you look into it and clear discreptancy? Thanks for your help

