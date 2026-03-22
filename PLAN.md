# Context Health Monitor — Vision & Implementation Plan

> A system that treats context window utilization as a first-class health metric for AI-assisted repositories, analogous to how code coverage tracks test quality.

---

## 1. Problem Statement

As a codebase grows, its AI-readiness silently degrades. More files mean agents spend more tokens on orientation (reading, searching, mapping). More instruction files (CLAUDE.md, .cursorrules, .claude/rules/) consume a larger share of the finite context window before any productive generation begins. There is no standard way to observe, measure, or alert on this degradation.

Today's tools track token *costs* — how much you spent. Nothing tracks token *efficiency* — how much of your context window is working for you versus wasted on overhead. Without this signal, teams discover the problem only when agent sessions start failing, truncating, or producing shallow output because there simply wasn't enough room left in the window to do good work.

The core thesis: **context window utilization is a repo health metric** that should be monitored continuously, the same way CI monitors test coverage, lint errors, or build times.

---

## 2. Goals

1. **Detect degradation early.** Surface when instruction bloat or repo growth is eroding the effective capacity available to coding agents.
2. **Make it measurable.** Define concrete, reproducible metrics that can be tracked per-commit and compared over time.
3. **Make it actionable.** When metrics regress, the data should point to *why* — which instructions grew, which files are being read unnecessarily, where the budget is going.
4. **Support multiple agents.** The system should work across Claude Code, Cursor, Aider, GitHub Copilot, and any agent that uses an LLM with a context window.
5. **Run anywhere.** Local developer machine, GitHub Actions, or any CI system.

---

## 3. Architecture — Three Pillars

The system is built around three complementary approaches, each providing a different lens on context health.

### Pillar 1: Static Analysis (fast, deterministic, every commit)

**What it does:** Tokenizes everything that gets loaded into an agent's context *before any task-specific work begins* — instruction files, rules, repo structure maps — and computes what percentage of the target model's context window is already consumed.

**No LLM calls required.** This is pure tokenization and arithmetic.

**What it measures:**

| Component | Source | How measured |
|-----------|--------|-------------|
| Instruction tokens | `CLAUDE.md`, `.claude/rules/*.md`, `.cursorrules`, `.github/copilot-instructions.md` | Tokenize each file |
| Repo map tokens | Directory tree, file listing | Generate a representative tree and tokenize |
| Imported/referenced files | `@path/to/file` imports in CLAUDE.md | Follow imports, tokenize referenced files |
| System prompt overhead | Model-specific constant | Estimated per-model (Claude ~1.5k, GPT ~1k) |

**Output:** A budget breakdown showing tokens consumed and percentage of context window used, per target model.

**How token counting works for different models:**

- **Claude models:** Use Anthropic's free `messages.countTokens()` API for accurate counts. For offline/CI without API access, fall back to a local approximation using the `anthropic-tokenizer` package or tiktoken with `cl100k_base` (known to be ~5-10% inaccurate for Claude, but sufficient for trend tracking).
- **OpenAI models:** Use `tiktoken` with the appropriate encoding (`cl100k_base` for GPT-4, `o200k_base` for GPT-4o).
- **Offline fast path:** Use tiktoken `cl100k_base` as a universal approximation. The absolute numbers will be slightly off for non-OpenAI models, but the *trend over time* will be accurate, which is what matters for monitoring.

**Key design decision:** Static analysis intentionally *overestimates* by assuming all instruction files are loaded simultaneously. This gives a conservative worst-case budget. Agents that load rules on-demand (like Claude Code loading subdirectory CLAUDE.md files lazily) will perform better than the static estimate — that's fine, the static number is a ceiling.

---

### Pillar 2: Synthetic Benchmarks (controlled, periodic, requires LLM calls)

**What it does:** Runs a fixed set of representative prompts against the repo via the LLM API, measures how many tokens the agent consumes on orientation (file reads, tool calls, search) before generating output, and computes an efficiency ratio.

**Why this matters:** Static analysis tells you how much context is consumed by *instructions*. Synthetic benchmarks tell you how much is consumed by *the repo itself* — when an agent needs to understand your codebase to do a task, how expensive is that understanding?

**Benchmark design principles:**

