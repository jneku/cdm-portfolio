# Module 2 Readiness Gate Test: GCP & Data Privacy
**Date:** 12/26/2026
**Hours Logged:** 2.5 hrs
**Passing Score:** 80%+ (16/20 points)

---

## Part 1: Multiple Choice Questions (1 Point Each)
*Type the letter (A, B, C, or D) next to `**Answer:**` for each question.*

1. **What are the two primary purposes of ICH Good Clinical Practice (GCP)?**
   * A) Maximizing drug profits and speeding up hospital billing
   * B) Protecting the rights, safety, and well-being of trial participants, and ensuring clinical data is credible and reliable
   * C) Replacing doctors with automated software and eliminating FDA audits
   * D) Reducing sample sizes and skipping Phase II trials
   * **Answer:** B

2. **Which ALCOA+ principle is violated when two clinic nurses share the same EDC login username and password?**
   * A) Legible
   * B) Attributable
   * C) Contemporaneous
   * D) Enduring
   * **Answer:** B 

3. **A patient's Adverse Event form states a headache started on `May 12`, but their Concomitant Medication form states they took pain medication for that headache on `May 9`. Which ALCOA+ principle is broken?**
   * A) Consistent
   * B) Original
   * C) Available
   * D) Legible
   * **Answer:** A

4. **What is the ONLY compliant way to correct a written mistake on a paper hospital source chart?**
   * A) Use White-Out correction fluid and write the new number cleanly on top
   * B) Tear out the page and rewrite it from memory
   * C) Draw a single thin line through the error (keeping it readable), write the correct value next to it, and add initials, date, and reason
   * D) Scribble over the number with black marker so no one gets confused
   * **Answer:** C

5. **Under FDA 21 CFR Part 11, what happens when a user edits a value in a validated EDC database?**
   * A) The old value is permanently deleted to save server space
   * B) The system automatically logs the old value, new value, user ID, timestamp, and reason in an uneditable audit trail
   * C) Only the system administrator can see the new value
   * D) The database automatically locks the entire study
   * **Answer:** B

6. **Which three elements must every 21 CFR Part 11-compliant electronic signature display?**
   * A) Signer's home address, phone number, and medical license number
   * B) Printed name of the signer, date and time of signing, and the meaning of the signature
   * C) Sponsor company logo, protocol number, and drug price
   * D) CRC's initials, patient's full name, and hospital room number
   * **Answer:** B

7. **A Principal Investigator (PI) electronically signs a patient's Visit 2 form on Monday. On Wednesday, the CRC updates a blood pressure value on that same form. What must happen to the PI's signature?**
   * A) Nothing—the Monday signature automatically covers any future edits
   * B) The Monday signature is invalidated, and the PI must review and re-sign the updated form
   * C) The CRC signs on behalf of the PI using the PI's password
   * D) The edit is rejected by the FDA
   * **Answer:** B

8. **Under HIPAA Safe Harbor rules, how are clinical trial patients identified in the Sponsor's EDC database?**
   * A) By their full first and last name
   * B) By their Social Security Number
   * C) By a coded Subject ID (e.g., `104-012`) with all 18 personal identifiers stripped
   * D) By their Hospital Medical Record Number (MRN)
   * **Answer:** C

9. **Under European GDPR rules, what does "Data Minimization" require when designing an eCRF?**
   * A) Collecting as much extra personal data as possible for future marketing
   * B) Collecting only the minimum data strictly necessary to fulfill the Clinical Protocol
   * C) Deleting patient safety records after 30 days
   * D) Shrinking font sizes on paper forms
   * **Answer:** B

10. **Where in an EDC database do HIPAA/GDPR privacy leaks happen most frequently?**
    * A) Numeric heart rate fields
    * B) Dropdown menus for biological sex
    * C) Free-text "Comment" or Medical History boxes where coordinators type names or hospital details
    * D) Automated Subject ID fields
    * **Answer:** C

