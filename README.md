<p align="center">
  <img src="assets/cover.png" alt="SurveyMerge cover: merge and clean questionnaire data from Excel and Google Forms, offline" width="440">
</p>

<h1 align="center">SurveyMerge</h1>

<p align="center">
  An offline browser app that turns several questionnaire exports into one clean, scored, analysis-ready dataset.<br>
  Official product documentation for SurveyMerge by Senasann.
</p>

<p align="center">
  <a href="https://karyakarsa.com/Senasann/surveymerge"><img src="https://img.shields.io/badge/Get%20SurveyMerge-1F6663?style=for-the-badge" alt="Get SurveyMerge on KaryaKarsa"></a>
</p>

<p align="center">
  <a href="#key-features">Features</a> ·
  <a href="#workflow">Workflow</a> ·
  <a href="#architecture">Architecture</a> ·
  <a href="#testing-and-verification">Testing</a> ·
  <a href="#engineering-challenges">Challenges</a> ·
  <a href="#ai-assisted-development">AI-assisted development</a>
</p>

---

## Overview

Many quantitative student theses in Indonesia collect data through several separate questionnaires, often one Google Form per research variable (for example X1, X2 and Y). Before any analysis, those files have to be combined into one row per respondent.

SurveyMerge does that preparation in the browser, on the student's own computer. It matches respondents across files, asks the user to resolve duplicate submissions, shows who is missing from which form, merges the data, converts Likert answers to scores, and exports the result with a report of every decision it involved.

The app is a single folder opened directly from disk (`file://`). There is no installer, server, account or network access. The interface and user guide are in Indonesian.