1. **Fixed prompts.** The same prompts run every time so results are comparable across commits. Prompts should represent real tasks: "add an endpoint," "write tests for module X," "fix the type error in file Y."
2. **Deterministic where possible.** Use temperature=0, fixed seeds where supported.
3. **Measure orientation cost.** Count tokens consumed by tool-use messages (file reads, grep results, directory listings) separately from the final generation.
4. **Multiple difficulty tiers.** Some prompts should require reading 1-2 files (shallow), others should require understanding cross-cutting concerns across many files (deep). This reveals whether complexity, not just size, is growing.

**Benchmark execution flow:**

```
For each benchmark prompt:
  1. Start a fresh conversation with the model
  2. Provide the system prompt + instruction files (same as real usage)
  3. Send the benchmark prompt
  4. Let the agent use tools (file reads, search, etc.)
  5. Capture the full message history
  6. Categorize and count tokens:
     - instruction_tokens: system prompt + rules
     - orientation_tokens: tool calls + tool results (file contents, search results)
     - generation_tokens: the agent's actual code/text output
     - overhead_tokens: conversation scaffolding, thinking tokens
  7. Compute ratios and record
```

**Implementation options for the LLM interaction:**

- **Option A (Recommended for Claude Code repos): Use Anthropic Messages API directly.** Send messages, provide tool definitions for file-read/search, handle tool-use responses, count tokens from the `usage` field in each response. This gives exact token counts including `cache_read_input_tokens`.
- **Option B: Use a framework like LangChain/LangGraph with Langfuse tracing.** Easier multi-model support, automatic token tracking, but adds dependencies.
- **Option C: Wrap actual agent CLIs.** Run `claude --print` or `aider --message` and parse their output. Most realistic but hardest to control and parse consistently.

**Recommended approach:** Start with Option A for accuracy and control. Consider Option C as a future enhancement for "real agent" benchmarks.

---

### Pillar 3: Live Session Tracking (observational, continuous, production usage)

**What it does:** Captures telemetry from real developer sessions and aggregates it into the same metric framework. This is the only pillar that measures *actual* agent behavior in the wild — real prompts, real codebases, real developer workflows.

**Data sources by agent:**

| Agent | Telemetry mechanism | What's available |
|-------|---------------------|-----------------|
| Claude Code | Native OTLP export (`CLAUDE_CODE_ENABLE_TELEMETRY=1`) | Input/output tokens, cache hits, tool calls, session duration, cost. Events include `user_prompt`, `api_request`, `tool_result` with `prompt.id` linking them. |
| Cursor | Dashboard API (unofficial) | Token usage per request, model used. Limited programmatic access. |
| Aider | CLI output parsing / `--analytics` flag | Token counts per message, repo map size, model info. |
| GitHub Copilot | VS Code extension API (limited) | Acceptance rate, completions count. Token-level data not easily accessible. |
| Custom agents | Instrument via Langfuse/LangSmith SDK | Full control over what's captured. |

**Recommended collection architecture:**

```
Developer machine / CI runner
  │
  ├── Claude Code ──► OTLP export ──┐
  ├── Aider ──► log parser ──────────┤
  ├── Custom agent ──► SDK ──────────┤
  │                                  ▼
  │                        ┌─────────────────┐
  │                        │  Local Collector │  (OpenTelemetry Collector
  │                        │  (OTLP receiver) │   or lightweight custom)
  │                        └────────┬────────┘
  │                                 │
  │                                 ▼
  │                        ┌─────────────────┐
  │                        │  context-health  │  (our tool — enriches,
  │                        │  ingestion       │   categorizes, stores)
  │                        └────────┬────────┘
  │                                 │
  │                                 ▼
  │                        ┌─────────────────┐
  │                        │  Storage         │  (JSON files in repo,
  │                        │                  │   SQLite, or Langfuse)
  │                        └─────────────────┘
```

**Claude Code OTLP setup (the highest-value integration):**

Claude Code exports two telemetry types when enabled:

