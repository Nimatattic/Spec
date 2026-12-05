---
title: UI Copy and Terminology
description: Interface tone, button and error copy, terminology alignment, number and date formats, and words that must not appear in the interface.
order: 15
---

# UI Copy and Terminology

**Scope**: applies to all user-visible text in the interface, including buttons, headings, messages, errors, emails, and notification bodies. Documentation and marketing copy are out of scope, but terminology follows the [Glossary](../glossary.md).

UI copy is part of the product, not decoration. There is one test: can the user tell, as quickly as possible, “what happened, and what can I do now”.

## 1. Tone and Point of View

- Use a concise, restrained, fact-first tone; be neither cute nor self-pitying, and do not force humour;
- Address the user as “you”; do not stack honorifics, and do not refer to the user in the third person as “the user”;
- The system refers to itself as “we” or omits the subject; stiff constructions such as “this system” or “the platform party” must not be used;
- State the fact and the next step without judging the user: write “The file exceeds 20 MB”, not “Your operation was wrong”;
- Do not promise results that cannot be guaranteed; where time and money are involved, give conditions or ranges.

## 2. Button and Action Copy

| Rule | Correct | Wrong |
|---|---|---|
| Start with a verb that states the result | Save draft | OK |
| Length should be 2 to 6 words | Delete 3 files | Confirm that the deletion operation will be executed |
| Dangerous actions name the object | Delete project | Delete |
| Do not mix synonyms on one screen | Use “Delete” site-wide | “Remove” and “Erase” mixed |
| Do not use negative buttons | Unsubscribe | Do not subscribe |

- There must be no more than one primary button; the rest must be secondary or text buttons;
- Cancel buttons read “Cancel”; “Close” and “Back” must not be mixed in for the same purpose;
- Button copy must not contain punctuation, except question marks.

## 3. Error and Notice Copy

Error copy must answer three questions: what went wrong, what the impact is, and what the user can do.

```text
Example: save failed
▪ What went wrong: the server did not accept this save
▪ Impact: your changes are still local and have not been synced
▪ What you can do: retry; if it keeps failing, copy the content and try again later
```

- Empty expressions such as “Oops” or “Something went wrong” must not be used;
- Technical details must not be dumped on the user: stack traces, internal error code names, internal host names, and internal system names must not be shown; when troubleshooting is needed, provide a copyable tracking identifier;
- Do not use exclamation marks, do not blame the user, and do not use judgemental words such as “illegal” or “invalid operation”;
- Notice copy must offer a way out instead of only “No data” or “Unavailable”;
- When permission is missing, say which permission and how to request it; “No permission” alone must not be used.

## 4. Terminology Alignment

Nouns used across pages and products must be registered in the [Glossary](../glossary.md), and interface copy and documentation must use the same form.

- One concept maps to one term; the English name may be given at first mention and the registered term used afterwards;
- Do not invent abbreviations; an unfamiliar abbreviation must be spelled out at first mention;
- Product and feature names must not be replaced with synonyms, and must not be reworded for “elegance”;
- Register a new term before using it; unregistered terms are sent back during review.

## 5. Numbers, Dates, and Units

| Item | Form | Example |
|---|---|---|
| Arabic numerals | Quantities, amounts, and times always use Arabic numerals | 3 files, CNY 12.50 |
| Thousands separator | Numbers of four digits or more use a half-width comma | 12,345 |
| Date | Year-month-day, zero padded | 2026-03-08 |
| Time | 24-hour clock, zero padded | 14:05 |
| Time range | Separated by an en dash with no spaces | 09:00–18:00 |
| Units | One half-width space between the number and the unit | 20 MB, 5 s |
| Percentage | No space between the number and the percent sign | 35% |
| Amount | Two decimal places with the currency stated | CNY 1,200.00 |

- Relative time (“3 minutes ago”) may be used only within 24 hours; use absolute time beyond that;
- Whenever time zones differ, the time zone must be stated explicitly;
- Do not mix half-width and full-width symbols; units follow the table above.

## 6. Mixed Script and Punctuation

- Chinese text uses full-width punctuation, while English words, numbers, and code use half-width;
- Put one half-width space between Chinese text and English words or numbers;
- Use the ellipsis character “…”, not three periods;
- Use the em dash “—” for parenthetical breaks and a hyphen “-” for compounds;
- When quoting interface element names, use Chinese quotation marks or bold; angle brackets must not be used, as described in the next section.

## 7. Placeholders and Examples

Placeholders in documentation and examples must not use angle brackets, which Markdown would parse as tags:

| Case | Correct | Wrong |
|---|---|---|
| Host name | 〔host〕 | A host name wrapped in angle brackets |
| Customer name | Example Product A | A real customer name |
| Address | 10.x.x.x | A real internal address |
| Person | On-call lead | A specific employee name |

## 8. Words That Must Not Appear

The following expressions must not appear in product interfaces:

- Unverifiable promotional adjectives such as “advanced” or “smart” used alone as a feature name;
- “Please wait” or “Processing” as the only message (the actual content must be added);
- “Unknown error” or “System error” as the only conclusion;
- “Click here” or “More” as link copy;
- Stacked exclamation marks, or emoji used in place of explanatory text.

## 9. Copy Review and Maintenance

Copy is not a fill-in task after design is done; it must take part in review:

- When a new feature enters design review, the copy deck is submitted together with the mock-ups; missing copy counts as a blocker;
- Every sentence shown in the interface must be traceable to the copy deck; developers must not invent copy during implementation;
- Copy changes go through review as well and are not skipped because “only a few words changed”; changes involving external commitments or amounts must be reviewed by Legal;
- Adding or renaming a term updates the [Glossary](../glossary.md) first, then the interface copy is replaced in bulk, with the replaced scope recorded in the [Change Log](../changelog.md).

## Self-check

- [ ] Every piece of copy answers “what happened, what can I do”
- [ ] Buttons start with a verb and dangerous actions name the object
- [ ] Error copy contains no stack traces, internal system names, or internal addresses
- [ ] Terminology matches the glossary with no synonyms
- [ ] Number, date, and unit formats follow the table on this page
- [ ] Mixed-script spacing and punctuation are correct
- [ ] No real customer, address, or employee name appears

## Related Standards

- [Glossary](../glossary.md): all registered terms
- [Interaction Patterns](./interaction.md): when and where notices appear
- [Accessibility and Readability](./accessibility.md): accessible names and error announcement
- [External Communication and Representing the Company](../staff/external-communication.md): tone requirements for published material
