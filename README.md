# Project - NeuroSync

- **Period (publicly disclosable scope)**: 2026.03.26 – 2026.07.31
- **Title**: Pre-clinical Mental Health Handoff and Hospital Routing System via Multi-Korean-LLM Orchestration
- **Team**: AI Researchers & Engineers, AI Product Engineer, Full-stack Developer, Clinicians & Psychiatrists

## Role and Contributions

- **Team Lead**: Dae Hyeon Kim (dhkim1016.kr@gmail.com)
- **Role**: Research proposal, AI server design, agent implementation (`apps/ai-server/`)

**Key Contributions**
- Implemented the F1–F5 agentic AI pipeline and rule-based orchestrator (`src/f1–f5.py`, `src/agents/`)
- Built 3-tier fallback routing across Korean LLMs (`src/routing/`)
- Evidence verification, risk classification, system prompts, regression tests, deployment (`prompts/`, `tests/`, `infra/deploy/`)

**Skills**: PyTorch, LLM, STT/TTS, OCR, RAG, FastAPI, PostgreSQL, Docker

**Collaboration**
- Web/app frontend and backend
- Clinical advisory and ground-truth evaluation
- Auxiliary APIs (Kakao Map, HIRA)
- Agent system security

## Workspace Separation

The **Platform team** and the **AI Research team** work in parallel in separate workspaces.
The boundary policy is defined in [`docs/prd/PRD_neuro-sync.md` §0 Ownership Matrix](./docs/prd/PRD_neuro-sync.md) and [`.github/CODEOWNERS`](./.github/CODEOWNERS), the single source of truth.

```
neuro-sync/
├── docs/
│   ├── prd/PRD_neuro-sync.md        Platform master PRD
│   ├── todo_plan/PLAN_neuro-sync.md Platform master plan
│   └── ai/                          🤖 AI Research workspace
│       ├── README.md                AI entry point + boundary contract
│       ├── PRD_ai.md                AI domain PRD
│       ├── PLAN_ai.md               AI team plan
│       ├── AI_API_가이드.md         Guide to 5 vendor APIs
│       ├── orchestration/ prompts/ safety_guard/ stt/ ocr/ eval/
├── apps/
│   ├── api/                         Platform — FastAPI backend (Auth/DB/WS/Workers)
│   ├── ai-server/                   🤖 AI — FastAPI AI service (5 interfaces)
│   ├── mobile/                      Platform — React Native (patient app)
│   └── web/                         Platform — Next.js (clinician dashboard)
├── packages/
│   └── shared-contracts/            ⚖️ Shared — Pydantic + TypeScript interface schemas
├── infra/                           Platform — deployment, CI, secrets
├── tools/                           Shared dev scripts
├── references/                      Source materials (read-only)
└── .github/CODEOWNERS               Automatic reviewer assignment
```

## Entry Points by Team

### Platform Team
1. [`docs/prd/PRD_neuro-sync.md`](./docs/prd/PRD_neuro-sync.md) — master PRD
2. [`docs/todo_plan/PLAN_neuro-sync.md`](./docs/todo_plan/PLAN_neuro-sync.md) — master plan
3. `apps/api/`, `apps/mobile/`, `apps/web/`, `infra/`

### AI Research Team
1. [`docs/ai/README.md`](./docs/ai/README.md) — AI workspace entry point
2. [`docs/ai/PRD_ai.md`](./docs/ai/PRD_ai.md) — AI domain PRD
3. [`docs/ai/PLAN_ai.md`](./docs/ai/PLAN_ai.md) — AI team plan
4. `apps/ai-server/`

## Communication Architecture

```
Mobile / Web ──HTTPS──> apps/api ──HTTP(internal)──> apps/ai-server ──> External LLM/STT/OCR
                              │
                              ├──> PostgreSQL (owned by Platform only)
                              └──> S3 SSE-KMS (audio, documents)
```

- Mobile and web call **only the Platform API** (no direct access to the AI server)
- The AI server has **no direct DB access**; it returns results only as HTTP responses
- `packages/shared-contracts/` is the single source for the 5 AI interface schemas

## Interface Change Procedure

When changing `packages/shared-contracts/`:
1. CODEOWNERS automatically assigns reviewers from both teams
2. Update [`docs/prd/PRD_neuro-sync.md` §0.3](./docs/prd/PRD_neuro-sync.md) and [`docs/ai/PRD_ai.md` §1](./docs/ai/PRD_ai.md) together
3. Merge after both teams approve
4. `apps/api` and `apps/ai-server` update to the new version

## Current Status

**PoC complete (2026.07)**: the F1–F5 pipeline is integrated with the patient app and clinician dashboard, and deployed with Docker.
