# 2. Process Walkthrough and Data Mapping

## 2.1 Walkthrough narrative

A customer starts an onboarding request through the provider's mobile application. The customer enters identity and contact information and submits the required verification documents. The application sends the information to the customer management system. A document verification provider receives the required documents through a controlled interface. After verification, the onboarding team reviews the result and activates the service.

This process walkthrough is included to demonstrate how data collection, use, sharing, storage and retention can be documented during an assessment. It is not a client process record.

## 2.2 Data-flow map

| Step | Activity | Personal data involved | System / recipient | Control questions |
|---|---|---|---|---|
| 1 | Customer enters details | Name, contact details, identity details | Mobile application | What notice is shown? Which fields are mandatory? |
| 2 | Documents submitted | Identity document and verification attributes | Mobile application | Is collection limited to what is needed? |
| 3 | Application creates record | Customer and onboarding details | Customer management system | Is the transfer protected? Is the record linked to the right customer? |
| 4 | Verification requested | Required identity data and documents | Verification provider | What data is shared? What instructions and contract terms apply? |
| 5 | Verification result received | Result, status and exception details | Customer management system | Who can view and change the result? |
| 6 | Staff review and activation | Customer record and verification status | Onboarding team | Is access role-based? Is the decision traceable? |
| 7 | Record retained or deleted | Onboarding record and supporting documents | Internal systems and provider | What retention trigger applies? How is deletion confirmed? |

## 2.3 Example inventory entry

| Field | Demonstration entry |
|---|---|
| Record ID | DI-001 |
| Business process | New customer onboarding |
| Process owner | Head of Customer Onboarding |
| Purpose | Establish and activate a customer account |
| Individuals | Prospective and new customers |
| Personal data | Name, contact details, identity details, verification result |
| Collection source | Customer |
| Collection channel | Mobile application |
| Systems | Mobile application; customer management system |
| External recipient | Identity verification provider |
| Provider role | To be confirmed from actual service instructions and decision-making facts |
| Access | Approved onboarding roles; provider access as defined by service |
| Retention trigger | To be confirmed against approved schedule and applicable requirements |
| Deletion | Internal deletion workflow and provider deletion process |
| Open questions | Confirm retention period, backup treatment and provider deletion evidence |

## 2.4 Walkthrough questions and responses to validate

| Question | What the process owner says in this example | Auditor follow-up |
|---|---|---|
| Which data is collected? | Identity and contact details plus documents required for verification | Compare with application fields and actual sample records |
| Why is it collected? | To establish the account and complete verification | Obtain approved purpose and processing-condition analysis |
| Who receives it? | Onboarding team and verification provider | Trace interface and contract |
| How long is it retained? | According to the retention schedule | Obtain schedule and identify the trigger |
| Who can access it? | Approved onboarding staff | Obtain access population and role matrix |

A process-owner statement is a lead for testing, not proof by itself. I validate it against documents and operating evidence.

## 2.5 Reconciliation checks

I would reconcile the process map against:

- Application field list.
- Customer management system data dictionary.
- Interface and integration inventory.
- Vendor register and executed contract.
- Access role matrix.
- Retention schedule and deletion workflow.

Any mismatch is recorded as an open question and resolved before I finalise the inventory or finding.