- **Metrics** (counters/gauges): `input_tokens`, `output_tokens`, `cache_read_tokens`, `cache_creation_tokens`, `total_cost_usd`, `session_duration_ms`, `num_turns`, `num_tool_calls`.
- **Events** (via OTLP logs): `user_prompt` (with prompt length), `api_request` (model, tokens, cost per call), `tool_result` (tool name, parameters including file paths and commands).

Key config:
```bash
export CLAUDE_CODE_ENABLE_TELEMETRY=1
export OTEL_METRICS_EXPORTER=otlp
export OTEL_LOGS_EXPORTER=otlp
export OTEL_EXPORTER_OTLP_PROTOCOL=grpc
export OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4317
# Optional: include prompt text (disabled by default for privacy)
# export OTEL_LOG_USER_PROMPTS=1
```

Events are linked by `prompt.id` — filter by a single prompt.id to trace user_prompt → api_request(s) → tool_result(s) for that interaction.

**Privacy considerations:**

- By default, Claude Code does NOT export prompt text or file contents — only lengths, paths, and tool names.
- `OTEL_LOG_USER_PROMPTS=1` must be explicitly enabled to capture prompt text.
- Tool parameters (bash commands, file paths) ARE included and may contain sensitive values — the collector should be configured to redact if needed.
- For team deployments, all OTLP settings can be pushed via managed settings files.

---

## 4. Metrics Taxonomy

### 4.1 Core Metrics (the "Context Health Score")

These are the primary metrics the system tracks. Together, they form the **Context Health Score** — a single composite number (0-100) representing how much effective capacity remains.

| Metric | Definition | Unit | Source |
|--------|-----------|------|--------|
| `instruction_tokens` | Total tokens in all instruction/rules files | tokens | Static |
| `instruction_pct` | `instruction_tokens / model_context_window * 100` | % | Static |
| `repo_map_tokens` | Tokens to represent the repo's file structure | tokens | Static |
| `orientation_tokens` | Tokens spent on file reads + tool calls before generation | tokens | Synthetic / Live |
| `orientation_pct` | `orientation_tokens / model_context_window * 100` | % | Synthetic / Live |
| `generation_tokens` | Tokens in the agent's actual output | tokens | Synthetic / Live |
| `effective_capacity_pct` | `100 - instruction_pct - orientation_pct` | % | Derived |
| `context_efficiency_ratio` | `generation_tokens / total_input_tokens` | ratio | Synthetic / Live |
| `cache_hit_rate` | `cache_read_tokens / total_input_tokens` | ratio | Live |

### 4.2 Trend Metrics (tracked over time)

| Metric | What it reveals |
|--------|----------------|
| `instruction_tokens_delta` | How much instructions grew since last measurement |
| `instruction_density` | Instruction tokens per 1,000 LOC — are instructions scaling faster than code? |
| `orientation_cost_trend` | Is the repo getting more expensive to navigate? |
| `effective_capacity_trend` | Is available generation room shrinking? |
| `benchmark_pass_rate` | % of synthetic benchmarks where agent produced valid output within context limits |

### 4.3 Threshold Defaults

These are starting-point thresholds. Teams should tune based on their experience.

| Metric | Green | Yellow | Red |
|--------|-------|--------|-----|
| `instruction_pct` | < 10% | 10-20% | > 20% |
| `orientation_pct` | < 30% | 30-50% | > 50% |
| `effective_capacity_pct` | > 50% | 30-50% | < 30% |
| `context_efficiency_ratio` | > 0.3 | 0.15-0.3 | < 0.15 |
| `instruction_density` | < 5 tok/kLOC | 5-15 tok/kLOC | > 15 tok/kLOC |

**Rationale for the 50% effective capacity red line:** Research on "context rot" (Chroma, 2024) and "Maximum Effective Context Window" (2024) shows that LLM performance degrades well before the context window is full. Models struggle to attend to relevant information when the window is heavily loaded. A 50% effective capacity threshold builds in a safety margin for this degradation.

---

## 5. CLI Interface Design

### 5.1 Command Structure

```
context-health <command> [options]

Commands:
  check       Run static analysis and report current context budget
  benchmark   Run synthetic benchmarks against the repo
  ingest      Process live session telemetry data
  trend       Show metrics over time, detect regressions
  report      Generate a full report (markdown, JSON, or badge)
  init        Create a default .context-health.yml config file

Global options:
  --config <path>     Path to config file (default: .context-health.yml)
  --model <model>     Target model (default: from config)
  --output <format>   Output format: terminal, json, markdown (default: terminal)
  --quiet             Only output warnings and errors
```

