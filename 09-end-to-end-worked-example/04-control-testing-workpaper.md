# 4. Control Testing Workpaper

## 4.1 Testing summary

The following results belong only to this fictional worked example.

| Test ref | Control area | Procedure | Sample | Demonstration result |
|---|---|---|---|---|
| T-01 | Data mapping | Compare process map with application fields and vendor flow | One process | Partially complete: retention and provider deletion details need confirmation |
| T-02 | Privacy notice | Compare live onboarding notice with approved version | One notice version | No difference identified in the selected version |
| T-03 | Processing condition | Review purpose-by-purpose assessment and trace selected records | Five records | Documentation available for selected purposes; legal owner confirmation required for final criteria mapping |
| T-04 | Access control | Compare selected user access with approved roles and review record | Five accounts | One access review exception requires follow-up |
| T-05 | Vendor oversight | Review due diligence, agreement and service data flow | One provider | Agreement reviewed; deletion evidence not available |
| T-06 | Retention and deletion | Compare schedule with selected records and deletion reports | Three records | One record could not be traced to deletion evidence in the supplied extract |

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
| U-05 | Former contractor account | No current owner confirmation | No closure evidence in supplied extract | Exception |

**Auditor follow-up:** Confirm account status with the application owner, obtain the latest authentication and access status, and check the de-provisioning ticket. Do not conclude that the account remains active until this is verified.

## 4.3 Detailed test T-06: Retention and deletion

**Control objective:** Records are retained according to an approved schedule and are deleted or otherwise handled when the applicable retention period ends, subject to valid exceptions.

**Evidence:** EV-010 and EV-011.

**Procedure:**

1. Confirm the approved retention trigger and period.
2. Identify records that have passed the trigger.
3. Check whether legal holds or approved exceptions apply.
4. Trace selected records to deletion job output.
5. Check failed jobs and unresolved exceptions.
6. Check how the provider and backups are covered.

**Demonstration result:** One selected record could not be traced to a completed deletion event in the supplied extract. This is an evidence exception requiring follow-up. It is not yet proof that the record was retained unlawfully or that deletion did not occur.

## 4.4 Test result definitions

- **Pass:** The control objective was supported by the evidence and sample tested.
- **Exception:** A difference or missing evidence needs investigation.
- **Fail:** Testing confirmed that the control did not meet the agreed criterion.
- **Not tested:** The test could not be completed; reason recorded.
- **Not applicable:** The criterion does not apply; rationale recorded.

I use the organisation's approved result and risk-rating definitions where available. I keep test results separate from final findings until exceptions are validated.
