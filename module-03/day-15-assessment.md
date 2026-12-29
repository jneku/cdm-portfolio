# Module 3, Day 15: Module 3 Assessment & Portfolio Checkpoint

**Date:** 2026-12-29  
**Program:** 14-Week Clinical Data Management Training  
**Module:** Module 3 — EDC Build & CRF Design (Days 11–15)  
**Hours Logged:** 2.5 hrs (Cumulative: 37.5 / 175 hrs)  
**Assessment Result:** **PASSED — 9.5 / 10 (95.0%)**

---

## 1. Module 3 Competency Summary
Over Days 11–15, I completed the end-to-end EDC database build lifecycle for **Protocol AURORA-201**:
* **Day 11 (Protocol & SoA Review):** Audited draft Schedule of Assessments against protocol endpoints and body text, separating fixed visits from event-driven Early Termination visits.
* **Day 12 (CRF Design & CDASH):** Built standardized `VS` and `AE` eCRF specifications using CDASH variable naming (`VSPERF`, `SYSBP`, `DIABP`, `AETERM`, `AESER`) and controlled codelists.
* **Day 13 (Edit Checks & DVS):** Authored programmatic `IF/THEN` validation rules (`EC_DM_001` through `EC_XF_002`) covering range checks, chronology, protocol timing, cross-domain logic, and non-leading query text.
* **Day 14 (UAT & Database Go-Live):** Executed positive and negative UAT scripts (`UAT_001`–`UAT_008`), logged and regression-tested defect `DEF_001`, and verified Production Go-Live readiness.

---

## 2. Gated Assessment Key Takeaways
* **Split event-driven visits from scheduled visits:** Never bind `Early Termination` to a fixed `±` target day window.
* **Cross-domain edit checks protect consistency:** Programmatic rules comparing `DM`, `LB`, `AE`, and `DS` catch contradictions before Database Lock.
* **Go-Live Checklist:** Requires 100% defect resolution/regression verification, isolation of dummy UAT subjects from Production, archived UAT evidence in the TMF, and verified Production user training/access.
