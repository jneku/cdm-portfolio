# Module 2, Day 9 Lab: Protocol Deviations, Fraud Detection & Inspection Readiness
**Date:** 12/24/2026
**Hours Logged:** 2.5 hrs

---

## Part 1: Guided Practical Lab

### 1. Protocol Deviation Classification Drill
*Classify each event below as a **MINOR Deviation** or **MAJOR Deviation**, and explain why in 1 sentence.*

* **Event 1:** The Protocol requires Visit 3 to occur on `Day 28 ± 3 days` (Days 25–31). Due to a snowstorm, Subject `102-014` comes in on `Day 32` and completes all procedures safely.
  * **Classification:** Minor Deviation
  * **Why:** Because the event did not impact patient safety or data validity

* **Event 2:** The Protocol strictly excludes patients taking blood thinners (`Warfarin`). During data review, the CDM discovers Subject `105-003` has been taking Warfarin daily since before enrollment.
  * **Classification:** Major Deviation; 
  * **Why:** Because it impact the patient safty dirrectly

* **Event 3:** A patient randomized to `Active Drug 100 mg` was accidentally dispensed a `Placebo` bottle at Visit 2 and took it for 4 weeks.
  * **Classification:** Major Deviation
  * **Why:**  It affects and impact the patient safety

* **Event 4:** A routine height measurement was missed at Visit 4 because the clinic's wall scale was broken that morning, though all blood tests and safety checks were completed.
  * **Classification:** Minor Deviation
  * **Why:** Because the event did not impact patient safety or data validity

---

### 2. Data Anomaly & Misconduct Detective Exercise
*You are running a centralized data review across 25 clinical sites and notice the following patterns at **Site 409**:*
* *Pattern A:* Across 18 enrolled patients over 4 visits (72 total visits), 68 visits show a blood pressure of `118/78 mmHg` and a resting pulse of `70 bpm`.
* *Pattern B:* Five patients have outpatient clinic vital signs recorded on `Sunday, December 25` and `Sunday, January 1`.
* *Pattern C:* Site 409 has reported **0 Adverse Events** across all 18 patients, whereas the average across the other 24 sites is 3.4 Adverse Events per patient.

* **Questions:**
  1. **Which red flag does Pattern A represent, and why is it suspicious?**
     * *Answer:* Digit Preference / Repeating Numbers ("Copy-Paste Vitals") because real human blood pressure and pulse naturally vary across patients and visits
  2. **Why is Pattern B an immediate data integrity concern?**
     * *Answer:* Weekend / Holiday Anomalies: Because outpatient clinics are typically closed on Sundays and major holidays like Christmas and New Year's Day
  3. **How should the CDM escalate these findings professionally without using the word "fraud" in a site query?**
     * *Answer:* CDM flags unusual data patterns / anomalies objectively and escalates them to the Clinical Operations Lead, CRA, and Quality Assurance (QA) team for an on-site audit.

---

### 3. FDA Inspection Readiness Checklist
*An FDA inspector arrives to audit your Phase III study database. Name **three essential documents or system records** the CDM must be able to produce immediately to prove data integrity.*
1. **Artifact 1:** Signed Data Management Plan (DMP) 
2. **Artifact 2:** Complete, Unbroken Audit Trail
3. **Artifact 3:** Database Lock (DBL) Checklist & Approval Certificate

---

## Part 2: Quick Check Questions

1. **What is the core difference between a Minor Protocol Deviation and a Major Protocol Deviation?**
   * *Answer:* Minor protocol deviations is a small departure from the Protocol that does not affect patient safety, patient rights, or the scientific validity of the data while 
		later is a serious departure that impacts patient safety, rights, or the integrity/reliability of the trial's efficacy data.

2. **Why do human beings usually get caught when they try to fabricate clinical trial vital signs?**
   * *Answer:* Because human beings are terrible at inventing realistic random numbers.

3. **What does "Inspection Readiness" mean for a Clinical Data Manager?**
   * *Answer:* A complete track of records, signed, dated and tracked cleaning for any question/s at all time
