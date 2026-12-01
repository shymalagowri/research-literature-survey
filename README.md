# research-literature-survey: a Claude Skill for literature surveys and research gap analysis

*(formerly `research-gap-finder`; see “Changes in v1.1” below)*

A Claude Skill that turns **one research topic** into a **review-ready research pack**:
faceted literature survey tables, an Indian and foreign patent landscape,
evidence-linked research gaps with priority scores,
objectives traced to gaps, a verification report, an Excel literature matrix and
(optionally) presentation slides in Gamma.

**Repository:** https://github.com/shymalagowri/research-literature-survey

Built by **Dr. S. Shymala Gowri**, Assistant Professor (Selection Grade), Department of
Information Technology, PSG College of Technology, Coimbatore, as part of *AI in Action:
Transforming Research and Engineering Education*.

---

## Why this skill

A literature survey for a project or thesis usually means searching several databases
separately, copying results into tables by hand, and finding gaps late. Generic chat
prompts give inconsistent tables and can invent references.

This skill fixes the **procedure**, not just the prompt:

| Problem | What the skill does |
|---|---|
| Ad-hoc searching | Plans sub-questions and queries, runs one search per sub-question, logs every query |
| Published and preprint work mixed | Consensus for peer-reviewed papers, alphaXiv for arXiv preprints, every paper tagged |
| Patents checked separately, if at all | 3–5 Indian and 3–5 foreign patents found with free web search (Google Patents, IP India journal), each one verified |
| No screening record | Inclusion/exclusion rules with PRISMA-style counts |
| Inconsistent tables | One fixed-column table per **facet** (comparison dimension) |
| Gaps by intuition | Coverage matrix + gap taxonomy; every gap cites its evidence |
| No way to choose a gap | Scores gaps on Novelty, Impact, Feasibility and Evidence (out of 20) |
| Hallucinated references | Every reference re-checked in OpenAlex; invented ones removed, wrong details corrected |
| Retracted papers cited | Retraction status checked for every reference |

## Workflow (Bloom's taxonomy)

```
Topic ─► 1 Scope ─► 2 Search ─► 3 Screen ─► 4 Extract ─► 5 Synthesise
          (Retrieve)            (Analyse)                 (Assess)
      ─► 6 Gaps ─► 7 Prioritise ─► 8 Formulate ─► 9 Verify ─► 10 Deliver
          (Assess)  (Evaluate)      (Create)       (Evaluate)
```

| Phase | Output |
|---|---|
| 1 Scope | Research question, 4–6 facets, sub-questions, search plan |
| 2 Search | Consensus + alphaXiv results, Indian + foreign patents, search log |
| 3 Screen | Included papers, PRISMA counts, Published/Preprint tags |
| 4 Extract | One literature table per facet |
| 5 Synthesise | Coverage matrix, key findings |
| 6 Gaps | 4–6 gaps with type and evidence |
| 7 Prioritise | Score table and top gap |
| 8 Formulate | Problem statement, SMART objectives, gap→objective traceability, design justification, innovation, key researchers |
| 9 Verify | Reference + retraction check, preprint → journal check, patent check, unverified claims, manual checklist |
| 10 Deliver | Report (Project Presentation structure), Excel matrix, optional Gamma deck |

## Repository structure

```
research-literature-survey/     ← the skill (this folder is what you install)
├── SKILL.md                    ← workflow instructions Claude follows
├── references/
│   ├── facet-library.md        ← comparison dimensions per domain
│   ├── patent-search.md        ← Indian + foreign patent search and checks
│   ├── screening-criteria.md   ← inclusion/exclusion rules, PRISMA counts
│   ├── gap-taxonomy.md         ← 8 gap types and how to evidence them
│   ├── scoring-rubric.md       ← gap prioritisation (out of 20)
│   └── verification-protocol.md
├── templates/
│   ├── project-presentation-template.md   ← report sections and order
│   ├── papers-schema.json          ← data format for the Excel script
│   └── gamma-deck-outline.md       ← slide plan for Gamma
└── scripts/
    ├── build_matrix.py         ← builds the multi-sheet Excel literature matrix
    └── verify_references.py    ← fallback reference check (OpenAlex + Crossref APIs)
examples/driver-drowsiness/     ← sample input and generated Excel matrix
evals/test-prompts.md           ← trigger and quality tests
releases/research-literature-survey.zip
```

Claude loads the skill in stages: only the `name` and `description` at first, the
`SKILL.md` instructions when a request matches, and each reference file only in the
phase that needs it. This keeps the context small even though the skill is detailed.

## Requirements

- A Claude plan with **Skills** and **code execution** enabled.
- **Connectors (all free to use):** Consensus and alphaXiv (search), OpenAlex
  (reference verification and retraction check), Gamma (optional, slides; free tier).
  Connect them in Claude under Settings → Connectors.
- **Web search** turned on in Claude (built in, free) for the patent search.

## Install

