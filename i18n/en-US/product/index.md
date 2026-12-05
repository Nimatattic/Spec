---
title: Product Standards Overview
description: Scope of the product standards, the four pillars, tone levels, and the approval path for deviations and waivers.
order: 10
banner: /img/banner-product.png
bannerTitle: Product Standards Overview
---

# Product Standards Overview

**Scope**: this page is the entry point of the product standards. It applies to every product interface for which Nimatattic Network Technology (Guizhou) Co., Ltd. (Nimatattic) and its affiliated units hold the right to define interaction and appearance.

The product standards solve one class of problem: for the same action and the same state, on any product and any platform, what the user sees should say the same thing. They are not a list of aesthetic preferences but a set of decidable engineering constraints — where the text is vague, there is no rule.

## 1. What These Standards Cover

An interface falls under these standards when it satisfies all three conditions below:

- the interface is defined by us or by a team acting on our behalf;
- the user-facing flow, appearance, or copy is decided by us;
- the product is offered under the Nimatattic brand or the brand of an affiliated unit.

Boundary cases are handled as follows:

| Case | Applies | Note |
|---|---|---|
| Customer-owned branded interface | Partially | The interaction and accessibility clauses apply; colors and marks follow the contract and are reviewed by Legal |
| Third-party finished interface embedded in our product | Partially | The embedding contract (title, back, loading, error) applies; the internal interface does not |
| Internal admin console | Yes | The hard clauses on accessibility and information security are not waived on the grounds that only employees use it |
| Marketing landing pages and collateral | No | Governed separately by the brand standards; any form that carries product functionality still falls under these standards |
| Sample interfaces of the open platform or SDK | May be simplified | The brand layer may be omitted, but error messages and visible focus must not be omitted |

## 2. The Four Pillars and Reading Order

The product standards consist of seven pages, read in the order “define the language, then the behavior, then the handoff”:

| Page | Covers | Read it when |
|---|---|---|
| [Appearance and Design Language](./design-language.md) | Color, type, spacing, shape, motion, brand marks | Before drawing the first interface |
| [Interaction Patterns](./interaction.md) | Feedback cadence, loading, errors, confirmation and undo, navigation | While designing a flow or a state machine |
| [Components and States](./components.md) | Component naming, anatomy, state matrix, change rules | While reusing or adding a component |
| [Accessibility and Readability](./accessibility.md) | Contrast, keyboard, focus, semantics, zoom | On every interactive interface, before review |
| [UI Copy and Terminology](./writing.md) | Tone, buttons, error copy, terminology, formatting | While writing any user-visible text |
| [Design Handoff and Acceptance](./deliverables.md) | Deliverables, tokens, review, defect severity | During handoff and acceptance |
| [Platform Differences and Adaptation](./platforms.md) | Platform matrix, breakpoints, input methods, performance budget | When choosing launch platforms and adaptation scope |

These seven pages must not define the same thing twice. When one question is described on two pages, the more specific page takes precedence; if the two pages conflict, the case must be escalated under “Deviations and Waivers” on this page, and no one may decide it on their own.

## 3. Using the Tone Levels

Text on this site uses four words to express the strength of a requirement; the definitions are in [About This Site](../about.md). In the product standards they are applied as follows:

| Term | Meaning | Consequence of violation |
|---|---|---|
| must | Unconditional | Must not be released; acceptance fails outright |
| should | Default practice | May depart, but only with the reason and alternative recorded in the 〔Design Review Record〕 |
| may | Permitted option | Not doing it is not a defect |
| must not | Prohibited | Same as “must”; no waiver on grounds of schedule or cost |

Terms such as “recommended”, “where possible”, or “preferably” must not replace the four terms above. A rule that cannot be checked for compliance is not a rule.

## 4. Deviations and Waivers

A deviation is not a rubber stamp for exceptions but a bounded state with a scope, an expiry date, and an owner:

1. The requester states the clause being departed from, the reason, the affected scope, and the compensating measures;
2. The deviation is recorded in the 〔Design Review Record〕 with the product, version, and planned removal date;
3. The 〔Design System Maintenance Group〕 confirms it; where data or security is involved, the 〔Security Owner〕 counter-signs;
4. It expires automatically on the due date; any extension must go through review again.

The following three classes of clause must not be waived: keyboard reachability and visible focus for accessibility, the explicit statement of errors and dangerous operations, and display restrictions related to information security.

```mermaid
graph LR
  A["Deviation found"] --> B["Record clause and impact"]
  B --> C{"Security or data involved"}
  C -->|"Yes"| D["Security Owner counter-signs"]
  C -->|"No"| E["Design System Maintenance Group confirms"]
  D --> E
  E --> F["Effective for a limited period"]
  F --> G["Review on expiry"]
```

## 5. The Shortest Path Before Release

- [ ] Tokens checked against [Appearance and Design Language](./design-language.md); no hard-coded colors or font sizes
- [ ] Loading, error, empty, and disabled states completed against [Interaction Patterns](./interaction.md)
- [ ] Keyboard walkthrough and contrast check completed against [Accessibility and Readability](./accessibility.md)
- [ ] User-visible text reviewed against [UI Copy and Terminology](./writing.md)
- [ ] Deliverables and acceptance records complete, see [Design Handoff and Acceptance](./deliverables.md)

## Self-check

| Item | Pass condition |
|---|---|
| Scope | The product is confirmed to fall under these standards, and boundary cases have a written conclusion |
| Decidable clauses | Every constraint uses one of the four tone words; no vague wording |
| Page references | Every referenced standard page exists and the link is a relative .md path |
| Deviation records | Every deviation has a record, an owner, and an expiry date |
| Hard clauses | No waiver of accessibility and security clauses |

## Related Standards

- [About This Site](../about.md): the formal definitions of the tone levels and the revision process
- [Glossary](../glossary.md): terminology shared across pages
- [Contributing and Submitting](../contributing.md): how to add or change a product standard clause
