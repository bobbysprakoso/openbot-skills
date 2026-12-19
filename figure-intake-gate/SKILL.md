---
name: figure-intake-gate
description: "Use before diagrams. Classify purpose and venue rules."
version: 1.2.0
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

The gate runs when a figure is commissioned or installed, not on a timer. It does not watch folders, and it does not reopen an earlier task by itself: a new session starts from the request in front of it. Describe or audit figures that already exist without drawing: inventory the files and drawing anchors, and say that nothing was drawn.

## 1. Classify the purpose

Ask or infer from the request. Never guess when the deliverable will be submitted somewhere.

| Purpose | Theme | Style source | Connectors |
|---|---|---|---|
| Social media, slide deck, internal explainer, quick overview | A — dark screen theme | `architecture-diagram` design system | Bézier curves allowed |
| Journal, thesis, paper, publisher submission | B — light print theme | journal figure style reference in the `academic-skill-adoption` skill | Orthogonal right-angle polylines only |
| Unknown / other | hold | ask the user | do not draw yet |

Output of this step is a one-line spec: `purpose · theme · venue (if any)`.

## 2. For theme B, check the publisher before drawing

1. Identify the target venue. A venue becomes authoritative only after the user confirms it for this submission. If no venue is confirmed, hold the figure and ask; never substitute a default journal.
2. Fetch the venue's current author guidelines with web tools. Record the URL and access date.
3. Extract only what is actually stated: caption position, file formats and dpi, font and point size, colour and accessibility rules, anonymity, AI disclosure, and any flowchart symbol convention.
4. If the guide is silent on symbol shapes, do not invent a publisher rule. Apply conventional flowchart notation — decision = diamond, process = rectangle, terminator = rounded rectangle — and label it as an assumption in the report.
5. If the guide specifies a shape or notation, follow that over the convention.

Reference rule: the authority is the current official guideline of the venue confirmed for this submission, with URL and access date recorded. APJITM/UKM is not the default reference. The guide checked 27 Nov 2026 is retained only as a worked example of how to extract rules (caption below the image, image-only figure, 8 pt Times callouts, good resolution, inline embedding, and no flowchart symbol rule). Do not apply its rules to a different venue.

## 3. Build the spec card before drawing

Record: purpose, theme, venue confirmed for this submission plus guideline URL and access date, required checks, connector style, symbol set, caption treatment, and output formats. If the venue is not confirmed, mark the card as blocked and ask; never write an assumed venue into the card.

## 4. Plan the displays of a paper as one set

For theme B, when the paper has two or more figures or tables in the main text, plan them together before any of them is drawn. This is a protocol, not a script: it produces one document, and the drawings follow it.

Inputs: the manuscript source, the detailed result files the figures will quote, and the picked Figure 1 as the level to reach. The plan is written by one agent in one pass (SAGA by default) and reviewed by HEIMDALL only if the user asks for a review.

`figures/display-plan.md` holds:

- **Overview table** — one row per display: the single conclusion the reader should learn, a first and a second form (genuinely different), span (one column or both), proposed height, place in the text, and what changes from the present state.
- **Palette** — one palette for all displays, with hex values, so a colour means the same thing in every figure.
- **One section per display** — conclusion, the data files and fields that matter, both forms with a one-sentence reason each, and content moved elsewhere with its destination.

Rules that make the plan worth having:

- One conclusion per display. Content that answers a different question moves to another display, a table, or the appendix.
- Each result appears once. Variety across the set is secured by the plan, because artists do not see each other's work.
- A figure spans both columns only when its content needs the width.
- The plan may change a figure into a table or the reverse. It does not invent data, new experiments, or new statistics.

Skip this step for a single figure, for a sketch, and for theme A. Do not let planning delay a first picture the user is waiting for: if the paper is not yet stable, draw the one figure that was asked for and say the set plan is deferred.

## 5. Generate, with more than one variant for theme B

For theme B, do not deliver the first drawing as the answer.

- Draw **two variants** of the same content, in different forms or compositions, from the same spec card and the same data.
- Draw **up to four** when the user asks for more choice, or when the display is Figure 1 or the paper's main result.
- Both variants must satisfy the spec card; a variant is not an excuse to break the venue's rules.
- Draw them independently. Do not make the second a recoloured copy of the first.
- Theme A and one-off sketches may be delivered as a single version.

## 6. Show the variants side by side and let the user choose

- Present the variants together in one image, each labelled, at the same printed width, so they can be compared.
- State what each variant shows in one sentence, taken from your own note on it.
- Do not name a favourite, and do not rank them. The user judges the picture.
- Record the choice before continuing.

## 7. Verify the print defects

Visual inspection catches what looks wrong. A PDF check catches what breaks in print, and it works on any figure however it was drawn.

If `figcheck.py` (PaperDraw, Apache-2.0) and PyMuPDF are present, run it on the exported PDF and pass the real slot width:

```text
figcheck.py FIGURE.pdf --width <slot>   # slot in TeX points: \the\columnwidth or \the\textwidth
```

It reports, with the page width and the slot width, whether the figure is as wide as its slot, runs onto a second page, has a face that is not embedded or a Type 3 program, sets type below the floor, has text on text or text cut by the page edge, and has strokes thinner than 0.4 pt.

Reading the result:

- The default width is 468 pt, the full text width. A one-column figure must be passed its column width (about 234 pt) or it will be reported as wrong when it is right.
- Treat an ERROR as a defect to fix before delivery. Treat a WARN as something to look at: a badge or a gap in a line also produces them.
- If the tool or PyMuPDF is missing, do not install anything on your own. Say the check was not run, and say that the figure has only been inspected visually. Never report the check as passed.

## 8. Record the state of each display

One display has one state at a time, and a later state is not implied by an earlier one:

| State | Meaning |
|---|---|
| `draft` | drawn, not yet chosen |
| `picked` | the user chose it to continue with |
| `installed` | it stands in the manuscript |
| `accepted` | the user said explicitly that this display is final |

Record `picked` and `accepted` with the user's own words and the date. Installation is not acceptance: a figure can sit in the draft and still be rejected. An accepted display is reopened only on the user's word.

## Route the figure work

Call this gate before a router generates or commissions a figure. Keep the router thin: add one short section with the spec card and a pointer, not a copy of these rules. Academic figures stay in `tridharma-office-routing`; dev architecture and process diagrams enter `dev-delivery-routing` at G2/G3 with the same spec card; HEIMDALL reviews at G5.

## Pitfalls

- Do not ask about venue for a purely social graphic; classify and proceed.
- Do not treat a general flowchart convention as a publisher requirement.
- Do not use APJITM/UKM as the default acuan; the confirmed venue's current official guideline governs the figure.
- Do not reuse a dark-theme figure for a paper by changing only the background colour; connector style, typeface, caption placement, and anonymity all change.
- Do not paste the whole gate into both routers: duplicated rules drift. Leave one pointer and the spec card in each router and keep the authoritative rules here.
- Do not offer one variant and call it a choice. Two is the minimum for theme B; four is the ceiling, not a target.
- Do not recommend a variant. A recommendation turns the user's judgement into yours.
- Do not run the PDF check with the default width on a one-column figure, and do not report it as passed when it was not run.
- Do not treat `installed` as `accepted`. Only the user's explicit words make a display final.
