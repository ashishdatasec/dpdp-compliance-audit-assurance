# 3. Evidence Register and Validation

## 3.1 Evidence register

The evidence references and descriptions below form a portfolio workpaper set. They demonstrate how evidence is indexed and linked to control tests; they are not client evidence or extracts from a client repository.

| Evidence ref | Evidence requested / received | Source | Period / version | Validation performed |
|---|---|---|---|---|
| EV-001 | Mobile onboarding screen and privacy notice | Product owner | Version 3.2 | Compared displayed notice with approved copy |
| EV-002 | Approved privacy notice | Privacy team | Version 3.2 | Checked owner, approval and effective date |
| EV-003 | Processing-condition assessment | Privacy / Legal | Current version | Checked purpose-by-purpose rationale and approval |
| EV-004 | Sample onboarding records | Application owner | November 2026 | Traced five selected records to the process |
| EV-005 | Application data-field list | Product owner | Export dated 2 Dec 2026 | Compared fields with process map |
| EV-006 | System access listing | Application owner | Extract dated 2 Dec 2026 | Checked source, date, population and role details |
| EV-007 | Access review record | Information Security | Q4 2026 | Checked reviewer, scope and exception follow-up |
| EV-008 | Vendor due diligence and risk review | Procurement | Current file | Checked completion and approval |
| EV-009 | Executed vendor agreement and data terms | Procurement / Legal | Current agreement | Checked service, instructions, confidentiality, security and exit terms |
| EV-010 | Retention schedule | Records owner | Version 2.1 | Checked approval, trigger and period |
| EV-011 | Deletion job report | Application owner | November 2026 | Checked job status, failures and selected record references |
| EV-012 | Vendor deletion confirmation | Vendor owner | Not provided as at assessment cut-off | Recorded as unavailable; follow-up and deletion-trigger confirmation remain pending |

## 3.2 Evidence validation record

For every evidence item, I check:

- **Authenticity and source:** Who supplied it, and can the source be identified?
- **Completeness:** Does it cover the full population or only a filtered extract?
- **Relevance:** Does it relate to the process, system, entity and period under review?
- **Currency:** Was it the version in force during the period being tested?
- **Consistency:** Does it agree with other evidence and process-owner explanations?
- **Traceability:** Can the selected sample be traced to the source record?
- **Integrity:** Are there signs that the file or extract is incomplete or altered?

For system extracts, I also record the query or report name, extraction parameters, filters, time zone where relevant, record count, preparer and any reconciliation performed.

## 3.3 Evidence gap handling

For EV-012, the vendor deletion confirmation was not provided in the demonstration scenario.

I would:

1. Record the original request and date.
2. Confirm the correct vendor owner and contract contact.
3. Ask whether the confirmation exists in another repository.
4. Check whether another reliable record can support the same control objective.
5. Confirm whether the vendor currently holds in-scope data and whether a deletion event was actually triggered.
6. Record the limitation if evidence remains unavailable.
7. Avoid stating that the vendor failed to delete data unless evidence supports that conclusion.

## 3.4 Evidence-to-test traceability

| Test ref | Evidence used | What the evidence supports |
|---|---|---|
| T-01 | EV-004, EV-005, EV-008, EV-009, EV-010, EV-012 | Process/data-flow reconciliation and unresolved retention/provider deletion details |
| T-02 | EV-001, EV-002 | Comparison of displayed and approved notice versions |
| T-03 | EV-003, EV-004 | Review of purpose-by-purpose processing-condition records |
| T-04 | EV-006, EV-007 | Selected account access and periodic review |
| T-05 | EV-008, EV-009, EV-012 | Vendor due diligence, contract terms and missing deletion confirmation |
| T-06 | EV-010, EV-011 | Retention trigger and selected internal deletion records |

## 3.5 Evidence log fields for a live engagement

The working evidence log should include reference, description, request date, receipt date, provider, period, version, storage location, confidentiality classification, test reference, status, reviewer and follow-up. Client evidence should remain in the approved secure engagement repository, not in this public GitHub portfolio.