### 5.2 Usage Examples

```bash
# Quick local check — no LLM calls, runs in seconds
$ context-health check

# Run with specific model target
$ context-health check --model claude-sonnet-4-6

# Run synthetic benchmarks (requires API key)
$ ANTHROPIC_API_KEY=sk-... context-health benchmark

# Run a single benchmark by name
$ context-health benchmark --name add-endpoint

# Show trend over last 10 measurements
$ context-health trend --last 10

# Fail CI if any metric crossed into red
$ context-health trend --fail-on-regression

# Generate a JSON report for CI artifacts
$ context-health report --output json > context-health-report.json

# Generate a badge for README
$ context-health report --output badge > context-health-badge.svg

# Initialize config in a new repo
$ context-health init
```

### 5.3 Terminal Output Design

```
Context Health Report
═══════════════════════════════════════════════════════

Target model: claude-sonnet-4-6 (200,000 token window)
Measured at:  commit abc1234 (2026-03-22)

CONTEXT BUDGET
──────────────────────────────────────────────────────
  Instructions & rules     12,400 tokens    6.2%  ██░░░░░░░░
  Repo map / structure      4,800 tokens    2.4%  █░░░░░░░░░
  Estimated orientation    38,000 tokens   19.0%  ██████░░░░
  ──────────────────────────────────────────────────
  Available for generation  144,800 tokens  72.4%  ✓ HEALTHY

INSTRUCTION BREAKDOWN
──────────────────────────────────────────────────────
  CLAUDE.md                 4,200 tokens   33.9%
  .claude/rules/style.md    2,100 tokens   16.9%
  .claude/rules/testing.md  1,800 tokens   14.5%
  .claude/rules/api.md      1,600 tokens   12.9%
  .cursorrules              1,400 tokens   11.3%
  .github/copilot-*.md      1,300 tokens   10.5%

TREND (last 5 commits)
──────────────────────────────────────────────────────
  Instructions:  12,400 ▲ +800 (+6.9%) since e5f6789
  Orientation:   38,000 ▲ +2,100 (+5.8%) since e5f6789
  Capacity:      72.4%  ▼ -3.2% since e5f6789

  ⚠  Instruction growth rate (6.9%) exceeds code growth rate (2.1%)
     Consider reviewing recently added rules for consolidation.
```

---

## 6. Configuration Schema

