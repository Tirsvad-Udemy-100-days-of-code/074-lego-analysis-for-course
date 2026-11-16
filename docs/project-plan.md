# Project Plan

## Metadata
| Key | Value |
| --- | --- |
| ID | PP-001 |
| CrossReference | [BC-001], [SA-001], [MIL-001], [MIL-002], [MIL-003], [MIL-004], [MIL-005] |
| Language | en |
| Domain | education |

## Version History
| Date | Status | Author | Reviewer | Change | Commit |
| --- | --- | --- | --- | --- | --- |
| 2026-11-11 | Deprecated | Jens Tirsvad Nielsen | AI as stand-in for S01 | Initial version | [1ee907b] |
| 2026-11-12 | Deprecated | Jens Tirsvad Nielsen | AI as stand-in for S01 | Added gateway MIL-004 (type checking, packaging fixes, notebook answers) at S01's request | [6bcfb5d] |
| 2026-11-16 | Accepted | Jens Tirsvad Nielsen | AI as stand-in for S01 | Added the baseline gateway MIL-005 with its schedule row, scope coverage, dependency, risk and Gantt entries; corrected the Purpose (four gateways, not three) and the Open Issue about the traceability matrix; recorded the move of the end date, the domain, the prompt log, the missing workflow file and the earlier repository spelling in the Planning Assumptions and Open Issues; set the domain to education; corrected the repository name in the commit links; reviewed in autonomous mode, not independent<br>Reviewed in RC-015: Go | [5bb7235] |

---

## Purpose

This plan schedules four gateways that turn the Day 74 LEGO assignment into a tested repository, a notebook and a three-language wiki, inside the Business Case constraint of completion by 2026-11-12, and, since the baseline gateway [MIL-005], a fifth gateway that brings the finished project to the baseline of the framework without changing the program.

## Planning Assumptions

- The plan starts 2026-11-11 and ends 2026-11-12, per the Business Case constraint ([BC-001]).
- One branch and one pull request per gateway; each pull request closes its issues.
- Stakeholders are served as [SA-001] sets out: S01 accepts the plan in chat; S02 and S03 are informed through the README and the wiki.
- Baseline: the plan was created fresh; no earlier baseline exists.
- The baseline gateway MIL-005 starts 2026-11-16 and ends 2026-11-23, one week (source: [BC-001], Constraints). It brings the finished project to the baseline of the framework, a decision of S01. The decision dates of MIL-001 to MIL-004 stay as their milestone documents give them, so the end date of the plan moves from 2026-11-12 to 2026-11-23.
- For MIL-005 S01 has authorised the assistant to commit, push, open the pull request and merge it, and the review is done by an AI stand-in for S01 (source: [BC-001], Constraints and Risks).
- The PO language is English; the domain is IT until [MIL-005] and education since.

## Gateway Schedule

| Gateway | Document | Window | Decision date | Owner | Stories | Main deliverable | Milestone |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Foundation | [MIL-001] | 2026-11-11 | 2026-11-11 | S01 | none (technical tasks) | Project configuration, data, set-up guide, repository description | [MIL-001 milestone](https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/074-lego-analysis-for-course/milestone/464) |
| Analysis library | [MIL-002] | 2026-11-11 | 2026-11-11 | S01 | none (technical tasks) | Tested `lego_analysis` package | [MIL-002 milestone](https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/074-lego-analysis-for-course/milestone/465) |
| Notebook and documentation | [MIL-003] | 2026-11-11 to 2026-11-12 | 2026-11-12 | S01 | none (technical tasks) | Notebook, screenshots, README and wiki in en, da and ms | [MIL-003 milestone](https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/074-lego-analysis-for-course/milestone/466) |
| Type checking, packaging fixes and notebook answers | [MIL-004] | 2026-11-12 | 2026-11-12 | S01 | none (technical tasks) | Strict type check, SPDX licence, notebook answers | [MIL-004 milestone](https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/074-lego-analysis-for-course/milestone/485) |
| Framework Baseline | [MIL-005] | 2026-11-16 to 2026-11-23 | 2026-11-23 | S01 | none (technical tasks) | Branch `mil-005-framework-baseline` merged: the adopted framework release, the README, project URL and author metadata, `.editorconfig`, `.env.example`, the traceability matrix and the review records | [Milestone 595][ms-595] |

