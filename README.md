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

### [Keeping meeting reviews tied to the right evidence](https://github.com/srosalia/ph-meeting-action-assistant)

Reprocessing a recording could erase a reviewer's decision or leave an action pointing to the wrong transcript. I changed the app to save the transcript, actions and reviews together.

In synthetic tests, reordering actions preserved both reviews. Adding “Wait for approval” after “Send the report” reopened only that action for review and kept the original evidence.

[Read the fix](https://github.com/srosalia/ph-meeting-action-assistant/pull/3) · [Inspect the regression tests](https://github.com/srosalia/ph-meeting-action-assistant/blob/07ec9584602e21371f988f469cca501c1c288c2a/tests/test_reprocessing.py#L102-L134)

## Other AI projects

- **[MCP Ops Agent](https://github.com/srosalia/mcp-ops-agent)** requires human approval for sandbox writes and rejects expired or reused approvals.
- **[RAG Eval Workbench](https://github.com/srosalia/rag-eval-workbench)** compares four retrieval strategies in an offline benchmark of 22 questions, seven of them unanswerable.
- **[Tenant AI Workspace](https://github.com/srosalia/tenant-ai-workspace)** tracks tenant memory and credits. Local tests verify that duplicate billing events trigger one upgrade.
- **[Evidence Research](https://github.com/srosalia/evidence-research)** is a portable Agent Skill for checking claims, finding contradictory evidence and distinguishing independent review from a self-check.

## Product development

[TrailQuest PH](https://trailquest-ph.vercel.app/) is a live prototype with offline hiking quests for Philippine mountains. Local guides have yet to review the quests.

## Core stack

`Python` · `FastAPI` · `TypeScript` · `Next.js` · `PostgreSQL` · `pgvector` · `MCP` · `Supabase` · `Docker`

## Let's work together

I'm open to **Senior AI Engineer** roles and freelance AI engineering contracts.

[Sinag Labs](https://sinaglabs.dev) · [steph@sinaglabs.dev](mailto:steph@sinaglabs.dev)
