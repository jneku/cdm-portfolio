# Module 4, Day 17 Lab: Edit Check Logic & Data Validation Specifications (DVS)
**Study:** ONCO-301 (Phase III Randomized Oncology Trial)  
**Author:** jneku  
**Date:** 2026-12-30  

---

## Part A: Edit Check Specification Table (DVS)

| Check ID | Target Field(s) | Clinical Rule / Scenario | Check Type (Hard/Soft) | Trigger / Firing Logic | Auto-Query / System Message |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **EC_DM_001** | `DM.BRTHDAT`, `DM.ICFDAT` | Subject must be $\ge 18$ years old at Informed Consent (`ICFDAT`). | Soft Check | `IF DM.BRTHDAT IS NOT NULL AND DM.ICFDAT IS NOT NULL AND ((DM.ICFDAT - DM.BRTHDAT) / 365.25) < 18 THEN FIRE QUERY` | Subject age at Informed Consent (`DM.ICFDAT`) is calculated to be under 18 years based on Date of Birth (`DM.BRTHDAT`). Per protocol inclusion criteria, subjects must be $\ge 18$ years of age at consent. Please verify and update `DM.BRTHDAT` or `DM.ICFDAT`, or confirm if a protocol deviation occurred. |
| **EC_VS_002** | `VS.SYSBP`, `VS.DIABP` | Systolic BP must be greater than Diastolic BP (`SYSBP > DIABP`). | Hard Check | `IF VS.SYSBP IS NOT NULL AND VS.DIABP IS NOT NULL AND VS.SYSBP <= VS.DIABP THEN BLOCK SAVE` | Systolic Blood Pressure (`VS.SYSBP`) must be greater than Diastolic Blood Pressure (`VS.DIABP`). Please review the source records and update the applicable value(s). |
| **EC_AE_003** | `AE.AEONGO`, `AE.AEENDAT`, `AE.AESTDAT` | If Adverse Event is marked Not Ongoing (`AEONGO = 'N'`), an End Date (`AEENDAT`) is required and cannot be before Start Date (`AESTDAT`). | Soft Check | `IF AE.AEONGO = 'N' AND (AE.AEENDAT IS NULL OR AE.AEENDAT < AE.AESTDAT) THEN FIRE QUERY` | Adverse Event is marked as Not Ongoing (`AE.AEONGO = 'N'`), but the End Date (`AE.AEENDAT`) is missing or precedes the Start Date (`AE.AESTDAT`). Please verify the source records and update the applicable field(s). |
| **EC_CM_004** | `CM.CMINDC`, `CM.CMAENO`, `CM.CMSTDAT`, `AE.AESPID`, `AE.AESTDAT` | If Concomitant Medication indication is "Adverse Event" (`CMINDC = 'AE'`), the linked AE Number (`CMAENO`) must exist on the AE form, and `CMSTDAT` should not be prior to `AESTDAT`. | Soft Check | `IF CM.CMINDC = 'AE' AND (CM.CMAENO NOT IN AE.AESPID OR CM.CMSTDAT < AE.AESTDAT[matched]) THEN FIRE QUERY` | Concomitant Medication is indicated for an Adverse Event (`CM.CMINDC = 'AE'`), but either the linked AE Number (`CM.CMAENO`) does not match a recorded Adverse Event or the medication start date (`CM.CMSTDAT`) precedes the AE start date (`AE.AESTDAT`). Please verify and update the applicable record(s) or clarify. |
| **EC_LB_005** | `LB.LBORRES` (Hemoglobin) | Flag Hemoglobin values $< 7.0\text{ g/dL}$ or $> 20.0\text{ g/dL}$ as critical/out-of-range. | Soft Check | `IF LB.LBTESTCD = 'HGB' AND LB.LBORRES IS NOT NULL AND (LB.LBORRES < 7.0 OR LB.LBORRES > 20.0) THEN FIRE QUERY` | Hemoglobin result (`LB.LBORRES`) is outside the expected clinical range ($7.0\text{–}20.0\text{ g/dL}$). Please verify against the laboratory report, update if entered in error, or confirm the value is accurate. |

---

## Part B: Edit Check Design & UAT Scenarios

### 1. Hard vs. Soft Check Justification (`EC_LB_005`)
Why must `EC_LB_005` (Hemoglobin $< 7.0\text{ g/dL}$) be programmed as a **Soft Check** rather than a **Hard Check** in an oncology trial? What data integrity risk arises if a programmer mistakenly builds it as a Hard Check?
* **Answer:** In an oncology trial, severe anemia (hemoglobin $< 7.0\text{ g/dL}$) is a clinically plausible reality due to disease progression or myelosuppressive chemotherapy. A **Soft Check** allows the coordinator to save the true lab result while triggering an automated query to verify there was no transcription error. If built as a **Hard Check**, the EDC blocks the site from saving real patient data, creating a severe **ALCOA+ data integrity risk** where frustrated staff might enter a falsified value (e.g., `7.1 g/dL`) just to bypass the screen and complete the visit.

### 2. User Acceptance Testing (UAT) Test Script for `EC_CM_004`
Write three UAT test cases to verify `EC_CM_004` before production go-live:
* **Test Case 1 (Positive / Pass — No Query Expected):** Create `AE` record with `AESPID = '01'` and `AESTDAT = 2026-10-10`. Enter `CM` record with `CMINDC = 'AE'`, `CMAENO = '01'`, and `CMSTDAT = 2026-10-11`. **Expected Result:** Form saves cleanly; no query fires.
* **Test Case 2 (Negative / Fail — Missing/Invalid AE Link):** With only `AESPID = '01'` on the AE form, enter `CM` record with `CMINDC = 'AE'`, `CMAENO = '99'`, and `CMSTDAT = 2026-10-11`. **Expected Result:** `EC_CM_004` triggers an open query flagging invalid `CMAENO`.
* **Test Case 3 (Negative / Fail — Chronology Mismatch):** Enter `CM` record with `CMINDC = 'AE'`, `CMAENO = '01'`, and `CMSTDAT = 2026-10-05` (5 days prior to `AE.AESTDAT`). **Expected Result:** `EC_CM_004` triggers an open query flagging `CMSTDAT < AESTDAT`.

### 3. Preventing "Query Fatigue" (Edit Check Optimization)
During study conduct, you notice `EC_VS_002` or a vital signs range check is firing on 45% of all visits due to overly tight normal ranges, overwhelming site coordinators. As the Lead CDM, what two steps do you take to remediate this safely under GCP?
* **Answer:**
  1. **Medical Review & Controlled DVS Revision:** Review query metrics with the Medical Monitor / Drug Safety to widen the range to clinically meaningful thresholds for the oncology population, document the change in a version-controlled DVS amendment, and complete UAT before deploying to production.
  2. **Audit-Trailed Bulk Query Closure:** Identify all open false-positive queries generated under the overly strict threshold and administratively close/cancel them with a documented audit-trail reason so sites are not burdened with resolving obsolete queries.
