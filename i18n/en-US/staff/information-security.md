---
title: Information and Data Security
description: Data classification, account and device management, storage and transmission requirements, and the path for responding to security incidents.
order: 22
---

# Information and Data Security

This page applies to all information and data that members of Nimatattic encounter in their work, and sets requirements for data classification, account and device management, storage and transmission, and response to security incidents. Boundaries for exchanging data with partners are set out separately in [Data Sharing and Security Boundaries](../partners/data-sharing.md).

## Data classification

All information must be classified when it is created or received; the classification determines the subsequent storage, transmission and sharing requirements.

| Level | Definition | Typical examples | Storage requirement |
|---|---|---|---|
| Public | Formally released to the public, or unconditionally disclosable | Website content, published product documentation | No special restriction |
| Internal | For use within the company only | Internal standards, meeting minutes, scheduling plans | Within company account systems |
| Restricted | Disclosure would cause material loss | Customer contracts, quotations, unreleased feature designs | Encrypted storage, under least privilege |
| Confidential | Disclosure would cause serious loss or legal liability | Bulk personal information, keys, production credentials | Encrypted storage, item-by-item approval, access logs kept |

Classification principles:

- Where the classification is unclear, it must be treated at the higher level until it is determined.
- Data may be escalated by aggregation. Where a single record is Internal but a bulk compilation can reconstruct personal information or commercial intelligence, the aggregated result must be treated as Restricted or above.
- Classification is the responsibility of the data owner, not something the user may downgrade unilaterally. Downgrading the classification must have the written consent of the data owner.

## Accounts and credentials

- One person, one account; accounts must not be shared. A service account that genuinely must be shared must be registered by the Security Owner, with its scope of use and rotation period limited.
- Passwords must meet the length and complexity requirements of the company password policy, must not be reused across systems, and must not be written on notes, in chat records or in code comments.
- Services for which multi-factor authentication must be enabled include: code hosting, cloud consoles, production jump hosts, mail and office suites.
- Credentials (API keys, access tokens, database passwords, certificate private keys) must not enter code repositories, ticket bodies, screenshots or logs. Where they already have, they must be revoked and rotated immediately and handled as a security incident.
- When a member leaves or transfers, the accounts and tokens in their name must be recovered or transferred by the direct manager before the handover is complete, and no usable old credential may be retained.
- On detecting abnormal account activity (login from an unusual location, action not performed by the member, permissions unexpectedly elevated), the member must change the password immediately and report to the Security Owner.

## Devices and endpoints

- Endpoints that handle Restricted data and above must be configured by the company, with disk encryption, screen lock and automatic updates enabled.
- Personal devices may be used only for Public and Internal data; accessing internal systems from a personal device must go through the access method designated by the company.
- Endpoints must not install software, browser extensions or cracking tools of unknown origin, and company-issued security policies must not be disabled.
- Where a device is lost, stolen or suspected to be compromised, it must be reported immediately, and the Security Owner assesses whether remote wipe and credential rotation are required.
- External storage media must be approved by the Security Owner before being connected to a company device; unregistered removable storage must not be used in areas where confidential data is processed.

## Storage and transmission

- Restricted data and above must be stored in the systems designated by the company, and must not be left in personal cloud drives, personal mailboxes, temporary directories or local download folders.
- Transmitting Restricted data and above must use an encrypted channel approved by the company; raw data files must not be sent directly through instant messaging tools.
- Before data is sent externally, the recipient and purpose must be confirmed, and approval must be completed under [Data Sharing and Security Boundaries](../partners/data-sharing.md).
- Data used for testing and demonstration must be de-identified; production data must not be copied directly into a test environment.
- Media produced by printing, photocopying and screenshots is managed at the same level as the data, must be destroyed after use, and must not be thrown into ordinary waste bins.

## Access and least privilege

- Access requests must state the purpose and duration and be granted under least privilege; access is reclaimed automatically at expiry without renewal.
- Members must not view data unrelated to their duties, even where it is technically accessible.
- Bulk export, bulk querying and cross-system data joining must have a stated purpose and a retained record.
- Access audits are organized periodically by the Security Owner; access unused for a long period must be reclaimed.

## Security incident response

On discovering or suspecting a security incident (data leak, credential exposure, lost device, system intrusion, misdirected data), proceed in the following order:

1. **Contain immediately**: disconnect the affected device from the network, revoke the relevant credentials and withdraw the misdirected content. Do not assign blame or investigate the cause first.
2. **Report immediately**: report to the Security Owner and the direct manager immediately after discovery, stating the time, the data level and scope involved, and the measures already taken.
3. **Preserve evidence**: do not delete logs, empty the recycle bin or reinstall the system; where this is genuinely required, obtain the Security Owner's consent first.
4. **Cooperate with handling**: provide information as required by the Security Owner, do not disclose incident details externally, and do not contact media or customers on your own.
5. **Review and improve**: after the incident is handled, the member should take part in the review and implement the improvement actions.

Concealing or delaying the report of a security incident causes more serious consequences than the incident itself, and is handled under [Reporting, Appeals and Handling](./reporting.md).

## Common exceptions

| Situation | Permitted | Explanation |
|---|---|---|
| Sending Internal meeting minutes from a personal mailbox | May | The recipient's identity must be confirmed, and no Restricted content may be included |
| Keeping a customer list in a personal cloud drive as a backup | Must not | Restricted data must remain within company systems |
| Pasting an error log into a ticket to troubleshoot | Content-dependent | It must first be de-identified, with tokens, personal information and internal addresses removed |
| Temporarily granting administrator access to a colleague | Must not | An access request must be filed stating the duration |
| Putting de-identified sample data into product documentation | May | The sample must not be traceable to a real subject |

## Self-check list

- [ ] All data I handle has been classified, and I treat it at the higher level when unclear.
- [ ] My accounts use unique passwords, and multi-factor authentication is enabled on critical systems.
- [ ] My code, tickets and screenshots contain no credentials or personal information.
- [ ] Disk encryption and screen lock are enabled on my endpoint.
- [ ] I know what to do first in a security incident and whom to report it to.
- [ ] I hold no access that has expired without being reclaimed.

## Related standards

- [Code of Conduct](./code-of-conduct.md): general requirements for the use of company assets and devices.
- [Engineering and Open Source Conduct](./engineering.md): credential management and dependency security in code.
- [Data Sharing and Security Boundaries](../partners/data-sharing.md): approval and boundaries when providing data externally.
- [Reporting, Appeals and Handling](./reporting.md): the consequences of concealment and the reporting path.
