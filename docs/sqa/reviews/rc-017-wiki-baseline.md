# Review Record: WIKI-001 against QC-WIKI-001

## Metadata
| Key | Value |
| --- | --- |
| ID | RC-017 |
| CrossReference | [WIKI-001], [QC-WIKI-001] |

## Version History
| Date | Status | Author | Reviewer | Change | Commit |
| --- | --- | --- | --- | --- | --- |
| 2026-11-16 | Accepted | Jens Tirsvad Nielsen | AI as stand-in for S01 | Initial review record; verdict Go (autonomous, not independent) | [5bb7235] |

---

## Artifact Under Review

- Instance reviewed: [WIKI-001]
- Checklist used: [QC-WIKI-001]
- Scope: full review
- Language and domain: en, da, ms / education (a wiki is not an artifact with Language and Domain rows)
- Language reviewer: none (the stand-in reads English and knows the education domain)
- Mode: autonomous, not independent (AI as stand-in for S01)

## Checklist Results

| # | Criterion | Status | Evidence/Notes |
| --- | --- | --- | --- |
| 1 | The wiki has a `_Sidebar.md`, because the host lists subpages only through it | Pass | docs/wiki/_Sidebar.md exists. |
| 2 | The sidebar starts with the wiki's title in bold, then one list of the pages in the primary language (English), `Home` first | Pass | The sidebar starts with the wiki title in bold (LEGO Analysis for Course), then one list of the twelve English pages with Home first. |
| 3 | The page list holds a link to every English page of the wiki, and no link points to a page that does not exist | Pass | The list links Home, Getting-Started, Step-1 to Step-9 and Summary; each of these files exists in docs/wiki/, no other English page exists, and a script found no broken link between pages. |
| 4 | A `**Related**` section follows the page list only when the wiki has related wikis (for example the checklists wiki for a framework wiki); each entry is a link to that wiki's Home. A wiki with nothing related has no such section | Pass | The wiki has no related wiki, so the sidebar has no Related section. |
| 5 | A `**Languages**` section is the last section of the sidebar. It has one line per language, the language written in that language, linking to that language's `Home` page | Pass | The Languages section is the last section and has one line each for English, Dansk and Bahasa Melayu, linking to Home, Home-da and Home-ms. |
| 6 | The sidebar does not repeat the page list per language | Pass | The page list appears once. |
| 7 | A sidebar produced by a generator carries a comment that says so and names the generator; the generator is changed, not the page | N-A | The sidebar is written by hand; no generator produces it. |
| 8 | The wiki has a `Languages` line on each page (criterion 11), so the sidebar is not the only way to switch language | Pass | Each page has the language line as its first line. |
| 9 | Every wiki exists in English and, as a minimum, in the language the project's registry names as the PO language; further languages are added on top, never instead of English | Pass | English (the PO language) exists, with Danish and Bahasa Malaysia on top. |
| 10 | Every English page has a page in each other language of the wiki: the page sets are identical | Pass | Each of the twelve English pages has a Danish (-da) and a Malay (-ms) page; the three sets are identical (36 pages, plus the sidebar). |
| 11 | Every page starts with the language line, with the current language in bold and a link to the same page in each other language | Pass | Every page starts with the language line with the current language in bold and a link to the same page in each other language (checked by a script). |
| 12 | A page in a language other than English is named `<Page>-<code>.md`, with a BCP 47 code; English has no suffix | Pass | Danish pages end in -da.md and Malay pages in -ms.md; English pages have no suffix. |
| 13 | Code blocks, commands, file names and IDs stay in English in every language | Pass | The fenced code blocks of each English page were compared mechanically with the Danish and the Malay page: every command, file name and URL in them is identical. |
| 14 | The sidebar, every page and every link were checked on the published wiki after the change, not only in the repository | Pass | All 37 files of `docs/wiki/` were fetched from the host page by page and compared with the folder: 37 identical (the host lists 37 pages: 12 pages in en, da and ms, and `_Sidebar`). The earlier check of the published wiki is RC-010. Link targets between pages were checked in the folder by a script and use the names the host serves. |
| 15 | A change to the layout rules (sections, order, naming) is made in the generator or template and in this checklist's source rules together | N-A | No generator or template exists for this wiki, so no layout rule changes. |
| 16 | The wiki folder (`docs/wiki/`) is flat: every page, `Home.md` and `_Sidebar.md` included, is directly in it, and languages are told apart by file name, never by a subfolder | Pass | All pages and `_Sidebar.md` are directly in docs/wiki/; no subfolder exists (the screenshots are in docs/images/ and are shown by their URL on the host). |

## Overall Verdict

Go — every Mandatory criterion of QC-WIKI-001 passes. All 37 files of `docs/wiki/` (36 pages and the sidebar) were compared one by one with the published wiki on the host and were identical; this milestone changes no wiki file, so the folder equals the published wiki. The comparison is repeated after the merge and its result is reported in the pull request and the end-of-run summary. The language criteria for the Danish and Malay pages stay with RC-009.

## Action Items

| Action | Owner | Due |
| --- | --- | --- |
| Repeat the comparison of the folder with the published wiki after the merge | S01 | 2026-11-23 |

---

[WIKI-001]: ../../wiki/Home.md
[QC-WIKI-001]: ../../../framework/qc/artifacts/qc-wiki.md
[5bb7235]: https://git.tirsystem.com/Tirsvad-Udemy-100-days-of-code/074-Lego_Analysis_for_Course/commit/5bb72352c69e8db21cc93a0a5ae994805be750b4
