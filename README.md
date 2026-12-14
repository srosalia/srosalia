# Hi, I'm Steph Rosalia 👋

**Senior AI Systems Engineer & Full-Stack Developer** · Founder at [Sinag Labs](https://sinaglabs.dev)

I have **10+ years of software engineering experience** and a background in **marketing and revenue operations**. I build production AI systems and web apps: custom MCP servers, human-in-the-loop agents, hybrid RAG with evaluation benchmarks, and multi-tenant SaaS products.

### What I Build
- **AI Agents & Custom MCP Servers:** Approval gates for write actions, Pydantic v2 JSON outputs, prompt-injection checks, cost and latency logs, and Docker setups.
- **Hybrid RAG & Data Modernization:** Converters that turn messy HTML, XML, and PDF sources into typed JSON APIs, BM25 + `pgvector` hybrid search, reranking, inline citations, and refusal guards.
- **Multi-Tenant Full-Stack SaaS:** Python (FastAPI), TypeScript (Next.js App Router), PostgreSQL / Supabase (Auth + Row-Level Security + SQL policy tests), persistent AI memory, and Stripe metered billing webhooks.

### How I Build With AI
Clients do not want fragile, untested "vibe-coded" prototypes. I use AI coding agents inside a strict engineering workflow so projects ship faster without cutting safety corners:
1. **Spec & security boundaries first:** Define schemas, database Row-Level Security, approval tokens, and outage fallbacks before generating code.
2. **Milestone commits:** Build backend, frontend, and test suites in small, clean, reviewable commits.
3. **Automated verification & eval harnesses:** Prove edge cases with unit, security, and offline benchmark tests (token replay, cross-tenant leaks, unanswerable RAG traps).
4. **Adversarial client-persona QA:** Run live browser and code-review audits as a skeptical end user to catch UX and edge-case bugs before handoff, then lock each fix with a regression test.

### Core Stack
`Python` · `FastAPI` · `Pydantic v2` · `MCP SDK` · `PostgreSQL / pgvector` · `TypeScript` · `Next.js` · `Supabase (RLS)` · `Stripe Webhooks` · `Docker` · `Anthropic / OpenAI APIs` · `Pytest / Vitest / Playwright`

### Selected Work
- **[mcp-ops-agent](https://github.com/srosalia/mcp-ops-agent)** — Custom MCP server and human-in-the-loop operations agent with live multi-field JSON normalization (`gov.ph`, Shopping, Finance, Tech), role-based approval tokens, and Docker setup.
- **[rag-eval-workbench](https://github.com/srosalia/rag-eval-workbench)** — FastAPI + PostgreSQL `pgvector` hybrid RAG (BM25 + vector + RRF + rerank) with clickable citations, framework-grounded refusal guards, and a 22-question 4-method evaluation harness.
- **[tenant-ai-workspace](https://github.com/srosalia/tenant-ai-workspace)** — Next.js 15 + Supabase Row-Level Security multi-tenant AI SaaS starter with persistent tenant memory, `402` credit quotas, and signature-verified idempotent Stripe webhooks.
- **[ph-procurement-retrieval](https://github.com/srosalia/ph-procurement-retrieval)** — Hybrid BM25 and ONNX vector search for Philippine procurement PDFs with page citations and test benchmarks.
- **[ph-meeting-action-assistant](https://github.com/srosalia/ph-meeting-action-assistant)** — Next.js and local `faster-whisper` app that extracts timestamped decisions and follow-up actions for human review.
- **[TrailQuest PH](https://trailquest-ph.vercel.app/)** *(live app)* — Mobile-first Next.js 15 and Supabase RLS hiking app with verified organizers, seat holds, and payment webhooks.

### Contact
Available for **freelance AI engineering contracts** and **Senior AI Engineer** roles.
- Website: [sinaglabs.dev](https://sinaglabs.dev) · Email: [steph@sinaglabs.dev](mailto:steph@sinaglabs.dev)