### Claude (web or desktop app)
1. Download `releases/research-literature-survey.zip` from this repository
   (https://github.com/shymalagowri/research-literature-survey/tree/main/releases).
2. In Claude, open **Settings → Capabilities** and make sure code execution / file
   creation is on.
3. Go to **Customize → Skills → + → Upload a skill**, and choose the ZIP.
4. Turn the skill's toggle **on**.

### Claude Code
```bash
git clone https://github.com/shymalagowri/research-literature-survey.git
cp -r research-literature-survey/research-literature-survey ~/.claude/skills/
```

## Use

Type a slash command, or just ask in plain language (the description triggers it):

```
/research-literature-survey vision-based driver drowsiness detection in low light and night driving
```

```
/research-literature-survey edge-based driver drowsiness detection using a synchronized wearable
physiological sensing platform; years 2021-2026; journals only; 10 papers; make Gamma slides
```

```
Do a literature survey and find research gaps on explainable AI for fetal distress
prediction from CTG signals, last 5 years.
```

Options you can add in the same line: year range, source rules (e.g. "SCIE journals
only", "no conference papers"), number of papers, conditions, and "make Gamma slides".

## Outputs

1. **Research pack report** following a Project Presentation structure: introduction,
   problem statement, search methodology, faceted literature survey, patent landscape
   (Indian and foreign), comparative
   analysis, gaps, prioritisation, objectives, traceability, design justification,
   innovation, methodology, feasibility, safety and ethics, key researchers,
   conclusion, references, verification report.
2. **`literature_matrix.xlsx`** with sheets: Summary, one per facet, Patents, Coverage,
   Search log, PRISMA, Gaps & scores, Traceability, Verification.
3. **Gamma slides** (on request).

See `examples/driver-drowsiness/` for a sample matrix.

## Validation: does it catch hallucinated references?

Phase 9 sends every reference to OpenAlex (`resolve_references`) and classifies it as
VERIFIED, CORRECTED, NOT FOUND (removed) or RETRACTED. Test results (details in
`evals/test-prompts.md`):

| Test | Result |
|---|---|
| 25 real references from a manual literature survey | 25 / 25 found, 0 retracted, missing DOIs filled |
| 3 invented references | 3 / 3 rejected |
| 2 real papers with wrong year / wrong authors | 2 / 2 flagged for correction |
| 1 known retracted paper | flagged as retracted |

Without the OpenAlex connector, `scripts/verify_references.py` does the same check
through the free OpenAlex and Crossref APIs (Crossref includes Retraction Watch data).

## Limitations and responsible use

- Consensus and alphaXiv cover only part of the literature. Cross-check in IEEE
  Xplore, Scopus or Web of Science before submission.
- Preprints are not peer-reviewed; they are tagged and treated as tentative evidence.
- AI can misread a paper. The skill audits itself, but **every reference and number
  must be checked by the researcher**.
- Free connector plans have rate limits; the skill waits and retries, so runs may be
  slower.
- The patent landscape is a prior-art scan for research planning, not a legal
  freedom-to-operate opinion. Indian numbers found on listing sites are marked
  "confirm on IP India InPASS".
- Do not enter confidential, unpublished or student data.
- The output is a first draft. Responsibility for research quality and decisions stays
  with the researcher.

## Changes in v1.1

| Area | Change |
|---|---|
| Name | Skill renamed `research-literature-survey` (Claude skill names use lowercase and hyphens, so `research_literature_survey` becomes `research-literature-survey`). Slash command: `/research-literature-survey`. |
| Rate limits | When Consensus is rate-limited (seen in testing), remaining sub-questions are merged and the shortfall is filled with OpenAlex `search_works`; PRISMA now counts OpenAlex hits. |
| Preprint → journal | Phase 9 now explicitly checks every preprint for a published version and retags it (the LDGCN case from testing). |
| Tags | Papers are tagged by real status, not by the tool that found them. |
| Status words | One set everywhere: VERIFIED, CORRECTED, NOT FOUND, RETRACTED, UNCHECKED (the script previously wrote `NOT_FOUND`). |
| Coverage matrix | `build_matrix.py` adds the “Patents claiming” row the workflow already required (patents can carry `attributes`). |
| Excel | Optional sheets: Search plan, Findings, Design justification, Key researchers; Verification sheet adds patent and unverified-claim counts. |
| Schema | Adds `title`, `arxiv_id`, `sub_questions`, `search_plan`, `findings`, `design_justification`, `key_researchers`, `identified_openalex`, patent `attributes`. |
| Facets | New facet sets: fairness / responsible ML, and health / social science / education studies. |
| Report | Scope line records missing or rate-limited connectors; verification section shows preprint → journal changes; AI-use disclosure appendix. |
| Gamma | Deck built only from the verified report; card count set from the plan; new Verification summary slide. |
| Docs | README tree now lists `verify_references.py`; the talk deck (slide 4) tree lists `patent-search.md`. |
| Repository | Moved to https://github.com/shymalagowri/research-literature-survey (previously `research-gap-finder`). |

## License

MIT. See `LICENSE`.
