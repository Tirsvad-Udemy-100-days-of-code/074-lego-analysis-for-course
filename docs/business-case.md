# Business Case

## Metadata
| Key | Value |
| --- | --- |
| ID | BC-001 |
| CrossReference | [SA-001], [PP-001], [MIL-005] |
| Language | en |
| Domain | education |

## Version History
| Date | Status | Author | Reviewer | Change | Commit |
| --- | --- | --- | --- | --- | --- |
| 2026-11-11 | Deprecated | Jens Tirsvad Nielsen | AI as stand-in for S01 | Initial version | [1ee907b] |
| 2026-11-16 | Accepted | Jens Tirsvad Nielsen | AI as stand-in for S01 | Added objective 7, success criterion 7, a scope item, an out-of-scope item, a risk, an assumption and constraints for the baseline milestone MIL-005; set the domain to education; corrected the repository name in the commit link; reviewed in autonomous mode, not independent<br>Reviewed in RC-014: Go | [5bb7235] |

---

## Executive Summary

This project turns the Day 74 assignment of Udemy's "100 Days of Code: The Complete Python Pro Bootcamp" (aggregating and merging data in Pandas with a LEGO dataset) into a readable, runnable Python repository. It delivers a tested Python package that answers the five LEGO questions of the assignment, a Jupyter notebook that follows the lecture steps, a README and a three-language wiki (English, Danish, Bahasa Malaysia) with one screenshot per lecture step. The project proceeds because it is small, has a fixed source, and serves both the course participant and the people who compare solutions.

## Methodological and Standards Foundation

The project follows the SQA and QC framework mounted at `framework/`: artifacts are reviewed against their QC checklists, and quality criteria are tagged with ISO/IEC 25010:2023 characteristics. Domain modelling follows Larman's *Applying UML and Patterns* where a design artifact is needed. Source code follows the Python conventions of the `coding-conventions` skill and the layering of the `clean-architecture` skill.

## Problem Statement

The assignment ships as a single notebook with unstructured cells and no tests. A participant who wants to keep the work, share it or compare it with others has no runnable repository, no installation instructions, no explanation of what each step teaches, and no evidence that the answers are correct.

## Business Opportunity

A clean repository makes the solution reusable as a reference for other course participants and as a portfolio piece, and it records what was learned in each lecture step in three languages.

## Objectives

1. Answer the five assignment questions (largest set, first release year and its set count, theme with most sets, sets and themes per year, parts per set over time) with functions that carry the assignment's names.
2. Provide a Jupyter notebook that reproduces every lecture step, including the charts.
3. Provide automated tests that check each answer against the dataset.
4. Provide a README with set-up, run and test instructions, and a wiki in English, Danish and Bahasa Malaysia that explains what each lecture step teaches.
5. Provide one screenshot per lecture step in the README and the wiki.
6. Publish the repository with a description and topics.
7. Bring the finished project to the common baseline of the framework: the adopted framework release, a README that lists only the documents of the repository, project URL and author metadata, the editor settings of the baseline, an `.env.example` in the framework's form and a traceability matrix that covers every document ([MIL-005]).

## Scope

### In Scope

- The Day 74 lecture steps: colours, sets, sets per year, themes per year with `.agg()`, two-axis line chart, scatter plot of parts per set, themes and keys, merge and bar chart.
- A Python package under `src/`, tests under `tests/`, the notebook, the data and images supplied with the lecture.
- `pyproject.toml`, a Python `.gitignore`, a `.venv` set-up guide, README and wiki.
- A local scan with opengrep before every push.
- The baseline milestone [MIL-005]: the framework release, the README without the private framework files in its appendix, project URL and author metadata, `.editorconfig`, `.env.example`, a traceability matrix that lists every document, a review record for each changed document and for the wiki, and the Project Plan and Artifact Registry settings that belong to the baseline. It changes no behaviour of the program.

### Out of Scope

- Other days of the bootcamp.
- A web or desktop user interface.
- Updating the dataset beyond the 2020 snapshot supplied with the lecture.
- Hosting the notebook in Google Colab.
- Any change to `src/`, `tests/`, the notebook, the data, `docs/images/` or the wiki pages in the baseline milestone [MIL-005]. That milestone runs the tests only and fetches no new data.

## Expected Benefits

### Tangible Benefits

- A repository that runs with three commands and passes its tests.
- Nine step screenshots and a three-language wiki that can be reused for later days.

### Intangible Benefits

- Understanding of grouping, aggregation, merging and plotting in Pandas and Matplotlib.
- A pattern for turning a course notebook into tested code.

