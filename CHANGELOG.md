# Changelog

This file records changes to the SurveyMerge product documentation and the product releases it describes.

## Documentation

### 2026-12-24 (update)

- Announced the commercial availability of SurveyMerge 1.0.0 on KaryaKarsa: added a purchase button, the official purchase link, the listed price and package contents.

### 2026-12-24

- First publication: README, architecture, features and testing documents, screenshots, cover image and demo recording for SurveyMerge 1.0.0.

## Product releases

### SurveyMerge 1.0.0 (2026-12-24)

First complete release, published for sale on KaryaKarsa as a one-time purchase at Rp15.000 (150 Kakoin): [karyakarsa.com/Senasann/surveymerge](https://karyakarsa.com/Senasann/surveymerge).

- Multi-file import: CSV (comma, semicolon, tab, pipe; UTF-8, UTF-16, Windows-1252) and XLSX
- Respondent ID mapping with column suggestions, three matching rules and warnings for IDs damaged at the source
- Duplicate review: first, last, latest timestamp, manual choice, or exclude the respondent
- Inner, left and full outer joins across any number of datasets
- Respondent coverage matrix, previewed answer cleaning and output column management
- Likert scoring with 4, 5 and 7-point and custom scales, reverse scoring and variable scores
- XLSX and CSV export with seven reports, including a codebook and source lineage
- Synthetic demo mode
- Indonesian user guide (HTML and PDF)

Verified with 58 unit and integration tests, 19 end-to-end tests each in Chrome 159 and Edge 159, and a real Excel 16 round-trip check. See [docs/testing.md](docs/testing.md).