```yaml
# .context-health.yml — checked into the repo root

# Target models to evaluate against.
# The system reports metrics for each model separately since context windows differ.
models:
  - name: claude-sonnet-4-6
    context_window: 200000
    tokenizer: anthropic          # "anthropic" uses API, "tiktoken" uses local
  - name: gpt-4o
    context_window: 128000
    tokenizer: tiktoken
    tiktoken_encoding: o200k_base

# Default model for quick checks
default_model: claude-sonnet-4-6

# Instruction sources — files loaded into context before any task.
# Glob patterns relative to repo root.
instruction_sources:
  - CLAUDE.md
  - .claude/**/*.md
  - .cursorrules
  - .github/copilot-instructions.md
  # Add any custom instruction files your team uses:
  # - docs/ai-guidelines.md

# Files to exclude from analysis
exclude:
  - node_modules/**
  - .git/**
  - "*.lock"

# Repo map configuration
repo_map:
  # Method for generating the repo map token estimate:
  # "tree" — generate a file tree and tokenize it
  # "aider" — use aider's repo-map algorithm if available
  method: tree
  max_depth: 4                    # directory depth for tree generation
  include_file_sizes: true        # include byte sizes in tree (agents often see these)

# Thresholds — customize per your team's tolerance
thresholds:
  instruction_pct:
    warn: 10
    fail: 20
  orientation_pct:
    warn: 30
    fail: 50
  effective_capacity_pct:
    warn: 50
    fail: 30
  context_efficiency_ratio:
    warn: 0.15
    fail: 0.10
  instruction_density:             # tokens per 1000 LOC
    warn: 5
    fail: 15

# Synthetic benchmarks
benchmarks:
  enabled: true
  api_provider: anthropic          # anthropic | openai
  # Each benchmark defines a fixed prompt and the files the agent will likely need.
  # "entry_files" are used to estimate orientation cost in static mode.
  tasks:
    - name: add-endpoint
      description: "Add a new REST endpoint"
      prompt: "Add a GET /api/v1/health endpoint that returns { status: 'ok', timestamp: <current time> }. Include appropriate tests."
      entry_files:
        - src/api/routes.ts
        - src/api/server.ts
        - tests/api/routes.test.ts
      tier: shallow                # shallow | deep — indicates expected complexity

    - name: write-tests
      description: "Write unit tests for a module"
      prompt: "Write comprehensive unit tests for the auth module, covering login, logout, token refresh, and error cases."
      entry_files:
        - src/auth/index.ts
        - src/auth/types.ts
      tier: deep

    - name: fix-bug
      description: "Fix a described bug"
      prompt: "The /api/users endpoint returns 500 when the email field is missing. Add proper validation and return a 400 with a descriptive error message."
      entry_files:
        - src/api/routes/users.ts
        - src/api/middleware/validation.ts
      tier: shallow

# Live session tracking
live_tracking:
  enabled: false                   # Enable when ready (Phase 3)
  collector: otlp                  # otlp | file
  otlp_endpoint: http://localhost:4317
  # Sources to ingest
  sources:
    - type: claude-code
      # Claude Code OTLP events are auto-detected
    - type: aider
      log_path: .aider.log        # parse aider's log file
  # Aggregation
  aggregate_by: session            # session | prompt | daily

# Storage for historical metrics
storage:
  # Where to store measurement history
  backend: file                    # file | sqlite
  # For file backend:
  path: .context-health/history    # directory for JSON measurement files
  # Retain this many historical measurements
  max_history: 500

# CI integration
ci:
  # Create a GitHub Actions check annotation on failure
  github_annotations: true
  # Generate a badge SVG
  badge: true
  badge_path: .context-health/badge.svg
  # Comment on PRs with context health diff
  pr_comments: true
```

---

## 7. Project Structure

```
context-health/
├── README.md
├── pyproject.toml                    # Package config (Python, pip-installable)
├── LICENSE
│
├── src/
│   └── context_health/
│       ├── __init__.py
│       ├── cli.py                    # Click/Typer CLI entry point
│       ├── config.py                 # Load and validate .context-health.yml
│       │
│       ├── analyzers/
│       │   ├── __init__.py
│       │   ├── static.py             # Pillar 1: tokenize instructions, repo map
│       │   ├── benchmark.py          # Pillar 2: run synthetic prompts
│       │   └── live.py               # Pillar 3: ingest OTLP / log data
│       │
│       ├── tokenizers/
│       │   ├── __init__.py
│       │   ├── anthropic.py          # Anthropic countTokens API wrapper
│       │   ├── tiktoken_wrapper.py   # tiktoken-based counting
│       │   └── registry.py           # Model → tokenizer mapping
│       │
│       ├── metrics/
│       │   ├── __init__.py
│       │   ├── models.py             # Dataclasses for all metric types
│       │   ├── calculator.py         # Derive ratios, scores, thresholds
│       │   └── trend.py              # Time-series comparison, regression detection
│       │
│       ├── reporters/
│       │   ├── __init__.py
│       │   ├── terminal.py           # Rich/colorful CLI output
│       │   ├── json_reporter.py      # Machine-readable JSON
│       │   ├── markdown.py           # Markdown report for PRs / docs
│       │   └── badge.py              # SVG badge generator
│       │
│       ├── storage/
│       │   ├── __init__.py
│       │   ├── file_store.py         # JSON file-based history
│       │   └── sqlite_store.py       # SQLite-based history (Phase 2+)
│       │
│       └── integrations/
│           ├── __init__.py
│           ├── github_actions.py     # GH Actions annotations + PR comments
│           ├── claude_code.py        # Claude Code OTLP event parser
│           └── aider.py              # Aider log parser
│
├── tests/
│   ├── test_static_analyzer.py
│   ├── test_benchmark.py
│   ├── test_metrics.py
│   ├── test_trend.py
│   └── fixtures/
│       ├── sample_claude_md.md
│       ├── sample_rules/
│       └── sample_telemetry/
│
├── .github/
│   └── workflows/
│       └── context-health.yml        # Dogfooding: run on this repo itself
│
└── .context-health.yml               # Dogfooding config
```

