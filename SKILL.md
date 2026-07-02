---
name: cancer-statistics-research
description: Use when researching cancer incidence, mortality, survival, cancer-site rankings, sex or age patterns, especially for China national/province/city comparisons or official cancer registry statistics.
---

# Cancer Statistics Research

## Overview

Use official cancer registry and health authority sources first, preserve source URLs, and audit statistical scope before comparing regions. The main risk is mixing incomparable measures: population cancer registry incidence, hospital discharge diagnosis, death-cause surveillance, and public-health white paper summaries.

## Workflow

1. Confirm the geography, years, metrics, and requested output shape.
2. Browse current sources when recency matters. Cancer reports are delayed and sources change.
3. Build a source map before extracting numbers. Prefer national/provincial/municipal official pages and peer-reviewed National Cancer Center papers.
4. Extract into raw tables with a `source_url`, `source_title`, `year`, `region`, `metric`, `unit`, and `scope_note` column.
5. Normalize only after recording the original wording and unit.
6. Separate incomparable scopes into different tabs or sections.
7. Deliver a concise comparison plus caveats. If creating Excel, use the spreadsheets skill and cite URLs inside the workbook.

## Source Priority

Read `references/official-sources.md` when working on China, Guangdong, or Shenzhen cancer statistics.

Preferred hierarchy:

1. National Cancer Center / National Central Cancer Registry outputs and Journal of the National Cancer Center papers.
2. Provincial or municipal health commission pages, statistical yearbooks, health white papers, and disease prevention center releases.
3. Peer-reviewed papers that use official registry or death surveillance data.
4. Media reposts only when the official source is unavailable; label them as secondary.

## Scope Audit

Before comparing values, classify each row:

| Scope | Typical label | Can compare with registry incidence? |
|---|---|---|
| Population cancer registry | incidence, mortality, ASIR, ASMR, cancer registry | Yes |
| Death-cause surveillance | death rate, cause-of-death ranking | Mortality only |
| Hospital discharge | discharge diagnosis, case fatality, inpatient disease composition | No |
| Screening/project data | high-risk population, positives, detection rate | No |
| Health education article | prevention week, popular science | Use only if it quotes official data |

If a province only publishes hospital or yearbook hospital tables, do not present them as population cancer incidence. State the limitation plainly.

## Extraction Tips

- For National Cancer Center papers on PMC, `pandas.read_html()` often extracts incidence and mortality tables directly.
- For Guangdong flipbook yearbooks, check `mobile/javascript/search_config.js`; it contains searchable page text. Use the search index to locate relevant pages before downloading images or OCR.
- For Shenzhen pages, search both annual cancer prevention week releases and resident health white paper pages. White paper pages often contain age and sex breakdowns that news releases omit.
- Preserve Chinese cancer names and English/ICD labels when available. Add translations only after extraction.

## Output Contract

For a comparison workbook or table, include these sections when available:

- `Comparison`: national/province/city headlines and caveats.
- `National`: all-cancer incidence and mortality, top cancer sites, sex-specific rates.
- `Local`: province/city annual incidence, sex, age, top cancer sites.
- `Survival`: 5-year relative survival, with period and source.
- `Sources`: URL, title, publisher, publication date, scope, and extraction notes.

Always include:

- Units: cases, deaths, ten-thousand persons, per 100,000, percent.
- Rate type: crude rate, age-standardized rate, China-standardized rate, world-standardized rate.
- Population basis: resident population, registered population, registry-covered population, hospital discharges.
- Data year versus publication year.

## Common Pitfalls

- Do not call the latest publication year the data year. Example: a 2024 paper may estimate 2022 incidence.
- Do not compare crude rates across regions without noting age structure.
- Do not mix `malignant tumors`, `all tumors`, and selected screening cancers.
- Do not infer survival by dividing mortality by incidence.
- Do not use a chart image as the only source if surrounding text or tables provide auditable numbers.
