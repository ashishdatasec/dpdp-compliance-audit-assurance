# Access and Retention Testing Workpaper

## 1. Test details

- **Access test:** T-04 / criteria C-04 / evidence EV-006 and EV-007.
- **Retention test:** T-06 / criteria C-06 / evidence EV-010 and EV-011.
- **Cut-off:** 28 December 2026.
- **Workpaper context:** Customer onboarding application and records; no client system or record is identified.

## 2. Access test T-04

**Objective:** Check whether selected accounts are appropriate for their roles and whether review exceptions are resolved. This sample does not test log coverage, monitoring or one-year retention of security logs under Rule 6(1)(e); those require a separate test and evidence set.

| Sample | Account description | Role approval | Review evidence | Result |
|---|---|---|---|---|
| U-01 | Onboarding agent | Available | Reviewed | Supported |
| U-02 | Onboarding supervisor | Available | Reviewed | Supported |
| U-03 | Application support | Available | Reviewed | Supported |
| U-04 | Privileged administrator | Available | Reviewed | Supported |
| U-05 | Former contractor | Current owner confirmation not supplied | Closure evidence not in supplied extract | Open exception EX-01 |

**EX-01 — what is known:** The supplied access listing and review material did not establish the current status and closure evidence for U-05.

**What is not established:** It is not established that the account remains active, that it can authenticate, or that unauthorised access occurred.

**Follow-up:** Obtain current account status, authentication/access evidence, owner confirmation and the de-provisioning ticket. If the account is disabled and the record was simply missing from the extract, update the workpaper and close the exception. If access remained enabled without approval, assess a separate finding against the applicable current and future criteria.

## 3. Retention test T-06

**Objective:** Check whether selected records are handled against an approved retention trigger and whether deletion evidence is traceable.

| Sample | Retention trigger | Legal hold / exception check | Deletion evidence | Result |
|---|---|---|---|---|
| R-01 | Trigger and period recorded in EV-010 | No exception recorded in supplied sample | EV-011 job output trace available | Traced |
| R-02 | Trigger and period recorded in EV-010 | No exception recorded in supplied sample | EV-011 job output trace available | Traced |
| R-03 | Trigger needs owner confirmation | Not confirmed | No completed deletion event trace in supplied extract | Open exception EX-02 |

**EX-02 — what is known:** R-03 could not be traced to a completed deletion event in the supplied extract.

**What is not established:** It is not established that deletion was due, that the record still exists, that a legal hold does not apply, or that no alternative evidence exists.

**Follow-up:** Confirm record status, retention trigger, applicable legal retention requirement, legal hold, system and backup treatment, and alternative deletion evidence.

## 4. Legal mapping and caution

Section 8(5) and Rule 6 security safeguards, and Section 8(7) and Rule 8 retention/erasure, are scheduled to commence on 13 May 2027. They are readiness criteria at this assessment cut-off. Rule 6(1)(e) separately requires at least one year retention of relevant logs and personal data for its stated security-safeguard purposes; this sample has not tested that control. Other existing sectoral, contractual or cybersecurity duties must be mapped separately.

Rule 8(1) applies only to the specific Data Fiduciary classes and purposes in the Third Schedule. Rule 8(3) is limited to the purposes in the Seventh Schedule, covering specified State use purposes and assessment for notifying a Significant Data Fiduciary; it is not a general private-sector telecom retention rule. Separately, Rule 6(1)(e) requires at least one year retention of relevant logs and personal data for its stated security-safeguard purposes, not for every customer record. Confirm the exact rule, purpose, commencement date and other laws before recommending deletion.

## 5. Conclusion

- T-04: Four selected accounts supported; U-05 remains an open exception.
- T-06: Two selected records traced; R-03 remains an open exception.
- Neither exception is automatically a formal finding.
- No DPDP statutory breach is concluded from these sample results.
