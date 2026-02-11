# Usage Guide — Research Analysis Orchestra

## Quick Start

### Step 0: Declare Your Compute Environment
At the very beginning of your session, tell the Strategist or Conductor which environment you're using:
```
@Strategist I'm on my personal computer. Plan analysis for: {your research question}
@Strategist I'm on cluster. Plan analysis for: {your research question}
```

| Environment | Stata | Execution | Heavy Jobs |
|-------------|-------|-----------|------------|
| **Personal Computer** | Available (`stata-mcp`) | Direct, local RAM/CPU | Run directly |
| **Cluster** | Not available | Login node (limited resources) | Submit via SLURM (`sbatch`) |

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
@Conductor    →  Phase 1: Preflight→Build→Validate  →  ⛔ approve  →  Phase 2: Regressions+Self-check  →  ⛔ approve  →  Phase 3: Figures‖Robustness  →  ⛔ approve  →  Phase 4: Docs‖Cleanup
```

Key changes from earlier versions:
- **Preflight checks** before expensive Builder work
- **Staged validation** (fast checks first, deep checks only if needed)
- **Self-check** replaces mandatory Reviewer (Reviewer invoked only on flag)
- **Parallel** Vizmaker + Executor in Phase 3; Scribe + Janitor in Phase 4
- **Scribe batched** to Phase 4 (no longer blocks Phases 1-3)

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
1. Scout runs a **preflight check** — verifies input files exist, merge keys are valid, date ranges are compatible
2. Builder reads inlined context and constructs the analysis sample
3. Builder chooses DuckDB or pandas based on data size (you can override)
4. Sentinel validates in **staged tiers**: fast checks (schema, completeness, descriptives) first; deep checks (correlations, tails, bias) only if fast pass succeeds
5. Documentation deferred to Phase 4 (Scribe not called here)

**Your role**: Approve the sample after reviewing Sentinel's validation report.

**Common issues**:
- Low merge rate → Builder will flag and ask for guidance
- Unexpected sample size → Check filters in the analysis plan
- Missing variables → May need to update `_DATA.md`

### Phase 2 — Regressions & Tables
**What happens**:
1. Executor runs regression specifications with inlined hypotheses and variable definitions
2. Executor checks stata-mcp availability; uses Python fallback if needed
3. Executor generates publication-ready LaTeX tables
4. Executor performs **self-check** — cross-checks all coefficients against expected signs
5. Reviewer is invoked ONLY if self-check flags contradictions or unexpected results

**Your role**: Review regression results and hypothesis cross-check.

**Common issues**:
- Stata not available → Executor falls back to Python `linearmodels`
- Unexpected signs → Reviewer will flag; may need to revisit hypothesis or data
- Convergence issues → Debugger will investigate

### Phase 3 — Figures & Robustness
**What happens**:
1. Vizmaker and Executor run **IN PARALLEL**:
   - Vizmaker generates all planned figures in journal-ready format
   - Executor runs robustness specifications (alternative measures, subsamples, etc.)
2. Reviewer is invoked ONLY if robustness results diverge from main findings

**Your role**: Approve final figures and robustness results.

**Common issues**:
- Font issues → Vizmaker uses serif fallbacks if Times New Roman isn't available
- Robustness fails → May indicate fragile main results; discuss with Strategist

### Phase 4 — Documentation & Cleanup
**What happens**:
1. Scribe and Janitor run **IN PARALLEL**:
   - Scribe compiles ALL documentation in one batch (results summary, data dictionary, processing log, phase records)
   - Janitor consolidates scripts, removes temp files, verifies structure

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
| Econometric regressions (PC) | Stata (via stata-mcp) | Industry standard, `reghdfe` |
| Econometric regressions (Cluster) | Python/linearmodels | Stata not available on cluster |
| Heavy processing (Cluster) | Python + SLURM | Must submit to scheduler |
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
7. **Documentation is batched** — Scribe runs in Phase 4, not after each phase; this speeds up execution
8. **Subagents have budgets** — if an agent seems stuck, it will return partial results with options for you to decide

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
| Stata-MCP not available | On PC: check Stata install. On cluster: Stata is never available — uses Python `linearmodels` |
| Memory errors | Tell Builder to use DuckDB instead of pandas. On cluster: submit via SLURM with more `--mem` |
| Wrong results | Have Reviewer audit; check hypothesis cross-check table |
| Slow processing | Consider DuckDB for large data; on cluster use SLURM for heavy jobs |
| Subagent too slow | Models are optimized: Sonnet 4.5 for most agents, Opus 4 only for Debugger |
| Subagent stuck in loop | Agents have tool-call budgets and early-return rules; report if persists |
| Redundant file reads | Conductor inlines context; subagents shouldn't re-read backbone docs |
| Missing documents | Run `@Conductor Initialize the document system` |