---

## 8. Phased Implementation Plan

### Phase 1 — Static Analyzer (MVP)
**Goal:** Ship a working CLI that answers "how much of my context window do instructions consume?"
**Timeline estimate:** 1-2 weeks
**LLM calls required:** None (offline tokenization only)

| Step | Task | Details |
|------|------|---------|
| 1.1 | Project scaffold | pyproject.toml, src/ layout, CLI skeleton with Typer, basic tests |
| 1.2 | Config loader | Parse .context-health.yml, validate schema, provide sensible defaults |
| 1.3 | Tokenizer registry | Implement tiktoken wrapper (offline, fast). Add Anthropic API tokenizer behind a flag for accuracy. Abstract behind a common interface. |
| 1.4 | Instruction scanner | Glob for instruction files, follow `@imports` in CLAUDE.md, tokenize each file, produce per-file breakdown |
| 1.5 | Repo map estimator | Generate file tree (respecting .gitignore, exclude patterns), tokenize it |
| 1.6 | Budget calculator | Compute instruction_pct, repo_map_pct, estimated effective_capacity_pct. Apply thresholds. |
| 1.7 | Terminal reporter | Rich-formatted output with color-coded thresholds, progress bars, per-file breakdown |
| 1.8 | JSON reporter | Machine-readable output for CI consumption |
| 1.9 | File storage | Write each measurement as a timestamped JSON file in .context-health/history/ |
| 1.10 | Trend command | Compare current measurement against last N, detect regressions, compute deltas |
| 1.11 | GitHub Actions workflow | Example workflow YAML, --fail-on-regression exit codes |
| 1.12 | Dogfood | Run on the context-health repo itself |

**Phase 1 deliverable:** `pip install context-health && context-health check` works on any repo.

---

### Phase 2 — Synthetic Benchmarks
**Goal:** Measure how much context the repo *itself* consumes during representative tasks.
**Timeline estimate:** 2-3 weeks (after Phase 1)
**LLM calls required:** Yes — Anthropic Messages API

| Step | Task | Details |
|------|------|---------|
| 2.1 | Benchmark runner | Orchestrate a multi-turn conversation with the Anthropic API. Define tool schemas for file-read, grep, directory-list. Handle tool-use loops. |
| 2.2 | Token categorizer | Classify tokens in each message: instruction, orientation (tool results), generation (assistant output), overhead (tool-use scaffolding, thinking tokens) |
| 2.3 | Benchmark config | Support task definitions in .context-health.yml with prompt, entry_files, tier |
| 2.4 | Orientation estimator | Use entry_files + heuristic expansion (imports, related test files) to estimate orientation cost *without* LLM calls — a fast approximation for CI |
| 2.5 | Result aggregation | Per-benchmark and aggregate metrics. Statistical handling: run each benchmark 2-3 times, report median to smooth variance. |
| 2.6 | Integration with trend | Store benchmark results alongside static metrics, track orientation_pct over time |
| 2.7 | Cost controls | Configurable max_tokens per benchmark, timeout, dry-run mode that estimates cost before running |
| 2.8 | Multi-model support | Run same benchmarks against different models, compare efficiency |

**Phase 2 deliverable:** `context-health benchmark` runs representative tasks and reports how much context the repo consumes.

---

### Phase 3 — Live Session Tracking
**Goal:** Observe real developer sessions and feed metrics into the same framework.
**Timeline estimate:** 3-4 weeks (after Phase 2)
**Dependencies:** OTLP collector infrastructure

