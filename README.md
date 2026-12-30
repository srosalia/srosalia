# Hi, I'm Steph Rosalia 👋

**Senior AI Systems Engineer & Full-Stack Developer** · Founder at [Sinag Labs](https://sinaglabs.dev)

I have 10+ years of software engineering experience and a background in marketing. I build AI systems and full-stack web apps for real business workflows.

### What I Build
- **AI Agents & Custom MCP Servers:** I build agents that pause before write actions. Each app includes Pydantic v2 JSON outputs, prompt-injection checks, audit logs, and Docker files.
- **Hybrid RAG & Data Pipelines:** I turn messy HTML, XML, and PDF files into clean JSON APIs. I combine BM25 and `pgvector` search with reranking, clickable citations, and refusal checks.
- **Multi-Tenant Web Apps:** I build SaaS apps with Python (FastAPI), TypeScript (Next.js), PostgreSQL, and Supabase. Each app uses Row-Level Security, tenant memory, and Stripe billing webhooks.

### How I Build With AI
Clients do not want fragile, untested AI prototypes. I use AI coding tools inside a strict engineering process so projects ship faster without skipping safety checks:
1. **Set rules and safety first:** Define schemas, database Row-Level Security, approval tokens, and outage fallbacks before writing code.
2. **Work in small commits:** Build the backend, frontend, and tests in small, clean commits that are easy to review.
3. **Run automated tests and benchmarks:** Test edge cases with unit, security, and offline eval suites (token replay, cross-tenant leaks, and unanswerable RAG traps).
4. **Test like a skeptical client:** Run live browser and code checks as a new user. Fix UI and edge-case bugs before delivery, then add a test for each fix.

### Core Stack
`Python` · `FastAPI` · `Pydantic v2` · `MCP SDK` · `PostgreSQL / pgvector` · `TypeScript` · `Next.js` · `Supabase (RLS)` · `Stripe Webhooks` · `Docker` · `Anthropic / OpenAI APIs` · `Pytest / Vitest / Playwright`

### Selected Work
- **[mcp-ops-agent](https://github.com/srosalia/mcp-ops-agent)** — Custom MCP server and human-in-the-loop operations agent. Cleans live feeds (`gov.ph`, Shopping, Finance, Tech) into JSON, enforces role-based approval tokens, and runs in Docker.
- **[rag-eval-workbench](https://github.com/srosalia/rag-eval-workbench)** — FastAPI and `pgvector` hybrid RAG service (BM25 + vector + RRF + rerank). Adds clickable citations, blocks unsupported answers, and includes a 22-question benchmark.
- **[evidence-research](https://github.com/srosalia/evidence-research)** — Portable Agent Skill that checks claims against sources, looks for contradictory evidence, and cites each finding. Supports independent review and includes worked examples for remote jobs and hiking fees.
- **[tenant-ai-workspace](https://github.com/srosalia/tenant-ai-workspace)** — Next.js 15 and Supabase Row-Level Security multi-tenant AI SaaS starter. Includes tenant memory, `402` credit limits, and signed Stripe webhooks that ignore duplicates.
- **[ph-procurement-retrieval](https://github.com/srosalia/ph-procurement-retrieval)** — Hybrid BM25 and vector search for Philippine procurement PDFs. Returns page citations and runs offline test benchmarks.
- **[ph-meeting-action-assistant](https://github.com/srosalia/ph-meeting-action-assistant)** — Next.js and local `faster-whisper` app. Pulls timestamped decisions and follow-up actions from recordings for human review.
- **[TrailQuest PH](https://trailquest-ph.vercel.app/)** *(live prototype)* — Helps hikers get to know Philippine mountains through short quests they can use without signal. Built with Next.js 15, Supabase Row-Level Security, and a service worker that resumes interrupted downloads on weak connections. Includes sample quests for four mountains, a guide to 43 peaks with dated access notes, and private reflections that stay in the hiker's browser. Local guides have not reviewed the quests yet.

### Contact
Available for **freelance AI engineering contracts** and **Senior AI Engineer** roles.
- Website: [sinaglabs.dev](https://sinaglabs.dev) · Email: [steph@sinaglabs.dev](mailto:steph@sinaglabs.dev)
