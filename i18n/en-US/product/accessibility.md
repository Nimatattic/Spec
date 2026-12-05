---
title: Accessibility and Readability
description: Hard requirements and verification methods for contrast, keyboard reach, focus management, semantic structure, zoom, and screen readers.
order: 14
---

# Accessibility and Readability

**Scope**: applies to every user-facing interface, including internal admin consoles and features used only by employees. The clauses on this page must not be waived; other standards may be departed from during review, this page may not.

## 1. Readability Baseline

| Item | Must reach |
|---|---|
| Contrast of body text against background | At least 4.5:1 |
| Large text (18 pixels and above, or 14 pixels bold) | At least 3:1 |
| Non-text elements such as icons, borders, and shape boundaries | At least 3:1 |
| Body font size | At least 15 on desktop, at least 16 on mobile |
| Line height | At least 1.5 times the font size |
| Text zoomed to 200% | Content is not clipped or overlapping, and main tasks need no horizontal scrolling |

- Low-opacity grey text must not be used for secondary information; secondary information must still be readable;
- Text inside images must not be the only information carrier; key information must also exist in the page text;
- Color must not be the only distinguishing means: a state must also be expressed by text, icon, or position.

## 2. Keyboard Reach

- Every interactive element must be reachable with Tab, in an order that matches the visual order;
- Focus must always be visible; the focus ring must be at least 2 pixels wide and must not simply be removed with `outline: none`;
- Positive `tabindex` values must not be used to reorder focus; non-interactive elements must not enter the Tab sequence;
- Composite controls (dropdowns, tabs, date pickers) must support arrow keys between options, Esc to close, and Enter to confirm;
- When a layer opens, focus moves into it; when it closes, focus returns to the trigger; modal layers must trap focus inside;
- After a route-level page change, focus should move to the new page heading or to the start of the main content region.

## 3. Semantics and Screen Readers

- Native semantic elements should be used: a button must be a button and a link a link; clickable containers must not replace them;
- Every form control must have an accessible name that matches its visible label; a placeholder must not be the only name;
- Icon buttons must provide a readable name, and decorative icons must be hidden from assistive technology;
- Tables must use real headers with declared row and column relationships; layout tables must not carry data;
- Dynamically updated regions use a live region, and success and error messages must be announced by screen readers;
- The document language must be declared at page level; a Chinese page must not be marked with an English language tag.

## 4. Touch and Pointer

| Item | Requirement |
|---|---|
| Minimum clickable target size | 24×24 pixels; primary actions should be 44×44 |
| Spacing between adjacent clickable targets | At least 8 pixels |
| Gestures | Core tasks must not require multi-finger gestures |
| Information carried by hover | Must be equally available on focus or tap |

## 5. Motion and Timing

- The system reduce-motion preference must be respected;
- Content must not flash more than three times per second;
- Auto-playing audio and video must be pausable;
- Auto-advancing carousels or countdowns must offer a pause, with at least 5 seconds per step.

## 6. Common Defects and Their Rulings

The practices below are always treated as defects in review; “common in the industry” is not a reason to keep them:

| Practice | Problem | Fix |
|---|---|---|
| Removing the focus ring because it “looks cleaner” | Keyboard users lose their position entirely | Keep a 2-pixel focus ring, or use a custom style that is equally visible |
| An icon button as the only control with no name | Screen reader users cannot identify it | Add an accessible name and hide the icon from assistive technology |
| Using color to mark required and optional fields | Users with color vision deficiency cannot tell | Add a text marker such as “required” |
| Focus stays on the page background after a dialog opens | Keyboard users operate content that is covered | Move focus into the dialog and trap it there |
| Errors shown only by a red input border | Neither screen reader nor color-deficient users receive the message | Add text and announce it |
| Table headers or notes carried by images | Blurry when zoomed and unreadable by assistive technology | Use real text and semantic headers |

## 7. Verification Methods

The following verification must be completed before handoff, with the results recorded in the 〔Design Review Record〕:

1. Walk the main flow end to end with the keyboard only; the mouse must not be used;
2. Confirm states are still distinguishable by icon and text when color differences are removed;
3. Check the main flow with text zoomed to 200%;
4. Read the main flow with a screen reader and confirm every control is identifiable;
5. Scan contrast and accessible names with automated tools; tool output does not replace a manual walkthrough.

```mermaid
graph LR
  A["Submit for review"] --> B["Keyboard walkthrough"]
  B --> C["Contrast and zoom checks"]
  C --> D["Screen reader walkthrough"]
  D --> E{"All pass"}
  E -->|"No"| F["Return for fixes and repeat"]
  E -->|"Yes"| G["Record conclusion and release"]
```

## Self-check

- [ ] Body text contrast is at least 4.5:1 and non-text elements at least 3:1
- [ ] Every interaction is completable by keyboard and the focus ring is clearly visible
- [ ] Form controls all have accessible names and errors can be announced
- [ ] Main flows still work with text zoomed to 200%
- [ ] Motion respects the reduce-motion preference and nothing flashes
- [ ] Touch target sizes and spacing meet the thresholds
- [ ] Verification results are recorded, with both tool scans and manual walkthroughs done

## Related Standards

- [Appearance and Design Language](./design-language.md): color tokens and focus ring styling
- [Interaction Patterns](./interaction.md): interaction constraints for errors and confirmation
- [Components and States](./components.md): accessible names and state announcements in components
- [Platform Differences and Adaptation](./platforms.md): screen reader and zoom differences across platforms
