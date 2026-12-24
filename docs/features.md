# Features

SurveyMerge 1.0.0. The interface is in Indonesian, and this document describes it in English. All examples use the built-in synthetic demo: three questionnaires, 69 responses and 20 respondents.

## 1. Import

![Import step](../assets/screenshots/01-import.png)

- Select or drag in several files at once, mixing CSV and XLSX.
- CSV: comma, semicolon, tab or pipe delimiters; UTF-8, UTF-16 or Windows-1252 encoding. Each is detected automatically and can be changed.
- XLSX: sheet selection. Leading zeros, dates and cached formula values are read as Excel displays them.
- Header-row selection for files with title rows above the questions.
- Each dataset gets a name and a short code (X1, X2, Y) that prefixes its columns in the output.
- Problem files are explained individually. An invalid file does not stop the others from loading, and broken quoting or mismatched row lengths are reported with the option to exclude those rows.
- Rejected: `.xls`, `.xlsm`, `.ods`, password-protected workbooks, and files over the documented limits.

## 2. ID mapping

- Suggests the most likely ID column (NIM, NPM, email, respondent code) and timestamp column. The user confirms both.
- Optional matching rules: ignore surrounding spaces (on by default), ignore case, and remove inner spaces. Every ID affected by a rule is listed before it is used, with spaces shown visibly.
- Warnings for IDs already damaged in the source file: scientific notation, more than 15 digits, near-duplicates such as `007` and `7`, and blank IDs. Damaged IDs are never repaired automatically.
- Ambiguous date formats prompt the user to choose day/month order.

## 3. Duplicate review

![Duplicate review](../assets/screenshots/02-duplicate-review.png)

- Every repeated ID is listed with its row numbers, timestamps and only the answers that differ.
- Options: first, last, latest timestamp, a specific row, or exclude the respondent entirely (with confirmation and undo).
- Bulk actions apply to the visible list. A one-click action resolves all groups with identical copies.
- Filters show undecided groups, conflicting groups, identical groups, or a single dataset.
- The next step stays locked until every duplicate is resolved.

## 4. Merge and coverage

![Merge and coverage](../assets/screenshots/03-respondent-coverage.png)

| Mode | Who is included | Demo result |
| --- | --- | ---: |
| Complete only (inner join) | Respondents present in every dataset | 18 |
| Follow a main dataset (left join) | Everyone in the dataset the user chooses | 19 |
| Everyone (full outer join) | Anyone present in at least one dataset | 20 |
| Naive merge, for comparison only | Not offered as an option | 44 |

- The coverage matrix shows which respondent answered which form. The "incomplete" filter produces a follow-up list.
- Answer cleaning: trimming and label harmonisation, previewed cell by cell before it is applied.
- Column manager: include or exclude, rename, or switch to short names (`X1_Q1`, `X1_Q2` and so on) for SPSS and Python.
- A live preview of the merged table.

## 5. Scoring

![Likert scoring](../assets/screenshots/04-likert-scoring.png)

- Scale presets for 4, 5 and 7-point agreement, frequency, abbreviations (STS to SS) and numeric answers, all editable. Custom scales are supported.
- "Detect scaled questions" assigns a suggested scale to each column.
- Reverse scoring per item, calculated as min + max − score from the scale.
- A preview lists every distinct answer found. Unrecognised answers appear first and can be scored or left blank. Labels match regardless of case and extra spaces.
- Variables: one per dataset automatically, or custom item sets. Total and mean are calculated for each.
- Missing-item policy: blank unless complete (the default), or the mean of answered items above a minimum count, with the bias explained.
- Scores reach the export only after "Apply scores" is pressed.

## 6. Export

![Export preview](../assets/screenshots/05-export-preview.png)

- Full XLSX workbook with eight sheets: data, summary, coverage, duplicates, missing answers, unused rows, source lineage and codebook.
- Each sheet can also be downloaded on its own as XLSX or CSV.
- CSV options: comma or semicolon, decimal point or comma, UTF-8 with BOM for Excel.
- Options to include original answers next to scores, per-item scores and source row numbers, and to set the ID column name.
- The codebook documents every column: its source question, scale, score map and reverse flag.

## Accessibility and usability

- Every control has an accessible name, and technical terms have explanatory tooltips.
- Full keyboard operation with a skip link and visible focus. Focus is preserved across updates.
- The layout adapts down to 390 px, although the product is designed for desktop use.
- Plain-language Indonesian that addresses the user politely as "Anda".
- An Indonesian user guide is included as HTML and printable PDF.
