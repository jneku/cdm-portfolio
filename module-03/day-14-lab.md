# Module 3, Day 14: User Acceptance Testing (UAT) & Database Go-Live

**Date:** 2026-12-28  
**Program:** 14-Week Clinical Data Management Training  
**Module:** Module 3 — EDC Build & CRF Design  
**Hours Logged:** 2.5 hrs (Cumulative: 35.0 / 175 hrs)

---

## 1. UAT Test Script & Execution Log — Protocol AURORA-201

**Environment:** AURORA-201 EDC UAT v1.0  
**Tester:** Lead CDM (Trainee)  

| Test Case ID | Spec Ref | Test Type | Dummy Subject & Input Data | Expected System Behavior | Actual Result | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `UAT_001` | SoA / `DM` | Positive | `SUBJ-001`: Sex = `Male`, DOB = `15-MAY-1980` (Age 46), ICF = `01-DEC-2026`. | Demographics saves with no queries; Serum & Urine Pregnancy forms remain hidden. | Saved cleanly; Pregnancy forms hidden. | **PASS** |
| `UAT_002` | SoA / `DM` | Positive | `SUBJ-002`: Sex = `Female`, WOCBP = `Yes`, DOB = `10-AUG-1992` (Age 34). | Serum Pregnancy triggers at Screening; Urine Pregnancy triggers at Day 1 and Week 4. | All 3 pregnancy forms triggered properly. | **PASS** |
| `UAT_003` | `EC_DM_001` | Negative | `SUBJ-003`: DOB = `01-JAN-2010` (Age 16 at ICF). | Auto-query `EC_DM_001` fires on `BRTHDAT` flagging age outside 18–75 range. | Query `EC_DM_001` fired with exact text. | **PASS** |
| `UAT_004` | `EC_VS_001` | Positive | `SUBJ-001` (Day 1): `VSPERF = Yes`, `SYSBP = 138`, `DIABP = 86`, `PULSE = 72`. | Vital Signs saves cleanly; no soft-range query fires. | Saved cleanly; 0 queries triggered. | **PASS** |
| `UAT_005` | `EC_VS_001` | Negative | `SUBJ-004` (Day 1): `VSPERF = Yes`, `SYSBP = 235`, `DIABP = 110`. | Soft auto-query `EC_VS_001` fires on `SYSBP` asking site to verify value > 220 mmHg. | Query `EC_VS_001` fired; value allowed to save. | **PASS** |
| `UAT_006` | `EC_VS_002` | Negative | `SUBJ-004` (Week 2): `VSPERF = Yes`, `SYSBP = 80`, `DIABP = 95`. | Auto-query `EC_VS_002` fires on `SYSBP` (`SYSBP <= DIABP`). | **NO QUERY FIRED.** System saved `80/95` silently. | **FAIL** |
| `UAT_007` | `EC_AE_001` | Negative | `SUBJ-005`: `AESTDAT = 15-DEC-2026`, `AEONGO = No`, `AEENDAT = 10-DEC-2026`. | Auto-query `EC_AE_001` fires on `AEENDAT` (Stop Date < Start Date). | Query `EC_AE_001` fired properly. | **PASS** |
| `UAT_008` | `EC_XF_001` | Negative | `SUBJ-006`: `AEACN = Drug Withdrawn` on `AE`, `DSDECOD = Lost to Follow-Up` on `DS`. | Cross-domain query `EC_XF_001` fires asking site to reconcile AE and Disposition. | Query `EC_XF_001` fired on `AEACN`. | **PASS** |

---

## 2. UAT Defect Log & Regression Verification

| Defect ID | Failed Test | Defect Description | Root Cause (Programmer Note) | Fix & Regression Result (`v1.1`) |
| :--- | :--- | :--- | :--- | :--- |
| `DEF_001` | `UAT_006` (`EC_VS_002`) | Entering `SYSBP = 80` and `DIABP = 95` did not trigger edit check `EC_VS_002`. | Programmer coded `SYSBP < DIABP` instead of `SYSBP <= DIABP`, and accidentally linked the check to `Week 4` only instead of all scheduled visits. | **FIXED in v1.1:** Re-tested `80/95` and `90/90` across Day 1, Week 2, Week 4, and Week 8 (`PASS`), plus re-tested valid `120/80` (`PASS` — no false query). |

---

## 3. Database Go-Live (Production Release) Readiness Checklist
Before signing off to move **AURORA-201** from `UAT` to `Production`, the Lead CDM verifies:
- [x] **100% of UAT Test Scripts Executed:** All planned positive and negative test cases run with screenshot evidence archived in the Trial Master File (TMF).
- [x] **All Critical/Major Defects Closed:** `DEF_001` resolved and verified via regression testing in UAT v1.1.
- [x] **Test Data Purged / Isolated:** Confirmed that UAT dummy subjects (`SUBJ-001` through `SUBJ-006`) will NOT appear in the Production database.
- [x] **User Access & Training Verified:** Site coordinators and CRAs have completed EDC training and received Production login credentials.
- [x] **Formal Sign-Off Obtained:** UAT Summary Report signed by Lead CDM, Clinical Database Programmer, and Study Lead.

---

## 4. Key Takeaways (Module 3, Day 14)
* **Always run both Positive and Negative tests:** Testing only bad data misses "false-positive" bugs where valid patient entries trigger nuisance queries.
* **Regression testing protects the build:** Fixing one edit check can accidentally break another—always re-test both the fix and surrounding normal cases.
* **UAT documentation is regulatory evidence:** Inspectors verify that the EDC system was formally tested and approved *before* the first real patient was consented.
