---
title: Data Sharing and Security Boundaries
description: Baseline rules for data classification, sharing approval, access control, cross-border transfer and leakage handling in external partnerships.
order: 33
---

# Data Sharing and Security Boundaries

This page applies to all situations in which Nimatattic provides data to an external organization (data sharing), opens system access to it, or receives data from a partner, including interface integration, joint operations, outsourced development and managed operations.

## 1. Data Classification and Sharing Principles

Data classification in data sharing follows the four-level scheme in [Information and Data Security](../staff/information-security.md): Public, Internal, Restricted and Confidential. The names and definitions on that page prevail; this page only specifies the sharing preconditions for each level. Classification determines the approval level and the technical measures; where it is unclear, the higher level must be applied.

| Level | Content examples | Sharing precondition |
|---|---|---|
| Public | Published documents, public product introductions | No approval required; handled under the publication process |
| Internal | Unpublished processes, organizational information and other internal business data | Business Owner approval, confidentiality arrangements signed |
| Restricted | Customer information, contract terms, unpublished business data | Security owner and Legal Review; minimized provision |
| Confidential | Keys, credentials, source code, production environment access | **Must not** be shared; where sharing is genuinely required, confirmed by the 〔Governance Group〕 under the exception process, with scope and term limited |

Three principles that must not be conceded:

- **Minimum necessary**: provide only the data fields and time range necessary for the purpose of the partnership; whole tables or whole databases **must not** be provided.
- **Purpose limitation**: data may be used only for the purpose agreed in the contract; it **must not** be used for the partner's product training, resale or other customers.
- **Traceability**: every sharing must have a list, an approval and a receipt record, able to answer “who obtained what and when”.

## 2. Preconditions for Sharing

Before providing any non-public data to a partner, all of the following must be in place:

1. A signed contract and a data sharing annex stating the data items, purpose, term, storage location and destruction method.
2. A completed security assessment covering the partner's access control, log retention and incident response capability.
3. The data recipient, the users and the re-sharing restrictions clearly defined; the partner **must not** be allowed to pass data to its subcontractors.
4. The transmission method determined; Restricted data and above **must not** be transmitted through personal email, instant messaging tools or unauthorized cloud drives.

Where any item is missing, data must not be shared; in an emergency, the Security Owner may approve a written exception with a limited validity period.

## 3. Access Control

- System integration must use independent service accounts and least privilege; personal accounts of employees **must not** be reused.
- Credentials must be delivered through agreed channels and rotated periodically; they **must not** be hard-coded in code, documents or configuration samples.
- Partner access must be logged: record the accessor, time, object and result; logs must be kept for no less than 6 months.
- When a partnership ends or personnel change, permissions must be recovered within the period stated in the partnership agreement, and no later than the end of the partnership or the departure of the person.
- Production environment access **must not** be opened to partners; where it is genuinely required, it must go through a jump host, approval and full audit.

## 4. Receiving Data and Reverse Exchange

Data provided by a partner to Nimatattic is subject to the same rules on this page:

- Its lawful source and the necessary authorization must be confirmed, with a written statement.
- The purpose and retention period must be clarified; it **must not** be used beyond scope.
- When data quality or compliance problems are found, use must be suspended and reported; it **must not** be repaired independently and then used.

## 5. Cross-border and Third Parties

Where data export, an overseas entity or an overseas cloud service is involved, a compliance assessment must be completed and a written conclusion obtained before sharing, reviewed by Legal. While the assessment is incomplete, data **must not** be transmitted, and “put it in the test environment first” must not be used to circumvent this.

Where a partner acting as a data processor uses a subcontractor to process data, this is treated as a new sharing object and must be approved separately and listed in the data list.

## 6. Security Incident Handling

On discovering or suspecting data leakage, unauthorized access or credential exposure, handle the matter in the following order:

1. Block immediately: suspend the relevant accounts, interfaces or sharing channels.
2. Report: after discovery, immediately report to the Security Owner and the Business Owner; **must not** negotiate privately to conceal the matter.
3. Preserve evidence: keep logs and related records, and avoid overwriting them.
4. Notify: Legal and the Brand Owner decide whether and how to notify the partner and the affected parties.
5. Review: produce an incident report with corrective measures and owners.

Specific information security discipline is in [Information and Data Security](../staff/information-security.md).

## 7. Common Exceptions

- **Public data interface**: an interface that provides only Public information does not constitute sharing of Restricted or higher data, but it must be rate-limited and the caller recorded.
- **Joint troubleshooting**: during incident handling, read-only permissions may be opened temporarily; after handling they must be recovered immediately and the approval completed retroactively.
- **Regulatory reporting**: reporting to a competent authority in accordance with law follows Legal's opinion and is not subject to the approval process in this section, but must be kept on file.

## Self-check

- [ ] Data is classified as Public, Internal, Restricted and Confidential, and Restricted or higher data has completed the corresponding review.
- [ ] The data sharing annex states the data items, purpose, term and destruction method.
- [ ] Independent service accounts and least privilege are used, and credentials are not hard-coded.
- [ ] Access logs are kept for no less than 6 months.
- [ ] There is no cross-border transfer or subcontracting, or the corresponding assessment is complete.
- [ ] The incident handling process and contacts have been communicated to those concerned.

## Related Standards

- [Information and Data Security](../staff/information-security.md): data classification (Public through Confidential), account and endpoint requirements.
- [Contracts, Intellectual Property and Brand Licensing](./contracts.md): data and confidentiality clauses must be written into the contract.
- [Engineering and Open Source Conduct](../staff/engineering.md): credential and dependency management in interface development.
- [Change, Exit and Audit](./exit.md): return and destruction of data when a partnership exits.
