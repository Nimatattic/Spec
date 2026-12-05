---
title: Appearance and Design Language
description: Color tokens, type scale, spacing rhythm, shape and motion values, and the limits on using brand marks.
order: 11
---

# Appearance and Design Language

**Scope**: applies to every product interface whose appearance we define, including Web, desktop, mobile, and embedded pages. This page defines only “what it looks like”; behavior rules are in [Interaction Patterns](./interaction.md).

![Nimatattic standard color palette](/img/palette.png)

The image above illustrates the standard palette. Actual values must come from the token tables on this page; the image only helps readers understand color relationships and does not create new color values.

## 1. Color Tokens

Five base colors make up every interface hue: ink is the primary structural color, slate carries secondary text and borders, paper is the content background, seal is reserved for emphasis and danger, and brass is used for focus hints and honor or notice marks.

| Token | Value | Use | Must not be used for |
|---|---|---|---|
| ink | `#10233B` | Main headings, body text, dark backgrounds, primary button fill | Large background areas behind body paragraphs |
| slate | `#35506B` | Secondary text, borders, icons, disabled text | Accent color or error color |
| paper | `#F5F1E8` | Page background, card background, reversed-out text | Body text color |
| seal | `#A8332A` | Emphasis buttons, required markers, danger and deletion | Large decorative areas, or as a substitute for explanatory copy |
| brass | `#C8A45C` | Focus hints, status badges, honor and notice marks | Body text color |

Usage rules:

- Interface colors must be referenced through tokens; hexadecimal values must not be written directly in code or design files;
- A new semantic color must have its token name, value, light and dark variants, and use cases defined before it is used;
- Color must not be the only carrier of information: when red signals an error, an icon or text explanation must accompany it, see [Accessibility and Readability](./accessibility.md);
- Brand colors must not be used to express state meanings such as “success” or “failure”; state colors are a separate set.

The semantic layer is defined on top of the base colors, with this minimum set:

| Semantic token | Light value | Dark value | Note |
|---|---|---|---|
| Primary text | ink `#10233B` | paper `#F5F1E8` | Body text and headings |
| Secondary text | slate `#35506B` | Lightened slate | Supporting notes, timestamps |
| Accent | seal `#A8332A` | Lightened seal | Primary actions, current state |
| Surface | paper `#F5F1E8` | Darkened ink | Page and card backgrounds |
| Divider | Slate at reduced opacity | Paper at reduced opacity | Sectioning, table borders |

Dark mode must not simply invert the light theme: contrast must be checked separately. Thresholds are in [Accessibility and Readability](./accessibility.md).

## 2. Typography

Font sizes must come from the scale; sizes outside the scale must not appear. Body text uses the system sans-serif stack by default; headings may use the same stack in bold. Decorative typefaces must not be used.

| Level | Size | Line height | Weight | Use |
|---|---|---|---|---|
| Display | 40 | 1.2 | 700 | Home page main heading, at most one per page |
| Page title | 28 | 1.3 | 600 | The H1 of each page |
| Section title | 20 | 1.4 | 600 | H2 and deeper |
| Body | 16 | 1.7 | 400 | Paragraphs and table content |
| Supporting text | 14 | 1.6 | 400 | Notes, times, help text |
| Micro text | 12 | 1.5 | 500 | Badges, corner marks; must not carry essential information |

- Body text must not be smaller than 16 on mobile or smaller than 15 on desktop;
- A line of text should run 40 to 80 Latin characters (roughly 20 to 40 CJK characters);
- Body text must not use all caps or expanded letter spacing in place of weight; italics must not be used for emphasis in Chinese text — use bold or a quote block instead;
- Numbers and amounts should use tabular figures so table columns align vertically.

## 3. Spacing and Grid

Spacing uses 4 as its base unit and must be taken from this scale: `4`, `8`, `12`, `16`, `24`, `32`, `48`, `64`.

| Case | Should be |
|---|---|
| Between icon and text | 8 |
| Vertical padding inside a form control | 8 to 12 |
| Card padding | 16 or 24 |
| Between sibling blocks | 24 or 32 |
| Between blocks of different meaning | 48 or 64 |

- The content area must not exceed 1200 in width; beyond that it is centred with margins;
- The grid uses 12 columns on desktop, 8 on tablet, and 4 on mobile; gutters must be at least 16;
- Empty transparent elements must not be used to fake spacing; spacing must be expressed by layout containers.

## 4. Shape, Borders, and Shadows

| Element | Radius | Border | Shadow |
|---|---|---|---|
| Button | 6 | None or a 1-pixel outline | Low-opacity shadow on hover |
| Input | 6 | 1-pixel slate | No shadow; a focus ring on focus |
| Card | 8 | 1-pixel divider | Only in the raised state |
| Layer and drawer | 12 | None | One diffuse shadow layer |
| Tag and badge | 999 (pill) | None | None |

- Interfaces stay flat overall: shadows express raised layers only, never decoration;
- Two or more shadow strengths on one screen count as a hierarchy defect and must be consolidated;
- The focus ring must be clearly visible, at least 2 pixels wide, and must not be simulated with an outer shadow; see [Accessibility and Readability](./accessibility.md).

## 5. Motion

Motion serves causality and position only, never atmosphere:

| Duration | Use |
|---|---|
| 100 ms | Immediate feedback such as hover and press |
| 200 ms | Expanding, collapsing, small displacements |
| 300 ms | Page or panel transitions |

- Easing starts fast and ends slow by default; entrances are slightly faster than exits;
- A single animation must not block interaction; anything longer than 400 ms counts as a defect;
- The system “reduce motion” preference must be respected; when a user enables it, translation and scaling are removed and only fades remain;
- Flashing, shaking, or continuous looping animation must not be used to draw attention; loading spinners are exempt.

## 6. Using the Brand Mark

- The company mark is the only primary mark and must not be replaced by redrawn graphics; keep its original proportions, with a minimum display height of 24 pixels;
- Clear space around the mark must be at least half the mark height, and no text or graphic may intrude into that area;
- The mark must not be stretched, rotated, re-outlined, given a drop shadow, or placed directly on a busy photographic background;
- The mark currently exists only in one version — dark blue on white; it must not be recoloured, inverted, or filtered to fake a reversed version. On dark interfaces it must sit on a white or paper-coloured backing and must not be placed directly on the dark background;
- When shown alongside a partner, our mark and the partner's mark are laid out at equal height and width, separated by a divider, with no “primary/secondary” scaling; the exact arrangement is confirmed by Legal and the Brand Owner.

## Self-check

- [ ] All colors come from tokens; no hard-coded hexadecimal values in code
- [ ] Font sizes, spacing, and radii are within the scales on this page
- [ ] Dark mode was checked separately and is not a plain inversion
- [ ] Animations are 300 ms or shorter and respect the reduce-motion preference
- [ ] The mark is used within the clear-space and proportion rules
- [ ] Color does not carry state meaning on its own

## Related Standards

- [Product Standards Overview](./index.md): waiver and review paths
- [Components and States](./components.md): how tokens land in components
- [Accessibility and Readability](./accessibility.md): concrete thresholds for contrast and visible focus
- [Platform Differences and Adaptation](./platforms.md): font fallback and pixel density across platforms
