# Module 2, Day 6 Lab: ICH E6(R3) GCP & ALCOA+ Data Integrity
**Date:** 12/22/2026
**Hours Logged:** 2.5 hrs

---

## Part 1: Guided Practical Lab

### 1. ALCOA+ Violation Detective Drill
*Read each real-world scenario below. Identify **which specific ALCOA+ principle** was broken (**Attributable, Legible, Contemporaneous, Original, Accurate, Complete, Consistent, Enduring, or Available**) and explain why in 1 sentence.*

* **Scenario 1:** During a busy clinic day, two nurses share one EDC login (`nurse_station_1`) to save time entering patient vital signs.
  * **Broken Principle:** Attributable
  * **Why:** Every EDC entry is tied to a unique username and timestamp

* **Scenario 2:** A CRC writes a patient's blood pressure on a sticky note during the exam, types it into the eCRF three days later, and throws the sticky note in the trash.
  * **Broken Principle(s):** Contemporaneous
  * **Why:** Data is recorded at the exact time the event or measurement happens.

* **Scenario 3:** An FDA inspector asks to see the lab results for Subject `102-009`, but the site says the records are locked in a former coordinator's personal laptop and no one has the password.
  * **Broken Principle:** Available
  * **Why:** Data is accessible and retrievable immediately when auditors or monitors ask for it

* **Scenario 4:** A patient's Adverse Event form says their severe rash started on `August 14`, but their Concomitant Medication form says they started taking rash cream for it on `August 10`.
  * **Broken Principle:** Consistent
  * **Why:** Data follows a logical sequence and matches across all forms and systems


* **Scenario 5:** A site coordinator notices they accidentally typed `185 lbs` instead of `158 lbs` in a paper chart, so they use White-Out correction fluid to cover the mistake cleanly.
  * **Broken Principle(s):** legible
  * **Why:** Data is clear, readable, and permanent throughout the retention period.

---

### 2. Audit-Compliant Data Correction Drill
*A nurse accidentally wrote that a patient took `200 mg` of study drug instead of `20 mg` on `12/20/2026`.*
* **Task:** Explain the exact, compliant procedure to correct this error in **both** environments:
  * **How to fix it in a Paper Hospital Chart:** Draw a single thin line through the mistake, write the correct value next to it, and add your initials, date, and reason for the change.
  * **How to fix it in an Electronic EDC System:** When a field is updated, the EDC's Audit Trail automatically logs the old value, the new value, the user's name, the date/time, and forces the user to select a Reason for Change.


---

### 3. ICH E6(R3) Real-World Application
*Under ICH E6(R3), data governance applies across all media—including wearable devices and home eCOA apps—not just hospital computers.*
* **Scenario:** A cardiac trial uses a smart-watch worn by patients at home to measure resting heart rate, and the data transfers automatically to the Sponsor's database every night.
* **Task:** Name **two ALCOA+ checks** the Clinical Data Manager should verify for this smart-watch data before trusting it for FDA submission.
  1. **Check 1:** Complete/Consistent: checking that nightly transfers arrived without missing timestamps or impossible heart rates like 0 or 500 bpm
  2. **Check 2:** Attributable: verifying the watch ID is linked to the exact enrolled patien

---

## Part 2: Quick Check Questions

1. **What are the two main goals of ICH Good Clinical Practice (GCP)?**
   * *Answer:* Protect the rights, safety, and well-being of trial participants, and ensure that clinical trial data and results are credible and reliable.

2. **Why is using correction fluid (White-Out) or deleting old database entries strictly forbidden in clinical trials?**
   * *Answer:* So that mistake is legible

3. **In your own words, what is the difference between "Contemporaneous" and "Consistent" in ALCOA+?**
   * *Answer:* Difference between both is contemporaneous entail entering records at the exact time of measurement while later is a logical sequential of records in all forms
