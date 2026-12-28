# Consent, Retention and Individual-Rights Testing

## Legal timing note

The DPDP Act and Rules have phased commencement. As at 28 December 2026, most substantive duties discussed in this guide, including Sections 4–17 and Rules 3, 5–16, are scheduled to commence on 13 May 2027. A readiness assessment may test whether controls are being prepared, but must not report those future requirements as current statutory breaches. Check the legal criteria matrix and latest Gazette notifications for the assessment date.

## 1. Consent and processing condition

I first identify which processing activities rely on consent and which rely on a specific permitted use under Section 7. I do not assume that every activity must use consent. Section 7 is a defined set of permitted uses; it is not a general GDPR-style legitimate-interests basis. In particular, Section 7(d) is limited to fulfilling a legal obligation to disclose information to the State or its instrumentalities. I do not treat every statutory obligation as a blanket basis for all related processing.

For processing based on consent, I check whether the request is clear, specific, informed, unconditional and unambiguous, and whether it is supported by clear affirmative action. I also check whether the data and purpose are limited to what is necessary for that purpose.

### Practical test

| Step | What I do | Evidence |
|---|---|---|
| Identify the flow | Select a relevant customer journey or processing activity | Process map, application screen |
| Check the notice | Compare the notice with the actual data and purpose; map to Section 5 and Rule 3 when applicable | Notice version, screen capture |
| Check the choice | Confirm that the action represents a clear affirmative choice | Consent interface, configuration |
| Trace the record | Select consent records and trace them to the customer and purpose | Consent log, timestamp, purpose code |
| Test withdrawal | Submit or trace a withdrawal and check whether it is handled | Withdrawal record, workflow, system status |
| Check downstream impact | Confirm that relevant processors and systems receive the change | Integration log, processor instruction |

A checkbox that is pre-selected, bundled with unrelated purposes or not linked to a clear record needs further investigation. The conclusion depends on the actual flow and applicable requirements.

## 2. Withdrawal of consent

Where consent is the basis, I check whether withdrawal is as easy as giving consent. I then trace what happens after withdrawal. Under the DPDP Act, the specific duty to cease processing and cause processors to cease after withdrawal is in Section 6(6), which is scheduled to commence on 13 May 2027. Section 6(9), which commenced on 13 November 2026, concerns registration of Consent Managers; it is not the withdrawal provision.

Questions include:

- Is the withdrawal request authenticated appropriately?
- Is the request linked to the correct individual and purpose?
- Which systems and teams receive the instruction?
- Are relevant processors instructed to stop processing?
- Is any continued processing supported by another applicable legal requirement or a specific permitted use?
- Is the outcome recorded and communicated?

I do not assume that withdrawal means every record must be erased immediately. Other legal requirements or a separate permitted basis may need to be considered by the organisation's legal team.

## 3. Retention and deletion

I test whether the organisation has defined retention periods and whether those periods are applied in practice.

### Practical test

1. Obtain the approved retention schedule.
2. Identify the event that starts the retention period, such as account closure or completion of a transaction.
3. Select records that have passed the applicable retention period.
4. Check whether a legal hold or other approved exception applies.
5. Trace the selected records through the deletion or disposal process.
6. Review system logs, job reports, tickets or other evidence of completion.
7. Check how backups, exports, archives and processor-held copies are addressed.
8. Map each retention rule to the exact applicable law and purpose.

**Important DPDP distinction:** Section 8(7) and Rule 8 contain erasure and retention requirements, but they do not create one universal retention period for every organisation and every record. Rule 8(1) applies to the specific classes of Data Fiduciaries and corresponding purposes in the Third Schedule. Rule 8(3) is limited to the purposes in the Seventh Schedule: specified State use for national security, State functions or legally required disclosures, and assessment for notifying a Significant Data Fiduciary. It is not a universal one-year retention rule for all private-sector processing. Separately, Rule 6(1)(e) requires at least one year retention of relevant logs and personal data for its stated security-safeguard purposes: detecting unauthorised access, investigation, remediation and continued processing. This is not a blanket one-year retention period for every customer record. Check the exact rule, purpose, commencement date and other applicable laws before recommending deletion.

### Questions to ask

- Who approves the retention period?
- Is the period linked to a business purpose or a specific legal requirement?
- Does the retention schedule identify the applicable law and trigger?
- How are expired records identified?
- Is deletion automated or manual?
- Who reviews failed deletion jobs?
- How are legal holds recorded and released?
- How does the organisation confirm deletion by processors?
- What evidence is retained to show that deletion took place?

A policy that says data is deleted after a period is not, by itself, evidence that deletion happened.

## 4. Individual-rights request handling

I review the organisation's process for receiving, assigning, verifying, tracking and responding to requests from individuals.

Possible tests:

- Select requests from the request register.
- Trace receipt date, identity checks, request type and assigned owner.
- Check the response and closure evidence.
- Review any rejection or extension rationale, where applicable.
- Check whether the request required action by a processor or another team.
- Verify that the register is complete by reconciling it to available intake channels.

The applicable rights, response timelines and exceptions must be checked against Sections 11–14 and Rule 14, including their commencement status and the organisation's actual circumstances. Do not apply GDPR response deadlines to a DPDP assessment.

## 5. Evidence to request

- Privacy notice versions and approval records.
- Consent wording, interface screenshots and configuration.
- Consent and withdrawal logs.
- Retention schedule and supporting approvals.
- Deletion job reports, tickets and exception logs.
- Legal hold records.
- Processor deletion confirmations.
- Individual-rights procedure and request register.
- Selected request files with personal data protected.

## 6. How I report the result

I distinguish between:

- **Effective:** The control is suitably designed and the selected operating evidence supports that it is working.
- **Partially effective:** Some parts work, but a confirmed gap or exception remains.
- **Ineffective:** Evidence shows that the control is absent or not operating as required.
- **Not tested / Not applicable:** The reason and limitation are recorded.

I record the sample, evidence references, exceptions and basis for the conclusion. I do not infer a population-wide failure from one unexplained exception without further work.