```plantuml
@startgantt
Project starts 2026-11-11
[Foundation] starts 2026-11-11 and ends 2026-11-11
[Foundation Go/No-Go] happens 2026-11-11
[Analysis library] starts 2026-11-11 and ends 2026-11-11
[Analysis library Go/No-Go] happens 2026-11-11
[Notebook and documentation] starts 2026-11-11 and ends 2026-11-12
[Notebook and documentation Go/No-Go] happens 2026-11-12
[Type checking and notebook answers] starts 2026-11-12 and ends 2026-11-12
[Type checking and notebook answers Go/No-Go] happens 2026-11-12
[Framework Baseline] starts 2026-11-16 and ends 2026-11-23
[Framework Baseline Go/No-Go] happens 2026-11-23
@endgantt
```

## Scope Coverage

| Business Case scope item | Gateway |
| --- | --- |
| Python package under `src/`, tests under `tests/` | [MIL-002] |
| `pyproject.toml`, `.gitignore`, `.venv` guide, data and images | [MIL-001] |
| The Day 74 lecture steps as a notebook | [MIL-003], [MIL-004] (answers to the five questions) |
| Tested Python package (strict type check, current packaging metadata) | [MIL-004] |
| README and wiki | [MIL-003] |
| Local opengrep scan before every push | [MIL-001], [MIL-002], [MIL-003], [MIL-004] |
| The baseline: framework release, README, metadata, editor settings, environment template, traceability matrix, review records (objective 7) | MIL-005 |

## Dependencies

```
MIL-001 → MIL-002 → MIL-003 → MIL-004 → MIL-005
```

A No-Go on a gateway holds the later gateways; S01 decides whether the end date 2026-11-12 moves, and records the move in a new Version History row of this plan.

## Plan Risks

| Risk | Impact | Mitigation |
| --- | --- | --- |
| The git host is unreachable or a token lacks a scope | Issues, pull requests or the description cannot be published | The work stays on local branches; the run stops and reports |
| Language criteria 3, 5 and 9 of QC-LANG-001 cannot be closed by a stand-in | A document stays `Go-with-conditions` | S01 confirms them in chat when accepting the plan |
| Screenshots drift from the code | Documentation misleads | One script regenerates every screenshot |
| A continuous integration (CI) check fails on the pull request of MIL-005 | The merge is delayed past 2026-11-23 | The failure is fixed on the same branch and the checks run again; after three failed rounds on one cause the work stops and S01 decides (trace: success criterion 7 of [BC-001]) |

## Open Issues

- No domain dictionary (`DICT`) is written; the PO terms are those of the course and are used consistently. S01 may ask for one later.
- No governance document is planned; the traceability matrix [TM-001] is the single-project minimum and lists every document.
- Domain: since [MIL-005] the plan, the Business Case and the baseline milestone have the domain `education`. The other documents (Stakeholder Analysis and the milestones MIL-001 to MIL-004) keep the domain `it` they were accepted with; they are not changed by the baseline, and a change of their domain would need a new review of each.
- The prompt log `docs/ai-prompts/` is listed in `.gitignore` and not tracked (the repository is public); MIL-005 keeps its prompt log in the new session folder `session-002` there.
- The project has no workflow file of its own; the pull request of MIL-005 is checked by the shared CI checks of the git host.
- The repository was renamed after the first commit links were written: older documents (Stakeholder Analysis, milestones, review records) and the image links of the wiki pages still contain the earlier spelling `074-lego-analysis-for-course`. The git host forwards that address to the current repository; MIL-005 corrects the link only in the documents it changes (Business Case, Project Plan, README, Traceability Matrix) and leaves the other documents and all wiki pages as they were accepted.
- The wiki pages are not changed by MIL-005: all 37 files of `docs/wiki/` equal the published wiki, and the sidebar already starts with its title.
- The project is a Jupyter notebook backed by a small Python package (`src/lego_analysis`) with 71 tests; it has no server, no Dockerfile and no workflow file. The program reads no environment variable and no `.env` file, and no secret is in the repository. The baseline changes neither the program, the notebook nor the data.

---

[BC-001]: ./business-case.md
[SA-001]: ./stakeholder-analysis.md
[MIL-001]: ./milestones/mil-001-foundation.md
[MIL-002]: ./milestones/mil-002-analysis-library.md
[MIL-003]: ./milestones/mil-003-notebook-and-docs.md
[MIL-004]: ./milestones/mil-004-type-checking.md
[1ee907b]: https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/074-lego-analysis-for-course/commit/1ee907ba62907d8d6db910d9c4ecdc94ee8ad9d0
[6bcfb5d]: https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/074-lego-analysis-for-course/commit/6bcfb5d5c10e7f5512493b75214bcf1baa512314
[TM-001]: ./sqa/traceability-matrix.md
[MIL-005]: ./milestones/mil-005-framework-baseline.md
[ms-595]: https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/074-lego-analysis-for-course/milestone/595
[5bb7235]: https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/074-Lego_Analysis_for_Course/commit/5bb72352c69e8db21cc93a0a5ae994805be750b4
