---
title: About This Site
description: The positioning of the standards center, its scope, tone levels, conflict handling, and exception process.
order: 1
---

# About This Site

This page explains what the Nimatattic Standards center is, what it governs, how to read its clauses, and which process applies when an exception arises. Scope: every reader who cites clauses from this site, and every standard owner who must judge whether a clause applies.

## Positioning and Boundaries

The standards center is the single public source of Nimatattic standards texts. Where the same requirement is written both here and in project documentation, this site is the baseline; project documentation may be more detailed, but must not be looser. The site does not take on three responsibilities:

- It does not replace legal advice. Contract interpretation, intellectual property ownership, and the legality of personal information handling are always referred to Legal Review.
- It does not replace project documentation. Schedules, resources, concrete implementation plans, and acceptance records belong to the project, not to the standards.
- It does not collect sensitive data. Real customer information, contract amounts, host addresses, credentials, and staff personal information must not be written into this site.

## Scope and Governance Structure

The three sets of standards cover product, staff, and external cooperation respectively. They share one terminology, one tone scale, and one revision process; a category is maintained by its standard owner, and cross-category matters are coordinated by the 〔Governance Group〕.

![Scope and governance structure](/img/governance.svg)

| Name | Type | Responsibility / purpose | Boundary |
|---|---|---|---|
| Standards Owner | Role | Interpret the clauses of the category, receive exceptions, initiate revisions, organize review | Does not decide cross-category policy alone |
| 〔Governance Group〕 | Role | Confirm cross-category revisions, repeals, and major exceptions; rule on disputes | Does not make legal judgements in place of Legal |
| Site Maintainer | Role | Maintain the directory, links, navigation, and build configuration | Does not change the substance of clauses |
| Legal Review | Role | Give opinions on contracts, intellectual property, data, and compliance | Does not decide product design details |
| 〔Design System Maintenance Group〕 | Standing role | Under the product standards, maintain components, tokens, and the appearance baseline; review token additions and removals, component deprecation, and breaking changes; archive the 〔Design Review Record〕 | Does not decide product business scope or schedules |
| 〔Design Review Record〕 | Written record | The formal record of design handoff and acceptance conclusions, corresponding to the deliverable checklist in [Design Handoff and Acceptance](./product/deliverables.md); archived by the 〔Design System Maintenance Group〕 | The record is not itself an approval, and does not replace legal or security opinions |

Roles are always written as role names, never individual names; record names are marked with 〔〕 to distinguish them from roles. When personnel change, only the holder of the role is updated; the force of the clauses does not change.

## Tone Levels

The site uses only four tone words, with fixed meanings that do not vary from page to page:

| Level | Meaning | Consequence of departure | Typical phrasing |
|---|---|---|---|
| Must | Mandatory; no default exception | Treated as a nonconformity; remediation required | "Complete the self-check before submission." |
| Should | Default requirement; departure permitted with reasons | The reason must be stated and recorded; without a record it is a nonconformity | "UI copy should use the active voice." |
| May | Permitted option | Not adopting it is not a violation | "A comparison screenshot may be attached." |
| Must not | Prohibited requirement | No reason constitutes a waiver | "Credentials must not be committed to a public repository." |

When using these four levels, observe the following rules:

- Do not mix in vague words. "Suggest", "as far as possible", and "preferably" are not standard usage; when a preference genuinely needs expressing, write it as "may" and state the conditions.
- One sentence expresses one level only. Avoid stacked forms such as "should, as far as possible, must".
- Conditions and exceptions are written inside the clause, not implied by a footnote or parentheses. When an exception needs approval, state who approves it and where it is recorded.
- When the same requirement appears on different pages, the wording must be consistent; the page where it is first defined prevails, and other pages cite it without rewriting.

Clauses stated with "must" and "must not" do not admit an oral waiver; where compliance is genuinely difficult, follow the exception process in the next section.

## Conflicts and Precedence

When requirements are inconsistent in several places, they are judged in the following order, with earlier items taking precedence:

1. Laws, regulations, regulatory requirements, and mandatory standards.
2. Contract clauses and external commitments confirmed by Legal Review.
3. The standards on this site.
4. Internal project arrangements and team habits.

A project may set stricter requirements than this site, but must not lower its baseline. When two pages on this site conflict, the corresponding standard owner confirms the answer; a cross-category conflict is submitted to the 〔Governance Group〕 for a ruling, and the ruling must be fixed in the change log rather than explained only in a chat group.

## Versions, Effectiveness, and Repeal

- A clause takes effect on the date it is registered in the [Change Log](./changelog.md). A change that is not registered has no force.
- A revision generally does not apply retroactively to deliverables already completed and accepted; a revision involving security, data, or legal risk may require existing objects to be remediated within a transition period.
- Repealing a clause requires stating the replacement clause and the transition period. Where there is no replacement clause, state the reason the clause no longer applies.
- "Last updated" on a page comes from the repository commit time and does not represent the separate effective date of a clause; the change log prevails.

## Exceptions and Waivers

An exception to a "must" or "must not" clause must be applied for in writing and must include at least: the objects and scope, the specific clause that cannot be met, the reason, the risk and compensating measures, the period, and the review date. Approval rules are as follows:

- Product exceptions are approved by the product standard owner; where accessibility or user data is involved, written opinions from the relevant owners must also be obtained.
- Staff conduct exceptions are confirmed jointly by the staff standard owner and the HR role; where information security is involved, they must be reviewed by the Security Owner.
- Partnership exceptions are confirmed jointly by the partner standard owner and Legal.
- Exceptions that cross categories, or whose period exceeds one version cycle, are submitted to the 〔Governance Group〕 for confirmation.

An exception must have a period and expires automatically; an extension requires a new application. Exception records are not published on the site and are retained by the standard owner under internal process. An exception must not become a de facto new standard; when the same kind of exception recurs, a clause revision should be initiated.

## Self-check

| Item | Pass condition |
|---|---|
| Applicability | The applicable category is confirmed, and whether a more specific project arrangement exists |
| Tone | The consequences of "must", "should", "may", and "must not" can be distinguished |
| Conflict handling | Judged in precedence order; legal and contract matters have gone to Legal Review |
| Exception procedure | There is a written application, a period, an approver, and a review arrangement |
| Citation | The page and section are given; nothing is quoted out of context |

## Related Standards

- [Nimatattic Standards](./): the entry point and reading paths for the three categories.
- [Glossary](./glossary.md): definitions of the standards, baseline, exception, and other terms on this page.
- [Change Log](./changelog.md): versions and effective status.
- [Contributing and Submitting](./contributing.md): how revisions are proposed and reviewed.
