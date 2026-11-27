# Paper lifecycle patterns (adapted)

Source: HKUSTDial/Supervisor-Skills — `intro-drafter`, `benchmark-paper-template`, `rebuttal-guidance` (Yuyu Luo et al., CC BY-NC-SA 4.0). These are adapted checklists, not verbatim skill imports; upstream SKILL.md files were not copied. Any derivative stays non-commercial, share-alike, and keeps this attribution.

Use these patterns with the tridharma brief and evidence gates. They never override source rules, synthetic-data rules, or role routing in `SKILL.md`.

## 1. Introduction drafting (STEM/technical)

Trigger: user asks to draft, outline, or restructure the Introduction of a technical paper.
Owner: SAGA writes; MIMIR supplies verified literature; HEIMDALL reviews.

Internal scaffold (do not print it):

1. Background + real running example + why the problem matters.
2. Limitations of prior work (at most three).
3. Problem essence and goal, with hard constraints explicit. Short bridge for a Technique paper; load-bearing for a New Problem/Setting paper.
4. Key challenges (at most three).
5. Solution overview, one module per challenge.
6. Contributions (three or four), each mapped to a section.

Checks before prose: the running example returns in paragraph 5 or 6; every challenge answers a limitation or hard constraint; the goal matches contribution 1; challenges map one-to-one to modules; contributions map to sections; no vague "extensive experiments" claim.

Output discipline: six flowing paragraphs, no labels/checklists/tables in the delivered text; numeric citations by first appearance, verified through MIMIR; no invented numbers, percentages, or speedups; unsupported superlatives stripped; optional closing note of at most three lines for gaps only.

Non-STEM by method: do not force the six-paragraph scaffold. Use the standard scientific-writing path with the same evidence rules.

## 2. Benchmark / evaluation paper structuring

Trigger: writing or auditing a benchmark/evaluation paper, its Introduction, or its construction and experiment plan.
Owner: MIMIR for the gap and prior-benchmark table; EITRI only for prototype/tooling inside an explicit scope; SAGA for the structure; HEIMDALL for review.

Five-pillar audit — table columns: pillar / covered? / current content / improvement:

- **Research Gap**: a concrete failure case plus at most three prior benchmarks being addressed.
- **Construction Pipeline**: source selection, generation, annotation, quality control, split strategy, statistical profile.
- **Evaluation Framework**: difficulty tiers, error taxonomy, per-dimension rubrics; explains why the taxonomy diagnoses the gap.
- **Empirical Findings**: multi-angle comparison condensed into bolded *Finding X:* statements, each actionable.
- **Companion Method**: optional; mark `NA` unless a specialized model is warranted.

Introduction chain: background + running example (Figure 1); existing-benchmark limitations (at most three); two or three RQs; design considerations (quality, scale, coverage, reproducibility, contamination resistance); proposal; contributions (typically four).

Section skeleton: §2 task + design goals (G1 coverage, G2 fine-grained diagnostics, G3 reproducibility, G4 contamination resistance); §3 construction pipeline (canonical pipeline figure); §4 optional companion method; §5 experiments organized by RQ with Overall table, fine-grained analysis, human baseline when available; §6 discussion and research opportunities; §7 related work with benchmark comparison table.

Pre-submission self-check: Introduction / Benchmark section / Experiments / Overall, with CRITICAL / MAJOR / MINOR severity. Any unresolved CRITICAL or MAJOR item blocks completion.

Benchmark versus technique paper: the contribution is the evaluation dimension or dataset, not a new algorithm; the heaviest chapter is pipeline + evaluation framework; Figure 1 is a running example plus pipeline, not a method framework.

## 3. Rebuttal guidance

Trigger: user pastes reviewer comments and asks how to respond. If no review text is provided, ask for it first.
Owner: SAGA prepares guidance; HEIMDALL independently checks integrity. Nothing is posted to a venue without explicit user approval.

Procedure:

1. Inventory every numbered Weakness/Question (ID / type / one-line summary). If only one reviewer block was pasted, ask whether others exist.
2. Classify each item as `misunderstanding | evidence_gap | novelty | baseline_fairness | scope_claim | writing_clarity | theory | efficiency | other`.
3. Match reviewer mindset from behaviour signals (openness, severity, constructiveness, specificity, skepticism, harshness, actionability); state the cluster, confidence, and the phrases that triggered it. Do not invent historical statistics.
4. Set strategy priorities for that mindset. Use historical up-rates or rule-stat differences only when the data is actually available; otherwise state the limitation.
5. Per-concern block: type, mindset-aware strategy, structure `Acknowledge → Response → Evidence → Revision note`, where to look in the paper, the exact new experiment if needed, tone note, template choice, and what to avoid. Mark unverified items `[TO VERIFY]`.
6. Integrity gate: every W/Q has a block; no fabricated numbers; defensive phrasing flagged; overpromise risk flagged for `scope_claim` and `evidence_gap`; output is guidance, not ready-to-paste final prose.

Output: `## Rebuttal Guidance` with a mindset summary, three to five global priorities, per-concern blocks, and checklist highlights.
