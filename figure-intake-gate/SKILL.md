---
name: figure-intake-gate
description: "Use before diagrams. Classify purpose and venue rules."
version: 1.0.0
author: HUGINN
license: CC BY-NC-SA 4.0
metadata:
  hermes:
    tags: [diagrams, figures, workflow, venues, journal]
    related_skills: [academic-skill-adoption, architecture-diagram]
---

# Figure Intake Gate

Run this before generating any diagram or flowchart. It prevents a dark, screen-only figure from being delivered for a paper, and prevents an unstated venue from silently governing the design.

## When to Use

- Before generating any diagram, flowchart, architecture figure, or process map.
- When the same content may serve both social media and a paper, and the style must be chosen.
- Before submitting a figure to a journal, to check the venue's notation and caption rules.

## 1. Classify the purpose

Ask or infer from the request. Never guess when the deliverable will be submitted somewhere.

| Purpose | Theme | Style source | Connectors |
|---|---|---|---|
| Social media, slide deck, internal explainer, quick overview | A — dark screen theme | `architecture-diagram` design system | Bézier curves allowed |
| Journal, thesis, paper, publisher submission | B — light print theme | journal figure style reference in the `academic-skill-adoption` skill | Orthogonal right-angle polylines only |
| Unknown / other | hold | ask the user | do not draw yet |

Output of this step is a one-line spec: `purpose · theme · venue (if any)`.

## 2. For theme B, check the publisher before drawing

1. Identify the target venue. If it is not named, state the assumption explicitly and ask only when the difference would change the figure.
2. Fetch the venue's current author guidelines with web tools. Record the URL and access date.
3. Extract only what is actually stated: caption position, file formats and dpi, font and point size, colour and accessibility rules, anonymity, AI disclosure, and any flowchart symbol convention.
4. If the guide is silent on symbol shapes, do not invent a publisher rule. Apply conventional flowchart notation — decision = diamond, process = rectangle, terminator = rounded rectangle — and label it as an assumption in the report.
5. If the guide specifies a shape or notation, follow that over the convention.

Known baseline: the APJITM/UKM guide checked 27 Nov 2026 states caption below the image, figures contain only the image, 8 pt Times callouts, good resolution, and inline embedding. It states no flowchart symbol rule, so diamond/rectangle/terminator shapes are convention, not an APJITM requirement.

## 3. Build the spec card before drawing

Record: purpose, theme, venue plus guideline URL and access date, required checks, connector style, symbol set, caption treatment, and output formats. If the venue is unconfirmed, write the assumption into the card.

## 4. Generate and verify

- Write the SVG once; embed identical markup in the HTML; render PNG and PDF with headless Chrome.
- Theme B: white background, black serif text, colourblind-safe palette, caption outside the image, no curves, no grid, no decorative frame.
- Theme A: dark background and grid are fine; keep annotation contrast at `#64748b` or brighter.
- Inspect the rendered PNG: clipping, overlaps, arrowheads, label backing, legend, and grayscale readability for theme B.
- Report what was checked and what remains `REVIEW PENDING`.

## Pitfalls

- Do not ask about venue for a purely social graphic; classify and proceed.
- Do not treat a general flowchart convention as a publisher requirement.
- Do not reuse a dark-theme figure for a paper by changing only the background colour; connector style, typeface, caption placement, and anonymity all change.