## Strategic Alignment

The project supports the course participant's goal of completing the bootcamp with work that is worth sharing, and it practises the framework's plan-first workflow on a small project.

## Success Criteria

| # | Criterion | Target | Measure |
| --- | --- | --- | --- |
| 1 | Assignment questions answered | 5 of 5 answered, values equal the lecture's (135 colours, first year 1949 with 5 sets, largest set 9,987 parts, Star Wars with most sets) | automated tests pass |
| 2 | Notebook runs | 100 % of cells execute without error from a fresh `.venv` | `jupyter nbconvert --execute` exits 0 |
| 3 | Documentation languages | 3 of 3 wiki languages with the same page set | file listing of `docs/wiki/` |
| 4 | Screenshots | 9 of 9 lecture steps have a screenshot in the README and the wiki | file listing of `docs/images/` |
| 5 | Security scan | 0 findings from opengrep before each push | opengrep exit code |
| 6 | Runtime dependencies | at most 2 (pandas, matplotlib) | `pyproject.toml` |
| 7 | The baseline milestone is done (objective 7) | `framework/scripts/check-readme.sh`, `check-languages.sh`, `check-qc-tags.sh` and `check-editorconfig.sh` exit with code 0, `python -m pytest` passes, 100 % of the continuous integration (CI) checks of the pull request of [MIL-005] pass | The script exit codes and the pull request status on the git host |

## Risks

| Risk | Impact | Mitigation |
| --- | --- | --- |
| The dataset licence or the course material licence forbids republishing | The repository must be private or the data removed | Data is Rebrickable's public dataset supplied with the lecture; the README names the source and the licence note |
| A lecture value differs from the computed value because of a different Pandas version | A test fails | Tests assert exact values from the supplied snapshot and the lockfile-free `pyproject.toml` pins a minimum version only |
| Screenshots drift from the code | The documentation misleads | One script regenerates all screenshots from the code |
| A token leaks into the repository | Account compromise | `.env` is ignored by git, is never read by the project code and is never printed |
| The documents of the baseline milestone [MIL-005] change documents that were accepted earlier, and an AI stand-in for S01 reviews them | A defect is missed because the review is not independent | Every review record of the baseline says `Mode: autonomous, not independent`, `src/`, `tests/`, the notebook, the data and the wiki pages are not changed, the tests run before and after, and the end-of-run summary lists the reviews for challenge |

## Assumptions

- S01 is the Product Owner, developer and reviewer; the AI acts as stand-in reviewer in autonomous mode.
- The dataset supplied with the lecture is the only data source.
- Python 3.13 is installed on the machine of S01.
- The Product Owner (PO) language is English. The PO domain is education since [MIL-005] (it was IT until then; the documents that [MIL-005] does not change keep the domain `it`, see the Open Issues of [PP-001]).

## Constraints

- Target completion: 2026-11-12 (one working day plus review).
- The baseline milestone [MIL-005] starts 2026-11-16 and is finished within one week, by 2026-11-23; the target of 2026-11-12 above was met by the milestones MIL-001 to MIL-004. For [MIL-005] only, an AI stand-in for S01 reviews and accepts the changed documents.
- The repository holds no secret and the program reads no environment variable: `.env.example` holds empty placeholders only.
- Python 3.13 or newer, a local `.venv`, configuration in `pyproject.toml`.
- Folder structure `src/`, `tests/`, `docs/`.
- One branch and one pull request per milestone.
- Runtime dependencies only where needed (pandas, matplotlib); the notebook tools are development dependencies.

## Cost–Benefit Assessment

| Costs | Benefits |
| --- | --- |
| About one working day of effort by S01 with AI assistance; no licence or hosting cost | A shareable, tested reference solution and a three-language explanation; the justification is qualitative because the project has no revenue |

## Stakeholders

| Stakeholder ID (SA) | Interest in this project |
| --- | --- |
| S01 | Completes the assignment and owns the result |
| S02 | Runs and compares the code |
| S03 | Browses the repository for ideas |

## Recommendation

Proceed — the scope is small, the data is available and the result serves all three stakeholders.

---

[SA-001]: ./stakeholder-analysis.md
[1ee907b]: https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/074-lego-analysis-for-course/commit/1ee907ba62907d8d6db910d9c4ecdc94ee8ad9d0
[PP-001]: ./project-plan.md
[MIL-005]: ./milestones/mil-005-framework-baseline.md
[5bb7235]: https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/074-Lego_Analysis_for_Course/commit/5bb72352c69e8db21cc93a0a5ae994805be750b4
