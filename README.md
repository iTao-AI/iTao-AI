# Yang Tao

**AI Agent Engineer & Product Builder** · Shanghai, China  
Building evidence-grounded, human-governed agentic systems — *让 AI 推进工作，让人看清依据。*

[Interactive Portfolio (EN)](https://itao-ai.github.io/my-website/?lang=en) · [中文作品集](https://itao-ai.github.io/my-website/) · `tao.i@outlook.com`

## Open-Source Product Suite

Three modular systems built around one architectural principle: **models explore and propose, deterministic software owns business state and provenance, and humans hold final decision authority.**

| Layer | Project | Product Value & Distinctive Design | Live Experience | Stack |
| :--- | :--- | :--- | :--- | :--- |
| **Evidence Layer** | [**Multimodal Knowledge Engine**](https://github.com/iTao-AI/multimodal-knowledge-engine) `v0.1.7` | Local-first evidence engine for PDFs & media: 5-layer provenance (`Source → Run → Publication → Evidence → Consumer`), fail-closed atomic publishing, local `stdio` MCP server (`10` tools in `v0.1.7`, `15` on `main`), and a compiled single-file offline HTML Library Viewer. | [Evidence Tour](https://itao-ai.github.io/multimodal-knowledge-engine/?lang=en) · [Offline Viewer](https://itao-ai.github.io/multimodal-knowledge-engine/library-viewer.html) | Python · SQLite/FTS5 · PyMuPDF · CLI · MCP |
| **Decision Layer** | [**Decision Research Agent**](https://github.com/iTao-AI/decision-research-agent) `v0.2.2` | Decision Copilot & Vision Desk for FDEs: turns raw field notes into competing explanations and role-specific interview plans, re-evaluates judgments as follow-up evidence arrives, and produces human-reviewed handoff drafts. | [Vision Desk Walkthrough](https://itao-ai.github.io/decision-research-agent/?lang=en) | Python · FastAPI · LangGraph · DeepAgents · React · MKE |
| **Workflow Layer** | [**Night Voyager**](https://github.com/iTao-AI/night-voyager) `v0.1.6` | Multi-role human-in-the-loop decision workflow (advisor, student, family): forced PostgreSQL RLS, versioned fact-to-plan authority, SSE durable tasks, budget/intake re-evaluation, and persisted decision receipts. | [Bilingual Case Replay](https://itao-ai.github.io/night-voyager/?lang=en) | FastAPI · PostgreSQL (RLS) · Next.js · Docker |

## Architecture & Evaluation Highlights

- **Runtime vs. Business Authority**: [DRA Framework & Runtime Boundaries](https://github.com/iTao-AI/decision-research-agent/blob/main/docs/decisions/framework-runtime-boundaries.md) · [NV Versioned Planning Authority (ADR 0012)](https://github.com/iTao-AI/night-voyager/blob/main/docs/decisions/0012-versioned-planning-revision-authority.md) · [MKE Architecture](https://github.com/iTao-AI/multimodal-knowledge-engine/blob/main/docs/explanation/architecture.md)
- **Deterministic Evals & Negative Controls**: [DRA Sensitivity Gate v2](https://github.com/iTao-AI/decision-research-agent/blob/main/docs/reference/agent-evaluation-sensitivity-gate.md) & [Evidence-Gated Loop Kernel](https://github.com/iTao-AI/decision-research-agent/blob/main/docs/reference/evidence-gated-loop-kernel.md) — provider-free contract proofs with synthetic negative controls to catch evaluator false positives.
- **Evidence-Driven Rejection (`candidate_failed`)**: [MKE Local Dense Retrieval Candidate Review](https://github.com/iTao-AI/multimodal-knowledge-engine/blob/main/docs/superpowers/reviews/2026-06-28-local-dense-retrieval-candidate-review.md) — explicitly rejected promoting RRF fusion (recall rose, refusal collapsed) and holdout-failing rerankers into runtime.
- **Failure Capture & Recovery Proof**: [DRA Bounded Failure Cause](https://github.com/iTao-AI/decision-research-agent/blob/main/docs/evidence/run-failure-cause-v1.md) · [NV Reassessment Handoff](https://github.com/iTao-AI/night-voyager/blob/main/docs/evidence/reassessment-handoff-summary.md)
- **AI-Native Engineering Governance**: [`AGENTS.md` (DRA)](https://github.com/iTao-AI/decision-research-agent/blob/main/AGENTS.md) · [`AGENTS.md` (MKE)](https://github.com/iTao-AI/multimodal-knowledge-engine/blob/main/AGENTS.md) · [`AGENTS.md` (NV)](https://github.com/iTao-AI/night-voyager/blob/main/AGENTS.md)

## How I Build

I own problem framing, product & architecture boundaries, evaluation criteria, critical diff review, root-cause debugging, and release decisions — orchestrating **Codex**, **Claude Code**, and **Gemini** for parallel implementation, interface exploration, and independent cross-review.  
*Public interactive demos run on synthetic or public reference records to demonstrate real system behavior and engineering contracts, not production customer deployments.*
