# Scheduled Update Protocol

This repository is maintained as an **accuracy-first living bibliography** for LLM/VLM/Agent reliability. Automated refreshes run every 12 hours and should prefer a smaller, verifiable list over an inflated list with incorrect venue or presentation labels.

## 1. Research scope

Search all three system families:

1. **LLM** — language models, reasoning models, RAG systems.
2. **VLM / LVLM / MLLM** — vision-language and multimodal foundation models.
3. **Agent / Agentic AI / VLA** — tool-using, GUI, embodied, robotic and multi-agent systems when reliability/failure awareness is a central contribution.

Search the following concept families, including close variants:

- hallucination / confabulation / factuality / faithfulness;
- hallucination detection, localization, attribution, verification, evaluation and mitigation;
- uncertainty detection, estimation, quantification, decomposition and calibration;
- confidence estimation, semantic entropy / semantic uncertainty, knowledge boundaries;
- failure detection, failure prediction, error detection, failure diagnosis and failure attribution;
- runtime monitoring, trajectory monitoring, execution failure and agent failure;
- OOD / out-of-distribution detection when explicitly tied to LLM/VLM/Agent reliability;
- abstention, selective prediction, selective generation, selective planning;
- uncertainty-aware evaluators, reward/evaluation models and benchmarks when they directly detect or quantify reliability failures.

Do not include a paper merely because it mentions uncertainty or failures. Reliability detection/evaluation/quantification/mitigation must be a material part of the contribution.

## 2. Venue priorities

Primary conference targets: **CVPR, ICCV, ECCV, NeurIPS, ICLR, ICML**.

Also search **ACL, EMNLP, NAACL, AAAI** and other clearly strong venues when directly relevant.

Primary journal targets include **IEEE TPAMI/PAMI, IEEE TMM, Nature, Nature Machine Intelligence, Nature Communications, and Scientific Reports when directly on-topic**. Other high-quality journals may be retained only when the reliability contribution is central and the publication status is verified from the official publisher.

Workshop-only and position papers may be retained only when unusually relevant and must be explicitly marked as such. They must never be represented as main-conference papers.

## 3. Authoritative source hierarchy

Use authoritative sources whenever available:

1. official conference schedule, virtual conference, oral/highlight/spotlight/poster pages;
2. official OpenReview venue record;
3. CVF Open Access, NeurIPS proceedings, PMLR, ACL Anthology;
4. IEEE Xplore, Nature Portfolio, official journal/publisher pages;
5. author/project page only as supporting evidence when a stronger venue source does not expose the needed metadata;
6. arXiv / generic OpenReview submission for discovery only unless official acceptance is independently verified.

If sources conflict, the official venue record wins. Record unresolved conflicts conservatively.

## 4. Acceptance and track verification

For every candidate, verify as much as possible:

- exact title;
- author list;
- publication year;
- venue;
- main conference vs Findings vs workshop vs position paper vs dataset/benchmark track vs journal;
- canonical paper/venue URL;
- presentation type when applicable.

Exclude withdrawn, rejected and desk-rejected submissions from accepted-paper lists. Do not infer acceptance from an arXiv comment without an official venue record.

## 5. Presentation-status rules

Allowed values are **single normalized labels only**: `Oral`, `Highlight`, `Spotlight`, `Poster`, `Not verified`, and `N/A` for journals.

Always retain the **highest-status verified label** rather than concatenating presentation formats. The normalization priority is:

`Oral > Highlight > Spotlight > Poster > Not verified`.

Therefore:

- `Oral + Poster` → **`Oral`**;
- `Highlight + Poster` → **`Highlight`**;
- `Spotlight + Poster` → **`Spotlight`**.

Never store or display combination labels such as `Oral + Poster`, `Highlight + Poster`, or `Spotlight + Poster`. At conferences where oral/highlight/spotlight papers are also physically presented as posters, the poster component is treated as the base presentation format and is omitted in favor of the more selective designation.

Presentation status must be supported by a primary or official source. In particular:

- absence from an oral list does **not** prove Poster;
- an accepted-paper proceedings page alone does **not** prove Poster;
- an author-maintained list can support a label, but should not override a conflicting official conference page;
- when no authoritative presentation evidence is found, use **`Not verified`** instead of guessing.

## 6. Deduplication and metadata upgrades

Deduplicate by normalized canonical title, then use DOI / OpenReview / CVF / proceedings identifiers as secondary checks. Treat conference versions and their arXiv preprints as the same work unless the publication is substantively different.

When a preprint later becomes officially accepted, upgrade the existing record rather than adding a duplicate. When a presentation label is published later, update the existing record. `data/corrections.json` is loaded last by the web page and can be used for high-confidence metadata corrections that should override older seed records.

## 7. Repository update contract

Maintain:

