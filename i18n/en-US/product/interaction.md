---
title: Interaction Patterns
description: Decision rules for feedback cadence, loading and errors, confirmation and undo, navigation and back, plus the interface states that must be completed.
order: 12
---

# Interaction Patterns

**Scope**: applies to every product interface with user operations. This page defines “what happens after an action”; static appearance is in [Appearance and Design Language](./design-language.md) and component implementation is in [Components and States](./components.md).

The interaction standards have a single goal: after any action, the user must immediately know three things — whether the system received it, what is happening now, and what happens next. Missing any one of them is a defect.

## 1. Feedback Cadence

Feedback strength is graded by duration; a spinner for everything is not acceptable:

| Operation duration | Feedback | Note |
|---|---|---|
| Under 100 ms | No notice needed | The pressed state is enough; a progress indicator must not be inserted |
| 100 to 1000 ms | Button enters a busy state | The indicator is inline in the button and other areas remain operable |
| Over 1 s | Local progress indicator | Shown only in the affected area, with a text explanation |
| Over 10 s | Backgrounded | Becomes an asynchronous task the user can leave, with an entry point for the completion notice |

- Any wait over 1 second must include a readable status line; animation alone is not enough;
- The same operation must not be triggered twice while waiting; it must be debounced or disabled;
- Failures must be retryable, with the retry button and the failure explanation in the same viewport; the user must not have to walk through the whole flow again.

## 2. Loading, Empty, Error, and Disabled States

Every place that displays data must define the four states below at the same time; a missing one blocks handoff:

| State | Must include | Must not contain |
|---|---|---|
| Loading | A progress indicator and text saying what is happening | A blank page used in place of a loading state |
| Empty | Why it is empty and what the user can do next | Only “No data” with no way out |
| Error | The object that failed, an actionable retry, a reference number where needed | Exposing a stack trace or internal exception code to the user |
| Disabled | The reason it is disabled, visible on hover or on tap | Greying out a button with no explanation |

Error copy is specified in [UI Copy and Terminology](./writing.md). An error reference may be an internal tracking identifier, but it must not contain an internal host name or internal system name.

## 3. Skeletons and Placeholders

- Skeletons may be used only for lists and cards whose structure is predictable, and must be replaced as soon as real content arrives;
- If a skeleton has shown for more than 3 seconds with no content, the view must switch to the error or empty state; an endless skeleton must not appear;
- Placeholder elements must not be clickable and must not take focus;
- Skeleton color may vary by at most two steps to avoid flicker.

## 4. Confirmation and Undo

The severity of the operation decides which protection applies:

| Operation | Protection |
|---|---|
| Recoverable (drafts, ordering, flags) | Execute directly and offer undo, with an undo window of at least 5 seconds |
| Affects multiple people or not immediately recoverable (publish, transfer, bulk edit) | Secondary confirmation, with the affected scope stated in the dialog |
| Irreversible (delete account, purge data, unbind the only credential) | Secondary confirmation that requires typing the target name or a verification code |

- The dialog's button copy must name the action; uninformative words such as “OK” or “Yes” must not be used;
- For dangerous operations, the default focus must not land on the confirm button;
- A second click on the same button must not substitute for secondary confirmation;
- Undo must genuinely roll back; it must not merely look restored while the server state still changes.

## 5. Navigation and Hierarchy

- Page hierarchy must not exceed three levels; if it would, the information architecture must be reconsidered rather than adding breadcrumbs;
- Back behavior must be predictable: entering a detail page from a list and returning must keep the list's scroll position and filters;
- Layers and drawers must be closable with the keyboard, and focus must return to the trigger afterwards;
- Content must not be silently discarded from an unsaved form; the user must be warned before leaving;
- External links must clearly indicate that the user is leaving the site and must not masquerade as in-site navigation.

## 6. Forms and Input

- Labels must stay visible at all times; placeholders must not serve as the only label;
- Validation runs on blur and on submit, not continuously while the user types;
- Errors must be associated with the nearest field, and after submission a summary with jump links must appear at the top of the page;
- Required fields must be stated before submission, not revealed only afterwards;
- Format hints belong below the field, not only inside a dialog.

```mermaid
graph TD
  A["User submits"] --> B{"Local validation passes"}
  B -->|"No"| C["Field error and focus on first error"]
  B -->|"Yes"| D["Enter busy state"]
  D --> E{"Result"}
  E -->|"Success"| F["Show success and update the view"]
  E -->|"Retryable failure"| G["Error explanation and retry entry"]
  E -->|"Not retryable"| H["Error explanation and alternative path"]
```

## 7. Saving and Drafts

- A form longer than one screen, or with more than 10 fields, must offer autosave or explicit draft saving;
- Autosave must have a visible state (saving, saved, failed) and must not run silently;
- An autosave failure must not block further editing, but the user must be warned before leaving that content is unsynced;
- When a draft conflicts with content already committed on the server, the user must choose which to keep; the draft must not overwrite by default;
- A deleted draft must offer a recovery entry point or state clearly that it cannot be recovered.

## 8. Notifications and Interruption

- Inline notices are preferred over dialogs; modal dialogs are used only for blocking situations that must be decided by the user;
- At most one modal notice may appear on a screen at a time;
- Auto-dismissing notices must stay at least 4 seconds and must be closable by hand;
- Dialogs must not be used to push marketing content or to insist on updates.

## Self-check

- [ ] Every data area defines the loading, empty, error, and disabled states
- [ ] Every wait over 1 second has a readable text explanation
- [ ] Dangerous operations use the protection level that matches their irreversibility
- [ ] Undo really works, with a window of at least 5 seconds
- [ ] Layers close with the keyboard and return focus correctly
- [ ] Form labels stay visible and errors point to fields

## Related Standards

- [Components and States](./components.md): how the four states land in components
- [UI Copy and Terminology](./writing.md): how error and button copy is written
- [Accessibility and Readability](./accessibility.md): keyboard operation and focus management
- [Platform Differences and Adaptation](./platforms.md): how touch and desktop differ in confirmation
