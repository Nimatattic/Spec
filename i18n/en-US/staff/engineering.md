---
title: Engineering and Open Source Conduct
description: Code and repository discipline, open source compliance, dependency introduction and the handling of engineering credentials.
order: 23
---

# Engineering and Open Source Conduct

This page applies to all personnel of Nimatattic engaged in design, development, testing, operations and technical support, and sets requirements for code and repository discipline, open source compliance, dependency introduction and engineering credentials. Delivery standards on the product side are set out separately in [Design Handoff and Acceptance](../product/deliverables.md).

## Code and repository discipline

- Every repository must have a clearly identified owner; the owner is responsible for the branch strategy, review requirements and release cadence.
- The main branch must be protected and must not be pushed to directly. All changes must enter through a pull request and have at least one reviewer who is not the author.
- Commit messages must state what changed and why; descriptions carrying no information such as "fix" or "update" must not be used.
- Keys, tokens, private keys, production configuration, real personal data and build artifacts must not be committed; the repository must have its ignore rules configured in the initial commit.
- Force-pushing to rewrite the history of a shared branch must not be used; where cleanup is genuinely required, all collaborators must first be notified and the owner's consent obtained.
- Branches must be deleted after merging; long-lived feature branches must be synchronized with the main branch periodically.
- Abandoned code must be deleted; commented-out dead code must not be kept long term as a backup in case it is "needed later".

## Code review

- Reviewers must actually read the change and must not approve without looking at it.
- Review comments must point to a specific location and a specific problem and state the expected fix; a bare "optimize this a bit" must not be given.
- The author must respond to every review comment: accept and revise, or explain why not. Silent omission must not be used.
- Changes involving authentication, payment, permissions, data processing and external interfaces must be countersigned by the owner of the corresponding area.
- Review approval is completed before the code is merged; merging first and reviewing afterwards must not be used.

## Open source compliance

Before introducing any third-party code, asset or tool, the license type must first be confirmed.

| License type | Typical licenses | Use requirement |
|---|---|---|
| Permissive | MIT, Apache-2.0, BSD | May be used commercially and distributed in closed source, provided copyright notices and license texts are retained |
| Weak copyleft | LGPL, MPL-2.0 | May be linked and used; modifying the library itself must be released as open source under its original license |
| Strong copyleft | GPL, AGPL | Must not be used directly in closed-source products; where genuinely required, Legal Review must be obtained with a written conclusion |
| Non-commercial / restrictive | Custom licenses, CC-NC | Must not be used by default; each case must be reviewed by legal |

Requirements:

- Every repository must maintain a dependency list, and the license type must be stated in the pull request that introduces a new dependency.
- Copyright notices, license texts and author attribution in third-party code must not be removed.
- The company's closed-source code must not be incorporated into a strong copyleft project in any form.
- Releasing the company's own code as open source must first be authorized, with the license type made explicit; the process is in [Contributing](../contributing.md).
- Using public assets (icons, fonts, images, datasets) is subject to the same requirements; "found it online" must not be used as an excuse.

## Dependencies and supply chain

- Introducing a dependency must state its purpose; a project that is actively maintained and from a trusted source should be chosen.
- Dependency versions must be pinned; floating version ranges must not be used in production builds.
- Dependency vulnerability alerts must be handled periodically; a high-severity vulnerability must be fixed within a deadline after assessment, or a written mitigation provided.
- Dependencies must not be installed from unofficial sources, personal mirrors or addresses of unknown origin.
- Binary packages, cracking tools or scripts of unknown origin must be refused when they are to be introduced, and the owner must be notified.

## Engineering credentials

- Development, test and production environments must use different credentials, and they must not be reused across environments.
- Local development uses personal or sandbox credentials; production credentials must not be downloaded to a local machine.
- Credentials must be injected through the key management method designated by the company and must not be hard-coded into source code, configuration files or images.
- Logs and error reporting must not output complete credentials; where output is genuinely required, only a locatable prefix may be output.
- Once a credential is suspected of being exposed, it must be rotated immediately and handled under the security incident process in [Information and Data Security](./information-security.md).

## Data and environments

- Production data must not be used directly for development and testing; de-identified or synthetic data must be used.
- Access to test environments must also be controlled; permissions must not be opened up merely because it is "not production".
- Before a change goes to production, it must go through a release process that can be rolled back, with the rollback method and the responsible person made explicit.
- Unreviewed changes must not be executed manually in production; an emergency change must have its record and review added afterwards.

## Automation and tooling

- Automated checks (formatting, static analysis, testing, dependency scanning) may be introduced, but their results must not be treated as a substitute for review.
- Automation scripts must not contain company credentials; where credentials are required, they should be injected through environment variables or key management.
- An auxiliary script written by an individual that is to be used long term must be brought under repository management and reviewed; it must not remain scattered in a personal directory over the long term.

## Common exceptions

| Situation | Permitted | Explanation |
|---|---|---|
| Force-pushing to overwrite your own commits on a personal branch | May | Provided the branch is not used by anyone else |
| Introducing an MIT-licensed utility library | May | Retaining the copyright notice is sufficient |
| Skipping review and merging directly to meet a deadline | Must not | An emergency follows a review added afterwards with the reason recorded |
| Exporting the production database locally to troubleshoot | Must not | De-identified data must be used, or the work done in a controlled environment |
| Quoting an open source project's code snippet in documentation | License-dependent | The source and license must be attributed; strong copyleft projects require Legal Review |

## Self-check list

- [ ] My repository has not committed credentials, personal data or build artifacts.
- [ ] I have confirmed the license type of every dependency I introduced and recorded it in the dependency list.
- [ ] My change has been reviewed by at least one person who is not the author.
- [ ] I have responded to every review comment.
- [ ] The environment credentials I use are isolated from production credentials.
- [ ] I know that the first action on a credential leak is rotation, not deletion.

## Related standards

- [Information and Data Security](./information-security.md): data classification, account and endpoint requirements.
- [Code of Conduct](./code-of-conduct.md): use of company assets and conflicts of interest.
- [Design Handoff and Acceptance](../product/deliverables.md): review and acceptance criteria for deliverables.
- [Contributing](../contributing.md): the process for submitting content to this site and to company open source projects.
