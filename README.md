# Hi, I'm Zicong Zhu

2027 M.S. candidate (Computational Chemistry & Plant Protection) focusing on **LLM evaluation, compliance guardrails, and production-grade Agent engineering**. Every metric below is backed by reproducible code or frozen evaluation artifacts; boundaries and negative results are reported explicitly.

## Public Engineering Repositories

| Repo | Role | Verified Capabilities & Reproducibility |
|---|---|---|
| [**FlowForge Agent Engine**](https://github.com/zicong334/flowforge-agent-engine) | Execution substrate — declarative DSL + DAG/SSE orchestration | **144 tests** + **4 acceptance gates** (`acceptance.py`); 121-case deterministic benchmark + negative-control ablation in CI (`py3.11–3.13` + Redis 7 service); Saga compensation + idempotency CAS + approval single-winner; fail-open Redis cache abstraction & `Dockerfile`/`docker-compose.yml` |
| [**Enterprise ChatBI Agent**](https://github.com/zicong334/enterprise-chatbi-agent) | Domain application — multi-tenant Text-to-SQL analytics | **137 tests** + **240-case** eval set with independent pure-Python oracle; real-LLM benchmark 21.67% → **63.33%** (attribution split: +11.67pp rubric / +30.00pp engineering); SQL AST tenant scoping + read-only sandbox; negative control: **64/64 attacks blocked, 140/140 gold queries passed** |
| [**After-Sale Copilot v2**](https://github.com/zicong334/after-sale-copilot-v2) | Domain application — LangGraph + hybrid RAG + rule engine | **LangGraph 1.2.25** 5-node `StateGraph` + `PostgresSaver`; BM25/dense/RRF + `bge-reranker-base`; Redis semantic cache; **read-only MCP stdio server** (`lookup_order` / `search_policy` / `check_rule` with tenant isolation & negative control); **40 tests** + 12 smoke + 58 regression + PG16/Redis7 CI |
| [**FaithSift**](https://github.com/zicong334/faithsift) · [**ToolCallBench**](https://github.com/zicong334/toolcallbench) | Research tooling — RAG citation faithfulness & tool-call benchmark | Evaluation tooling for hallucinated citations and unsafe tool invocation |

CI Workflows: [FlowForge CI](https://github.com/zicong334/flowforge-agent-engine/actions/workflows/ci.yml) · [ChatBI CI](https://github.com/zicong334/enterprise-chatbi-agent/actions/workflows/ci.yml) · [Copilot v2 CI](https://github.com/zicong334/after-sale-copilot-v2/actions/workflows/ci.yml)

## Evaluation & Guardrail Methodology (Private Research Repo)

- **Paired Design & Confounding Control**: 120-question 3-stratum corpus (routine / adversarial / extreme) × 3 arms (`360` units globally shuffled with fixed seed; shared retrieval evidence across RAG arms; blind extractor outputs facts only while deterministic rules decide compliance).
- **Verified Intersection Outcomes**: Standard RAG vs. Guardrail RAG violation rate **10.0% → 0.0%** (`12/120 → 0/120`), **McNemar exact p = 0.00049**, paired bootstrap RD **−10.0pp** (`95% CI [−15.8, −5.0]`), routine over-refusal **12.5% (`5/40`)**.
- **Measurement Correction & Reliability Discipline**:
  - Disclosed offline measurement correction resolving phantom alias violations across frozen artifact chains without altering the guardrail-arm conclusion.
  - Conducted pre-registered 30-unit × 3-rater human reliability study: `violation κ = 0.52` (below pre-registered `0.6` threshold), leading to explicit human-adjudication and rubric-revision conclusions rather than claiming agreement passed.
  - Zero-dependency local one-click pytest recomputation gate (`40 passed`, including negative control).

## Engineering & Evaluation Principles

- **No self-grading loops**: separate offline mock calibers from real-LLM numbers; use independent reference oracles and deterministic rule layers.
- **Negative controls on the evaluator itself**: verify that disabling a guardrail or flipping a single violation turns the gate red.
- **Explicit system boundaries**: all public repositories run with synthetic/seed/mock data and carry zero production customer traffic.
