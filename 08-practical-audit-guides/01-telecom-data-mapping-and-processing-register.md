# Telecom Data Mapping and Processing Register

## Objective

Build a reliable view of where personal data enters the organisation, why it is used, where it moves, who can access it, which third parties receive it and how long it is kept.

A processing register or RoPA-style inventory is a useful audit and governance tool. The DPDP Act does not simply import the GDPR Article 30 RoPA requirement by using the same label. I check the actual duties under the DPDP Act and Rules. A structured inventory supports the organisation in understanding its processing, notices, security, retention, rights handling and vendor oversight; it should not be described as a standalone DPDP statutory RoPA requirement unless a separate applicable law or direction requires it.

## 1. Start with the business process

For a telecom service provider, I would not start by asking IT for a list of databases and assume that this is the full inventory. I would identify the business processes first.

Typical processes to consider:

- New customer connection and KYC.
- SIM activation and account management.
- Billing, payments and collections.
- Customer support and complaint handling.
- Network operations and service quality.
- Marketing and customer communications.
- Fraud prevention and security monitoring.
- Employee and contractor administration.

These are scoping prompts, not an assertion that every organisation performs each activity in the same way.

## 2. Trace one process end to end

**Worked process: new customer connection**

| Mapping point | Questions I would ask | Evidence to request |
|---|---|---|
| Collection | What data is collected, from whom and through which channel? | Application form, app screens, KYC process |
| Notice | What privacy information is shown at collection? | Notice version, screen capture, approval record |
| Purpose | Why is each data item needed? | Process requirement, purpose statement |
| Processing condition | Is the activity based on consent or a specific permitted use under Section 7? | Consent flow or documented Section 7 analysis |
| Systems | Which applications and databases receive the data? | Application architecture, data-flow diagram |
| Access | Which roles can view or change the data? | Role matrix, access review |
| Sharing | Which internal teams and external processors receive it? | Interface list, vendor register, contracts |
| Retention | What event starts the retention period, and which law or purpose supports it? | Retention schedule, legal hold rules |
| Deletion | How is data deleted from live systems, exports and backups? | Deletion workflow, job logs, exception records |
| Ownership | Who is accountable for the process and the inventory entry? | Process owner confirmation |

## 3. Validate the inventory

I compare three views:

1. **Business view:** What the process owner says happens.
2. **Document view:** What policies, notices, contracts and process documents say should happen.
3. **System view:** What application records, interfaces, access reports and selected logs show.

I investigate differences rather than copying one source into the register. For example, a vendor may appear in the contract register but not in the process owner's data-flow description. That difference needs clarification.

## 4. Questions for process owners

- What personal data do you collect or receive?
- Which individuals does it relate to?
- What is the exact business purpose for each use?
- Is any data collected from another team or external source?
- Which systems store or use it?
- Who can access it?
- Is it shared with another entity or processor?
- What notice or communication is provided?
- What event triggers the end of the retention period?
- How do you know deletion has taken place?
- Who updates this information when the process changes?

## 5. Sampling and validation

I would select a small number of processes based on risk, then trace selected records across the process. For example, one customer onboarding journey can be traced from collection through system entry, access, sharing and retention.

The sample should be selected from a known population where possible. I record the population, selection method, sample period, items checked and any limitation. I do not claim that a small sample proves every record is correct.

## 6. What I record

For each processing activity, I capture:

- Process and accountable owner.
- Data principal category and personal data categories.
- Purpose and applicable processing condition.
- Collection source and channel.
- Notice or consent reference, where relevant.
- Systems, storage and access roles.
- Internal recipients and external processors.
- Cross-border processing, where relevant.
- Retention trigger and approved period.
- Deletion method and evidence.
- Last validation date and unresolved questions.

The [data inventory template](../04-audit-toolkit/data-inventory-template.csv) is the working register. The organisation's legal and operational teams should confirm the entries.

## 7. Common audit observations to watch for

- Business teams maintain separate spreadsheets with conflicting information.
- The inventory lists systems but does not explain purposes or data flows.
- A process owner cannot identify external recipients.
- Retention periods are stated without a trigger or business/legal rationale.
- Deletion is described in a policy but there is no execution evidence.
- New applications or vendors are not reflected in the inventory.

These are areas to test, not pre-decided findings.
