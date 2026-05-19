# Admissions Bias Audit

A statistical investigation into whether university admissions data reveals gender bias across 4,839 applicants.

**Project page:** [choolwecheelo.com/project-admissions](https://www.choolwecheelo.com/project-admissions.html)

## Overview

The headline finding flipped expectations — what looked like discrimination against women was actually driven by major-selection patterns, a textbook case of Simpson's Paradox.

## Tools

- Power BI (dashboard and visualisation)
- Hypothesis testing (t-tests, chi-square)
- Excel (data preparation)

## Methods

- Two-sample t-tests comparing acceptance rates by gender
- Chi-square test of independence (gender vs. acceptance)
- Stratified analysis by major to isolate confounding variables

## Key Finding

At the aggregate level, men appeared to be accepted at higher rates than women. But stratified by major:

- Majors A and B had high acceptance rates (~70%) and were male-skewed
- Majors C–F had low acceptance rates (~26%) and were female-skewed
- Within each individual major, acceptance rates by gender were broadly comparable

The apparent gender gap was entirely explained by which majors women were applying to — not by bias in the admissions process itself.

## Files

| File | Description |
|---|---|
| `AdmissionsData.csv` | Raw dataset (4,839 applicants) |
| `AdmissionsData.xlsx` | Working data with calculations |
| `ChoolweCheelo_2026-03-18_AdmissionsBias.pbix` | Power BI report file |
| `ChoolweCheelo_2026-03-18_AdmissionsBias_ExecSummury.pdf` | Executive summary report |

## Live Dashboard

Embedded on the project page via Power BI Service public link.
