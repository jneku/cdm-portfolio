# Module 2, Day 7 Lab: FDA 21 CFR Part 11 & Audit Trails
**Date:** 12/23/2026
**Hours Logged:** 2.5 hrs

---

## Part 1: Guided Practical Lab

### 1. Part 11 Compliance Audit Drill
*Read each software scenario below. State whether it is **COMPLIANT** or **NON-COMPLIANT** with FDA 21 CFR Part 11, and explain which rule it follows or breaks in 1 sentence.*

* **Scenario 1:** An EDC system allows the Principal Investigator (PI) to click a single "Approve All Forms" button without re-entering their password or MFA code.
  * **Status:** NON-COMPLIANT
  * **Why:** Signature Authentication Rules

* **Scenario 2:** When a CRC changes a patient's weight from `95 kg` to `59 kg`, the database overwrites `95` so only `59` appears in the system history to keep the database neat.
  * **Status:** NON-COMPLIANT
  * **Why:**  Computer-Generated Audit Trails

* **Scenario 3:** Before a new Veeva Vault EDC database goes live for patient enrollment, the CDM and Programmer run test scripts to verify edit checks work and sign a UAT completion report.
  * **Status:** COMPLIANT
  * **Why:** System Validation

* **Scenario 4:** An electronic signature stamp at the bottom of a patient's Visit 4 form displays: *"Signed by Dr. Elena Rostova | 2026-12-20 15:10:05 UTC | Meaning: I verify this eCRF data is accurate and complete."*
  * **Status:** COMPLIANT
  * **Why:** Electronic Signatures (e-Signatures)

* **Scenario 5:** A clinic computer stays logged into the EDC system for 4 hours unattended in a public hallway without automatically locking the screen.
  * **Status:** NON-COMPLIANT
  * **Why:** Access Controls & Security

---

### 2. Audit Trail Investigation Exercise
*Examine this real-style EDC Audit Trail snippet for Subject `402-018` (Visit 3 – Study Drug Dose):*

| Timestamp (UTC) | User ID & Role | Field | Old Value | New Value | Reason for Change |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `2026-12-01 10:00:00` | `s_lee (CRC)` | `DOSE_MG` | `NULL` | `100` | `Initial Data Entry` |
| `2026-12-05 13:30:12` | `dr_chen (PI)` | `Visit 3 Form` | `Unsigned` | `Signed` | `e-Signature: Verified` |
| `2026-12-09 08:45:00` | `s_lee (CRC)` | `DOSE_MG` | `100` | `50` | `Updated per pharmacy log` |

* **Questions:**
  1. **What was the original dose entered on Dec 1, and who entered it?**
     * *Answer:* s_lee (CRC). It was the first time the dose was administered
  2. **Why is the Dec 9 edit a regulatory red flag for the Clinical Data Manager?** *(Hint: Look at what happened on Dec 5!)*
     * *Answer:* 1. The form was already electronically signed and verified by the PI (dr_chen) on Dec 5. Changing 100 to 50 on Dec 9 means the form now contains unverified data that the PI never reviewed or approved.
  3. **What immediate action must the CDM take regarding the PI's electronic signature after the Dec 9 change?**
     * *Answer:*  The CDM must ensure the system invalidates/strips the Dec 5 signature, and notify the Principal Investigator (dr_chen) to review and re-sign the updated form before Database Lock.


---

## Part 2: Quick Check Questions

1. **In plain English, what is the main purpose of FDA 21 CFR Part 11?**
   * *Answer:* It is rules governing electronic records and electronic signatures are considered trustworthy, reliable, and legally equivalent to paper records and handwritten ink signatures.

2. **What three pieces of information must every Part 11-compliant electronic signature display?**
   * *Answer:* (1) Printed name of the signer, (2) Date & time of signing, and (3) Meaning of the signature

3. **Why must an EDC audit trail be "computer-generated" and locked from editing even by system administrators?**
   * *Answer:* To avoid access/change by anyone altering patient data, forge a doctor's signature, or delete mistakes without leaving a permanent footprint.