| Step | Task | Details |
|------|------|---------|
| 3.1 | OTLP receiver | Lightweight OTLP/gRPC receiver (or configure OpenTelemetry Collector) to accept Claude Code telemetry |
| 3.2 | Claude Code event parser | Parse `user_prompt`, `api_request`, `tool_result` events. Group by `prompt.id`. Categorize tokens using the same taxonomy as synthetic benchmarks. |
| 3.3 | Aider log parser | Parse .aider.log for token counts, repo map size, model info per conversation |
| 3.4 | Session aggregator | Aggregate per-session: total tokens, orientation ratio, generation ratio, cache hit rate, duration, number of tool calls |
| 3.5 | Daily/weekly rollups | Aggregate across sessions: median orientation_pct, p95 token usage, trend over time |
| 3.6 | Anomaly detection | Flag sessions with unusually high orientation cost — these may indicate a confusing area of the codebase or missing documentation |
| 3.7 | Developer dashboard | Local web UI (simple HTML + Chart.js, or Grafana if the team already uses it) showing session history, trends, per-developer stats |
| 3.8 | Privacy controls | Configurable redaction for file paths, commands. Option to aggregate-only (no raw session storage). |
| 3.9 | Team onboarding docs | Guide for enabling OTLP in Claude Code, configuring the collector, reading the dashboard |

**Phase 3 deliverable:** Real session data flows into the same metric framework, enabling longitudinal analysis of actual developer workflows.

---

### Phase 4 — Intelligence & Integrations (Future)
**Goal:** Move from measurement to automated optimization recommendations.

| Step | Task | Details |
|------|------|---------|
| 4.1 | Instruction optimizer | Analyze which rules are frequently relevant vs. rarely triggered. Suggest consolidation or splitting into on-demand subdirectory rules. |
| 4.2 | PR impact preview | GitHub Action that comments on PRs: "This PR adds 1,200 instruction tokens (+8.4%). Context budget impact: capacity drops from 74% to 68%." |
| 4.3 | Badge & README integration | Auto-updating shield.io-style badge: `Context Health: 74% capacity` |
| 4.4 | Grafana / Langfuse export | Push metrics to external dashboards for teams that already use them |
| 4.5 | Multi-repo dashboard | Aggregate across repositories for organizations managing many AI-assisted repos |
| 4.6 | Model upgrade advisor | "Upgrading from Sonnet (200k) to Opus (200k) saves 0%. Switching to Gemini 2.5 (1M) would increase effective capacity from 68% to 94%." |
| 4.7 | Agentic loop budget advisor | Given a task complexity estimate, predict whether the context window is sufficient *before* starting the session |

---

## 9. GitHub Actions Integration

### Example workflow for CI

```yaml
# .github/workflows/context-health.yml
name: Context Health Check

on:
  push:
    branches: [main]
    paths:
      # Only run when instruction files or significant code changes
      - 'CLAUDE.md'
      - '.claude/**'
      - '.cursorrules'
      - '.github/copilot-instructions.md'
      - 'src/**'
      - '.context-health.yml'
  pull_request:
    branches: [main]

jobs:
  static-check:
    name: Context Budget Analysis
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: '3.11'

      - name: Install context-health
        run: pip install context-health

      - name: Run static analysis
        run: context-health check --output json > report.json

      - name: Check for regressions
        run: context-health trend --fail-on-regression

      - name: Upload report
        uses: actions/upload-artifact@v4
        with:
          name: context-health-report
          path: report.json

      - name: Comment on PR
        if: github.event_name == 'pull_request'
        run: context-health report --output markdown | gh pr comment ${{ github.event.number }} --body-file -
        env:
          GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}

  # Run benchmarks less frequently (weekly or on-demand)
  benchmark:
    name: Synthetic Benchmarks
    runs-on: ubuntu-latest
    if: github.event_name == 'push' && github.ref == 'refs/heads/main'
    # Only run on schedule or manual trigger to control costs
    steps:
      - uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: '3.11'

      - name: Install context-health
        run: pip install context-health

      - name: Run benchmarks
        run: context-health benchmark --output json > benchmark-report.json
        env:
          ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}

      - name: Store results
        run: |
          context-health trend --fail-on-regression
          git add .context-health/history/
          git diff --cached --quiet || git commit -m "chore: update context health metrics"
```

---

## 10. Technology Choices

