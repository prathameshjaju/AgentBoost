# AgentBoost

AgentBoost is a hackathon MVP that asks a company to describe a real AI-assisted workflow, maps its steps, and proposes the cheapest safe execution strategy for each one. It can then progressively replace repeatable LLM work with validated deterministic functions.

The included invoice demonstration compares three architectures on identical seeded inputs:

1. **LLM-heavy baseline** — intentionally sends every workflow operation to an LLM.
2. **Routing + cache** — uses lightweight/advanced model routing, deterministic code, and exact-match caching.
3. **AgentBoost** — adds constrained AI-to-code compilation, isolated validation, registration, and fallback.

Simulation mode is the default when no API key is present. Its estimates are prominently labelled and are never presented as live API measurements.

## Quick start

```bash
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
cp .env.example .env
.venv/bin/uvicorn app.main:app --reload --env-file .env
```

Open [http://127.0.0.1:8000](http://127.0.0.1:8000). The landing page guides you through describing a workflow, answering three operational questions, and generating an optimisation plan. No prepared input is required.

To use live OpenAI calls, export `OPENAI_API_KEY`, set `AGENTFUEL_SIMULATION=false`, and keep the configured spending limits conservative. API credentials remain server-side and are never logged, sent to generated code, or exposed to the dashboard.

## Architecture

```text
Invoice batch
    │
    ▼
Workflow engine ──► heuristic classifier ──► model router
    │                                          │
    ├── exact cache                            ├── lightweight model
    ├── deterministic library                  └── reasoning model
    └── constrained compiler
            │
            ▼
      isolated subprocess ──► held-out validation ──► function registry
            │
            ▼
      SQLite traces ──► FastAPI / SSE ──► observability dashboard
```

The constrained compiler was chosen because Docker is unavailable in the hackathon environment. It accepts only allowlisted operation specifications, renders inspectable Python, rejects imports and dangerous names through AST validation, removes inherited environment variables and builtins, runs in an isolated temporary directory, and enforces a timeout. Unsupported inputs fall back to the original strategy.

## Measurement rules

- Synthetic invoices are reproducible from `(size, seed)` and carry independent expected results.
- All architectures receive the same held-out cases and evaluation logic.
- `Decimal` arithmetic uses explicit `ROUND_HALF_UP` currency rounding.
- Live Responses API usage reads input, output, and cached-token counts from the SDK response.
- Model IDs and per-million-token prices are configuration, not availability claims.
- One-time compilation overhead and recurring execution cost are stored separately.
- Simulation-mode token/cost values are estimates and the UI/API labels them as simulated.

## API

- `GET /api/status` — runtime, models, budget, and measurement provenance.
- `POST /api/workflow/preview` — detect workflow steps and return three follow-up questions.
- `POST /api/workflow/analyse` — produce a step-level optimisation plan and clearly labelled projections.
- `GET /api/invoices?size=5&seed=42` — reproducible dataset and ground truth.
- `POST /api/benchmark` — synchronous three-way benchmark.
- `GET /api/benchmark/stream` — SSE progress and completion events.
- `GET /api/registry` — validated compiled functions, source, and tests.
- `GET /api/executions` — recent trace-level execution records.

## Tests

```bash
.venv/bin/python -m pytest -q
```

The suite covers dataset reproducibility, Decimal rounding, classification, routing, cache compatibility, budget refusal, sandbox rejection and timeout, held-out compilation validation, fallback, benchmark comparability, measurement labelling, API validation, and SSE completion.

## Demo script

1. Ask a judge for any company workflow that currently uses AI. Type their answer live and click **Map my workflow**.
2. Confirm the detected steps, answer the three short operational questions, and click **Build optimisation plan**. Explain that the displayed ranges are projections based on their answers—not measured savings.
3. Open **Validated case study** and click its single run button. This runs the same invoice cases through three architectures, checks every answer against independent ground truth, and shows measured calls, tokens, cost, accuracy, latency, routing, compiled code, validation tests, and fallbacks.

The advisor proves that AgentBoost can reason about a judge's own workflow live. The invoice case study separately proves that the optimisation machinery is measurable and correctness-preserving. Keeping those claims separate is intentional.

## Limitations

- The default compiler is a deliberately narrow operation DSL, not arbitrary-code execution.
- Duplicate truth is batch-aware; the current live model prompt receives one invoice at a time, while deterministic verification uses batch fixtures.
- SQLite and the in-process cache are intended for a single demo process.
- A paid live benchmark is never run automatically.
- The InfoQ URL supplied in the original brief resolved to unrelated content on 28 November 2026, so no findings or statistics are attributed to it.
