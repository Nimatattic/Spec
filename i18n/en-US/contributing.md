---
title: Contributing and Submitting
description: How to propose a standard revision, write a page, pass review, and complete publication.
order: 92
---

# Contributing and Submitting

This page sets out the channels for submitting content to the standards center, the material requirements, the review responsibilities, and the conditions for publication. Scope: everyone who proposes a revision, writes a page, or takes part in review.

## Ways to Participate

The standards center's texts are kept in a Git repository, and changes are made through submission and review. There are three ways to take part:

- **Raise a problem**: point out a missing, conflicting, outdated, or unclear clause. The problem should state the applicable situation, the current practice, and the desired outcome.
- **Submit a change**: provide a mergeable text change directly, with the reason for the change and its affected scope.
- **Take part in review**: as a standard owner or an affected party, give a written opinion on the necessity, feasibility, and impact of a change.

Clauses must not be changed orally outside the repository channel. Urgent security matters do not follow this process; they go through the incident reporting path in the information security standards.

## Change Types and Review Requirements

| Type | Typical examples | Review requirement | Version impact |
|---|---|---|---|
| Editorial correction | Typos, broken links, formatting errors | Confirmed by one maintainer | No separate release |
| Clause clarification | Wording adjustments that do not change obligations, added examples | Confirmed by the corresponding standard owner | Minor version |
| New or changed obligation | New "must" or "must not" clauses, raised requirements | Reviewed by the standard owner and affected parties | Major or minor version |
| Repeal of a clause | Deleting a whole section, replacing an old requirement | Proposed by the standard owner and confirmed by the 〔Governance Group〕 | Major version |
| Assets and layout | Image replacement, directory and navigation changes | Confirmed by the Site Maintainer | No clause change |

When a case is uncertain, treat it as the next higher level. Changes involving personal information, data sharing, contracts, or intellectual property must obtain a written opinion from Legal or the Security Owner before they are merged.

## Page Writing Requirements

When adding or modifying a page, observe the following hard requirements:

- The first line of the file is a delimiter line of three hyphens, and page metadata uses only the eight fields title, description, order, hidden, draft, banner, bannerTitle, and contributors.
- The first heading in the body is an H1 and is identical to the title in the page metadata.
- Internal links use relative .md paths, with ../ across directories; do not write absolute links containing the base path, and do not link to pages that do not exist.
- Images use absolute paths beginning with /img/, with files placed under the public directory; do not reference images that are not provided.
- Do not use raw HTML, footnotes, definition lists, or an automatic table of contents; when a placeholder is needed, use full-width brackets such as 〔host〕, not angle brackets.
- Every code block states its language; do not write build scripts that will be executed.
- Every page contains a one-sentence scope, clauses in sections, and a self-check list, with the body kept between 1,500 and 4,000 characters.
- Do not invent real customers, contract amounts, host addresses, internal network information, or staff personal information; where an internal decision is uncertain, write that it is confirmed by the 〔Governance Group〕 under the process.

Use terms according to the [Glossary](./glossary.md) and tone according to the four-level definitions in [About This Site](./about.md); do not invent new levels or synonyms.

## Text Style

Standard texts prioritize enforceability over completeness:

- One sentence expresses one requirement; split long sentences. Put conditions before the requirement so that readers do not discover the premise at the end of a sentence.
- Use concrete actions instead of abstract judgements. Write "check the three links before submission", not "pay attention to link quality".
- Examples illustrate structure only; do not introduce real customers, amounts, or internal codes. When a placeholder is needed, use "Example Product A" or "Example Supplier B".
- Keep terms consistent within a page; do not mix "user", "customer", and "end user".
- For statements involving law, contracts, or data, state that they are reviewed by Legal Review; do not reach conclusions on your own.

## Submission and Review Process

1. **Submit the problem**: describe the background, the pages involved, the desired change, and its affected scope. Discuss one topic at a time.
2. **Submit the change**: create a branch from the latest version and address one topic per submission; the commit message must state what changed and why.
3. **Self-check**: work through this page and the self-check list on each affected page, confirming links, images, metadata, and length.
4. **Review**: the corresponding standard owner reviews the change; where it crosses categories or involves an external partner, add the opinions of affected parties. Respond to every review comment; do not skip any silently.
5. **Merge and publish**: after review passes, merge the change, update the [Change Log](./changelog.md), and confirm that the pages are accessible. Merge authority follows the repository's current protection rules; authors must not merge normative changes they submitted themselves.
6. **Notify**: for revisions that affect external partners or change mandatory requirements, the standard owner notifies the relevant teams and states the transition period.

Factual questions raised in review should be answered with verifiable material; when agreement cannot be reached, submit the matter to the 〔Governance Group〕 for a ruling, and record the ruling in the change log or clause notes rather than leaving it in the discussion thread.

## Disputes and Escalation

- Disagreement about how a clause is understood: the corresponding standard owner explains first; if that does not resolve it, submit the matter to the 〔Governance Group〕.
- Objection to a review conclusion: state the reasons in the review record and request a re-review; without a re-review, the change is treated as not passed.
- A clause found to conflict with law or a contract: stop applying the clause, refer the matter to Legal Review, and inform the standard owner.
- A security or data risk: report it under the incident process and do not disclose details in a public submission.

## Self-check

| Item | Pass condition |
|---|---|
| Single topic | One submission addresses one describable problem |
| Metadata | Fields are within the whitelist, order is a number, and the H1 matches the title |
| Links | Internal links are relative .md paths and target pages exist |
| Images | Absolute /img/ paths are used and the files are present under public |
| Tone | Only must, should, may, and must not are used, with their defined meanings |
| Length | The body is between 1,500 and 4,000 characters, with a scope statement and a self-check list |
| Privacy | No real customers, amounts, addresses, credentials, or personal information |
| Record | The change log is updated, and the version number matches the change type |

## Related Standards

- [About This Site](./about.md): tone levels, conflict handling, and the exception process.
- [Glossary](./glossary.md): the unified terms used when submitting text.
- [Change Log](./changelog.md): version registration and repeal requirements.
- [Nimatattic Standards](./): the entry point to the standards center.
