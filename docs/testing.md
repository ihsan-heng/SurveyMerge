# Testing

Results for SurveyMerge 1.0.0, recorded on 24 December 2026. All test data is synthetic.

## Environment

| Item | Version |
| --- | --- |
| Operating system | Windows 11 Pro |
| Hardware | 12 logical processors, about 16 GB RAM |
| Browsers | Google Chrome 159.0.8154.108, Microsoft Edge 159.0.4402.72 |
| Spreadsheet | Microsoft Excel 16.0 (build 14334) |
| Test tooling | Node.js 24 built-in test runner; Playwright for Python 1.65 |

## What was tested

The browser tests ran against the **release package itself**, extracted from its ZIP into an empty folder and opened through `file://` with networking disabled, not against the development source tree.

| Level | Coverage | Result |
| --- | --- | --- |
| Unit and integration | CSV decoding and delimiter detection, XLSX reading, ID normalisation and warnings, duplicate grouping and selection, all join modes, scoring and reverse scoring, missing-data policies, report contents, CSV sanitisation, prototype-key safety, a static scan for prohibited APIs, fixed demo figures | 58 / 58 passed |
| End-to-end, Chrome | 19 scenarios covering the full workflow | 19 / 19 passed |
| End-to-end, Edge | The same 19 scenarios | 19 / 19 passed |
| Real Excel | The exported workbook opens with 8 sheets; IDs stay text (`0099001`); scores are numeric; formula-like text does not become a formula in XLSX or CSV; files saved by Excel re-import correctly | All passed |

### End-to-end scenarios

1. Empty start screen; later steps locked with an explanation
2. Demo: 69 rows, 44 naive, 20 full outer, 18 inner, through to export
3. XLSX export: 8 sheets, no formulas, text IDs, numeric scores, re-importable
4. CSV export: BOM, delimiter, decimal comma, every report separately
5. Mixed CSV and XLSX import; rename, code, sheet, header row and delimiter
6. Replacing a file keeps its settings; removal asks for confirmation and can be cancelled
7. An invalid file shows an error while the other files still load
8. Drag-and-drop import
9. Duplicates: manual choice, exclusion with confirmation, undo, filters
10. Moving back and forward keeps decisions and settings
11. Answer cleaning via preview, short names, renaming, excluding columns
12. Scoring a user's own files: detection, reverse items, new labels, variables, missing-data policy
13. Security: HTML and script-like content renders as text; formulas are neutralised in CSV and intact as text in XLSX
14. Privacy: no outgoing requests, `fetch` blocked by CSP, nothing stored
15. Reset: Escape cancels, and confirming clears the session
16. Keyboard: skip link, Enter, focus kept after updates, tooltips, visible focus
17. Every control has an accessible name; no horizontal scrolling at 1366, 1024 and 390 px
18. The guide link opens the local guide
19. Performance at 1,000, 5,000 and 20,000 respondents across three datasets

## Performance

Three datasets of 10 Likert items each, plus 5% duplicate submissions. Times are in seconds from the final verification run of the release package on the machine above, which was one run per browser.

| Respondents per form | Browser | Import | Resolve all duplicates | Open merge step | Change join mode | Apply scoring | Full XLSX | CSV |
| ---: | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 1,000 | Chrome | 0.18 | 0.05 | 0.07 | 0.12 | 0.29 | 0.43 | 0.16 |
| 1,000 | Edge | 0.18 | 0.06 | 0.06 | 0.10 | 0.26 | 0.46 | 0.26 |
| 5,000 | Chrome | 0.12 | 0.07 | 0.16 | 0.22 | 0.34 | 1.24 | 0.24 |
| 5,000 | Edge | 0.13 | 0.07 | 0.20 | 0.22 | 0.35 | 1.42 | 0.25 |
| 20,000 | Chrome | 0.27 | 0.13 | 0.58 | 0.71 | 0.65 | 5.58 | 0.57 |
| 20,000 | Edge | 0.27 | 0.12 | 0.60 | 0.66 | 0.63 | 5.33 | 0.51 |

Timings vary between runs. Across the release-verification runs, the full XLSX export at 20,000 respondents ranged from about 5.1 to 8.0 seconds. The 50,000-row limit per dataset has not been benchmarked.

## Defects found through testing

| Defect | Found by | Resolution |
| --- | --- | --- |
| An ID such as `__proto__` corrupted lookups | Hostile-input unit tests | Null-prototype maps and a regression test |
| No single-column warning when the user picked the wrong delimiter by hand | Browser tests | The warning now covers manual choices too |
| Export preview hid score columns | Browser tests | Fixed, with the preview checked in tests |
| Formula cells without cached values disappeared silently | XLSX fixtures | Detected and reported to the user |
| Excel converts the CSV ID `01` to `1` | Real Excel check | A documented limitation; the app warns users and recommends XLSX |
| Privacy test failed only in Edge | Edge run of the release package | A test-harness issue: Edge's download panel loads internal `edge://` pages. The filter was narrowed so that `http(s)` requests still fail the test. |

## Not verified

- Importing exports into SPSS, R, pandas, LibreOffice or Google Sheets
- Firefox, Safari, macOS, Linux, and real mobile devices (390 px was simulated)
- Screen readers
- Real Google Forms downloads (test files reproduce their format)
- Testing with real users, or on other computers
