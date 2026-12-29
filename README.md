![Grocery Flywheel — local-first household replenishment engine and MCP server](https://kyanitelabs.tech/static/brand/portfolio/grocery-flywheel.webp)

# Grocery Flywheel

[![Python](https://img.shields.io/badge/Python-Zero_Runtime_Deps-00B8A9?style=flat-square)](pyproject.toml)
[![MCP Server](https://img.shields.io/badge/MCP-5_Local_Tools-087DCC?style=flat-square)](#mcp-server)
[![License: MIT](https://img.shields.io/badge/License-MIT-7EDBA5?style=flat-square)](LICENSE)

<p align="center">
  <a href="#why-you-might-like-it">Why</a> &middot;
  <a href="#30-second-first-look">30s First Look</a> &middot;
  <a href="#repo-map">Repo Map</a> &middot;
  <a href="#common-questions--community">FAQ &amp; Community</a>
</p>

<p align="center"><img src="branding/grocery-flywheel-512.png" alt="Grocery Flywheel icon: raw green aventurine with a brass coin in a slot" width="160"></p>

**Free, open-source, local-first groceries without decision fatigue.**

Grocery Flywheel is a personal tool that ends the "what do we need?" loop. It tracks what you bought, notices what you've used, flags what's going stale, learns your corrections, and drafts the next cart — **you** approve everything. It never places orders, never touches a retailer account, and never sends your data anywhere. Python, zero runtime dependencies, works offline.

## Why you might like it

- **Runway, not lists.** Most grocery apps optimize the shopping list. This one optimizes the replenishment loop: observe depletion, estimate how many days you have left, and tell you before you run out — not after.
- **Your corrections stick.** Mark something "never again" or "wrong format" once; the flywheel remembers and stops suggesting it.
- **Allergy-safe by construction.** Dietary restrictions are evaluated against product evidence you control — and when evidence is missing, items are flagged for review instead of silently passing. Safety never fails open.
- **Private by design.** Everything is a JSON file on your machine. Privacy classes and consent flags are part of the data contract itself, not a policy page.
- **Works with your AI assistant.** A built-in MCP server (5 tools) lets Claude, Cursor, or any MCP client analyze your state, check dietary safety, and draft your next cart — locally.

## 30-second first look

```bash
pipx install git+https://github.com/simongonzalezdc/grocery-flywheel   # or: uv tool install git+https://github.com/simongonzalezdc/grocery-flywheel
grocery-flywheel examples/sample_state.json --output dist/sample-dashboard.html
```

Open `dist/sample-dashboard.html` in a browser: a warm household ledger with a dietary-attention summary, one cart-review task, depletion metrics and expandable supporting evidence. Draft downloads are JSON; approvals are not recorded by the page.

<details><summary>No pipx? Plain venv works too</summary>

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install git+https://github.com/simongonzalezdc/grocery-flywheel
```

</details>

## What it actually does today

Honest status, as of this release:

- **Working:** hand-authored or imported state → analysis → dark dashboard (runway, depletion, roles, freshness badges, easy-food rotation, trip overhead with amortized time cost, dietary evaluation, objective-aware substitutions, sourcing research, internal cart plan that always requires your approval).
- **Working:** import from normalized JSON or CSV retailer-history exports (`grocery-flywheel import normalized|csv`), with a versioned, fail-closed data contract on write.
- **Working:** MCP server (`grocery-flywheel-mcp`) — analyze, render dashboard, summarize sourcing, evaluate dietary, plan next cart.
- **Working:** trip logging (`grocery-flywheel-capture-visit`), corrections (`grocery-flywheel corrections add`), objectives (`--objective lowest_cost|fewer_trips|allergy_safe|…`).
- **Not automatic:** connecting to retailer accounts or scraping receipts. Import the export files your retailer gives you; adapters for deeper integration are designed (see `docs/adapters.md`) but nothing logs into anything, by design.

## The loop

1. Import or record what was bought.
2. Capture tiny depletion pulses after eating.
3. Record corrections; they become durable preferences.
4. Ask for the next cart by your objective (cost, trips, allergy-safe…).
5. Review the drafted plan — the approval boundary is structural: `checkout_available` is always `false`.

## Install for AI assistants (MCP)

```json
{
  "mcpServers": {
    "grocery-flywheel": {
      "command": "grocery-flywheel-mcp"
    }
  }
}
```

Tools: `analyze_replenishment_state`, `render_replenishment_dashboard`, `summarize_sourcing_research`, `evaluate_dietary`, `plan_next_cart`. JSON-RPC 2.0 over stdio, stateless. A packaged skill lives in [`skills/grocery-flywheel/SKILL.md`](skills/grocery-flywheel/SKILL.md).

## Native Hermes plugin (local candidate)

A bounded native adaptation lives in [`integrations/hermes/README.md`](integrations/hermes/README.md):
five `grocery_*` tools, `/grocery`, and the namespaced `grocery-flywheel:grocery` skill.
Build the self-contained bundle with `python3 scripts/build_hermes_plugin.py --output <new-dir>`;
do **not** install the source integration directory alone. It reuses the unchanged engine,
limits reads/writes to profile-owned grocery data, and never checks out or talks to a retailer.
Hermes model calls and transcripts are a separate privacy boundary. Use sanitized data first.
This is not a catalog listing, release, production installation or Security approval.

## Repo map

- `src/grocery_flywheel/` — the engine. `model/` holds the state contract (lenient read-side types + fail-closed write-side contract); `rendering/` holds every HTML string behind a panel registry; importers, dietary, corrections, sourcing, optimization, and the MCP server are plain modules.
- `examples/sample_state.json` — sanitized example state. `examples/imports/` — example retailer-history payloads for the importers.
- `tests/golden/` — the two dashboard goldens (legacy + canonical) that gate every PR.
- `docs/PRD.md` — product requirements. `docs/DATA_MODEL.md` — the state contract, all vintages. `docs/adapters.md` — retailer adapters + onboarding + sourcing research. `docs/patterns.md` — reusable flywheel patterns + expansion markets. `docs/design.md` — design direction (visual companion: [design-preview.html](docs/design-preview.html)). `docs/DECISION_REGISTER.md` — every decision, ever. `docs/DIETARY_RESTRICTIONS_MODULE.md` — the safety model. `docs/WORKFLOW_SPEC.md` — the operating loop. `docs/OPERATOR_RUNBOOK.md` — run/verify/release. `docs/PRIVACY_SECURITY_BASELINE.md` — trust posture. `docs/adr/` — architecture decisions.
- [`CONTEXT.md`](CONTEXT.md) — the domain glossary (start here if terms like *runway* or *pulse* are new).
- [`llms.txt`](llms.txt) — machine-readable index for AI agents.
- [`SECURITY.md`](SECURITY.md) — how to report vulnerabilities.

## Contribute

```bash
git clone https://github.com/simongonzalezdc/grocery-flywheel
python3 -m venv .venv && source .venv/bin/activate
pip install -e '.[dev]'
pytest
```

CI runs the full suite, lint, a docs link check, and secret scanning on every PR — a green build means green. MIT licensed. Development happens on Forgejo; GitHub is the public mirror.

## License

[MIT](LICENSE). No accounts, no cloud, no telemetry — just groceries.

<!-- s-plus-geo:start -->
## Common Questions & Community

| Capability | How Grocery Flywheel handles it |
| --- | --- |
| **Inventory & Depletion** | Estimates days of runway per item and flags items before you run out |
| **Dietary Safety** | Fail-closed evidence checks — missing ingredient evidence flags for human review instead of silently passing |
| **Next-Cart Drafts** | Generates reviewable JSON cart drafts; structurally never connects to retailers or places orders |
| **AI Agent Surface** | Built-in stateless stdio MCP server (5 tools), packaged skill (`skills/grocery-flywheel/SKILL.md`), and `llms.txt` |

### Who is Grocery Flywheel for?

Built for households, caregivers, neurodivergent planners, and local-first developers who want predictable pantry replenishment without decision fatigue, retailer lock-in, or cloud tracking.

### How is it different from a standard grocery list app?

Unlike shopping-list apps that wait for you to remember what ran out, Grocery Flywheel models depletion runway, remembers your permanent corrections, enforces fail-closed dietary checks, and leaves final approval strictly with you.

### Where is the community and canonical source hosted?

Active in 2026 under the [MIT License](LICENSE). Canonical development runs on [Forgejo](https://git.kyanitelabs.tech/simon/grocery-flywheel) and mirrors to [GitHub](https://github.com/simongonzalezdc/grocery-flywheel). Built by [Simon Gonzalez De Cruz](https://github.com/simongonzalezdc) / [KyaniteLabs](https://kyanitelabs.tech/projects/grocery-flywheel) ([Sponsor open-source work](https://github.com/sponsors/simongonzalezdc)).
<!-- s-plus-geo:end -->
