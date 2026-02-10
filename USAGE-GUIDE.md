# Usage Guide — Research Analysis Orchestra

## Quick Start

### Step 1: Plan Your Analysis
```
@Strategist Plan analysis for: {your research question and hypotheses}
```

The Strategist will:
1. Discuss hypotheses, expected signs, and identification strategy with you
2. Explore available data (via Scout/Analyst)
3. Write a detailed analysis plan
4. Present the plan for your approval

### Step 2: Execute the Plan
After approving the plan, use the handoff button or type:
```
@Conductor Execute the analysis plan documented in docs/plans/
```

The Conductor will orchestrate the full pipeline with mandatory stops for your approval at each major phase.

---

## Workflow Patterns

### Normal Flow (Most Common)
```
@Strategist   →  discuss hypothesis  →  approve plan
                      ↓ handoff
@Conductor    →  Phase 1: Build sample  →  ⛔ approve  →  Phase 2: Regressions  →  ⛔ approve  →  Phase 3: Figures  →  ⛔ approve  →  Phase 4: Docs
```

### Direct Agent Invocation (Advanced, ~5% of cases)
You can invoke specific subagents directly for targeted tasks:
```
@Builder    Construct a firm-year panel from CRSP and Compustat data in data/raw/
@Sentinel   Validate the analysis sample in data/final/analysis_sample.parquet
@Executor   Run the main regression specification from the analysis plan
@Vizmaker   Create a coefficient plot from the regression results
@Reviewer   Review the sample construction code in scripts/build_sample.py
```

---

## Common Prompts

### Planning Phase
```
@Strategist Plan analysis for: {research question}
  - Data: {available datasets}
  - Hypothesis: {what you expect to find}
  - Method: {preferred identification strategy}
```

```
@Strategist I want to add a robustness check using {alternative variable}
```

```
@Strategist Let's discuss the identification strategy for H2
```

### Execution Phase
```
@Conductor Execute the analysis plan
@Conductor Resume from Phase 2
@Conductor Re-run Phase 1 with the updated sample filters
```

### Attention & Special Instructions
When you need the Executor to be careful about something:
```
@Conductor Tell the Executor: cluster standard errors at the firm AND year level for all specifications.
The data has a known issue with {ticker} before 2005 — exclude those observations.
```

### Data Exploration
```
@Conductor Have Scout explore what data files are available in data/raw/
@Conductor Have Analyst assess the quality of the ESG ratings data
```

### Debugging
```
@Conductor The Builder's script failed with a memory error. Have the Debugger investigate.
@Conductor Table 2 shows unexpected signs for H1. Have the Reviewer check the regression code.
```

### Cleanup
```
@Conductor Have the Janitor clean up the repository after this phase
@Conductor Have the Janitor review all new files created in Phase 2
```

---

## Phase Details

### Phase 0 — Initialize
**What happens**: Conductor creates the document system and directory structure.
**Your role**: None — automatic.
**Output**: `docs/_backbone/` files initialized, all directories created.

### Phase 1 — Sample Construction
**What happens**:
1. Builder reads the plan and constructs the analysis sample
2. Builder chooses DuckDB or pandas based on data size (you can override)
3. Sentinel validates: descriptive stats, correlations, tail analysis, bias checks
4. Scribe documents the sample construction

**Your role**: Approve the sample after reviewing Sentinel's validation report.

**Common issues**:
- Low merge rate → Builder will flag and ask for guidance
- Unexpected sample size → Check filters in the analysis plan
- Missing variables → May need to update `_DATA.md`

### Phase 2 — Regressions & Tables
**What happens**:
1. Executor runs regression specifications from the plan
2. Executor checks stata-mcp availability; uses Python fallback if needed
3. Executor generates publication-ready LaTeX tables
4. Reviewer verifies code correctness and checks results against expected signs

**Your role**: Review regression results and hypothesis cross-check.