11. **If a coordinator accidentally types a patient's real full name into an EDC comment field, what is the CDM's two-part technical fix?**
    * A) Ignore it until Database Lock
    * B) Query the site to remove the name from the visible field, and contact EDC Admin/Tech Support to redact it from the audit trail
    * C) Delete the entire patient from the clinical trial
    * D) Email the patient directly to apologize
    * **Answer:** B

12. **Which event is classified as a MAJOR Protocol Deviation?**
    * A) A patient completes Visit 3 one day outside the allowed `±3 day` window with no safety issues
    * B) Enrolling a patient who meets an Exclusion Criterion (taking a prohibited blood thinner) or dispensing Placebo instead of Active Drug
    * C) Missing a routine height measurement because the clinic's wall scale broke
    * D) A coordinator takes 2 days instead of 1 day to answer a minor typo query
    * **Answer:** B

13. **During centralized data review, a CDM sees that Site 210 recorded the exact same blood pressure (`120/80 mmHg`) and pulse (`72 bpm`) across 14 patients over 5 consecutive visits. What red flag is this?**
    * A) Weekend/holiday anomaly
    * B) Digit preference / repeating numbers ("copy-paste vitals") indicating potential data fabrication
    * C) Normal human biology
    * D) An eTMF filing error
    * **Answer:** B 

14. **If a CDM spots strong statistical signs of data fabrication at a site, how should they handle it?**
    * A) Send an angry query to the site accusing them of fraud
    * B) Flag the objective data anomalies and escalate internally to Clinical Operations, the CRA, and Quality Assurance (QA)
    * C) Quietly change the numbers so they look more random
    * D) Post about the site on social media
    * **Answer:** B

15. **Which set of artifacts must a CDM maintain in the eTMF for FDA Inspection Readiness?**
    * A) Signed Data Management Plan (DMP), UAT Validation sign-offs, unbroken Audit Trails, Reconciliation logs, and Database Lock Certificate
    * B) Patient home addresses, hospital billing invoices, and marketing brochures
    * C) Only the final statistical graphs
    * D) Sticky notes from clinic visits
    * **Answer:** A

---

## Part 2: Practical Scenarios (5 Points Total)

### Scenario A: Privacy Breach & Data Scrubbing (2 Points)
*During pre-lock review, you find the following entry in the Adverse Events free-text field:*
`Subject 209-004 | AE Term: Maria Lopez (MRN 883920) was hospitalized at Dallas Presbyterian Hospital on 12/15/2026 for severe dehydration.`
* **Task:**
  1. **Rewrite the text** so it is 100% HIPAA/GDPR compliant while preserving the clinical facts (1 pt):
     * *Compliant Text:* `Subject 209-004 | AE Term: 12/15/2026 for severe dehydration.`
  2. **State the two actions** you take to remove the identifiers from both the eCRF and the audit trail (1 pt):
     * *Actions:* Query the site to remove the name from the visible field, and contact EDC Admin/Tech Support to redact it from the audit trail

### Scenario B: Regulatory Audit & Deviation Triage (3 Points)
*You are auditing three issues before Database Lock:*
1. *A nurse used White-Out on a paper clinic chart to hide an incorrect drug dose.*
2. *Subject `104-007` had a screening ECG performed on `Nov 2`, but signed the Informed Consent Form on `Nov 4`.*
3. *A site had 12 patients attend routine outpatient clinic visits on `Sunday, December 25` (Christmas Day).*

* **Task:** For each item, identify the **specific rule/principle violated** (ALCOA+, Protocol Deviation tier, or Fraud Red Flag) and explain **why it matters** in 1 sentence (1 pt each).
  1. **Issue 1:** ALCOA+ Legible: No white-out is allowed on documentation
  2. **Issue 2:** Performing a screening ECG before Informed Consent was signed is a Major Protocol Deviation (and GCP ethics violation), because zero trial procedures may occur before patient consent. 
  3. **Issue 3:** Fraud Red Flag because clinical visit occured on a holiday (christmasd day)
