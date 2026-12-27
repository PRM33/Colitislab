---
title: 'ColitisLab: an open, browser-based planner and disease activity scoring tool for DSS and AOM-DSS mouse colitis experiments'
tags:
  - DSS colitis
  - AOM-DSS
  - disease activity index
  - inflammatory bowel disease
  - mouse model
authors:
  - name: Pooja Rani Mina
    orcid: 0000-0003-2471-4967
    affiliation: 1
affiliations:
 - name: "Division of Gastroenterology, Hepatology and Nutrition, Department of Medicine, Vanderbilt University Medical Center, Nashville, TN 37232, USA"
   index: 1
date: 27 December 2026
bibliography: paper.bib
---

# Summary

ColitisLab is a free, browser-based application for planning, recording,
analysing and exporting mouse colitis experiments. It supports dextran
sulfate sodium (DSS) colitis in a single cycle [@wirtz2017] and
azoxymethane–DSS (AOM-DSS) colitis-associated cancer, with multiple DSS
cycles separated by water recovery [@okayasu1990; @tanaka2003]. Its simple tabs follow spreadsheet workflows researchers already use. Daily monitoring is entered once and converted into publication-style graphs, statistics and GraphPad Prism files. Entries autosave; group graphs show
mean ± SEM with per-day and endpoint significance against Control, shown as
stars, exact p-values, or both. No installation is needed: users may create
an account so experiments sync across devices, or download a single offline
file and work with no account and no internet.

# Statement of need

In DSS and AOM-DSS experiments the same mice are weighed and scored daily
for weight loss, stool consistency and rectal bleeding, combined into a
disease activity index (DAI) [@cooper1993]; at harvest, colon length,
colon and spleen weight, histology and, for AOM-DSS, tumour number and size
are recorded. Most laboratories manage this in ad hoc spreadsheets, then
re-enter or reshape data by hand for graphing and statistics. That transfer is slow and error-prone, and the link between a published star and raw per-mouse values is often lost. Spreadsheets do not enforce structure, humane-endpoint alerts or reproducible statistics; graphing software assumes data were reshaped elsewhere. ColitisLab fills the gap
between animal facility and figure, for mucosal immunology,
gastroenterology and cancer-biology laboratories, particularly trainees and
small groups needing publication-ready analysis without programming.
Reporting follows the spirit of the ARRIVE guidelines [@arrive2020]: raw
per-mouse data, exact p-values, n and test names are exported with results.

# Features

**Setup.** Two modes: DSS only (single cycle) and AOM-DSS (multiple cycles,
water recovery, AOM dose calculator, DSS/water day banner, tumour endpoint;
protocol days are set by the user, never preset). Single-sex experiments,
free-text cage and genotype labels, editable DSS concentration and duration,
baseline weighing, mouse date of birth with age in weeks, randomisation and
blinding codes, and humane-endpoint safeguards (alert at 20% weight loss,
STOP at 25%).

**Daily scoring.** An Excel-like Daily Sheet: one row per mouse, one column
per day, mouse-ID column frozen. Each cell holds body weight with
stool-consistency (0–5) and bleeding (0–5) scores, and DAI is calculated in
the same cell as **DAI = (weight score + blood score + stool score) / 3**,
each component 0–5. Weight-loss bands and stool/bleeding descriptors are
editable defaults for each laboratory protocol. Entries autosave with a
visible "Saved" indicator; dead-animal marking and cage notes are included.

**Graphs and statistics.** One mean ± SEM line per group for weight, weight
loss (%) and DAI by day, with optional individual mice. Significance is
drawn on the graphs each day and large at the endpoint, comparing every
group **against Control only**: stars if significant, **ns** if not — never
hashes. An endpoint picture shows weight loss and DAI as mean ± SEM bars
with one dot per mouse, brackets to Control with stars and exact p-values,
and a values table. A **Stars / p-value / Both** toggle switches labels,
brackets and downloaded graphs (* p < 0.05, ** p < 0.01, *** p < 0.001,
**** p < 0.0001). Harvest graphs (colon length/weight, spleen, histology,
tumour count/size, survival) use the same convention. Tests: Welch's t-test
for two groups; one-way ANOVA with Tukey HSD for three or more. Per-day
tests are exploratory and uncorrected; repeated-measures two-way ANOVA is
not yet implemented, so final analysis should be confirmed in Prism or R.

**Library, comparison and tumour sheet.** An experiment library keeps many
experiments over time, with dates, notes, status, endpoint summaries,
search, clone and archive. Users can compare experiment against experiment
and one group in one experiment against a group in another, online or
offline, with the same stars/ns display. For AOM-DSS, a Colon Tumour Sheet
replicates the paper method: distal colon/rectum at the bottom of the sheet,
proximal at the top; tumours are marked and numbered 1, 2, 3… and, once
length × width (mm) is entered, each marker scales to tumour size with
occupied area calculated. Distal, middle and proximal count, total area,
share of burden and largest tumour are summarised per mouse and per group.

**Export.** Native GraphPad Prism (.pzfx, Prism 9/10) with XY and Column
tables; multi-sheet Excel workbook; raw per-mouse and statistics CSV;
tumour measurements in Excel, CSV and Prism; PNG/SVG graphs with
significance labels; and an "Everything" zip with data, graphs and a methods
paragraph. No parameter is lost between recording and analysis.

**Validation.** Built-in demos use sample mice only. DEMO CHECK
(Control/DSS/DSS + Treatment, n = 6, Day 0–7): Day 7 vs Control, DSS weight
loss 11.33 ± 0.62% **** (p = 8.24e-12), DAI 3.67 ± 0.17 ****
(p = 2.82e-11); treatment weight loss −1.24 ± 0.39% **ns (p = 0.4386)**,
DAI 0.44 ± 0.14 **ns (p = 0.2193)**. DEMO CHECK 2, reshuffled with two
treatments, gave partial and borderline verdicts (***, *, ** and ns).
All p-values and star/ns verdicts matched independent SciPy calculations
[@scipy2020] (ANOVA + Tukey; Dunnett vs Control agreed), with raw tables and
CSV provided for re-analysis.

**Limitations.** A colon/histology photograph panel and repeated-measures
two-way ANOVA are planned. Offline experiments save in the browser where
the file is opened; backup export/import moves them between devices.

# Availability

- Web: https://prm33.github.io/Colitislab/ (account/cloud sync or offline
  download, no account required)
- Source: https://github.com/PRM33/Colitislab
- Archived release: https://doi.org/10.5281/zenodo.25681151 (v1.4.1,
  27 December 2026)
- Download: single self-contained `web/ColitisLab.html`
- License: MIT, Copyright (c) 2026 Pooja Rani Mina

# Acknowledgements

Thanks to colleagues for feedback on DSS and AOM-DSS workflows.

# References
