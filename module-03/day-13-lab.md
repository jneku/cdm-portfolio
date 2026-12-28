# Module 3, Day 13: Edit Checks & Data Validation Specifications (DVS)

**Date:** 2026-12-28  
**Program:** 14-Week Clinical Data Management Training  
**Module:** Module 3 — EDC Build & CRF Design  
**Hours Logged:** 2.5 hrs (Cumulative: 32.5 / 175 hrs)

---

## 1. Data Validation Specification (DVS) — Protocol AURORA-201

| Check ID | Domain | Target Field | Check Type | Programmatic Logic (`IF` Condition) | Action | Standard Query Message Text |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `EC_DM_001` | `DM` | `BRTHDAT` | Eligibility / Range | `Age at ICFDAT < 18 OR Age at ICFDAT > 75` | Auto-Query | Subject age at Informed Consent falls outside the protocol eligibility range (18–75 years). Please verify Date of Birth and Informed Consent Date. |
| `EC_VS_001` | `VS` | `SYSBP` | Range (Soft) | `VSPERF = 'Yes' AND (SYSBP < 70 OR SYSBP > 220)` | Auto-Query | Systolic Blood Pressure is outside the expected clinical range (70–220 mmHg). Please verify and confirm or update. |
| `EC_VS_002` | `VS` | `SYSBP` | Intra-Form Logic | `VSPERF = 'Yes' AND SYSBP <= DIABP` | Auto-Query | Systolic Blood Pressure is less than or equal to Diastolic Blood Pressure. Please verify both values and correct if entered in error. |
| `EC_VS_003` | `VS` | `VSTIM` | Protocol Timing | `VISIT = 'Day 1' AND (EXSTTIM - VSTIM > 30 mins OR VSTIM > EXSTTIM)` | Auto-Query | Day 1 Vital Signs must be collected within 30 minutes prior to First Dose (Footnote b). Please verify assessment and dosing times. |
| `EC_AE_001` | `AE` | `AEENDAT` | Chronology | `AEONGO = 'No' AND AEENDAT < AESTDAT` | Auto-Query | Adverse Event Stop Date is earlier than Start Date. Please review and update the applicable date(s). |
| `EC_AE_002` | `AE` | `AESER` | Protocol Rule | `AESTDAT < EXSTDAT AND AESER = 'No'` | Auto-Query | Per Protocol Footnote d, only Serious Adverse Events (SAEs) should be recorded prior to First Dose. Please confirm seriousness or delete if non-serious. |
| `EC_XF_001` | `AE` / `DS` | `AEACN` | Cross-Domain | `AEACN = 'Drug Withdrawn' AND DS.DSDECOD != 'Adverse Event'` | Auto-Query | Action Taken with Study Drug is recorded as 'Drug Withdrawn', but Primary Reason for Discontinuation on Disposition is not 'Adverse Event'. Please reconcile. |
| `EC_XF_002` | `DM` / `LB` | `LBTEST` | Cross-Domain | `DM.SEX = 'Male' AND LBTEST = 'Pregnancy Test' AND LBPERF = 'Yes'` | Auto-Query | A Pregnancy Test is recorded for a subject whose Sex is Male on Demographics. Please verify Sex or delete the Pregnancy Test record. |

---

## 2. Query Message Audit: Fixing Flawed Site Queries

In EDC systems, queries are part of the permanent **audit trail** inspected by the FDA. Queries must be objective, polite, and **non-leading** (never suggest a specific answer).

1. **Flawed Query:** *"You typed the wrong year for AE Stop Date. Change it to 2026."*
   * **Why It Fails:** Leading the site to enter a specific value violates ALCOA+ data integrity principles.
   * **CDM Rewrite:** *"Adverse Event Stop Date is earlier than Adverse Event Start Date. Please verify both dates against source records and update as needed."*

2. **Flawed Query:** *"Heart rate is 185, which is impossible. Fix it."*
   * **Why It Fails:** Confrontational tone, and a heart rate of 185 bpm *is* clinically possible during severe tachycardia—it requires confirmation, not a demand to change.
   * **CDM Rewrite:** *"Heart Rate (185 beats/min) is above the expected range (40–150 beats/min). Please verify against source documentation and confirm or update."*

3. **Flawed Query:** *"Check the ConMed page."*
   * **Why It Fails:** Too vague—the coordinator does not know which medication, which field, or what discrepancy triggered the query.
   * **CDM Rewrite:** *"Concomitant Medication 'Ibuprofen' has a Start Date prior to the subject's Date of Birth. Please verify and update the Start Date."*

---

## 3. Key Takeaways (Module 3, Day 13)
* **DVS bridges clinical and technical teams:** Writing exact `IF` logic with CDASH variables ensures database programmers build what the protocol actually requires.
* **Soft vs. Hard checks:** Use soft auto-queries for clinically rare values (so valid outliers can be confirmed) and hard rules only for true impossibilities.
* **Never write leading queries:** Always ask the site to *verify against source* rather than telling them what value to enter.
