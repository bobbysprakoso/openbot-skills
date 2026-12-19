---
name: tridharma-office-routing
description: Route lecturer work across education, research, and community service; choose source types, handoffs, and evidence gates. Use for academic outputs and research reports; hand off prototype execution to dev-delivery-routing.
---

# Tri Dharma Office Routing

At the start of a matching task, read the current operating model and brief template:

- `/home/bsp/OpenBot/Shared/AcademicOffice/01-Operating-Model.md`
- `/home/bsp/OpenBot/Shared/AcademicOffice/templates/brief-tri-dharma.md`
- For agent/skill routing, `/home/bsp/OpenBot/Shared/AcademicOffice/03-Agent-and-Skill-Routing.md`
- For prototype/synthetic-user work, `/home/bsp/OpenBot/Shared/AcademicOffice/02-Research-Prototype-and-Synthetic-User-MVP.md`
- For paper-lifecycle drafting, structuring, or rebuttal patterns, `references/paper-lifecycle-patterns.md`

## Stop rule

When the user asks for review first or says not to write anything yet, produce a draft or plan and stop. Skill installation, configuration changes, and new notes are made only after explicit approval.

## Classify the request

Choose one or more: Education, Research, Community Service, Administrative Report, Research Prototype, or Synthetic-User Test. Capture output, topic/domain, audience, deadline, source types, available evidence, criteria for completion, and any required venue or protocol. Ask only for information that changes the work; otherwise state a safe assumption. Classification is the main baseline before new brainstorming. When a task is ambiguous, confirm the classification with the user before assigning it.

### Education sub-routing

When a request is classified as **Education**, route by deliverable type:
- **Course material package** (RPS/PDF/topic → `deckcraft` slides, glossary, formative quiz + rubric, or concept infographic via `figure-intake-gate` theme A) → delegate to **`teaching-studio`**.
- **Interactive learning media / concept simulator** (1 standalone static HTML/CSS/JS page, client-side only, no login/DB/API/real student PII) → delegate to **`teaching-simulator`** (lightweight path outside `dev-delivery-routing` G1–G6). If it requires auth, database, external APIs, or real student data, reject from the lightweight path and hand off to `dev-delivery-routing`.
- **Book authoring** (Buku Bahan Ajar, Buku Referensi, Buku Luaran Dosen/BKD) → delegate to **`book-authoring`** sub-skill.

### Research sub-routing

When a request is classified as **Research**, route by output type:
- **Journal** (jurnal) → journal submission workflow (`references/paper-lifecycle-patterns.md`).
- **Proceedings** (proseding) → proceedings workflow.
- **Research grant / hibah penelitian** (hibah) → grant-oriented workflow.
- **Monograph / book as research output** → `book-authoring` sub-skill.

### Book authoring handoff and loop-back

When the deliverable is a book, delegate to **`book-authoring`** sub-skill, which runs: premise/architecture (Book Writing) → chapter drafting (Academic Chapter Writer / Content Writer) → prose pass (Better Writing) → HEIMDALL review → stage update (Book Pipeline / Second Brain). After the book deliverable leaves draft, return control to this router for the next classification / submission decision; before new brainstorming on the next deliverable, re-run classification with user confirmation when ambiguous.

## Figure and diagram intake

Before producing or commissioning any figure, flowchart, architecture drawing, or process map, run `figure-intake-gate` and record the one-line spec `purpose · theme · venue` in the brief. The gate holds the authoritative rules; this section only says what the router must not skip.

- Social media, slide, or internal quick explainer → theme A (dark, screen-first); curved connectors are acceptable.
- Journal, thesis, paper, or any venue submission → theme B (light print figure); orthogonal connectors, no Bézier curves.
- Unknown purpose → ask; do not default to a theme for a submission.

For theme B the router requires four things before a figure is delivered:

1. **A confirmed venue and a spec card.** The venue becomes authoritative only when the user confirms it for this submission, with the guideline URL and access date recorded. If no venue is confirmed, hold the figure and ask. APJITM/UKM is not the default acuan.
2. **Two variants, side by side.** Draw two genuinely different versions of the same content from the same spec card, up to four when the user wants more choice or the display is Figure 1. Show them together, labelled, and let the user choose. Never name a favourite. One version alone is acceptable only for theme A and one-off sketches.
3. **A display plan when the paper has several displays.** With two or more figures or tables in the main text, plan them as one set first: one conclusion per display, a first and second form, span and height, place, and one shared palette, recorded in `figures/display-plan.md`. Skip it for a single figure, and do not let it delay a picture the user is waiting for.
4. **A recorded state per display.** `draft` → `picked` → `installed` → `accepted`. Installation is not acceptance; `picked` and `accepted` need the user's own words and the date.

Print defects are checked on the exported PDF, not only by eye. If `figcheck.py` and PyMuPDF are available, run it with the real slot width (`--width` in TeX points: the column width for a one-column figure, the text width for a two-column figure). An ERROR is fixed before delivery; a WARN is inspected. When the tool is missing, do not install it on your own: report that the check was not run and that the figure was only inspected visually.

Route figure work: academic figure → this router (SAGA drafts, HUGINN consolidates, HEIMDALL reviews); dev architecture or process diagram from a prototype → hand off to `dev-delivery-routing` with the same spec card. Do not deliver a dark-theme figure for a paper, and do not claim a publisher rule that was not read in the guideline.

## Paper-lifecycle patterns

For Research outputs that are a technical-paper Introduction, a benchmark/evaluation paper, or a reviewer rebuttal, load `references/paper-lifecycle-patterns.md` after classification. These are adapted checklists only: they do not replace the brief, source rules, evidence gates, or role routing. Keep the router thin — do not paste the full upstream skills into this file. The patterns derive from HKUSTDial/Supervisor-Skills under CC BY-NC-SA 4.0; keep that attribution and the non-commercial/share-alike status.