- `data/papers.json` as the legacy/seed collection;
- `data/expanded_YYYY.json` as systematic year-specific expansion files;
- dated expansion/correction files for incremental verified additions;
- `data/corrections.json` for verified overrides;
- `README.md`, `index.html`, and this protocol so they remain consistent with the taxonomy and data model.

The web page must merge all datasets, normalize legacy `domain/topic` fields to the newer `system_type/research_tasks` taxonomy, normalize any legacy combined presentation labels to the single highest-status label, deduplicate by title, and apply correction records last.

Commit only when there is a substantive verified addition, correction, or metadata upgrade. A no-change search should not create a cosmetic commit.

## 8. Reporting after each run

Report concisely:

- number and titles of newly added high-confidence papers;
- corrected venue/track/presentation metadata;
- newly verified Oral/Highlight/Spotlight/Poster labels;
- important candidates deliberately excluded because acceptance or status could not be verified;
- authoritative source families checked;
- whether GitHub was updated.

The guiding rule is **accuracy first, completeness second, and explicit uncertainty instead of invented metadata**.

## 9. Completion and synchronization integrity

Before reporting a refresh as complete, reconcile the default branch with prior automation branches or pending commits. Additions count as repository updates only when their data file is reachable from the default branch and loaded by index.html. A successful write to a side branch is not a completed repository update.

Check newly indexed proceedings volumes and distinguish Main Conference, Findings, Industry, Dataset/Benchmark, and Workshop records. For CVPR, inspect the separate Findings proceedings as well as the main proceedings; for ACL/EMNLP, inspect newly indexed Anthology volumes. Keep presentation status at Not verified unless an official schedule, virtual page, or venue record explicitly supports the label. Treat the default branch as the live source of truth.

## Verified additions — 2026-11-18

- Added `data/expanded_2026_11_18.json` with two officially published EMNLP 2026 Findings records: ToolHACE and DynHD (ACL Anthology IDs `2026.findings-emnlp.1919` and `2026.findings-emnlp.368`).
- Both are `Not verified` for presentation status; no inferred Poster or higher-status labels.
- Additional discovery candidates await comprehensive cross-file deduplication and authoritative presentation checks.

## Verified additions — 2026-11-19

- Added EMNLP 2026 Findings paper *Dynamic Alignment Compensation for Hallucination Mitigation in Large Vision-Language Models* to the existing November expansion file (official ACL Anthology ID `2026.findings-emnlp.161`, DOI `10.18653/2026.findings-emnlp.161`).
- `presentation: Not verified`; no inferred Poster or higher label.
- Audited discovered candidate titles across the seed database, year expansions and correction file; previously indexed titles were not re-added.

## Official backfill — 2026-11-19 (additional pass)

- Added five EMNLP 2026 Main Conference/Findings papers in `data/expanded_2026_11_19.json`: Agentic Uncertainty Quantification, INTRYGUE, When Response Variation Does Not Indicate Uncertainty, CHARM, and K-FinHallu.
- Official source: ACL Anthology individual proceedings pages; all presentation labels are `Not verified` (no unsupported Poster inference).
- Deduplicated against the canonical seed, corrections, and all pre-existing year/date expansion files by title. No historical status correction established.

## Official additions — 2026-11-20

- Added three ACL Anthology-verified records to `data/expanded_2026_11_20.json`: TRUST agent tool-use uncertainty (EMNLP Findings), abstention prompt-artifact analysis (EMNLP Main), and SHROOM-Visions 2026 overview (UncertaiNLP Workshop, separately classified).
- Each uses a single `Not verified` presentation label; no oral/spotlight/poster inference.
- Confirmed that the previously added FLOW-ABSTAIN, Sieve and Sage, pre-generation epistemic routing and related items were already in the October 28 expansion; did not duplicate them.

## Additional EMNLP Main verification — 2026-11-20

- Added `data/expanded_2026_11_20_pm.json` with three official EMNLP 2026 Main papers: *Beyond the Final Layer* (`2026.emnlp-main.958`), *The Mirage of Calibrated Confidence* (`2026.emnlp-main.1506`), and *OmniHalluc-L* (`2026.emnlp-main.882`).
- Each is recorded as `Not verified` for presentation because the official proceedings record does not establish Oral, Highlight, Spotlight, or Poster.
- Cross-checked titles against all currently tracked JSON bibliography files before inclusion.

## Official EMNLP Main additions — 2026-11-21

- Added `data/expanded_2026_11_21.json` with four official EMNLP 2026 Main papers: PropUQ-MAS (`2026.emnlp-main.891`), Last Step Matters (`2026.emnlp-main.475`), HaluMem (`2026.emnlp-main.220`), and Perceive, Localize, Reflect (`2026.emnlp-main.1597`).
- Official ACL Anthology records verified title, authors, track and DOI. All presentation statuses remain `Not verified`; no unsupported oral/spotlight/poster inference.

## Supplementary verified additions — 2026-11-21

