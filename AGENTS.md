# AGENTS.md — Research Analysis Orchestra

## Overview
This workspace contains a multi-agent orchestration system for academic research analysis — from hypothesis formulation through sample construction, regression analysis, and publication-ready results generation. Agents cooperate through a shared 3-tier document system to plan, build, validate, execute, visualize, review, and document research analyses.

## Document System
All agent communication happens through structured documents in `docs/`:
- **`docs/_backbone/`** — Tier 1: compact backbone files all agents reference (_INDEX, _HYPOTHESES, _DATA, _STATUS)
- **`docs/plans/`** — Tier 2: analysis plans and phase completion records
- **`docs/details/`** — Tier 3: detailed validation reports, review reports, processing logs, results summaries

Agents should read `_INDEX.md` first and only load other documents when relevant.

## Docs Directory
docs/

## Language Conventions
- **Processing language decision**: Agents choose based on data size and task requirements. User may override at project start.
  - **DuckDB/SQL**: Preferred for large datasets (>1GB or millions of rows), complex joins, aggregations
  - **Python** (`pandas`, `numpy`, `scipy`, `statsmodels`, `linearmodels`): General-purpose processing, smaller datasets, custom transformations
  - **Stata** (via `stata-mcp`): Regressions, econometric analysis, table generation. Check availability at start; fall back to Python `statsmodels`/`linearmodels` if unavailable.
- Prefer **Parquet** format for intermediate data files (typed, compressed, cross-platform)
- Also save **`.dta`** when downstream Stata processing is expected

## Data Directory Conventions
- `data/raw/` — untouched files from upstream data extraction (NEVER modify)
- `data/processed/` — cleaned, transformed, merged datasets
- `data/final/` — analysis-ready datasets (final samples for regressions)
- `scripts/` — processing, analysis, and utility scripts
- `scripts/style/` — matplotlib style sheets and formatting templates
- `output/tables/` — regression tables (LaTeX and CSV)
- `output/figures/` — publication-quality graphs (PDF and PNG, ≥300 DPI)

## Publication Style — Generic Top-3 Finance Journal
All tables and figures must follow a consistent format compatible with JF, JFE, and RFS:
- **Font**: Times New Roman (or serif equivalent in matplotlib)
- **Figure sizing**: Single column (3.5in) or double column (7.0in) width
- **Colors**: Grayscale-friendly palette; avoid color-only encoding
- **Tables**: Panel labels (A, B, C), t-statistics in parentheses, significance stars (*, **, ***), N and R² rows
- **Figures**: Clear axis labels with units, legend outside plot area when possible, minimal gridlines
- **Resolution**: Minimum 300 DPI for raster; vector PDF preferred

## Coding Style
- Well-commented code with header blocks (purpose, input, output, date)
- Configuration variables at the top of scripts (dates, paths, parameters)
- Functions over monolithic scripts
- Error handling and logging for all data operations
- Checkpoint saves for long-running processes

## Testing & Validation
- Always test on a small sample before full run
- Validation is **MANDATORY** after every sample construction and processing phase
- Cross-check: row counts, date ranges, merge rates, summary statistics against expectations
- Sentinel validation includes: descriptive stats, correlation matrix, tail analysis, research-specific bias checks
