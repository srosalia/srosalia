# Hi, I'm Steph Rosalia 👋

**Senior AI Systems Engineer & Full-Stack Developer** · Founder at [Sinag Labs](https://sinaglabs.dev)

I build AI tools that let people check the source before they act. I have 10+ years of software engineering experience.

## Engineering decisions and outcomes

### [Searching Philippine procurement documents](https://github.com/srosalia/ph-procurement-retrieval)

I compared three search methods across four procurement PDFs. For each of 10 answerable development questions, I checked whether the top three pages contained enough evidence to answer it.

| Search method | Successful searches |
| --- | ---: |
| Keyword (BM25) | 9/10 |
| Vector | 8/10 |
| Hybrid (BM25 + vector) | 9/10 |

BM25 and hybrid search found enough evidence for the same nine questions. For one budget question, hybrid moved the supporting page from second to first.

I added checkpoints so indexing could resume after interruption. In a local test, the worker reused 32 saved chunks and encoded the remaining 40.

[Compare the rankings](https://github.com/srosalia/ph-procurement-retrieval/blob/b3f7c3fc3e2545bc965ccd0d269ca79e0b8d2aa4/dev_comparison_report.md#L21-L45) · [Check the restart results](https://github.com/srosalia/ph-procurement-retrieval/blob/b3f7c3fc3e2545bc965ccd0d269ca79e0b8d2aa4/docs/tracing.md#L118-L133)

### [Keeping chat history and credit charges in sync](https://github.com/srosalia/tenant-ai-workspace)

I check workspace membership on each authenticated request and save chat messages, extracted facts and credit deductions in one PostgreSQL transaction.

In CI, signed test sessions showed that users could read saved facts only from workspaces they belonged to.

When I forced a ledger write to fail, no new messages or facts were saved and the credit balance stayed unchanged. When two requests competed for the last 10 credits, only one succeeded.

[Inspect the isolation tests](https://github.com/srosalia/tenant-ai-workspace/blob/af245033ce32731efb7001e1a09f94ded808cd48/tests/integration/isolation.mjs#L83-L109) · [Check rollback and concurrency](https://github.com/srosalia/tenant-ai-workspace/blob/af245033ce32731efb7001e1a09f94ded808cd48/tests/integration/isolation.mjs#L130-L157) · [View passing CI](https://github.com/srosalia/tenant-ai-workspace/actions/runs/52716206780/job/163150362896)

### [Keeping meeting reviews tied to the right evidence](https://github.com/srosalia/ph-meeting-action-assistant)

Reprocessing a recording could erase a reviewer's decision or leave an action pointing to the wrong transcript. I changed the app to save the transcript, actions and reviews together.

In synthetic tests, reordering actions preserved both reviews. Adding “Wait for approval” after “Send the report” reopened only that action for review and kept the original evidence.

[Read the fix](https://github.com/srosalia/ph-meeting-action-assistant/pull/3) · [Inspect the regression tests](https://github.com/srosalia/ph-meeting-action-assistant/blob/07ec9584602e21371f988f469cca501c1c288c2a/tests/test_reprocessing.py#L102-L134)

## Other AI projects

- **[MCP Ops Agent](https://github.com/srosalia/mcp-ops-agent)** queues sandbox writes for approval using simulated roles. It rejects expired or reused approval tokens.
- **[RAG Eval Workbench](https://github.com/srosalia/rag-eval-workbench)** compares four retrieval strategies in an offline benchmark of 22 questions, seven of them unanswerable.
- **[Evidence Research](https://github.com/srosalia/evidence-research)** is a portable Agent Skill for checking claims, finding contradictory evidence and distinguishing independent review from a self-check.

## Product development

[TrailQuest PH](https://trailquest-ph.vercel.app/) is a live prototype with offline hiking quests for Philippine mountains. Local guides have yet to review the quests.

## Core stack

`Python` · `FastAPI` · `TypeScript` · `Next.js` · `PostgreSQL` · `pgvector` · `MCP` · `Supabase` · `Docker`

## Let's work together

I'm open to **Senior AI Engineer** roles and freelance AI engineering contracts.

[Sinag Labs](https://sinaglabs.dev) · [steph@sinaglabs.dev](mailto:steph@sinaglabs.dev)
