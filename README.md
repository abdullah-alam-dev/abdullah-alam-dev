<div align="center">

<img src="docs/readme/hero-profile.svg" width="100%" alt="Abdullah Alam — AI Evaluation Engineer. Building AI that can be verified: grounded answers, checked numbers, human-approved actions."/>

### I build the tests that decide whether frontier AI can *really* reason — and AI products built to pass them.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/abdullah-alam-dev)
[![Email](https://img.shields.io/badge/Email-abdullahalamcs@gmail.com-0d1620?style=for-the-badge&logo=gmail&logoColor=8cebc5&labelColor=0d1620)](mailto:abdullahalamcs@gmail.com)
[![Live flagships](https://img.shields.io/badge/%E2%96%B6_5_Live_Flagships-0d1620?style=for-the-badge&labelColor=0d1620&color=1d6b5a)](#-the-flagship-constellation)
[![Faisalabad](https://img.shields.io/badge/%F0%9F%93%8D_Faisalabad%2C_Pakistan-0d1620?style=for-the-badge&labelColor=0d1620&color=123a8f)](#-about)

<img src="docs/readme/proof-strip.svg" width="100%" alt="5 live flagships · 408 flagship tests · 235 golden eval cases · 1.000 faithfulness · 3 languages · 22 MCP tools"/>

**[Flagships](#-the-flagship-constellation) · [AI Products](#-ai-products) · [More Builds](#-more-builds) · [Philosophy](#-how-i-build) · [Experience](#-experience) · [Toolbox](#-toolbox) · [Education](#-education) · [Connect](#-connect)**

</div>

<img src="docs/readme/divider.svg" width="100%" alt="Grounded · Governed · Verifiable"/>

## 👋 About

I'm **Abdullah Alam**, an **AI Evaluation Engineer at Deaimer** and an **Applied AI Engineer** building **grounded, governed, verifiable LLM systems** — from Faisalabad, Pakistan.

My job is to find out whether frontier AI agents can *really* reason and code, by building benchmark tasks they can't pattern-match their way through and verifiers that can't be fooled. That work shapes everything I ship: my own AI products treat the model as the **least-trusted component** — every figure checked against its source, every write gated by a human, every claim backed by a test.

> **The proof is playable.** Five flagship systems are live in your browser right now — no server, no sign-up, no API key. Click one.

<img src="docs/readme/divider.svg" width="100%" alt="divider"/>

## ✦ The Flagship Constellation

<div align="center">
<img src="docs/readme/flagship-constellation.svg" width="100%" alt="The five live flagships: First Contact, Black Box, GroundTruth, Livewire, War Room"/>
</div>

| | Flagship | The magic | The proof | Play |
|:--:|---|---|---|---|
| 👽 | **[FIRST CONTACT](https://github.com/abdullah-alam-dev/first-contact)** | An alien speaks a language invented fresh for *you* — 120 words, grammar that changes by seed. No translator. Learn it by pointing, or never understand its final question. | 6 word orders · **5,000/5,000** sentence round-trip · 88 tests · 5 missions · 4 endings | [▶ Live](https://abdullah-alam-dev.github.io/first-contact/) |
| 🛩️ | **[BLACK BOX](https://github.com/abdullah-alam-dev/blackbox)** | The flight recorder for AI apps — replay any bad answer step by step and watch the fabricated citation turn red. | 60 golden evals · **93.9%** accuracy · **100%** faithfulness · CI gate proven both ways · 80 tests | [▶ Live](https://abdullah-alam-dev.github.io/blackbox/) |
| 🔎 | **[GROUNDTRUTH](https://github.com/abdullah-alam-dev/groundtruth)** | RAG that proves every sentence — hybrid retrieval, transparent reranker, citations enforced, contradictions surfaced, refusal when the docs can't prove it. | 175 golden questions · faithfulness **1.000** · citation coverage **1.000** · recall@5 0.980 · 90 tests | [▶ Live](https://abdullah-alam-dev.github.io/groundtruth/) |
| ⚡ | **[LIVEWIRE](https://github.com/abdullah-alam-dev/livewire)** | Talk to an AI and watch every millisecond — live latency waterfall, barge-in interruption, a degradation ladder that never dead-ends. | First token p50 **1.66 ms** on my laptop · 800 ms budget line · 70 tests · 37 E2E checks | [▶ Live](https://abdullah-alam-dev.github.io/livewire/) |
| 🚨 | **[WAR ROOM](https://github.com/abdullah-alam-dev/war-room)** | You're in charge. Everything is on fire. Three AI advisors argue, consequences compound, a newspaper judges you every morning. Survive 14 days. | 5 crisis presets + custom scenarios · deterministic seeded play · 80 tests | [▶ Live](https://abdullah-alam-dev.github.io/war-room/) |

<sub>Flagship test total: 88 + 80 + 90 + 70 + 80 = **408**. Golden eval cases: 175 (GroundTruth) + 60 (Black Box) = **235**. Arithmetic shown, nothing inflated.</sub>

<img src="docs/readme/divider.svg" width="100%" alt="divider"/>

## 🤖 AI Products

| | Product | What it does | Proof | Live |
|:--:|---|---|---|---|
| 🕵️ | **[CausaAI](https://github.com/abdullah-alam-dev/causa-ai)** | Evidence-driven incident investigator that cross-examines its own conclusions — native tool calling, adversarial skeptic, counterfactual simulation. | **6/6** root causes · 0/6 false accusations · 100% valid citations · 58 tests | [▶ Demo](https://abdullah-code-causa-ai.hf.space) |
| 🛡️ | **[MCP Business Assistant](https://github.com/abdullah-alam-dev/mcp-business-assistant)** | An AI that can never change your data on its own — genuine Model Context Protocol, human-approved writes, cryptographically sealed audit chain. | **22** typed MCP tools · Ed25519 identities · 403 separation of duties · 358 backend tests / 91% | [▶ Demo](https://abdullah-code-mcp-business-assistant.hf.space) |
| 💬 | **[Aria](https://github.com/abdullah-alam-dev/aria-ai-accounting-assistant)** | Trilingual accounting assistant — ask in English, Roman Urdu or اردو, get answers grounded in live books. | 13 read-only tools · 129 tests · **43/43** retrieval cases | [▶ Demo](https://abdullah-code-causa-ai.hf.space/aria) |
| 📚 | **[FlowBooks](https://github.com/abdullah-alam-dev/FlowBooks-Online)** | Your books can talk — double-entry accounting/ERP with Aria streaming answers in three languages. | Double-entry core · token streaming · 72 tests | [▶ Demo](https://abdullah-code-causa-ai.hf.space/flowbooks) |
| 📍 | **[GeoTaskPro](https://github.com/abdullah-alam-dev/GeoTaskPro)** | Android reminders that know *where* you are, not just *when* — geofence hysteresis so it buzzes once, at the right place. | Kotlin · Room · Google Maps · ≤2,500 m notify / >3,000 m re-arm | [📲 APK](https://github.com/abdullah-alam-dev/GeoTaskPro/releases/latest) |

<sub>💤 The Hugging Face demos run on free hosting and may take ~30–60 s to wake on first visit.</sub>

<img src="docs/readme/divider.svg" width="100%" alt="divider"/>

## 🧠 How I Build

```mermaid
flowchart LR
    Q[❓ Question] --> M[🤖 LLM<br/>least-trusted component]
    M --> T[🛠️ Typed read-only tools]
    T --> V[✅ Verifier<br/>claims vs source]
    V -->|supported| A[💬 Grounded answer<br/>with citations]
    V -->|unsupported| R[🛑 Refuse / flag]
    M --> P[📝 Write proposal]
    P --> H[👥 Human approval<br/>separation of duties]
    H --> E[🔏 Execute once<br/>sealed audit chain]
```

- **Grounded** — every claim cites its source; unsupported claims are dropped, flagged, or refused. Never hallucinated quietly.
- **Governed** — the model proposes, humans approve, execution is sealed and auditable. Separation of duties enforced in code, not policy docs.
- **Verifiable** — golden eval sets, deterministic checkers (never "an LLM judges the LLM"), CI regression gates, and numbers that reproduce exactly.

<img src="docs/readme/divider.svg" width="100%" alt="divider"/>

## 💼 Experience

### AI Evaluation Engineer — **Deaimer** · Faisalabad, Pakistan
`Sep 2026 – Present`

- 🎯 Build high-stakes benchmark tasks measuring real reasoning and coding ability of frontier AI agents.
- 🐛 Engineer realistic codebases seeded with subtle, interacting bugs — output that *looks* correct, so agents must reason instead of pattern-match.
- ✅ Write exact, property-based verifiers (Python/pytest) with independent reference implementations, mutation testing and adversarial fuzzing.
- 🔬 Study agent traces and pass rates to find where models fail, then rework tasks toward genuine expert-level reasoning.
- 🔒 Sandboxed, deterministic, tamper-proof evaluation environments with pinned dependencies and reproducible builds.

<img src="docs/readme/divider.svg" width="100%" alt="divider"/>

## 🧰 More Builds

| Build | What it is | Live |
|---|---|---|
| ⚡ **[TechGear / Novagear](https://github.com/abdullah-alam-dev/techgear)** | Precision-gear storefront — 8 devices, Zustand cart, Framer Motion (Next.js 16 + React 19) | [▶ Live](https://techgear-one.vercel.app) |
| 🌅 **[Morrow Workspace](https://github.com/abdullah-alam-dev/morrow-workspace)** | Calm local-first team workspace — kanban/list/calendar, command palette, undo/redo | [▶ Live](https://morrow-workspace.vercel.app) |
| 🛍️ **[Nova Market](https://github.com/abdullah-alam-dev/product-catalog-app)** | Tiny storefront with big manners — CRUD, search, cart, undo (Next.js 14 + TypeScript) | [▶ Live](https://abdullah-alam-dev.github.io/product-catalog-app/) |
| 🏧 **[ATM Machine UI](https://github.com/abdullah-alam-dev/atm-machine-ui)** | Insert the card, feel the machine — keypad, cash, receipt, PIN lockout (vanilla TypeScript) | [▶ Live](https://abdullah-alam-dev.github.io/atm-machine-ui/) |
| 💻 **[ATM CLI](https://github.com/abdullah-alam-dev/atm-cli-typescript)** | A whole bank branch in your terminal — zero runtime deps, **70 tests** | — |
| ✅ **[To-Do, Taken Seriously](https://github.com/abdullah-alam-dev/todo-app-typescript)** | Quick-add parsing, drag-and-drop, undo ×20, import/export (vanilla TypeScript, 0 deps) | [▶ Live](https://abdullah-alam-dev.github.io/todo-app-typescript/) |
| 🏥 **[ClinicFlow](https://github.com/abdullah-alam-dev/clinicflow-landing-page)** | Multi-page clinic SaaS landing experience (HTML/CSS/vanilla JS) | [▶ Live](https://abdullah-alam-dev.github.io/clinicflow-landing-page/) |
| 🎵 **[Spotify Clone](https://github.com/abdullah-alam-dev/Spotify-clone)** | Press play — the library builds itself from folders (10 albums · 28 songs, vanilla JS) | — |
| 🌦️ **[WeatherApp](https://github.com/abdullah-alam-dev/WeatherApp)** | Real-time weather for any city (OpenWeatherMap API) | — |
| 📝 **[To-do App](https://github.com/abdullah-alam-dev/To-do-app)** | Classic task manager with localStorage persistence | — |
| 🔊 **[Text-to-Speech Converter](https://github.com/abdullah-alam-dev/Text-to-speech-converter)** | Type it, hear it — multi-voice speech in the browser | — |

<img src="docs/readme/divider.svg" width="100%" alt="divider"/>

## 🛠️ Toolbox

<div align="center">
<img src="https://skillicons.dev/icons?i=python,fastapi,ts,js,react,nodejs,express,postgres,sqlite,kotlin,androidstudio,tailwind,vite,docker,githubactions,git,linux&perline=17&theme=dark" alt="Python, FastAPI, TypeScript, JavaScript, React, Node.js, Express, PostgreSQL, SQLite, Kotlin, Tailwind, Vite, Docker, GitHub Actions, Git, Linux"/>
</div>

| Area | Stack |
|---|---|
| 🧠 **AI & LLM engineering** | Gemini (native tool calling, streaming) · Model Context Protocol · RAG (BM25 / TF-IDF, rerankers, citation enforcement) · agent evaluation & trace analysis · prompt-injection defence |
| 🧪 **Testing & verification** | pytest · property-based testing · mutation testing · adversarial fuzzing · golden evals · CI regression gates · Vitest · Playwright |
| ⚙️ **Backend** | Python · FastAPI · WebSockets · Node.js · Express · PostgreSQL · SQLite · REST & SSE |
| 🎨 **Frontend** | React · Next.js · TypeScript · Tailwind CSS · Vite · vanilla JS that ships |
| 📱 **Mobile** | Kotlin · Android · Coroutines · MVVM · Room · Google Maps SDK · Fused Location |
| 🐳 **Infrastructure** | Docker (sandboxed, reproducible) · GitHub Actions CI · GitHub Pages + Pyodide · Hugging Face Spaces · Vercel |

<img src="docs/readme/divider.svg" width="100%" alt="divider"/>

## 🎓 Education

| | Qualification | Details |
|---|---|---|
| 🎓 | **BS Software Engineering** — Government College University Faisalabad (GCUF) | Graduated **June 2026** · CGPA **3.42 / 4.00** |
| 📜 | **Web & Mobile App Development** (Certification) — Saylani Mass IT Training (SMIT) | Completed **2026** |

<img src="docs/readme/divider.svg" width="100%" alt="divider"/>

## 🔭 Currently

- 🧪 Evaluating frontier AI agents at **Deaimer** — benchmark tasks, exact verifiers, failure analysis.
- 🚀 Shipping flagship Applied AI systems that are **live, tested, and playable** — the constellation above.
- 🎯 Open to elite AI evaluation / LLM engineering teams, worldwide.

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/abdullah-alam-dev/abdullah-alam-dev/output/github-contribution-grid-snake-dark.svg"/>
  <img src="https://raw.githubusercontent.com/abdullah-alam-dev/abdullah-alam-dev/output/github-contribution-grid-snake.svg" width="100%" alt="Contribution graph animation"/>
</picture>

<img src="docs/readme/footer.svg" width="100%" alt="Let's build AI that can be verified"/>

## 🤝 Connect

[![LinkedIn](https://img.shields.io/badge/LinkedIn-abdullah--alam--dev-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/abdullah-alam-dev)
[![Email](https://img.shields.io/badge/Email-abdullahalamcs@gmail.com-0d1620?style=for-the-badge&logo=gmail&logoColor=8cebc5&labelColor=0d1620)](mailto:abdullahalamcs@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-abdullah--alam--dev-0d1620?style=for-the-badge&logo=github&logoColor=white&labelColor=0d1620)](https://github.com/abdullah-alam-dev)

**Hiring for AI evaluation, LLM engineering or Applied AI roles?** The flagships above are live — click one, then let's talk.

</div>
