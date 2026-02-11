# AGENTS.md — Research Analysis Orchestra

## Overview
This workspace contains a multi-agent orchestration system for academic research analysis — from hypothesis formulation through sample construction, regression analysis, and publication-ready results generation. Agents cooperate through a shared 3-tier document system to plan, build, validate, execute, visualize, review, and document research analyses.

## Document System
All agent communication happens through structured documents in `docs/`:
- **`docs/_backbone/`** — Tier 1: compact backbone files all agents reference (_INDEX, _HYPOTHESES, _DATA, _STATUS)
- **`docs/plans/`** — Tier 2: analysis plans and phase completion records
- **`docs/details/`** — Tier 3: detailed validation reports, review reports, processing logs, results summaries

**Context inlining**: The Conductor inlines relevant backbone content directly into subagent delegation prompts. Subagents should use the inlined context first and only read backbone files if critical information is missing.

## Docs Directory
docs/

## Compute Environment
The user declares their compute environment at the start of each project. This affects tool availability, resource management, and job submission:

| Dimension | Personal Computer | Cluster (SLURM) |
|-----------|-------------------|------------------|
| **Stata** | Available (via `stata-mcp`) | **NOT available** — use Python `linearmodels` |
| **RAM/CPU** | Local resources, direct execution | Login node has limited resources |
| **Heavy processing** | Run directly | **Must submit to SLURM** for large RAM/CPU/long-running jobs |
| **Job submission** | Not needed | `sbatch` scripts for heavy tasks |
| **DTA files** | Save when Stata regressions planned | **Skip** — no Stata downstream |

**The Conductor must capture the compute environment in Phase 0** and inline it into every subagent delegation prompt.

### SLURM Submission (Cluster Only)
When on cluster, heavy processing scripts must be wrapped in a SLURM submission script:
```bash
#!/bin/bash
#SBATCH --job-name={job_name}
#SBATCH --output=logs/%x_%j.out
#SBATCH --error=logs/%x_%j.err
#SBATCH --time={HH:MM:SS}
#SBATCH --mem={memory_in_GB}G
#SBATCH --cpus-per-task={n_cpus}
#SBATCH --partition={partition_name}

module load python/{version}
source {venv_path}/bin/activate

python scripts/{script_name}.py
```
- Scripts must be **self-contained** (no interactive input, all paths absolute or relative to project root)
- Always create a `logs/` directory for SLURM output
- Use `--mem` based on data size estimate from Scout preflight
- Agents should write both the Python script AND the SLURM wrapper

## Language Conventions
- **Processing language decision**: Agents choose based on data size, task requirements, and **compute environment**. User may override at project start.
  - **DuckDB/SQL**: Preferred for large datasets (>1GB or millions of rows), complex joins, aggregations
  - **Python** (`pandas`, `numpy`, `scipy`, `statsmodels`, `linearmodels`): General-purpose processing, smaller datasets, custom transformations
  - **Stata** (via `stata-mcp`): Regressions, econometric analysis, table generation. **Only available on Personal Computer**. On cluster, always use Python `linearmodels`.
- Prefer **Parquet** format for intermediate data files (typed, compressed, cross-platform)
- Save **`.dta`** only when on Personal Computer and downstream Stata processing is expected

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
- **Staged validation**: Sentinel runs fast checks (schema, completeness, descriptives) first; expensive checks (correlations, tails, research-specific) only on Conductor request
- Cross-check: row counts, date ranges, merge rates, summary statistics against expectations
- Sentinel validation includes: descriptive stats, correlation matrix, tail analysis, research-specific bias checks

## Efficiency Conventions
- **Model tiering**: Opus 4 reserved for Debugger (complex reasoning); Sonnet 4.5 for Builder/Executor/Analyst/Reviewer/Vizmaker/Sentinel (fast execution); Gemini Flash for Scout/Scribe/Janitor (cheap operations)
- **Context inlining**: Conductor pastes relevant backbone content into delegation prompts to eliminate redundant file reads (saves 30-60s per subagent call)
- **Token budgets**: Every subagent has a tool-call budget (typically 15-30). Partial results are acceptable; infinite loops are not.
- **Early return**: Subagents return immediately on critical blockers with structured options, rather than attempting workarounds
- **Conditional agents**: Reviewer is invoked only when Executor's self-check flags issues, not as a mandatory step
- **Scribe batching**: Documentation is batched to Phase 4, not run after every phase
- **Preflight checks**: Scout verifies file existence and merge key compatibility before expensive Builder processing
- **Parallel execution**: Vizmaker + Executor robustness run in parallel; Scribe + Janitor run in parallel
