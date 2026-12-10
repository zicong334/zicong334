# Hi, I'm Zicong Zhu 👋

LLM application engineer. I build **production-grade agent systems** — deterministic
evaluation, concurrency safety, and defense-in-depth guardrails. Every number in this
profile is reproducible from a committed report artifact bound to a `git_sha`, and every
badge below is a live CI status.

## The Matrix

Four open-source engines covering the full LLM-application stack, from execution
substrate to domain applications to research tooling:

| Repo | Role | Headline engineering claims (all measured, in-repo) |
|---|---|---|
| [**FlowForge Agent Engine**](https://github.com/zicong334/flowforge-agent-engine) | Execution substrate — declarative DSL + DAG/SSE agent orchestration | 121-case deterministic benchmark gated in CI (py3.11/3.12/3.13 matrix); saga compensation + three-layer idempotency with negative-control ablation; measured load: 50 concurrent SSE readers replay every event losslessly, 30-way approval race → exactly 1 winner / 29 × 409, 50-way same-key replay → 1 side effect / 1 ledger row |
| [**After-Sale Copilot v2**](https://github.com/zicong334/after-sale-copilot-v2) | Domain application — high-concurrency RAG + rule-judged after-sales agent | LangGraph 5-node workflow, hybrid retrieval (BM25 + dense + cross-encoder rerank), 58-case real-LLM evaluation with honest historical caliber (51/58) + 42-case retrieval holdout; PostgreSQL 16 + Redis 7 service-container CI; measured stampede: 50 concurrent refunds on one order → 1 ticket, 0 double-spend |
| [**Enterprise ChatBI Agent**](https://github.com/zicong334/enterprise-chatbi-agent) | Domain application — secure multi-tenant Text-to-SQL analytics | 240-case eval set with an independent pure-Python oracle (no self-grading); real-LLM stratified benchmark 63.33% with per-case failure bucketing and closed accounting (60 = 38 + 20 + 2); per-SELECT tenant scoping via AST, negative-control guardrail ablation; 5-gate one-command acceptance |
| [**FaithSift**](https://github.com/zicong334/faithsift) · [**ToolCallBench**](https://github.com/zicong334/toolcallbench) | Research tooling — RAG citation faithfulness detector · bilingual deterministic function-call sandbox benchmark | Evaluation infrastructure for two failure modes that dominate production LLM systems: hallucinated citations and unsafe tool invocation |

## Live CI

![FlowForge CI](https://img.shields.io/github/actions/workflow/status/zicong334/flowforge-agent-engine/ci.yml?label=FlowForge%20CI)
![After-Sale Copilot CI](https://img.shields.io/github/actions/workflow/status/zicong334/after-sale-copilot-v2/ci.yml?label=Copilot%20CI)
![ChatBI CI](https://img.shields.io/github/actions/workflow/status/zicong334/enterprise-chatbi-agent/ci.yml?label=ChatBI%20CI)

## How I Engineer

- **Eval discipline** — separate calibers for offline vs real-model numbers; no
  judge-self-grading loops; failure accounting must close (60 = 38 + 20 + 2, published
  with per-case attribution); documented rather than flattered.
- **Concurrency you can test** — atomic conditional writes, partial unique indexes,
  saga compensation, bounded event hubs — each claim backed by a committed load report
  with P50/P95/P99, not a slide.
- **Reproducibility** — fully pinned dependencies, artifacts bound to `git_sha`,
  one-command acceptance gates, public-history hygiene enforced in CI.

---
<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=zicong334&show_icons=true&hide_rank=true" alt="GitHub stats" height="150"/>
</p>
