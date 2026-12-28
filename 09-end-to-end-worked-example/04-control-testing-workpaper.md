# 4. Control Testing Workpaper

## 4.1 Testing summary

The following results belong only to this portfolio workpaper and must not be interpreted as results from a client audit. The legal commencement position is explained in the [DPDP Legal Criteria Matrix](07-dpdp-legal-criteria-matrix.md).

| Test ref | Control area | Procedure | Sample | Demonstration result |
|---|---|---|---|---|
| T-01 | Data mapping | Compare process map with application fields, vendor flow and retention information | One process | Partially complete: retention and provider deletion details need confirmation |
| T-02 | Privacy notice | Compare displayed notice with approved version; assess readiness against the future Rule 3 content requirements | One notice version | No difference identified between the selected displayed and approved versions; full Rule 3 readiness not concluded |
| T-03 | Processing condition | Review purpose-by-purpose assessment and trace selected records | Five records | Documentation available for selected purposes; legal owner confirmation required against the exact Section 4, 6 or 7 conditions |
| T-04 | Access control | Compare selected user access with approved roles and review record | Five accounts | One access review exception remains unresolved |
| T-05 | Vendor oversight | Review due diligence, agreement and service data flow | One provider | Agreement reviewed; vendor deletion confirmation not available |
| T-06 | Retention and deletion | Compare schedule with selected records and deletion reports | Three records | One record could not be traced to a completed deletion event in the supplied extract |

## 4.2 Detailed test T-04: Access control

**Control objective:** Access to onboarding records is limited to approved roles and reviewed periodically.

**Evidence:** EV-006 and EV-007.

**Procedure:**

1. Obtain the access listing and record its extraction date and source.
2. Confirm the listing covers the agreed application and user population.
3. Select five accounts, including one privileged account.
4. Compare each account's role with the approved role matrix.
5. Check whether the accounts were included in the periodic review.
6. Trace any exceptions to an approved decision or removal record.

**Demonstration test record:**

| Sample | Role in listing | Role approved? | Review evidence | Result |
|---|---|---|---|---|
| U-01 | Onboarding agent | Yes | Reviewed | Pass |
| U-02 | Onboarding supervisor | Yes | Reviewed | Pass |
| U-03 | Application support | Yes | Reviewed | Pass |
| U-04 | Privileged administrator | Yes | Reviewed | Pass |
| U-05 | Former contractor account | No current owner confirmation | No closure evidence in supplied extract | Open exception |

**Auditor follow-up:** Confirm account status with the application owner, obtain the latest authentication and access status, and check the de-provisioning ticket. Do not conclude that the account remains active until this is verified.

## 4.3 Detailed test T-06: Retention and deletion

**Control objective:** Records are handled according to an approved retention schedule and applicable legal requirements. Deletion is tested only after confirming the relevant trigger and checking for legal holds or other valid retention requirements.

**Evidence:** EV-010 and EV-011.

**Procedure:**

1. Confirm the approved retention trigger and period.
2. Identify records that have passed the trigger.
3. Check whether legal holds or approved exceptions apply.
4. Trace selected records to deletion job output.
5. Check failed jobs and unresolved exceptions.
6. Check how backups, exports and processor-held copies are addressed.
7. Map the proposed retention rule to applicable sector-specific laws and the DPDP Rule 8 only where its defined scope and purposes apply.

**Demonstration result:** One selected record could not be traced to a completed deletion event in the supplied extract. This is an open evidence exception requiring follow-up. It is not proof that the record was retained unlawfully or that deletion did not occur.

## 4.4 Result definitions and reporting status

- **Pass:** The control objective was supported by the evidence and sample tested.
- **Open exception:** A difference or missing evidence needs investigation; the conclusion is not final.
- **Fail:** Testing confirmed that the control did not meet the agreed criterion.
- **Not tested:** The test could not be completed; reason recorded.
- **Not applicable:** The criterion does not apply; rationale recorded.

An open exception is not automatically a formal finding. I keep the test result, legal conclusion and final finding status separate. I use the organisation's approved result and risk-rating definitions where available.
