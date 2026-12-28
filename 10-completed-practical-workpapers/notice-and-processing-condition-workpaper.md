# Notice and Processing-Condition Workpaper

## 1. Test details

- **Process:** New customer onboarding.
- **Evidence:** EV-001 displayed mobile notice; EV-002 approved notice; EV-003 processing-condition assessment; EV-004 selected onboarding records.
- **Tests:** T-02 and T-03.
- **Criteria:** C-02 and C-03.
- **Cut-off:** 28 December 2026.
- **Sample:** One notice version and five selected onboarding records.

The records and results shown are portfolio workpaper content, not client records or client audit results.

## 2. Notice comparison — T-02

| Check | Work performed | Result |
|---|---|---|
| Version | Compared version displayed in the selected journey with approved copy | Both identified as version 3.2 |
| Text comparison | Compared the supplied screen capture with approved notice | No difference identified in the selected version |
| Collection point | Confirmed the notice appears in the described onboarding journey | Evidence available for the selected journey |
| Rule 3 mapping | Full clause-by-clause mapping of itemised data, specified purposes and required access routes | Not concluded in this sample |
| Other channels | Web, assisted sales, retail and alternate journeys | Not tested |

**Result:** No version mismatch identified for the one selected notice. This is not a conclusion that the notice fully complies with Rule 3 or that all collection channels are covered.

## 3. Processing-condition review — T-03

I do not assume that all processing requires consent. I identify each purpose and ask the privacy/legal owner to confirm the exact applicable condition under the law in force for the relevant date.

| Sample | Purpose reference | Evidence trace | Demonstration result |
|---|---|---|---|
| REC-01 | Account creation | EV-003 and EV-004 | Documentation located; legal validation pending |
| REC-02 | Identity verification | EV-003 and EV-004 | Documentation located; legal validation pending |
| REC-03 | Verification exception handling | EV-003 and EV-004 | Documentation located; legal validation pending |
| REC-04 | Customer account administration | EV-003 and EV-004 | Documentation located; legal validation pending |
| REC-05 | Customer communication linked to onboarding | EV-003 and EV-004 | Documentation located; legal validation pending |

The table does not assert that the five purposes share the same legal basis. Each must be separately assessed against the actual facts and applicable provisions.

**Consent operating test limitation:** The supplied evidence set does not include a dedicated consent-event log or a withdrawal transaction trace. I therefore have not claimed that consent was successfully captured or withdrawn in operation. First identify which purpose, if any, actually relies on consent. For that purpose, request the event-level record showing the individual reference, purpose, notice version, affirmative action, timestamp and withdrawal status, then trace a selected withdrawal through relevant systems and processors. Do not create a consent test where the activity does not rely on consent.

## 4. Consent-specific checks where consent is relied upon

For each consent-based purpose, the live test should check:
- Clear, specific and informed request.
- Unambiguous affirmative action.
- Purpose-specific record and timestamp.
- Link between the individual, notice version and purpose.
- Withdrawal route and ease of withdrawal.
- Downstream action by relevant systems and processors after withdrawal.
- Evidence that processing stops unless another applicable legal requirement or permitted use supports continued processing.

Section 6(6) addresses cessation after withdrawal and is scheduled to commence on 13 May 2027. Section 6(9), which commenced on 13 November 2026, concerns Consent Manager registration, not withdrawal.

## 5. Required follow-up

The privacy/legal owner should:
1. Confirm the purposes and exact processing condition for each activity.
2. Confirm which activities rely on consent.
3. Confirm whether any Section 7 permitted use is relied upon and document the specific clause and facts.
4. Complete a Rule 3 notice mapping for each relevant collection channel before readiness sign-off.
5. Confirm the control design for withdrawal and processor coordination.

**Conclusion:** T-02 has a limited version-comparison result. T-03 remains pending legal-owner confirmation. No statutory breach is concluded.
