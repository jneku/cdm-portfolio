# Module 4, Day 16 Lab: Data Cleaning & Discrepancy Management

- **Protocol:** AURORA-201 (Phase II Hypertension)
- **Hours Logged:** 2.5 hrs (Running Total: 40.0 / 175.0 hrs)
- **Reference Standards:** SCDM GCDMP, ICH E6(R3), ALCOA+ audit traceability

## 1. Daily Triage & Aging Rules
- **Critical / High (Safety, Eligibility, Primary BP):** Triage same day; escalate to CRA at Day 7 open/aging.
- **Medium (Cross-Domain Dates, ConMeds, Visit Windows):** Triage within 2 business days; escalate at Day 14.
- **Low (Formatting, Non-Blocking Notes):** Batch review weekly; close once source-verified.

## 2. Active Discrepancy Queue (Sample Cleaning Pass)

| Query ID | Subject | Domain / Field | Source | Category | Draft Query Text (Non-Leading) | Status | Aging (Days) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Q-1601 | 101-004 | VS.SYSBP (235 mmHg) | EDC Auto | Range / Clinical | Please verify Visit 2 supine systolic BP against source notes and confirm whether a repeat cuff reading was taken. | Open | 4 |
| Q-1602 | 102-011 | AE.AESTDAT > DS.DSSTD | Cross-Form | Logic | Adverse event start date occurs after recorded study disposition date; please verify both dates against source records. | Answered | 9 |
| Q-1603 | 104-002 | LB.LBORRES (K+ mismatch) | Central Lab | External Recon | Central lab potassium differs from local repeat entry; please confirm which result is protocol-designated source. | Re-Opened | 16 |
| Q-1604 | 103-009 | CM.CMTRT ("bp pill") | Coding | Medical Coding | Concomitant medication entry is abbreviated; please provide full trade or generic name from source chart. | Open | 2 |

## 3. External Data Reconciliation Checklist
- [ ] Verify subject ID, collection date/time, and specimen/visit mapping before opening vendor queries.
- [ ] Distinguish true lab/EDC discrepancies from unmapped or late-arriving external files.
- [ ] Document duplicate-record handling rules so re-transmissions do not overwrite cleaned values silently.

## 4. Escalation & Closure Notes
- **Q-1603 (16 days aging):** Second-cycle re-open; notify Clinical Research Associate (CRA) and log site follow-up date before next DM review meeting.
- **Closure Gate:** Confirm underlying CRF/external record is updated (or non-actionable reason is documented) and audit trail retains original value, reviewer ID, timestamp, and reason.

## 5. Self-Check Summary
- **Leading query avoided?** Yes—all prompts ask for source verification without dictating values.
- **Next step:** Connect discrepancy metrics to cleaning listings and query-aging reports on Day 17.
