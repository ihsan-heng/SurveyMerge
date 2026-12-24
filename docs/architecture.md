# Architecture

This document describes how SurveyMerge is structured and why. It covers design, not implementation; the source code is private.

## Runtime constraints

The product is a folder of static files that customers open by double-clicking `index.html`. That one requirement shaped most of the architecture:

| Constraint | Consequence |
| --- | --- |
| Opened from `file://`, with no web server | No ES modules, `fetch` or Web Workers, because browsers restrict them on `file://` pages. The app uses classic scripts on one namespace and does its processing on the main thread. |
| No network access | Libraries, icons and styles are bundled, and the interface uses system fonts. The Content Security Policy forbids outgoing connections. |
| No persistence | State lives only in memory. Closing or reloading the page clears it, and the browser asks for confirmation first. |
| Non-technical users | Every step explains itself, blocks unsafe progress, and shows the effect of a setting before it is applied. |
| Research data | Nothing is discarded, guessed or converted without the user deciding, and every decision is recorded in the export. |

## Layers

```mermaid
flowchart TB
    subgraph UI["UI layer · one view per step"]
        Shell["App shell<br/>navigation, status panel, dialogs"]
        Steps["Import · IDs · Duplicates · Merge · Scoring · Export"]
    end
    subgraph Core["Core layer · pure functions, no DOM"]
        Read["Readers<br/>CSV and XLSX"]
        Model["Dataset model"]
        Ids["ID index"]
        Dups["Duplicate decisions"]
        Joins["Joins and coverage"]
        Scoring["Scoring"]
        Pipeline["Pipeline<br/>final table"]
        Reports["Reports and writers"]
    end
    subgraph Vendor["Bundled libraries"]
        Papa["Papa Parse"]
        Sheet["SheetJS CE"]
    end
    State[("Single in-memory state")]
    Steps -- "update(fn)" --> State
    State -- "full redraw" --> Steps
    Steps --> Pipeline
    Read --> Papa
    Read --> Sheet
    Read --> Model --> Ids --> Dups --> Joins --> Pipeline
    Scoring --> Pipeline
    Pipeline --> Reports
    Reports --> Sheet
```

**Core layer.** These are pure functions that take plain data and return new plain data. They never touch the page, which means the same functions run unchanged in Node-based tests and in the browser.

**UI layer.** Each of the six steps is a function that turns the current state into page elements. Text from user files is always inserted as text nodes, never as HTML.

**State.** There is one state object. Views change it only through a single update function, and then the entire view is redrawn. This removes a whole class of out-of-sync bugs. Redrawing everything stays fast because large tables only build the rows on the visible page. Keyboard focus is restored after each redraw, so redrawing does not disrupt keyboard users.

**Draft and applied scoring.** The scoring step edits a draft configuration. Exports use only the configuration the user has explicitly applied, so a half-edited scale never leaks into a file.

## Data flow

1. **Read.** Bytes are decoded (UTF-8, UTF-16 or Windows-1252) and the delimiter is detected. XLSX files are checked for declared uncompressed size before they are parsed. Cells are read as they appear: numbers formatted with leading zeros keep them, dates become ISO-like text without time-zone conversion, and formulas use their cached values.
2. **Model.** The user chooses the header row. Column names are made unique and safe, and malformed rows are reported with the option to exclude them.
3. **Index.** The chosen ID column is normalised for matching only. The original text is kept. Damage indicators are collected: scientific notation, more than 15 digits, near-duplicates and blanks.
4. **Duplicates.** Rows sharing an ID within a dataset form a group. Each group needs a decision, and the result is a map from each ID to exactly one row.
5. **Join.** The maps from all datasets are combined into a coverage matrix and joined in the selected mode. Because each dataset contributes at most one row per ID, the output cannot contain multiplied rows.
6. **Table.** Optional cleaning, column selection and renaming, and scoring are applied to produce the final table. Source rows are never modified.
7. **Reports.** The data sheet is written along with a summary, coverage, duplicate decisions, missing answers, unused rows, source lineage and a codebook.

## Security model

| Threat | Mitigation |
| --- | --- |
| Data leaving the device | No network code; CSP `connect-src 'none'` and `form-action 'none'`; tests confirm that `fetch` is blocked and that no requests are made |
| Script injection from file contents | All user text is rendered as text nodes. Tests import files containing HTML and script payloads. |
| Formula injection in exported CSV | Risky leading characters, including full-width variants, are prefixed with an apostrophe. Numbers are left unchanged. |
| Formulas in exported XLSX | Every text value is written as a string cell, and ID columns use the Text format |
| Decompression bombs in XLSX | The declared uncompressed size is checked before parsing (limit 300 MB). Because a file can misreport this size, it is a best-effort guard. |
| Prototype pollution through IDs | Lookup tables keyed by user data have no prototype |
| Residual data | No storage APIs or cookies. Reset replaces the state object, though when memory is actually freed is up to the browser. |

## Notable design decisions

- **The naive join is computed only as an explanation.** The app reports how many rows a plain merge would produce, so users understand why their earlier attempts gave inflated counts.
- **"Last" and "latest" are separate options.** File order and time order can differ in Google Forms exports.
- **Ambiguous dates stay ambiguous** until the data or the user settles the order.
- **The 4-point scale is never suggested automatically.** Data without "Neutral" answers may still come from a 5-point scale.
- **Limits reject, never truncate.** Files over 50,000 rows, 500 columns, 25 MB (CSV) or 15 MB (XLSX) are refused with an explanation.
- **SheetJS mini build.** XLSX support without legacy formats reduces size and attack surface.
- **Custom CSV writer.** Writing CSV needs to tell computed numbers apart from user text, which a general-purpose serializer cannot do. Papa Parse is used only for reading.
