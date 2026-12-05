---
title: Design Handoff and Acceptance
description: Deliverable checklist, file organization and naming, review process, defect severity, and the conditions for acceptance and release.
order: 16
---

# Design Handoff and Acceptance

**Scope**: applies to every handoff step from design to release, involving our own teams, outsourced teams, and external design suppliers. Review is organised and recorded by the 〔Design System Maintenance Group〕.

## 1. Deliverable Checklist

A complete handoff must contain the following; a missing item is returned:

| Deliverable | Content requirements | Form |
|---|---|---|
| Screen designs | Cover every state and breakpoint, with sizes and spacing annotated | Editable source files and a read-only preview |
| Component mapping | Which existing component each interface element uses | Comparison table |
| Token references | Color, type, and spacing all reference token names, with no raw values | Comparison table |
| Interaction notes | Trigger conditions, state transitions, exceptional branches | Text and flow diagrams |
| Copy deck | All user-visible text, including empty and error states | Table |
| Asset files | Icons, illustrations, images, with multiple densities and dark versions | Original and exported formats |
| Accessibility record | Results of the keyboard walkthrough, contrast, and zoom checks | Record sheet |

- Screen designs must correspond one-to-one with the final implementation; states must not be omitted on the grounds that they can be “adjusted during implementation”;
- Sample data in deliverables must be placeholder data; real customer data or production data must not be used;
- Licensing scope for images and fonts must be confirmed, see [Contracts, Intellectual Property, and Brand Licensing](../partners/contracts.md).

## 2. File Organisation and Naming

- The handoff package is organised in three levels: product, version, page;
- File names use lowercase English with hyphens, never spaces, Chinese characters, or abbreviated dates;
- Version numbers use two parts, major.minor, such as `2.1`; the major version is raised only for breaking changes;
- Every handoff includes a readme stating the version, the changes, known issues, and open questions.

```text
Example handoff package structure
example-product/
  v2.1/
    pages/
      dashboard-default.png
      dashboard-empty.png
      dashboard-error.png
    tokens/
      token-usage.md
    specs/
      interaction.md
      copy-deck.md
    assets/
      icon-export.zip
    README.md
```

## 3. Review Process

```mermaid
graph LR
  A["Submit handoff package"] --> B["Completeness check"]
  B -->|"Missing items"| C["Return for completion"]
  B -->|"Complete"| D["Standards compliance review"]
  D --> E["Accessibility and copy review"]
  E --> F{"Blockers present"}
  F -->|"Yes"| G["Fix and review again"]
  F -->|"No"| H["Record conclusion and release"]
```

1. The completeness check is performed by the 〔Design System Maintenance Group〕; it looks for missing items only and makes no aesthetic judgement;
2. The standards compliance review judges item by item against [Appearance and Design Language](./design-language.md) and [Components and States](./components.md);
3. The accessibility and copy review is performed by the responsible owners, with conclusions following [Accessibility and Readability](./accessibility.md);
4. Where data display, permissions, or external content are involved, the 〔Security Owner〕 and Legal counter-sign;
5. All conclusions are written into the 〔Design Review Record〕, including participants, date, version, and open items.

Review must happen in the real environment or in a preview that matches it; judging interaction and performance from static designs alone is not acceptable.

## 4. Defect Severity

| Level | Definition | Handling time | Blocks release |
|---|---|---|---|
| P0 | Core flows cannot be completed, or there is a data or security risk | Immediately | Yes |
| P1 | Key flows work but are wrong, misleading, or have an obvious accessibility defect | Within one business day | Yes |
| P2 | Non-core defects, copy and formatting errors | Within the current version | No |
| P3 | Experience improvement issues | Scheduled for a later version | No |

- Severity is decided by the review group as a whole; the submitting party must not downgrade it on its own;
- A problem that recurs twice or more is raised one level;
- Every P0 and P1 must have clear reproduction steps and expected results.

## 5. Acceptance and Release

Acceptance is not “looks fine”; it is judged item by item against the following conditions:

- The deliverable checklist is complete and the review records are intact;
- No P0 or P1 remains open; every P2 has a version assigned;
- Every state, breakpoint, and platform difference is implemented and matches the handoff designs;
- Token references contain no raw values, and colors, type, and spacing match the standards;
- Accessibility verification has passed and the records are traceable;
- Copy has been re-reviewed and terminology matches the [Glossary](../glossary.md).

The release decision is confirmed jointly by the 〔Design System Maintenance Group〕 and the Product Owner; if either has not confirmed, the release has not been granted. A P0 found after launch is handled under the incident process, and the records are kept in the [Change Log](../changelog.md).

## 6. Outsourcing and External Suppliers

- Outsourced teams must use our tokens and component library and must not bring their own design system;
- Deliverables must include editable source files; images alone must not be submitted;
- Confidentiality and intellectual property clauses are reviewed by Legal, see [Supplier and Outsourcing Management](../partners/suppliers.md);
- When delivery quality falls short, it is handled under the contract; scope must not be changed through verbal agreement.

## 7. Record Retention and Traceability

Handoff and acceptance records are the only basis for later judging “why we decided this at the time”; they are retained as follows:

| Record | Content retained | Retention period |
|---|---|---|
| Handoff package | All screen designs and readme files from that handoff | Until one year after the product is retired |
| Review record | Participants, conclusions, open items, and owners | Same as above |
| Deviation record | Clause, reason, period, approver, and review date | Same as above |
| Defect record | Severity, resolution, and reproduction steps | Same as above |
| Accessibility conclusions | Method, executor, and conclusion | Same as above |

- Records must be kept in a shared team location; they must not exist only on personal devices or in chat history;
- Records must not contain real customer data, production logs, or internal addresses; when giving examples, rewrite them using the placeholder rules in [UI Copy and Terminology](./writing.md);
- Multiple handoffs for the same feature are archived by version, keeping historical versions for traceability;
- Handoff records related to external partnerships are archived in step with the requirements of [Supplier and Outsourcing Management](../partners/suppliers.md) and [Change, Exit, and Audit](../partners/exit.md).

## Self-check

- [ ] All seven deliverables are present and sample data is placeholder data
- [ ] File naming and directory structure follow the rules on this page
- [ ] Review records include participants, date, version, and open items
- [ ] No P0 or P1 remains open
- [ ] The implementation matches the handoff designs with no missing states
- [ ] Outsourced handoffs include editable source files and a licensing statement

## Related Standards

- [Product Standards Overview](./index.md): handling of deviations and waivers
- [Components and States](./components.md): component change and deprecation process
- [Accessibility and Readability](./accessibility.md): verification methods needed for acceptance
- [Contributing and Submitting](../contributing.md): how the standard clauses themselves are changed
