# Module 1, Day 3 Lab: Key Trial Roles & Cross-Functional Teams
**Date:** 12/15/2026
**Hours Logged:** 2.5 hrs

---

## Part 1: Guided Practical Lab

### 1. "Who Do I Call?" Cross-Functional Routing Drill
*Read each bottleneck below and name the **exact role** (PI, CRC, CRA, Database Programmer, Medical Coder, Drug Safety Specialist, or Biostatistician) the CDM should contact first, plus a 1-sentence reason why.*

* **Situation 1:** A site typed `"tummy issue"` on the Adverse Events form, and it needs to be standardized into an official dictionary term—or queried for clarification.
  * **Role to Contact:** Medical coder 
  * **Why:** To standardize medical codes

* **Situation 2:** A hospital site has 45 open data queries sitting unanswered for 3 weeks, and the CRC isn't replying to electronic messages.
  * **Role to Contact:** CRA
  * **Why:** To get better explanation and resolution to sites

* **Situation 3:** An automated edit check that is supposed to flag heart rates over `200 bpm` is failing to fire when `250 bpm` is entered during testing.
  * **Role to Contact:** Clinical database programmer
  * **Why:** To comprehend what went wrong

* **Situation 4:** A patient was hospitalized for pneumonia (a Serious Adverse Event). The Safety team has the admission date as `July 4`, while the eCRF says `July 6`.
  * **Role to Contact:** CRC 
  * **Why:** To check with the master data in hospital/site but the Drug Safety / Pharmacovigilance (PV) Specialist is the first person the CDM contacts during SAE Reconciliation to see which date (July 4 vs. July 6) appears on the official SAE report sent to Safety before querying the site

* **Situation 5:** All data for Patient `104-002` is completely clean and all queries are closed. Someone at the hospital needs to apply the final legal electronic signature confirming the patient's chart is accurate.
  * **Role to Contact:** PI
  * **Why:** To append signature

---

### 2. RACI Ownership Matrix
*In project management, **R** = Responsible (does the work), **A** = Accountable (approves/owns it), **C** = Consulted (gives input), **I** = Informed. Fill in the table below using **CDM**, **Database Programmer**, **CRC**, or **Biostatistician** for each deliverable.*

| Deliverable | Who Does the Work (**R**) | Who Gives Input (**C**) |
| :--- | :--- | :--- |
| **Writing the Data Management Plan (DMP)** | CDM | Database programmer / biostatistician |
| **Coding the EDC Screens & Edit Checks** | Database programer | CDM |
| **Entering Patient Visit Data from Charts** | CRC | CDM |
| **Running Final Efficacy Statistical Models** | Biostatistician | CDM |

---

### 3. Real-World Escalation Email
*Scenario: Site 202 has 18 unanswered data queries that are over 30 days old, and Database Lock is in 2 weeks.*
* **Task:** Write a short, professional **3–4 sentence email** from the CDM to the **CRA (Clinical Monitor)** asking for their help getting Site 202 to resolve the overdue queries before lock.
  * **Draft Email:** Hello CRA Jane Doe. It has been over 30 days and site 202 has not responded to 18 unanswered queries. I would appreciate any and all help to resolve, because data lock is schedule for 2 weeks from now.  

---

## Part 2: Quick Check Questions

1. **What is the difference between a CRA (Clinical Research Associate) and a CDM (Clinical Data Manager)?**
   * *Answer:* CRA mostly work with the CRO, they flags missing source data and helps the CDM push slow sites to answer open queries Who CDM is responsible for is resposible for data management, cleaning and gathering from start to submision to FDA 

2. **Why do the Drug Safety (Pharmacovigilance) team and the CDM have to compare their databases before Database Lock?**
   * *Answer:* To make sure everything is consistent and thorough. All SAE reconciliation is completed.

3. **Why should a Biostatistician review the eCRF design *before* the database goes live?**
   * *Answer:* To make sure it is consistent. They review eCRF before go-live to ensure all required endpoints and variables are captured in the exact format needed for the final statistical analysis
