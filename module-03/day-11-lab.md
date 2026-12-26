# Module 3, Day 11: Reading a Clinical Protocol & Schedule of Assessments (SoA)

**Date:** 2026-12-26  
**Program:** 14-Week Clinical Data Management Training  
**Module:** Module 3 — EDC Build & CRF Design  
**Hours Logged:** 2.5 hrs (Cumulative: 27.5 / 175 hrs)

---

## 1. Study Scenario & Protocol Excerpt (Protocol AURORA-201)

**Study Title:** A Phase II, Randomized, Double-Blind, Placebo-Controlled Study of Drug AUR-101 in Adults with Moderate Hypertension  
**Primary Endpoint:** Change from Baseline in seated Systolic Blood Pressure (SBP) at Week 8.  
**Key Secondary Endpoint:** Incidence of QT prolongation (>480 ms) on 12-lead ECG through Week 8.

### Protocol Body Text Excerpt
* **Section 4.1 (Eligibility):** Subjects must be aged 18–75 years. Females of childbearing potential (WOCBP) must have a negative serum pregnancy test at Screening and a negative urine pregnancy test prior to dosing on Day 1 and Week 4.
* **Section 6.2 (Vital Signs):** Seated blood pressure (SBP/DBP) and heart rate must be measured after 5 minutes of rest at every scheduled visit.
* **Section 6.4 (ECG):** A 12-lead ECG will be performed at Screening, Day 1 (pre-dose), Week 4, and Week 8/ET.

### Draft Schedule of Assessments (SoA) Table

| Assessment / Procedure | Screening (Day -14 to -1) | Day 1 (Baseline) | Week 2 (Day 15 ± 3d) | Week 4 (Day 29 ± 3d) | Week 8 / ET (Day 57 ± 5d) | Follow-Up (Day 71 ± 3d) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Informed Consent | X | | | | | |
| Inclusion / Exclusion | X | X^a | | | | |
| Demographics & Med History | X | | | | | |
| Physical Exam | X | | | X | X | |
| Vital Signs (SBP/DBP, HR) | X | X^b | X | X | | X |
| 12-Lead ECG | X | X^b | | | X | |
| Serum Pregnancy Test | X^c | | | | | |
| Urine Pregnancy Test | | X^c | | | | |
| Study Drug Dispensing | | X | | X | | |
| Adverse Events & ConMeds | X^d | X | X | X | X | X |

**SoA Footnotes:**
* **^a** Confirm eligibility criteria prior to randomization.
* **^b** Must be collected within 30 minutes prior to first dose of study drug.
* **^c** Only required for women of childbearing potential (WOCBP).
* **^d** Serious Adverse Events (SAEs) only from Informed Consent until first dose; all AEs from Day 1 onward.

---

## 2. CDM Protocol & SoA Discrepancy Log

As the Lead CDM reviewing Draft 1 of Protocol AURORA-201 before EDC build, I identified the following discrepancies and ambiguities between the protocol text, endpoints, and SoA table:

1. **Missing Primary Endpoint Assessment at Week 8:**
   * **Issue:** The Primary Endpoint is change from Baseline in seated SBP at Week 8, and Section 6.2 requires Vital Signs at *every* scheduled visit, but the `X` is missing under **Week 8 / ET** for Vital Signs.
   * **CDM Fix:** Add `X` for Vital Signs at Week 8 / ET.

2. **Missing Week 4 12-Lead ECG:**
   * **Issue:** Section 6.4 states a 12-lead ECG is performed at Week 4 (supporting the key secondary endpoint), but the SoA table omits the `X` at Week 4.
   * **CDM Fix:** Confirm with the Medical Monitor whether Week 4 ECG is required and add `X` to the SoA if confirmed.

3. **Missing Week 4 Urine Pregnancy Test:**
   * **Issue:** Section 4.1 requires a negative urine pregnancy test prior to dosing at Day 1 and Week 4, but the SoA only marks Day 1 (`X^c`).
   * **CDM Fix:** Add `X^c` to Urine Pregnancy Test at Week 4 so EDC generates the form for WOCBP subjects.

4. **Undefined "Baseline" Anchor & Window Calculation:**
   * **Issue:** The SoA headers list `Day 15 ± 3d` and `Day 29 ± 3d`, but do not explicitly state whether the target day is calculated from the **Date of Randomization** or **Date of First Dose** (if they occur on different days).
   * **CDM Fix:** Clarify in the SoA header footnote that Day 1 = Date of First Dose (or Randomization) so EDC visit window calculations are exact.

5. **Early Termination (ET) vs. Week 8 Bundling:**
   * **Issue:** `Week 8 / ET` is combined into a single column (`Day 57 ± 5d`). An ET visit can happen at *any* time (e.g., Day 12), so applying a `Day 57 ± 5d` window to ET will trigger false out-of-window protocol deviations.
   * **CDM Fix:** Split `Week 8` (scheduled visit with `Day 57 ± 5d` window) and `Early Termination (ET)` (dynamic/unscheduled trigger with no fixed day window) into separate EDC visit definitions.

---

## 3. Preliminary EDC Visit & Form Trigger Matrix

Based on the corrected SoA, here is how visits and conditional triggers map into the EDC build:

| Visit Folder | Visit Type | Target Day & Window | Conditional / Branching Logic Rules |
| :--- | :--- | :--- | :--- |
| **Screening** | Scheduled | Day -14 to -1 | Serum Pregnancy form triggers only if `Sex = Female` and `Childbearing Potential = Yes`. |
| **Day 1 (Baseline)** | Scheduled | Day 1 (Anchor Date) | Urine Pregnancy triggers for WOCBP; Vital Signs & ECG must have timestamps $\le 30$ min before First Dose timestamp. |
| **Week 2** | Scheduled | Day 15 (± 3 days) | Standard forms only (Vital Signs, AE/ConMeds). |
| **Week 4** | Scheduled | Day 29 (± 3 days) | Urine Pregnancy triggers for WOCBP; ECG added per Section 6.4 alignment. |
| **Week 8** | Scheduled | Day 57 (± 5 days) | Vital Signs added to capture Primary Endpoint. |
| **Early Termination** | Dynamic / Event | Triggered if `Discontinued Early = Yes` | No fixed visit window; collects Physical Exam, Vital Signs, ECG, and AE/ConMeds. |
| **Follow-Up** | Scheduled | Day 71 (± 3 days) or +14d post-last dose | Collects Vital Signs and AE/ConMeds safety follow-up. |
| **Unscheduled** | Dynamic / Repeatable | Any date post-Consent | Allows ad-hoc safety labs, vitals, or ECGs outside planned visits. |

---

## 4. Key Takeaways (Module 3, Day 11)
* **Never build directly from an unreviewed SoA:** Always cross-check the SoA grid against the Synopsis, Endpoints, and Body Text to catch missing `X`s before programming begins.
* **Footnotes are database logic:** Every superscript in an SoA translates to a dynamic form trigger, field-level edit check, or protocol deviation rule.
* **Separate fixed visits from event-driven visits:** Bundling `Week 8 / ET` in a Word table is common in protocols, but in EDC they must be modeled separately so window math does not break.