## Source rules

- Follow the brief's source categories. Possible types: journal articles, conference proceedings, books/book chapters, official technical documentation, and user-provided activity evidence.
- For systematic reviews, record the protocol and inclusion/exclusion rules before searching. Do not exclude proceedings by default; follow the declared protocol.
- Record title, author/organization, publication/source type, year/edition/version, DOI or URL, retrieval date, and verification status. If type or metadata is unclear, mark it unresolved.
- For journals and proceedings, use academic indexes (for example OpenAlex, Crossref, or Semantic Scholar) for discovery, then verify publication type and venue at the publisher or proceedings page. Treat preprints as preprints unless a journal/proceedings record is separately verified.
- For books/book chapters, search publisher catalogs and use ISBN, edition, author, and publication year to distinguish editions. Index metadata is a lead, not final verification.
- For technical procedures, prefer the product vendor's official documentation, version-specific manuals, release notes, or API docs. Record the product/version and access date; use that source for product behavior only.
- For regulations/standards or institutional requirements, use the issuing body's official publication. Do not use secondary summaries as the sole authority.
- General-topic discovery is agent-driven from the brief's source categories; the current server AgriIT script is not the generic search backend.
- A vendor manual supports claims about the documented product/version; it does not establish research effectiveness.
- Do not invent citations, activity facts, results, participant counts, or impact claims.

## Current environment guardrails

- The server `research-agri` pipeline has fixed Agri-focused queries and a strict agriculture title filter. It is not a generic topic search. Do not run it for other fields or claim it searched the requested topic unless its query configuration has been changed and verified.
- The 15-minute cron syncs `~/.hermes/memories`, not research run outputs. Treat VPS run files as unavailable locally until a dedicated transfer has completed and the run manifest/checksums are verified.
- Three `academic-workflow` skill copies differ. Use the Shared AcademicOffice documents as the current working procedure; do not modify or merge installed skill copies without an approved change plan.
- Hermes skill names in documentation are references, not proof that a skill was loaded in this OpenBot session. State what was actually used.

## Role routing

- HUGINN: classify, create brief, delegate, track evidence and unresolved items, consolidate for the user.
- MIMIR: search and screen sources; return query, source metadata, evidence, and inclusion/exclusion reasons. Does not write the final deliverable.
- SAGA: write the requested deliverable from the brief, verified sources, and supplied evidence; flag unsupported claims.
- EITRI: build research prototypes and technical automation within the explicit workspace and scope; provide source, run instructions, configuration without secrets, and verification evidence.
- HEIMDALL: independently review the artifact and evidence. If no valid review arrives, say `REVIEW PENDING`.

Every delegated task must specify objective, inputs/path, allowed and prohibited operations, output format, evidence, completion criteria, and fallback on provider failure. A status message alone is not proof of completion.

## Prototype and synthetic-user boundaries

For prototype execution, planning gates, and release workflow, hand off to `dev-delivery-routing` (parallel skill). Keep the research framing and synthetic-data rules below here; return the resulting evidence to this routing for reporting and checkpointing.

- Separate research hypotheses from software requirements. Define MVP acceptance criteria and reproducibility metadata before implementation.
- Use synthetic responses only for instrument dry runs, code/format checks, and prototype task discovery unless the research explicitly studies LLM behavior.
- Always label generated outputs `synthetic=true`. Never conceal that a respondent is simulated or report it as a human sample. Do not infer human-population attitudes, prevalence, or effectiveness from synthetic responses alone.
- Do not send synthetic responses to third-party surveys, polls, or panels. Do not pass real participant data to a simulator by default.
- For any repo, model, dataset, or service adoption, inspect license, dependencies, privacy, network use, and costs before use. Never expose credentials in files or output.

## Second Brain documentation and checkpointing

When a matching task reaches an agreed checkpoint, produces a reusable decision, or the user asks to record the work in the Obsidian Second Brain vault:

1. Before drafting, read the current vault instructions: `/home/bsp/Documents/Second-Brain/04 Knowledge/Second Brain/Prompt - Dokumentasi Percakapan ke Obsidian Second Brain.md`, `Panduan Penggunaan Obsidian Second Brain.md`, and `Panduan Properties dan Vocabulary.md`. Follow `SOP Identifikasi dan Registrasi Project.md` when the note may represent a new project. Also check the relevant current index and candidate source notes using the vault's layered-search rules above.
2. Document the checkpoint as a concise, reusable note, not a raw transcript. Separate decisions from knowledge when both exist; use the vault's classifications, properties, date format, vocabulary, and `[[Wikilink]]` conventions. Include status, evidence level, verified facts, unresolved items, risks, artifact paths, and next action. Do not promote a reported or unverified claim to verified.
3. Keep the note in the existing appropriate vault folder; do not invent folders or project identities. If classification, project linkage, or an existing note match is ambiguous, prepare a draft and ask the user before creating or updating the vault note.
4. Never include secrets, credentials, or unnecessary private data. Do not save raw conversation content unless the user explicitly asks for it.
5. Before writing, show the proposed note path and a short description of what will be recorded when the user has not already authorized the write. After an authorized write, reopen the saved note and verify its contents and links. Report the path, evidence level, and any unresolved items.

The prompt and vault guides are the documentation authority for note structure and placement; this skill supplies the AcademicOffice checkpoint content and evidence gates. Do not edit those vault guides as part of recording a checkpoint unless separately requested.

## Completion report

Report what was done, who performed it, status, evidence level (`VERIFIED`, `REPORTED`, `UNVERIFIED`, or `FAILED`), artifact paths, limitations, and next action. Distinguish source inspection from runtime validation. Do not claim deployment when only a plan or scaffold exists.