- Added `data/expanded_2026_11_21_pm.json`: 9 papers verified against ACL Anthology (7 EMNLP Main/Findings) and CVF Open Access (2 CVPR Main).
- Verified title, authors, year, venue/track, official URL and DOI where available; `presentation` remains `Not verified` absent official presentation evidence.
- Checked all existing JSON expansion files for exact-title matches; an already indexed CVPR paper, *Same Attention, Different Truths*, was not duplicated.
- Maintained `data/papers.json` as seed and loaded the new expansion file in `index.html`.

## Official EMNLP additions — 2026-11-22

- Three unique officially verified ACL Anthology records: DualStake (EMNLP Main), From Answers to Interpretations (Findings), Tracking Truth Through Layers (Findings).
- Cross-file title matching against all existing data JSON files found no duplicates. DOI, authors, venue, track and official links verified.
- Presentation for all three: `Not verified`. No new Oral/Highlight/Spotlight/Poster or historical correction this run.
- Other conference and journal sources were not exhaustively audited in this pass.

### 2026-11-22 supplemental verification

Added one officially indexed EMNLP 2026 Findings paper: Jing et al., *A Comprehensive Analysis for Visual Object Hallucination in Large Vision-Language Models* ([ACL Anthology](https://aclanthology.org/2026.findings-emnlp.115/)). Cross-checked all existing data JSON files for the canonical title. No official presentation status was identified, so `Not verified` is retained. Updated `data/expanded_2026_11_22.json` in place. No new data file is required; `index.html` already loads it.

## Verified additions — 2026-11-23

Three official EMNLP 2026 proceedings records added in `data/expanded_2026_11_23.json`: Ask or Assume? (Findings, ACL Anthology `2026.findings-emnlp.15`); How to Speculate about Uncertainty in Agentic Coding? (Industry Track, `2026.emnlp-industry.206`); SVR-MAD (Findings, `2026.findings-emnlp.483`). Presentation remains `Not verified` for all three. No legacy combination presentation labels found in the inspected historical JSON files. The canonical seed `data/papers.json` is unchanged.

## Verified additions — 2026-11-23 PM

Added three EMNLP 2026 Main Conference papers in `data/expanded_2026_11_23_pm.json`: AgentHallu (`2026.emnlp-main.925`), LexAgentHallu (`2026.emnlp-main.2121`), and Teaching LLMs to Abstain via Fine-Grained Semantic Confidence Reward (`2026.emnlp-main.243`). Verified from official ACL Anthology proceedings; all presentation labels remain `Not verified`. No changes to canonical seed database.

## Verified additions — 2026-11-24

Added one CVPR 2026 Main Conference paper, *Breaking the Illusion: When Positive Meets Negative in Multimodal Decoding* (Yubo Jiang et al., pp. 4210–4220), to `data/expanded_2026_11_24.json`. Verified against the [CVF Open Access proceedings](https://openaccess.thecvf.com/content/CVPR2026/html/Jiang_Breaking_the_Illusion_When_Positive_Meets_Negative_in_Multimodal_Decoding_CVPR_2026_paper.html). No matching title in the 29 pre-existing data JSON files. Presentation remains `Not verified`; no new official presentation labels or metadata corrections. `data/papers.json` remains unchanged.

## Verified additions — 2026-11-30

Five November IJCNLP-AACL 2026 papers (two main-conference long papers and three Findings papers) were added after checking the 30-file historical index. All presentation statuses are `Not verified`.

- [DECK: A Consistency × Confidence Taxonomy of LLM Hallucinations](https://aclanthology.org/2026.findings-aacl.164/) — Findings; hallucination detection, confidence estimation, uncertainty evaluation.
- [When Do Supervised UQ Ensembles Improve LLM Hallucination Detection? A Robustness Study](https://aclanthology.org/2026.findings-aacl.159/) — Findings; hallucination detection, uncertainty estimation, distribution shift.
- [Detect Before You Disambiguate: Perturbation-Based Input Ambiguity Detection in LLMs](https://aclanthology.org/2026.aacl-long.256/) — Main Conference; input uncertainty, ambiguity detection.
- [Quantifying Uncertainty Through Coverage in Latent Semantic Space](https://aclanthology.org/2026.findings-aacl.125/) — Findings; uncertainty estimation, hallucination detection.
- [The Geometry of Uncertainty in Language Model Representations](https://aclanthology.org/2026.aacl-long.122/) — Main Conference; uncertainty detection, hallucination detection, representation probing.

## Verified additions — 2026-12-01

- Added [HALT: Hallucination Assessment via Log-probs as Time series](https://aclanthology.org/2026.emnlp-main.399/) (EMNLP 2026 Main Conference; LLM hallucination detection and confidence estimation) in `data/expanded_2026_12_01.json`. Official ACL Anthology title, authors, DOI and pages verified; presentation remains `Not verified`.
- Compared all 31 previous data blob SHAs against the persistent index in a single recursive tree read; no changed shards or matching title/identifier. Seed unchanged.
