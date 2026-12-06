<div align="center">

# Abdullah Alam

### Applied AI Engineer — LLM systems that are grounded, governed, and verifiable

I build production-grade AI systems where the model is the *least* trusted component:
evidence-checked answers, typed tool interfaces instead of raw SQL, and human approvals
that a compromised model cannot bypass.

Faisalabad, Pakistan · 7th-semester Software Engineering student · Open to Applied AI / AI Engineering roles and internships

</div>

---

## Flagship projects

### 🔎 [CausaAI](https://github.com/abdullah-alam-dev/causa-ai) — Evidence-Driven AI Incident Investigator

**Live demo:** https://abdullah-code-causa-ai.hf.space

An AI workbench for investigating software incidents that refuses to bluff: bounded
Gemini tool calling plans support *and* counterevidence searches, an independent second
pass synthesizes the diagnosis, and deterministic provenance checks trace every
conclusion to source records — with counterfactual simulation ("would this fix have
prevented it?") on top.

- **Bounded agent loop:** exactly two model calls per investigation — one planning,
  one adversarial synthesis; no unbounded retries
- **Provenance verification:** citations are checked deterministically; a valid citation
  is never treated as proof of causality
- **Evaluation discipline:** holdout scenarios and adversarial tests; failures are
  preserved in the repo alongside successes (`docs/evaluation.md`, `artifacts/`)
- **Stack:** Python · FastAPI · React 19 · Tailwind CSS 4 · Gemini native tool calling
- **Verified:** 58/58 tests passed locally (2026-12-06)

### 🛡️ [MCP Business Assistant](https://github.com/abdullah-alam-dev/mcp-business-assistant) — AI that can never change your data without verified human approval

**Live demo:** https://abdullah-code-mcp-business-assistant.hf.space — sign in with the documented demo accounts (`manager / Manager#2026!`, second approver `ops / Ops#2026!`)

A business assistant built on a genuine Model Context Protocol architecture, designed
so the model **cannot** mutate data even if fully compromised: it can only *propose*
changes, which execute solely after cryptographically verified human approval.

- **22 typed MCP tools** (count verified in `backend/app/mcp_server/server.py`) over a
  whitelisted query engine — the model never writes SQL
- **Human-in-the-loop that cannot be bypassed:** the API re-validates and signs each
  proposal; a human approves the exact SHA-256 change set; bulk/delete/workflow changes
  require a second, different approver (separation of duties)
- **Process isolation:** Ed25519 single-use identity assertions bound to the exact tool
  + arguments; MCP subprocesses hold only the public key and physically cannot write
  business tables (SQLite authorizer)
- **Evidence-grounded answers:** every figure is semantically verified against its
  cited source — metric, entity, period, unit, precision — and misattributions are flagged
- **Tamper-evident audit:** HMAC hash chain with Ed25519-signed external anchors
- **Stack:** Python · FastAPI · MCP Python SDK · React 19 · TypeScript · SQLite (WAL) · Docker
- **Verified:** **343/343 backend tests passed locally (2026-12-06).** Getting there
  meant fixing a real bug the suite exposed: a calendar-dependent grounding failure
  turned out to be *two* defects in the evidence verifier itself — margin metrics were
  misclassified into the profit family, and a "(prior …%)" parenthetical leaked its
  period cue onto the current figure. Both were root-caused and fixed in the verifier
  (not by pinning the test date), with 26 regression tests added — including report
  grounding parametrized across the calendar and a frozen-clock sweep (32/32). I publish
  the real number, not the flattering one.

### 📚 [FlowBooks Online](https://github.com/abdullah-alam-dev/FlowBooks-Online) — Double-entry accounting you can talk to

Full-stack accounting/ERP (React · Express · PostgreSQL) with **Aria**, a Gemini-powered
assistant that answers questions about the *live ledger* — doing the maths itself and
replying in English, Roman Urdu, or اردو. Ships with a one-click Render deployment
blueprint (`render.yaml`).

**Live demo:** https://abdullah-code-causa-ai.hf.space/flowbooks — register a free account and try it.

- **Verified:** 50/50 backend tests passed locally (2026-12-06) — double-entry
  invariants, invoice mathematics, and reporting (balance sheet, P&L, AR aging);
  see `backend/TESTING.md`. Writing that baseline surfaced two latent defects
  (a case-sensitive import that broke the backend on Linux, and a missing import
  that crashed the P&L report), both fixed.

---

## What I optimize for

| Principle | In practice |
|---|---|
| **Grounding over fluency** | Figures are verified against cited tool output before they reach the user |
| **Least privilege for models** | Typed tools, process isolation, signed identities — never prompt-level trust |
| **Humans approve consequences** | AI proposes; independent humans dispose, with tamper-evident audit trails |
| **Honest evaluation** | Holdouts, adversarial tests, published failures, reproducible verification reports |

## Toolbox

**AI/LLM:** Model Context Protocol (MCP) · Gemini API (native tool calling) · agent
orchestration · retrieval & evidence verification · prompt-injection resistance
**Backend:** Python · FastAPI · Node.js / Express · PostgreSQL · SQLite · REST · SSE
**Frontend:** React · TypeScript · Vite · Tailwind CSS
**Engineering:** pytest · Docker · GitHub Actions CI · Playwright · Vitest

## Connect

<a href="https://linkedin.com/in/abdullah-alam-dev"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>

---

<sub>Test counts on this page were verified by running the suites locally on 2026-12-06.
Demo links will be added only after each deployment is live and checked — no placeholder
projects, no inflated numbers.</sub>
