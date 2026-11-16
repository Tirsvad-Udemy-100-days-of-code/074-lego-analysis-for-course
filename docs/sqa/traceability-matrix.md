# Traceability Matrix

## Metadata
| Key | Value |
| --- | --- |
| ID | TM-001 |
| CrossReference | [BC-001], [PP-001], [MIL-005] |

## Version History
| Date | Status | Author | Reviewer | Change | Commit |
| --- | --- | --- | --- | --- | --- |
| 2026-11-11 | Deprecated | Jens Tirsvad Nielsen | AI as stand-in for S01 | Initial version | [1ee907b] |
| 2026-11-16 | Accepted | Jens Tirsvad Nielsen | AI as stand-in for S01 | Rewritten for the baseline milestone MIL-005: merged the two Purpose sections, added the domain education of the changed documents, the milestone MIL-005 and the review records RC-014 to RC-017, and linked the review records of every document; corrected the repository name in the commit link; reviewed in autonomous mode, not independent | [5bb7235] |

---

## Purpose

Tracks backward and forward links between artifact instances so that the Business Case's cross-artifact traceability success criterion is measurable. A row is added or updated whenever an artifact instance is created or reviewed.

## Traceability Table

| Artifact Instance | Type | Language | Domain | Upstream (Backward Link) | Downstream (Forward Link) | Last Reviewed (RC-ID) |
| --- | --- | --- | --- | --- | --- | --- |
| [BC-001] | BC | en | education | - | [SA-001], [PP-001], [MIL-005] | [RC-014], [RC-001] |
| [SA-001] | SA | en | it | [BC-001] | [PP-001] | [RC-002] |
| [PP-001] | PP | en | education | [BC-001], [SA-001] | [MIL-001], [MIL-002], [MIL-003], [MIL-004], [MIL-005] | [RC-015], [RC-012], [RC-003] |
| [MIL-001] | MIL | en | it | [PP-001] | [MIL-002] | [RC-004] |
| [MIL-002] | MIL | en | it | [MIL-001] | [MIL-003] | [RC-005] |
| [PY-001] | PY | - | - | [MIL-002] | - | [RC-013], [RC-007] |
| [WIKI-001] | WIKI | en, da, ms | education | [MIL-003], [MIL-005] | - | [RC-017], [RC-010], [RC-009], [RC-008] |
| [MIL-003] | MIL | en | it | [MIL-002] | [MIL-004] | [RC-006] |
| [MIL-004] | MIL | en | it | [MIL-003] | [MIL-005] | [RC-011] |
| [MIL-005] | MIL | en | education | [PP-001], [BC-001], [MIL-004] | - | [RC-016] |

## Concern Coverage

| Concern (CN-ID) | Views that answer it | Decisions (ADR) | Quality check (TP) | Status |
| --- | --- | --- | --- | --- |
| CN-001 | [SA-001] | - | - | Covered by plan; verified at the gateway |
| CN-002 | [PP-001] | - | - | Covered by plan; verified at the gateway |
| CN-003 | [MIL-001] | - | - | Covered by plan; verified at the gateway |
| CN-004 | [MIL-002] | - | - | Covered by plan; verified at the gateway |
| CN-005 | [MIL-001] | - | - | Covered by plan; verified at the gateway |
| CN-006 | [MIL-001] | - | - | Covered by plan; verified at the gateway |

## Open Inconsistencies

| # | Views | Inconsistency | Found in (RC-ID) | Status | Resolved in |
| --- | --- | --- | --- | --- | --- |
| 1 | - | None found | - | Closed | - |

## Coverage Notes

- In Upstream, `-` means foundational; in Downstream, `-` means nothing is built on it yet.
- The domain of [BC-001], [PP-001], [MIL-005] and the wiki is `education` since [MIL-005]; the other documents keep the domain `it` they were accepted with (see the Open Issues of [PP-001]). [MIL-005] changes no source, test, notebook, data, image or wiki page.
- Code is traced as [PY-001]; its review records are [RC-007] and [RC-013]. The wiki records are [RC-008], [RC-009], [RC-010] and [RC-017]. The review records [RC-011] and [RC-012] review MIL-004 and the plan after it was added.
- The project has no `AD`, `TP`, `ADR`, `DICT` or view; the concerns are answered by the Go/No-Go criteria of the milestones.

---

[BC-001]: ../business-case.md
[SA-001]: ../stakeholder-analysis.md
[PP-001]: ../project-plan.md
[MIL-001]: ../milestones/mil-001-foundation.md
[MIL-002]: ../milestones/mil-002-analysis-library.md
[MIL-003]: ../milestones/mil-003-notebook-and-docs.md
[RC-001]: ./reviews/rc-001-business-case.md
[RC-002]: ./reviews/rc-002-stakeholder-analysis.md
[RC-003]: ./reviews/rc-003-project-plan.md
[RC-004]: ./reviews/rc-004-mil-001-foundation.md
[RC-005]: ./reviews/rc-005-mil-002-analysis-library.md
[RC-006]: ./reviews/rc-006-mil-003-notebook-and-docs.md
[RC-007]: ./reviews/rc-007-python-code-mil-002.md
[PY-001]: ../../src/lego_analysis
[RC-008]: ./reviews/rc-008-wiki-structure.md
[RC-009]: ./reviews/rc-009-wiki-language.md
[RC-010]: ./reviews/rc-010-wiki-published-check.md
[RC-011]: ./reviews/rc-011-mil-004-type-checking.md
[RC-012]: ./reviews/rc-012-project-plan-mil-004.md
[RC-013]: ./reviews/rc-013-python-code-mil-004.md
[MIL-004]: ../milestones/mil-004-type-checking.md
[WIKI-001]: ../wiki/Home.md
[1ee907b]: https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/074-lego-analysis-for-course/commit/1ee907ba62907d8d6db910d9c4ecdc94ee8ad9d0
[MIL-005]: ../milestones/mil-005-framework-baseline.md
[RC-014]: ./reviews/rc-014-business-case-baseline.md
[RC-015]: ./reviews/rc-015-project-plan-baseline.md
[RC-016]: ./reviews/rc-016-milestone-005.md
[RC-017]: ./reviews/rc-017-wiki-baseline.md
[5bb7235]: https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/074-Lego_Analysis_for_Course/commit/5bb72352c69e8db21cc93a0a5ae994805be750b4
