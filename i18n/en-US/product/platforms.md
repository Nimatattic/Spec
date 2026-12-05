---
title: Platform Differences and Adaptation
description: Platform matrix, breakpoints and layout strategy, input-method differences, performance budgets, and the criteria for cross-platform consistency.
order: 17
---

# Platform Differences and Adaptation

**Scope**: applies to product interfaces released on two or more platforms, or that must adapt to different input methods. General visual and interaction clauses are in [Appearance and Design Language](./design-language.md) and [Interaction Patterns](./interaction.md); this page covers only the differences.

## 1. Platform Matrix

Every product must have its platform matrix filled in before launch; a platform not listed is not promised:

| Platform | Input method | Minimum supported width | Commitment level |
|---|---|---|---|
| Desktop Web (recent Chrome, Edge, Safari, Firefox) | Pointer and keyboard | 1024 | Full support |
| Tablet Web | Touch and keyboard | 768 | Full support |
| Mobile Web | Touch | 360 | Core flows only |
| Desktop client | Pointer and keyboard | 1024 | Full support |
| Embedded WebView pages | Touch | 360 | Core flows only |

- Platforms that are not promised must not appear in marketing or documentation;
- Browser support covers the last two major versions; end-of-life versions are not promised;
- A new platform requires the input method and minimum width to be settled before interfaces are designed.

## 2. Breakpoints and Layout

| Breakpoint | Range | Layout strategy |
|---|---|---|
| Compact | Under 600 | Single column, primary action pinned to the bottom or top |
| Medium | 600 to 1023 | Mostly single column, secondary content collapsible |
| Wide | 1024 to 1439 | Two columns, sidebar collapsible |
| Ultra-wide | 1440 and above | Content centred with a maximum width, never stretched indefinitely |

- Layout changes must occur only at breakpoints and must not jump because copy got longer or shorter;
- The number of steps for the same feature should be consistent across breakpoints; mobile must not split it into more required steps;
- At the compact breakpoint, tables must offer a card layout or column hiding; the primary action must not depend on horizontal scrolling;
- Hidden information must remain accessible; essential explanations must not be deleted merely because the screen is narrow.

## 3. Input Method Differences

| Capability | Desktop | Touch | Requirement |
|---|---|---|---|
| Hover tooltips | Yes | No | Important information must not live only in a tooltip |
| Context menu | Yes | Long press | Long press must provide an equivalent entry |
| Keyboard shortcuts | Yes | May be unsupported | Shortcuts must not be the only entry |
| Multi-finger gestures | May be supported | Yes | Must not be the only way to perform a core action |
| Precise dragging | Yes | Difficult | A non-dragging alternative must be provided |

## 4. Platform Visual Differences

- Typography uses each platform's system font stack; the same font file must not be forced everywhere;
- System-level controls (date picker, file picker, scrollbars) should use native platform implementations; custom ones must not break native behavior;
- Safe areas and status bar heights must come from platform-provided variables; pixel values must not be hard-coded;
- Pixel densities of 1×, 2×, and 3× must be provided, and icons should use a vector format;
- Native back gestures and swipe-to-go-back must be preserved and must not be swallowed by horizontal swipe areas inside the page.

## 5. Performance Budget

| Metric | Budget |
|---|---|
| Time to interactive on first screen (medium network) | No more than 3 seconds |
| Response per operation (local computation) | No more than 100 ms |
| Transfer size of the first page load (compressed) | No more than 1.5 MB |
| A single content image | No more than 500 KB, long edge no more than 2000 pixels |
| Long lists | More than 100 items must be rendered in batches |

- Performance budgets are measured on real devices and constrained networks, not only on the development machine;
- An interface that exceeds its budget must come with an optimisation plan or an explicit waiver record;
- Skeletons and placeholders must not be used to hide slow loading, see [Interaction Patterns](./interaction.md).

## 6. What Cross-Platform Consistency Means

Consistency means the same operation has the same result and feedback meaning — not identical pixels:

- Must be consistent: terminology, button copy, state meaning, error handling, data formats;
- May differ: control appearance, motion details, navigation placement, system-level gestures;
- Must not differ: the same operation producing different business results on different platforms.

## 7. Adaptation Review and Regression

Adaptation is not a one-off: any change affecting layout, input, or network requests must regress the following items.

| Change that triggers a regression | What must be regressed |
|---|---|
| Adding or modifying a breakpoint | Main flows and table behavior at all four breakpoints |
| Adding user-visible copy | Truncation and wrapping at the compact breakpoint |
| Modifying a form | Visible area after the touch keyboard opens, and reachability of the submit button |
| Modifying assets | First-screen size and whether image long edges exceed the budget |
| Modifying navigation | Conflicts between native back gestures and in-page swipes |

Regression records are retained together with acceptance records, see [Design Handoff and Acceptance](./deliverables.md). Adaptation supported only by screenshots from the development machine, with no verification on real devices, counts as incomplete.

## Self-check

- [ ] The platform matrix is filled in and the commitment level matches actual support
- [ ] Main flows work at every breakpoint with no layout jumps
- [ ] Information carried by hover and the context menu has equivalent entries on touch platforms
- [ ] Safe areas and pixel density use platform variables
- [ ] Performance budgets are measured on real devices and met
- [ ] Terminology and state meaning are consistent across platforms

## Related Standards

- [Appearance and Design Language](./design-language.md): font fallback and spacing scale
- [Accessibility and Readability](./accessibility.md): zoom, touch targets, and screen reader differences
- [Components and States](./components.md): how components differ across platforms
- [Design Handoff and Acceptance](./deliverables.md): acceptance conditions for multi-platform deliverables