This repository is the official documentation for SurveyMerge, a commercial product by Senasann. The application is available as a paid download on [KaryaKarsa](https://karyakarsa.com/Senasann/surveymerge), and its source code is not public.

## The problem

Combining questionnaire exports looks like a simple lookup, but several issues appear in real data:

- **Duplicate submissions multiply rows.** If a student submits one form twice and another form twice, a naive join pairs every copy with every other copy. In the bundled synthetic demo, three forms with 69 rows from 20 people become **44 rows** after a plain merge. Removing duplicates afterwards hides which answers were kept.
- **IDs get damaged.** Student numbers (NIM) with leading zeros lose them when a CSV is opened in Excel, and long numbers turn into scientific notation such as `2,02E+10`. Extra spaces and inconsistent capitalisation stop matches silently.
- **"Last row" is not "latest response".** Google's documentation notes that downloaded responses are not necessarily sorted by timestamp, so "keep the last row" can keep the wrong answer.
- **Missing respondents are invisible.** After a merge it is hard to tell whether someone skipped a form or mistyped their ID in it.
- **Scoring by hand is error-prone.** Reverse-scored items, mixed capitalisation ("setuju", "SETUJU ") and blank answers often end up recorded as 0.

Generic CSV merge tools handle the join itself, but most of them accept only two files, keep the first duplicate automatically or multiply rows, and do not help with scoring.

## Motivation

SurveyMerge started with a problem I ran into myself. As a Management Informatics student, I collected data for a statistics research project through three separate Google Forms, aiming for 20 respondents. When I merged the three datasets, the result had 44 rows.

There were three causes. Some respondents had submitted a form more than once, the same student number (NIM) was written differently across forms, and some respondents had not completed every form. Working out which rows to keep, which were duplicates and who was missing took longer than the statistical analysis.

SurveyMerge is the tool I needed then. It was designed around three principles: nothing leaves the computer, nothing is discarded or guessed without the user deciding, and every number in the output can be traced back to a source row. It also had to run on the laptops students already own, without installing anything. The built-in demo reproduces the same situation with synthetic data.

## The solution

SurveyMerge walks the user through six steps. At each step it explains what it found and asks the user to decide, rather than deciding silently:

1. **Import** several CSV and XLSX files at once, with encoding, delimiter, sheet and header-row detection.
2. **Map IDs** by choosing the respondent ID and timestamp columns, with optional normalisation rules that are previewed before they are applied.
3. **Review duplicates** side by side, highlighting only the answers that differ.
4. **Merge** using one of three explicit join modes, with a coverage matrix showing who answered which form.
5. **Score** Likert items, including reverse-scored items and variable totals and means.
6. **Export** to XLSX or CSV, with a codebook and audit reports.

## Key features

| Area | What it does |
| --- | --- |
| Import | Multiple CSV (comma, semicolon, tab, pipe; UTF-8, UTF-16, Windows-1252) and XLSX files; sheet and header-row selection; malformed rows reported, not dropped |
| ID handling | IDs kept as text with leading zeros intact; whitespace and case rules with a preview of affected IDs; warnings for scientific notation, numbers over 15 digits, near-duplicates such as `007` and `7`, and blank IDs |
| Duplicates | Choose first row, last row, latest timestamp, a specific row, or exclude the respondent; bulk actions; ambiguous dates never guessed |
| Merge | Inner, left and full outer joins across any number of datasets; coverage matrix; naive-join row count shown for comparison |
| Cleaning | Optional trimming and label harmonisation (`setuju` → `Setuju`) with a before/after preview; column renaming and short names such as `X1_Q1` |
| Scoring | 4, 5 and 7-point presets, frequency and abbreviation scales, custom labels; reverse scoring (min + max − score); variable totals and means; configurable missing-data policy |
| Export | Full XLSX workbook with eight sheets, or CSV per report; Indonesian Excel CSV option (semicolon, decimal comma); codebook, coverage, duplicate decisions, missing answers, excluded rows and source lineage |
| Privacy | Runs entirely offline; strict Content Security Policy blocks network access; no storage, cookies, analytics or accounts |

A detailed walkthrough is in [docs/features.md](docs/features.md).

## Technology

| Layer | Choice | Reason |
| --- | --- | --- |
| Application | HTML, CSS and ES2019 JavaScript as classic scripts, with no framework or bundler | Runs from `file://`, where ES modules, `fetch` and Web Workers are restricted |
| CSV parsing | [Papa Parse](https://www.papaparse.com/) 5.7.2 (MIT) | Mature, streaming-capable parser |
| XLSX | [SheetJS Community Edition](https://sheetjs.com/) 0.20.3, mini build (Apache-2.0) | Covers XLSX without legacy formats; about 280 KB instead of about 950 KB |
| Unit and integration tests | Node.js built-in test runner | No test dependencies to install |
| End-to-end tests | Playwright for Python, driving installed Chrome and Edge | Tests the real `file://` experience with networking disabled |
| Excel verification | PowerShell automating a local Microsoft Excel installation | Confirms that exports open correctly in real Excel |

Both libraries are bundled unmodified with their licence texts in the distributed product. They are not included in this repository.

## Workflow

**1. Import.** Several forms are loaded at once. The status panel shows that 69 imported rows come from only 20 respondents.

<img src="assets/screenshots/01-import.png" alt="Import step showing three loaded datasets with name, code, delimiter and header-row settings" width="100%">

**2–3. Duplicate review.** Each repeated ID is listed with its timestamps and differing answers. Nothing is removed until the user chooses.

<img src="assets/screenshots/02-duplicate-review.png" alt="Duplicate review listing repeated IDs with first, last, latest-timestamp and exclude options" width="100%">

**4. Merge and coverage.** The three join modes show their resulting counts (18, 19 and 20) before the user commits, next to the 44 rows a naive merge would produce.

<img src="assets/screenshots/03-respondent-coverage.png" alt="Merge step with three join options and a respondent coverage matrix" width="100%">

**5. Likert scoring.** Labels map to scores, reverse scores are calculated automatically, and unrecognised answers stay blank instead of becoming zero.

<img src="assets/screenshots/04-likert-scoring.png" alt="Scoring step with a five-point agreement scale and reverse-score values" width="100%">

**6. Export.** A preview of the final table: 20 respondents and 76 columns, with IDs intact.

<img src="assets/screenshots/05-export-preview.png" alt="Export preview table with respondent IDs, timestamps and answers" width="100%">

A 42-second recording of the full demo is available as [assets/demo.webm](assets/demo.webm).

All screenshots and the recording use the built-in synthetic demo. No real respondent data appears in this repository.

## Architecture

```mermaid
flowchart LR
    subgraph Device["User's computer · no network access"]
        Files["CSV and XLSX files"]
        subgraph Tab["Browser tab opened from file://"]
            Parse["Parse and validate"]
            Index["ID index<br/>normalisation and warnings"]
            Review{"All duplicates<br/>resolved?"}
            Decide["Duplicate review<br/>user decision"]
            Join["Join<br/>inner · left · full outer"]
            Score["Scoring<br/>Likert · reverse · variables"]
            Table["Final table"]
            Reports["Reports and codebook"]
        end
        Out["XLSX and CSV downloads"]
    end
    Files --> Parse --> Index --> Review
    Review -- "no" --> Decide --> Review
    Review -- "yes" --> Join --> Score --> Table
    Table --> Reports
    Table --> Out
    Reports --> Out
```

The code is split into a **core** layer of pure data functions with no DOM access, and a **UI** layer with one view per step. All state lives in one object, changed only through a single update function, after which the view is redrawn. Because the core layer has no DOM access, the same functions are exercised directly in Node tests and through the real interface in browser tests.

More detail is in [docs/architecture.md](docs/architecture.md).

## Data processing methodology

- **Source rows are immutable.** Cleaning and scoring produce new values. The original answer can be exported next to its score.
- **IDs are strings.** They are never converted to numbers, and missing digits are never reconstructed. Normalisation (trimming, case folding, removing inner spaces) applies only to matching, and every affected ID is shown before the rule takes effect.
- **Blank and unknown mean `null`.** An empty or unrecognised answer is never counted as 0. Unrecognised labels are listed first in the scoring preview so the user can assign a score or leave them blank.
- **Reverse scoring uses the scale range, not the data range:** score′ = min + max − score. This matches the convention in common psychometric tools such as R's `psych` package.
- **Missing items in a variable.** By default, a variable score is blank unless every item is answered. As an opt-in alternative, the mean of answered items is used once a user-defined minimum is reached. This is effectively person-mean imputation, which the research literature shows can bias results, so the user guide warns about it. Totals are not prorated.
- **Nothing disappears without a record.** Every excluded row and its reason, and every duplicate decision, appear in the exported reports. A lineage report gives the source row used for each respondent in each dataset.

## Duplicate resolution

A duplicate is an ID that appears more than once **within the same dataset**, after the chosen normalisation rules.

| Option | Behaviour | When it is unavailable |
| --- | --- | --- |
| First / Last | Uses file order, which is not necessarily time order | Never |
| Latest timestamp | Uses the response with the latest parsed timestamp | No timestamp column, blank or invalid times, a tie for latest, or an unresolved date order |
| Manual | The user selects a specific row | Never |
| Exclude ID | Removes the respondent from the whole result, with confirmation | Never |

Design decisions:

- **Unresolved means blocked.** The merge step stays locked until every duplicate is decided. The join receives a map from each ID to exactly one row, so duplicate rows cannot reach the join at all.
- **Dates are not guessed.** A value like `05/03/2026` stays unparsed until another row in the column settles the day/month order, or the user chooses it.
- **Decisions follow their rows.** Each decision is stored with the rows it covered. If a later change to the ID rules alters a group, the old decision is discarded and the user is asked again.
- **Identical copies are labelled**, and all of them can be resolved together in one click.

## Privacy and offline-first design

- The page's Content Security Policy sets `default-src 'none'` and `connect-src 'none'`, so the browser refuses network requests even if code tried to make one.
- Scripts, styles and icons are local files, and the interface uses system fonts.
- The app does not use `localStorage`, IndexedDB, cookies or the Cache API. Data exists only in memory and is released when the page is closed or reset.
- User-supplied text is inserted into the page only as text nodes, never as HTML.
- CSV exports prefix formula-like text (`=`, `+`, `-`, `@`, tab, CR, LF and full-width variants) with an apostrophe, following OWASP guidance. Plain numbers are left unchanged. XLSX exports store text as string cells, so they contain no formulas.

These properties are checked by automated tests, described below. Extensions, synced folders and the security of the user's computer are outside the app's control, so no claim of absolute security is made.

## Testing and verification

Final results for version 1.0.0 on Windows 11. The browser suites ran against the release package itself, extracted from its ZIP into an empty folder:

| Suite | Scope | Result |
| --- | --- | --- |
| Unit and integration (Node) | Parsing, encodings, IDs, joins, scoring, reports, CSV safety, demo figures | 58 passed, 0 failed |
| End-to-end, Chrome 159 | All six steps over `file://` with networking disabled | 19 passed, 0 failed |
| End-to-end, Edge 159 | Same suite | 19 passed, 0 failed |
| Real Excel (Microsoft Excel 16) | Exported workbook and CSV opened in Excel; Excel-saved files re-imported | All checks passed |

The end-to-end suite checks that no request leaves the page, that the browser blocks `fetch`, and that browser storage remains empty. It also verifies keyboard navigation, accessible names for every control, absence of horizontal scrolling at 1366, 1024 and 390 px, and the contents of exported files.

The Excel check confirmed one limitation: Excel turns the CSV ID `01` into `1` when it opens the file. The app warns about this and recommends XLSX for that reason.

**Not yet verified:** SPSS, R, pandas, LibreOffice and Google Sheets import; Firefox, Safari, macOS, Linux and real mobile devices; screen readers; testing with real users.

Details are in [docs/testing.md](docs/testing.md).

### Performance

The test used three datasets of 10 Likert items each, with 5% duplicate submissions. Times are in seconds from a single run on one machine (Windows 11, 12 logical processors, about 16 GB RAM). They are indicative only and are not a guarantee for other hardware.

| Respondents per form | Browser | Import | Open merge step | Apply scoring | Full XLSX export | CSV export |
| ---: | --- | ---: | ---: | ---: | ---: | ---: |
| 1,000 | Chrome 159 | 0.18 | 0.07 | 0.29 | 0.43 | 0.16 |
| 1,000 | Edge 159 | 0.18 | 0.06 | 0.26 | 0.46 | 0.26 |
| 5,000 | Chrome 159 | 0.12 | 0.16 | 0.34 | 1.24 | 0.24 |
| 5,000 | Edge 159 | 0.13 | 0.20 | 0.35 | 1.42 | 0.25 |
| 20,000 | Chrome 159 | 0.27 | 0.58 | 0.65 | 5.58 | 0.57 |
| 20,000 | Edge 159 | 0.27 | 0.60 | 0.63 | 5.33 | 0.51 |

In an earlier run, the 20,000-respondent XLSX export took 7.97 seconds in Edge. Processing runs on the main thread, so the interface pauses during large exports.

### Limitations

- Up to 50,000 rows and 500 columns per dataset, CSV files up to 25 MB and XLSX files up to 15 MB. Larger files are rejected, never truncated. Only sizes up to about 21,000 rows per dataset have been benchmarked.
- `.xls`, `.xlsm`, `.ods` and password-protected workbooks are not supported. Excel formulas are not recalculated; the last saved value is used.
- One ID column per dataset. Mistyped IDs must be corrected in the source file, because the app suggests only near-duplicates that differ in case, spacing, punctuation or leading zeros.
- Work is not saved between sessions.
- The interface is Indonesian only.
- The app prepares data. It does not test validity, reliability or hypotheses.

## Engineering challenges

| Challenge | Approach |
| --- | --- |
| Duplicate rows multiply in a join | Duplicate selection produces a map from each ID to exactly one row, so the join cannot see duplicates. The naive count is computed separately for comparison. |
| Browsers restrict `file://` pages | Classic scripts on one namespace, with no modules, `fetch` or workers. The page draws only the visible rows, so a full redraw stays fast. |
| Excel damages IDs | IDs are always text, and XLSX ID columns are formatted as Text. CSV risks are documented and confirmed with real Excel; damaged IDs in source files are detected and reported. |
| An ID named `__proto__` broke lookups | Found by testing hostile inputs. All lookup tables keyed by user data now use null-prototype objects or `Map`, with a regression test. |
| Formula cells could vanish silently | The XLSX parser omitted formula cells that had no cached value. Such cells are now detected and reported to the user. |
| A privacy test failed only in Edge | Edge's download panel loads internal `edge://` pages that the request monitor counted as outgoing traffic. The filter now ignores only `edge://` requests from pages other than the app; any `http(s)` request still fails the test. |
| CSV injection without corrupting data | Only strings are sanitised; values of type `number` are written as-is, so negative scores and phone-like numbers are unchanged. |

## Lessons learned

- **The most useful thing a data tool can say is why a number changed.** Showing "44 rows if merged naively, 20 after resolving duplicates" next to each other explains the problem better than any help text.
- **Verify with the real program.** Assumptions about Excel and SheetJS behaviour were wrong in small but important ways, and only showed up when real files were opened in real software.
- **A refusal can be a feature.** Not guessing ambiguous dates, not prorating totals and not suggesting a 4-point scale automatically all add a step for the user, but each one prevents a silent error in a thesis.
- **Tests can be wrong too.** The Edge failure came from the test harness, not the app. Fixing it meant narrowing the filter as tightly as possible instead of loosening the check.
- **Constraints simplified the design.** Without a server, storage or network access, there is far less to secure and to explain to users.

## Roadmap

These are future plans and are not available in version 1.0.0.

### Planned for version 2.0

- **Fuzzy identifier matching** to find IDs that probably belong to the same person despite typing errors
- **Multi-attribute respondent matching**, which combines fields such as ID, name and email when one identifier is not enough
- **Inline identifier correction** inside the app, without editing the source file
- **Suggested corrections with manual confirmation**: the app proposes a fix, and nothing changes until the user accepts it
- **Undo and redo** for decisions and edits
- **Session saving and restoration** to a file the user controls, keeping the offline, no-storage design
- **Correction history**, included in the exported reports

### Also under consideration

- Verifying imports in SPSS, R and pandas
- Testing on Firefox and macOS, and with screen readers
- An English interface

## Commercial availability

SurveyMerge is a commercial product released under the **Senasann** brand. Version 1.0.0 was released on 24 December 2026 and is available on KaryaKarsa, an Indonesian creator marketplace.

**Official purchase page:** [karyakarsa.com/Senasann/surveymerge](https://karyakarsa.com/Senasann/surveymerge)

| | |
| --- | --- |
| Listed price | Rp15.000 (150 Kakoin) |
| Payment | One-time purchase, no subscription |
| Access | Lifetime access to the purchased product |
| Delivery | Downloadable ZIP |
| Requirements | Current Chrome or Edge on a computer; no installation and no internet connection needed to run |

The package contains:

- the SurveyMerge application, which runs entirely offline from the extracted folder;
- an Indonesian user guide in PDF and HTML;
- three synthetic practice datasets for beginners, duplicate responses and incomplete responses.

Prices and purchase terms are set on the KaryaKarsa page and may change. That page is the authoritative source.

SurveyMerge is distributed as commercial, closed-source software. The application source code is private. This repository contains documentation, screenshots and a demo recording only. It is not open source and does not grant any rights to the software. See [LICENSE.md](LICENSE.md).

## AI-assisted development

SurveyMerge was developed with AI assistance. I defined the problem, the product requirements and specifications, and the direction of development, and I evaluated the results against real cases from my own research workflow. An AI coding assistant (Anthropic's Claude) helped with code implementation, debugging, testing and documentation.

The claims in this document are limited to what the tests verified. Anything untested is listed under [Testing and verification](#testing-and-verification).

---

<sub>Copyright © 2026 Senasann. All rights reserved. Google Forms, Microsoft Excel, Microsoft Edge, Google Chrome, SPSS and other names are trademarks of their respective owners. SurveyMerge is not affiliated with or endorsed by them.</sub>