| Component | Choice | Rationale |
|-----------|--------|-----------|
| Language | Python 3.11+ | Ecosystem (tiktoken, anthropic SDK), familiarity, pip-installable |
| CLI framework | Typer | Clean interface, auto-generates help, type hints |
| Terminal output | Rich | Tables, progress bars, color coding |
| Tokenization (offline) | tiktoken | Fast, battle-tested, good enough for trend tracking |
| Tokenization (accurate) | anthropic SDK `count_tokens()` | Free API, exact for Claude models |
| LLM interaction | anthropic SDK (Messages API) | Direct control, exact usage data, tool-use support |
| Config format | YAML | Human-readable, standard for dev tools |
| Config validation | Pydantic | Schema validation, good defaults, type safety |
| Storage (Phase 1) | JSON files | Zero dependencies, git-friendly, inspectable |
| Storage (Phase 3+) | SQLite | Richer queries for session data without external infrastructure |
| OTLP ingestion | opentelemetry-sdk | Standard protocol, matches Claude Code's export format |
| Testing | pytest | Standard Python testing |

---

## 11. Open Questions & Decisions

These should be resolved during implementation:

1. **Package name.** `context-health`? `ctx-health`? `repo-context-monitor`? Check PyPI availability.

2. **Token counting accuracy vs. speed.** The offline tiktoken path is ~5-10% inaccurate for Claude models. Is this acceptable for the static analyzer, or should it always call the API? Recommendation: offline by default, `--accurate` flag for API-based counting.

3. **Benchmark determinism.** Even with temperature=0, LLM outputs aren't perfectly deterministic. How many runs per benchmark to get stable metrics? Recommendation: median of 3 runs.

4. **Storing benchmark history in git.** JSON files in `.context-health/history/` will grow over time. Should there be a rotation policy? Recommendation: keep last 500 measurements, provide a `context-health prune` command.

5. **Multi-model priority.** Which models to support first? Recommendation: Claude Sonnet and Claude Opus first (best telemetry support), then GPT-4o, then Gemini.

6. **Scope of "orientation tokens."** Should thinking/reasoning tokens (extended thinking in Claude) count as orientation or generation? Recommendation: separate category — they're valuable but consume budget.

7. **Live tracking privacy model.** For team deployments, what's stored and who can see it? Recommendation: aggregate-only by default, raw session data opt-in per developer.

---

## 12. Success Criteria

The system is successful when:

- A developer can run `context-health check` on any repo and get a meaningful budget breakdown in under 5 seconds.
- A CI pipeline can fail a PR that adds instruction bloat beyond the team's threshold.
- A team can look at a chart and say "our context efficiency dropped 15% over the last month because instruction files grew from 8k to 22k tokens" — and know exactly which files to optimize.
- The tool itself practices what it preaches: its own repo stays in the green zone, measured by dogfooding.

---

## Appendix A: Related Work & References

- [Anthropic Token Counting API](https://platform.claude.com/docs/en/build-with-claude/token-counting) — free, exact token counts for Claude
- [Claude Code Monitoring & OTLP](https://code.claude.com/docs/en/monitoring-usage) — native telemetry export
- [claude-code-otel](https://github.com/ColeMurray/claude-code-otel) — community OTLP wrapper for Claude Code
- [Tokscale](https://github.com/junhoyeo/tokscale) — multi-agent token tracking CLI
- [Langfuse Token Tracking](https://langfuse.com/docs/observability/features/token-and-cost-tracking) — open-source LLM observability
- [Context Rot (Chroma Research)](https://research.trychroma.com/context-rot) — performance degrades as context grows
- [Maximum Effective Context Window](https://arxiv.org/abs/2509.21361) — models fail well before their stated limit
- [LoCoBench-Agent](https://arxiv.org/pdf/2511.13998) — benchmarking agent context efficiency
- [JetBrains Context Management Research](https://blog.jetbrains.com/research/2025/12/efficient-context-management/) — observation masking > summarization
- [Aider Token Limits](https://aider.chat/docs/troubleshooting/token-limits.html) — Aider's approach to token tracking
- [Claude Memory & Rules](https://code.claude.com/docs/en/memory) — how Claude Code loads instruction files
- [Builder.io CLAUDE.md Guide](https://www.builder.io/blog/claude-md-guide) — best practices for instruction files
