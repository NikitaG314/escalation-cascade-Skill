# Escalation Cascade (`escalation-cascade`)

An agent skill for designing, gating, and evaluating **LLM effort and model escalation cascades** (cheap/low-effort -> higher effort -> stronger model -> scaffolding) under strict verifier, latency, and budget controls.

## What It Enforces

- **Gate 1 — Objective verifier first:** Refuses escalation without an external failure signal; rejects standalone verbalized-confidence gating; requires measuring false-pass rate, recall, and harmful flips against an oracle on `dev`.
- **Gate 2 — Compute-fixable errors only:** Classifies missing data, tables, files, or permissions as `blocked` with zero escalations.
- **Gate 3 — Latency SLO fit:** Caps escalation depth or switches to static routing / speculative hedging when sequential retries exceed `p95` SLO.
- **Economics & prompt caching:** Enforces the break-even bound `p0 > (c0 + v) / c3` and accounts for provider effort/thinking cache invalidation (Anthropic `output_config.effort`, OpenAI Responses `reasoning.effort` + `configuration_update`, Gemini `thinking_config.thinking_level`).
- **Statistical rigor:** Paired bootstrap non-inferiority, exact McNemar, Holm-Bonferroni multiplicity control, frozen test splits, and shadow -> canary rollout guidance.

## Contents

- [SKILL.md](SKILL.md) — Core gates, 8-step procedure, and pitfalls
- [references/signals.md](references/signals.md) — Escalation signal catalog and measured precision/recall/AUROC
- [references/policies.md](references/policies.md) — Policy matrix (`P0`–`P4`, `P2b`), stop rules, and provider cache table
- [references/verifiers.md](references/verifiers.md) — Verifier patterns (SQL, JSON extraction, code) and sandbox rules
- [references/eval-design.md](references/eval-design.md) — Sample-size power formula, paired tests, and contamination control
- [scripts/estimate_cost.py](scripts/estimate_cost.py) — Standalone JSONL trace summarizer (cost, wasted spend, p95 latency, harmful flips)
- [scripts/pareto_plot.py](scripts/pareto_plot.py) — Standalone Cost vs. Accuracy Pareto frontier plotter
- [templates/](templates/) — Starter `levels.yaml`, `policy_skeleton.py`, and `trace_schema.json`
- [tests/scenarios.md](tests/scenarios.md) — 7 behavioral validation scenarios

## Install

```bash
# macOS / Linux
cp -r . ~/.agents/skills/escalation-cascade

# Windows PowerShell
Copy-Item -Path . -Destination "$HOME\.agents\skills\escalation-cascade" -Recurse -Force
```

## Quick Script Usage

```bash
python scripts/estimate_cost.py path/to/traces.jsonl
python scripts/pareto_plot.py path/to/traces.jsonl --out pareto.png
```

Requires Python 3.12+ (`matplotlib` for `pareto_plot.py`; stdlib only for `estimate_cost.py`).

## License

MIT
