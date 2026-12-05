---
title: Supplier and Outsourcing Management
description: Supplier selection, outsourcing initiation, process control for development and operations outsourcing, acceptance and performance assessment.
order: 34
---

# Supplier and Outsourcing Management

This page applies to all situations in which Nimatattic procures hardware, software, cloud services or professional services, and outsources work such as development, design, operations and customer service (outsourcing) to an external organization, including direct procurement and procurement through an integrator.

## 1. Supplier Onboarding

Supplier onboarding follows [Partnership Tiers and Onboarding](./engagement.md) and additionally verifies the following:

- The supplier has a business scope and qualification certificates matching the products supplied.
- The supplier can provide stable delivery and after-sales capability, including response times and escalation channels.
- A cloud or hosting supplier must explain the data storage location, backup and destruction mechanisms.
- For hardware and software products, the open source components and licenses must be explained.

At least two usable suppliers should be maintained per category to reduce single-source risk; where only a single source is genuinely possible, the reason and the alternative must be stated in writing.

## 2. Outsourcing Initiation

Outsourcing is not “borrowing people in” but the procurement of defined deliverables. Initiation must answer four questions:

1. What is the deliverable: code, design files, documentation, operations service or staff augmentation.
2. What is the acceptance standard: functional scope, quality threshold, delivery format and time.
3. Where is the boundary: which systems, data and documents outsourced personnel may access.
4. How to exit: how to hand over if delivery is interrupted, quality is below standard or the partnership ends.

The outsourcing initiation document must contain the four items above; if any is missing, the work must not start.

## 3. Process Control for Development Outsourcing

| Stage | Requirement |
|---|---|
| Requirements and scope | The requirements document is confirmed by Nimatattic; changes follow the written process |
| Code ownership | Source code is hosted in a repository controlled by Nimatattic and delivered by milestone |
| Code quality | The agreed build, static analysis and test thresholds must be passed |
| Review | Key modules are reviewed by internal engineers; acceptance of the whole package must not be used |
| Documentation | Architecture notes, deployment notes and operations manuals are delivered with the code |
| Intellectual property | Ownership is agreed under [Contracts, Intellectual Property and Brand Licensing](./contracts.md) |

Where outsourced personnel access internal systems, independent accounts must be used and permissions recovered on schedule; internal accounts **must not** be shared, and production credentials **must not** be given to outsourced personnel for long-term holding.

## 4. Operations and Hosting Outsourcing

When hosting system operations, monitoring or infrastructure with an external organization:

- A service level agreement must be signed, specifying availability metrics, incident response time and compensation.
- Nimatattic must retain final control over configuration and data; **must not** rely entirely on the supplier's closed backend.
- Changes must be notified in advance and kept on file; emergency changes must be recorded retroactively within 1 working day.
- Supplier operations must have audit logs, and Nimatattic must be able to obtain them independently.

## 5. Acceptance and Assessment

Acceptance is carried out item by item against the deliverables; “it feels usable overall” **must not** replace acceptance. Acceptance records must include the acceptance items, the conclusion, outstanding issues and the correction deadline.

Supplier assessment is conducted at least once a year, covering:

| Dimension | Observation indicators |
|---|---|
| Delivery quality | Defect density, rework count, first-time acceptance rate |
| Delivery timeliness | Milestone achievement rate, response and fix duration |
| Collaboration | Communication efficiency, change responsiveness, documentation completeness |
| Compliance | Security incidents, data handling, completeness of authorization documents |

The assessment result is the basis for renewal, adjustment of share or exit; where two consecutive assessments fail, a replacement assessment should be initiated.

## 6. Cost and Settlement

Cost management for procurement and outsourcing must be traceable: budget, contract, order, acceptance and payment must correspond one to one; payment must not be made if any link is missing.

- The budget must be approved before procurement; an over-budget amount must be re-approved, and the budget **must not** be supplemented afterwards.
- Payment is conditional on the acceptance conclusion; payment **must not** be arranged on the basis of an invoice or the counterparty's payment reminder alone.
- Unit prices, discounts and settlement cycles must be fixed in the contract; a temporary adjustment must follow the change process in [Change, Exit and Audit](./exit.md).
- When a supplier's cumulative amount approaches the tier threshold, whether it triggers a tier increase must be assessed in advance.

A cost anomaly (such as duplicate invoicing or an amount inconsistent with the contract) should suspend payment and be checked; payment **must not** precede the check.

## 7. Management of Outsourced Personnel

Outsourced personnel who enter the office or access internal systems are managed as temporary members and must observe confidentiality and security requirements equal to those for employees.

- Identity verification, signing of the confidentiality agreement and a security briefing must be completed before entry; entry **must not** precede signing.
- An independent account must be issued per project; permissions are granted with the task scope and recovered when the task ends.
- Outsourced personnel **must not** access data, systems or documents unrelated to their deliverables; where access is genuinely required, separate approval is needed.
- Outsourced personnel **must not** communicate externally, sign documents or use the company brand on behalf of Nimatattic; external statements are made by the Business Owner.
- On leaving, equipment, access cards and accounts must be returned, and the Business Owner must confirm that no materials remain.

Where outsourced personnel violate confidentiality or security rules, the matter is handled under the contract, and the impact is assessed under the internal process in [Information and Data Security](../staff/information-security.md).

## 8. Common Exceptions

- **Emergency fault procurement**: to restore service, procurement may precede process completion; the completion deadline must not exceed 5 working days.
- **Open source and public-interest projects**: using a public open source project does not constitute a supplier relationship, but introduced code is still assessed under [Engineering and Open Source Conduct](../staff/engineering.md).
- **Related parties within the group**: related-party partnerships are subject to the same rules; the review may be replaced by internal functions, but the records must not be omitted.

## Self-check

- [ ] The supplier has completed onboarding verification, and the qualification and license documents are complete.
- [ ] The four elements of the outsourcing initiation are complete and approved.
- [ ] Source code is in a repository controlled by Nimatattic and delivered by milestone.
- [ ] Outsourcing accounts are independent, permissions are minimized, and a recovery time is agreed.
- [ ] The service level agreement contains availability metrics and compensation terms.
- [ ] Acceptance records and annual assessment records are filed.

## Related Standards

- [Partnership Tiers and Onboarding](./engagement.md): supplier tiers and onboarding assessment.
- [Contracts, Intellectual Property and Brand Licensing](./contracts.md): procurement contracts and ownership of results.
- [Engineering and Open Source Conduct](../staff/engineering.md): review and license requirements for outsourced code.
- [Information and Data Security](../staff/information-security.md): account and permission discipline for outsourced personnel.