**Common issues**:
- Stata not available → Executor falls back to Python `linearmodels`
- Unexpected signs → Reviewer will flag; may need to revisit hypothesis or data
- Convergence issues → Debugger will investigate

### Phase 3 — Figures & Robustness
**What happens**:
1. Vizmaker generates all planned figures in journal-ready format
2. Executor runs robustness specifications (alternative measures, subsamples, etc.)
3. Reviewer verifies robustness results

**Your role**: Approve final figures and robustness results.

**Common issues**:
- Font issues → Vizmaker uses serif fallbacks if Times New Roman isn't available
- Robustness fails → May indicate fragile main results; discuss with Strategist

### Phase 4 — Documentation & Cleanup
**What happens**:
1. Scribe compiles results summary, data dictionary, processing log
2. Scribe documents next steps and improvement suggestions
3. Janitor consolidates scripts, removes temp files, verifies structure

**Your role**: Review final documentation package.

---

## Processing Language Guide

The Builder and Executor choose tools based on task:

| Scenario | Tool | Why |
|----------|------|-----|
| Large dataset (>1GB) | DuckDB/SQL | Memory-efficient |
| Complex joins/aggregations | DuckDB/SQL | Optimized for SQL operations |
| Custom transformations | Python/pandas | Flexible, rich ecosystem |
| Small-medium data | Python/pandas | Simpler development |
| Econometric regressions | Stata (via stata-mcp) | Industry standard, `reghdfe` |
| Stata unavailable | Python/linearmodels | Capable fallback |
| User specifies | Whatever you say | Override always wins |

**To override**, tell the Strategist or Conductor:
```
@Strategist Use DuckDB for all data processing in this project — the datasets are very large.
@Conductor Tell the Executor to use Stata for all regressions — I need reghdfe specifically.
```

---

## Publication Style

All tables and figures follow generic top-3 finance journal standards:

### Tables
- Coefficients: 3 decimal places
- T-statistics or standard errors in parentheses
- Significance: *, **, *** for 10%, 5%, 1%
- Fixed effects and clustering as rows
- Panel labels (A, B, C) when applicable
- Table notes explaining methodology

### Figures
- Font: Times New Roman (serif)
- Sizing: 3.5in (single column) or 7.0in (double column)
- Colors: Grayscale-friendly palette
- Resolution: ≥300 DPI (PNG) + vector PDF
- Consistent style across all figures in the project

---

## Tips & Best Practices

1. **Pre-register expected signs** — tell the Strategist your expected directions BEFORE seeing any data
2. **Start with Scout** — let Scout scan your data before diving into complex processing
3. **Approve samples carefully** — bad samples produce bad results; the Phase 1 gate is critical
4. **Use the Reviewer** — don't skip code review; common errors include wrong clustering and missing FE
5. **Let the Janitor work** — run cleanup after every phase to prevent accumulation
6. **Iterate** — the system supports re-running individual phases; don't hesitate to go back
7. **Document as you go** — the Scribe maintains living documentation; use it

---

## Migrating from Existing Projects

### If you already have data and scripts:
```
@Strategist I have an existing project with data in data/raw/ and some preliminary scripts.
Please explore what's available and help me formalize the analysis plan.
```

### If you're coming from Research-Data-Orchestra:
```
@Strategist The data extraction is complete (via Research-Data-Orchestra).
Raw data is in data/raw/. Plan analysis for: {hypothesis}
```

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| Agent not recognized | Copy `.agent.md` files to `%APPDATA%\Code\User\prompts\` |
| Subagent calls fail | Enable `chat.customAgentInSubagent.enabled` in VS Code settings |
| Stata-MCP not available | Executor auto-detects; falls back to Python `linearmodels` |
| Memory errors | Tell Builder to use DuckDB instead of pandas |
| Wrong results | Have Reviewer audit; check hypothesis cross-check table |
| Slow processing | Consider DuckDB for large data; use checkpoint saves |
| Missing documents | Run `@Conductor Initialize the document system` |
