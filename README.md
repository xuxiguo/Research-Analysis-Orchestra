# Research Analysis Orchestra

A multi-agent orchestration system for academic finance research — from hypothesis formulation through sample construction, regression analysis, and publication-ready results generation.

Built upon the [Copilot Atlas](https://github.com/bigguy345/Github-Copilot-Atlas) architecture and designed as a companion to [Research-Data-Orchestra](https://github.com/xuxiguo/Research-Data-Orchestra) (data extraction).

## Architecture

```
USER
 ├── @Strategist ─── hypothesis discussion, analysis plan design
 │    ├── delegates to: Scout, Analyst
 │    └── hands off to: Conductor
 │
 └── @Conductor ──── pipeline orchestration, phase management
      ├── Scout ────── Gemini Flash ── READ-ONLY data exploration
      ├── Analyst ──── Opus 4 ──────── deep research & feasibility
      ├── Builder ──── Opus 4 ──────── sample construction (DuckDB/pandas)
      ├── Sentinel ─── Sonnet 4.5 ──── sample validation & statistics
      ├── Executor ─── Opus 4 ──────── regressions & tables (Stata/Python)
      ├── Vizmaker ─── Opus 4 ──────── publication-quality graphs
      ├── Debugger ─── Opus 4 ──────── error diagnosis & troubleshooting
      ├── Reviewer ─── Opus 4 ──────── code audit & results verification
      ├── Scribe ───── Gemini Flash ── documentation & results compilation
      └── Janitor ──── Gemini Flash ── repo cleanup & structure maintenance
```

## Pipeline Phases

| Phase | What Happens | Key Agents | Approval Gate |
|-------|-------------|-----------|---------------|
| 0 | Initialize docs & directories | Conductor, Scribe | — |
| 1 | Build analysis sample | Builder → Sentinel | **User approves sample** |
| 2 | Run regressions & tables | Executor → Reviewer | **User reviews results** |
| 3 | Generate figures & robustness | Vizmaker, Executor | **User approves outputs** |
| 4 | Document & clean up | Scribe, Janitor | — |

## 3-Tier Document System

Agents communicate through structured documents — not by talking to each other directly.

```
docs/
├── _backbone/          ← Tier 1: always loaded (~500 tokens each)
│   ├── _INDEX.md       ← Master registry of all documents
│   ├── _HYPOTHESES.md  ← Hypotheses, variables, expected signs
│   ├── _DATA.md        ← Data sources, sample definitions, merge keys
│   └── _STATUS.md      ← Phase progress tracker
│
├── plans/              ← Tier 2: loaded per-phase
│   ├── analysis-plan-{name}.md
│   └── phase-{N}-complete.md
│
└── details/            ← Tier 3: on-demand
    ├── validation-report-{name}.md
    ├── review-report-{name}.md
    ├── results-summary-{name}.md
    ├── data-dictionary-{name}.md
    ├── processing-log-{name}.md
    └── cleanup-log-{name}.md
```

## Key Features

- **Hypothesis-driven**: Every analysis decision traces back to testable hypotheses with pre-registered expected signs
- **Flexible processing**: Agents choose DuckDB/SQL or pandas based on data size; Stata-MCP for regressions with Python fallback
- **Publication-ready output**: Tables and figures formatted for JF/JFE/RFS submission
- **Comprehensive validation**: Full descriptive statistics, correlation matrices, tail analysis, and research-specific bias checks
- **Code review built-in**: Dedicated Reviewer agent verifies every script and result before proceeding
- **Error resilience**: Dedicated Debugger agent handles failures across Stata/Python/SQL/DuckDB

## Installation

### Prerequisites
- VS Code Insiders (February 2026+)
- GitHub Copilot with agent mode enabled

### Setup
1. Copy all `.agent.md` files and `AGENTS.md` to one of:
   - **User-level**: `%APPDATA%\Code\User\prompts\` (available in all workspaces)
   - **Project-level**: `.github/agents/` (shared via git)

2. Enable required VS Code settings:
   ```json
   {
     "chat.customAgentInSubagent.enabled": true,
     "github.copilot.chat.responsesApiReasoningEffort": "high"
   }
   ```

3. **Optional**: Install [Stata-MCP](https://github.com/your/stata-mcp) for Stata regression support

### Quick Start
```
@Strategist Plan analysis for: firms with higher ESG scores have lower cost of capital,
using MSCI ESG data merged with CRSP/Compustat, 2010-2023
```

## Context Efficiency

| Agent | Typical Context | Role |
|-------|----------------|------|
| Scout | ~500 tokens | Fast file discovery |
| Sentinel | ~800 tokens | Structured validation |
| Scribe | ~1,000 tokens | Template-based documentation |
| Janitor | ~600 tokens | Convention-based cleanup |
| Builder | ~1,500 tokens | Sample construction |
| Executor | ~1,500 tokens | Regression + tables |
| Vizmaker | ~1,200 tokens | Graph generation |
| Debugger | ~1,000 tokens | Error diagnosis |
| Reviewer | ~1,500 tokens | Code audit |
| Analyst | ~1,200 tokens | Deep research |

vs. a single monolithic agent: ~15,000+ tokens

## Companion Project

This orchestra handles **analysis and results generation**. For upstream **data extraction**, see:
[Research-Data-Orchestra](https://github.com/xuxiguo/Research-Data-Orchestra)

## License

MIT
