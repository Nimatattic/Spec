---
title: Components and States
description: Component naming, anatomy, state matrix, and change process, plus the rules for reuse, extension, and deprecation.
order: 13
---

# Components and States

**Scope**: applies to every reusable interface unit in product interfaces, including base controls, composite blocks, and page templates. Visual values are in [Appearance and Design Language](./design-language.md) and interaction behavior is in [Interaction Patterns](./interaction.md).

## 1. Component Layers

Components are split into three layers by reuse scope; reuse across layers must go through review:

| Layer | Scope | Examples | Change approval |
|---|---|---|---|
| Base component | Site-wide, no business semantics | Button, input, select, tag | Design System Maintenance Group |
| Composite component | Reused across products, light business semantics | Data table, filter bar, stat card | Design System Maintenance Group plus the Product Owner |
| Business component | Within a single product | Order summary, approval timeline | The design owner of that product |

- Base components must not carry business copy or business APIs;
- Before a business component is reused by a second product, it must be assessed for promotion to a composite component;
- Source code of base components must not be copy-pasted into private forks; extensions must use supported interfaces.

## 2. Naming Rules

- Component names are short English names built from a noun plus an optional qualifier, such as `Button`, `TextInput`, `DataTable`;
- Variant names describe purpose rather than appearance: write `primary`, `danger`, `ghost`, never `red`, `big`;
- State names are the eight standard ones — `default`, `hover`, `focus`, `active`, `disabled`, `loading`, `error`, `selected`; synonyms must not be invented;
- In Chinese documentation the English name is given at first mention and the same name is used throughout; see [UI Copy and Terminology](./writing.md).

## 3. Component Anatomy

Every component must define the following parts explicitly and list them in its documentation:

1. Structure: root container, required children, children that may be omitted;
2. Size: the available size steps with their padding and font sizes;
3. States: the state set defined by this page;
4. Interaction: behavior on click, hover, focus, and keyboard;
5. Accessible name: where the text read by screen readers comes from;
6. Constraints: maximum length, minimum width, number of icons allowed.

A component missing any of these is incomplete and must not enter the reuse library.

## 4. State Matrix

Taking a button as an example, the state matrix must be filled in for every cell; empty cells must not be left:

| State | Background | Text | Border | Cursor | Keyboard |
|---|---|---|---|---|---|
| default | Primary | paper | None | Pointer | Focusable |
| hover | Darkened primary | paper | None | Pointer | Focusable |
| focus | Primary | paper | 2-pixel focus ring | Pointer | Must be visible |
| active | Further darkened primary | paper | None | Pointer | Fires once |
| disabled | Low-opacity slate | slate | None | Disabled | Not focusable |
| loading | Primary | paper | None | Wait | Must not fire twice |
| error | seal | paper | None | Pointer | Focusable |
| selected | Primary outline | Primary | 2 pixels | Pointer | Announced as selected |

Rules:

- States must be distinguishable not only by color but also by border, icon, or copy; see [Accessibility and Readability](./accessibility.md);
- Every combination (such as disabled with focus) must have an explicit conclusion; by default such a combination must not occur;
- A click during loading must not produce a second request;
- Switching states must not cause layout shift.

## 5. Reuse and Extension

| Need | Correct approach | Must not be used |
|---|---|---|
| An existing component lacks one icon slot | Extend through a slot or property | Copy the source and modify it |
| Appearance differs | Use design tokens or a supported variant | Override internal structure with outer styles |
| Business-specific logic | Compose base components inside a business component | Write business decisions into a base component |
| One-off need | May be built in place, but must be marked | Quietly becoming a second component with the same name |

Extension interfaces must be forward compatible: a new property must not change existing default behavior, and removing or renaming one counts as a breaking change.

## 6. Change and Deprecation

- Breaking changes must include migration notes and at least one version of parallel support;
- A deprecated component is first marked `deprecated` with a replacement named, then removed in the next major version;
- References must be confirmed at zero before removal; “delete first, patch later” must not happen;
- Every component change is recorded in the [Change Log](../changelog.md) with its affected scope.

## 7. Component Documentation Template

Every component that enters the reuse library must have a short document with a fixed structure; a missing field counts as incomplete:

```yaml
name: Button
layer: base            # base | composite | business
variants: [primary, secondary, danger, ghost]
sizes: [sm, md]
states: [default, hover, focus, active, disabled, loading, error, selected]
a11y_name_source: visible label
keyboard:
  - Enter triggers
  - Space triggers
constraints:
  max_icon: 1
  min_width: 72
```

The fields in this template map one-to-one to the six anatomy items in Section 3. When a variant or state is added, the document changes first and the implementation second, so that implementation never runs ahead of documentation.

## Self-check

- [ ] Components sit in the right layer and base components carry no business semantics
- [ ] Names and state names are within the sets defined on this page
- [ ] All six anatomy items exist and the state matrix has no empty cells
- [ ] Focus and disabled behavior is explicit and causes no layout shift
- [ ] Extensions use supported interfaces, with no style piercing
- [ ] Breaking changes have a parallel period and migration notes

## Related Standards

- [Appearance and Design Language](./design-language.md): color, type, spacing, and radius tokens
- [Interaction Patterns](./interaction.md): the four states and feedback cadence
- [Design Handoff and Acceptance](./deliverables.md): component handoff and review
- [Platform Differences and Adaptation](./platforms.md): the same component on touch and pointer devices
