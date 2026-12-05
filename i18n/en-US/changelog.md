---
title: Change Log
description: Versions, effective status, major changes, and repeals of the standards center.
order: 91
---

# Change Log

This page records version changes of the Nimatattic Standards center, so that readers can confirm which version they are citing. Scope: everyone who needs to judge whether a clause is current, trace the reason for a change, or prepare to cite a standard.

## Recording Rules

- Only revisions that have passed review and been published enter this page; discussions in progress stay in the submission record and are not registered in advance.
- Each substantive revision is registered as one row, stating the version, date, affected scope, major changes, and status.
- Pure layout adjustments, link fixes, and typo corrections do not take a separate row; they are folded into the next revision note for the same period.
- Dates appear only in the tables in the body. Page metadata provides no date field; the footer shows the build time and must not be taken as the effective date of a clause.
- Repealed clauses are not deleted from the history; the table marks the repealing version and the page containing the replacement clause.
- One row describes one release batch only. Several similar changes merged on the same day are recorded in one row.

## Version Lifecycle

A clause passes through the following states from proposal to the end of its application. The status is marked on this page by the standard owner, and readers rely on this page only:

| Status | Meaning | What readers should do |
|---|---|---|
| Draft | Proposed but not reviewed; no binding force | Do not rely on it; comments may be raised |
| In review | Proposed text exists and comments are being collected | Preliminary work against the proposed text is possible, but no external commitment may be made |
| Effective | Published and binding | Apply the corresponding version |
| In transition | The new version is effective and existing objects are still in the remediation period | New objects follow the new version; existing objects follow the transition arrangement |
| Repealed | The clause no longer applies | Switch to the replacement clause and stop citing it |

A status change must be completed in the same release as the page change. A clause announced as effective only in discussion, without an update to this page, is not effective.

## Version Numbering

The site uses a two-part major.minor numbering scheme:

- **Major version**: a change that alters mandatory requirements, restructures the standard categories, repeals a group of clauses, or requires existing objects to be remediated.
- **Minor version**: adding a clause that does not conflict, clarifying wording, or adding examples and terms, without changing existing obligations.

Version numbers only increase, never decrease, and are not skipped. When the major version is raised, the record must state the transition period and the actions required; without a transition arrangement, the release process is not complete.

## Revision History

| Version | Date | Affected scope | Major changes | Status |
|---|---|---|---|---|
| v1.0 | 2026-12-05 | Site-wide | Established the standards center, published the first versions of the product standards, staff conduct standards, and partner standards, together with the glossary and contribution process | Effective |

## Pending Changes

There are currently no reviewed changes awaiting publication. Submitted changes still under review are not listed here; to track progress, consult the commits and review records in the repository.

A pending change must not be written into the table above and must not modify page clauses in advance. Publication completes the page update, version registration, and status switch in one pass, avoiding an intermediate state in which "the page has changed but the record has not".

## Repeal and Replacement

When a clause is repealed, add a record in the following format so that readers do not continue to cite withdrawn content:

| Repealed clause | Page | Replacement clause | Transition period | Effective version |
|---|---|---|---|---|
| None | None | None | None | None |

A replacement clause must point to a specific page and section; a placeholder such as "to be decided later" is not accepted. Where there is no replacement clause, state why the clause no longer applies and what readers should do instead.

When a clause is repealed, check three kinds of citation at the same time: links from other standard pages, quotations in external material, and references in partnership contracts. The first two are handled by the standard owner; contract references are confirmed by Legal Review, which decides whether a supplementary agreement is needed.

## Record Maintenance

The change log is maintained by the standard owner; the Site Maintainer is responsible only for layout and links. Three conventions apply: append only, never delete a historical row; when a registration error is found, add a correction note rather than quietly editing the old row; and a cross-category release is consolidated by the initiator into one record, so that one batch does not produce several contradictory version numbers.

The record must be understandable to a reader who did not take part in the discussion. Change notes must not use internal abbreviations or project codes; where necessary, give the corresponding page title in parentheses. For changes affecting external partners, state the notification method in the note so that it can be traced later.

## How Readers Confirm a Version

1. Find the most recent "Effective" or "In transition" record on this page and note its version number.
2. Open the page being cited and check whether its clauses fall within that version's scope.
3. When citing, state "version number + page title + section", for example "v1.0 · Interaction Patterns · Feedback".
4. If a page's content does not match the record on this page, the record on this page prevails; report the discrepancy under the contribution process.

A version number is not marketing information and must not be used for external promotion. When introducing the standards center externally, state the current version and its effective scope.

## How to Propose a Revision

Any reader may propose a revision. The process is: first describe the current state and the problem, then give the proposed text and affected scope, and finally submit it for review under [Contributing and Submitting](./contributing.md). Once accepted, the standard owner updates the corresponding page and registers the new version on this page.

A revision that crosses categories, changes mandatory requirements, or affects external partners must also be confirmed by the 〔Governance Group〕. Version registration and page changes must be completed in the same release; the page must not be changed first and the record added afterwards.

## Self-check

| Item | Pass condition |
|---|---|
| Version number | Increases by major.minor with no skipped numbers |
| Date | Written in the table in the body and matching the release date |
| Scope | The affected pages or categories are listed |
| Change note | It shows what changed and what readers must do |
| Status | Marked as effective, repealed, or in transition |
| Repeal handling | A replacement clause and transition period are given, or the reason for ending application is stated |
| Consistency | This page's records, page clauses, and navigation entries are updated together |

## Related Standards

- [About This Site](./about.md): general rules for versions, effectiveness, and repeal.
- [Contributing and Submitting](./contributing.md): how a revision is submitted and reviewed.
- [Nimatattic Standards](./): the entry point to the standards center.
