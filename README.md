# Hi, I'm Ritik Sachan

Backend engineer with about 2 years of experience in Node.js, TypeScript and Python. I build payments, async workflows and Shopify integrations, and I'm now building LLM agents and RAG systems. Based in Gurugram, India. Open to backend and AI engineer roles.

## What I work on

- **Backend systems:** transactions, queues with retries and dead-letter handling, idempotency, webhooks, the transactional outbox pattern, state machines and production debugging.
- **Applied AI:** tool-calling agents with code-enforced guardrails, retrieval-augmented generation, and evals that run against both scripted and real models.

## Selected projects

| Project | What it is | Stack |
| --- | --- | --- |
| [returns-agent](https://github.com/sachanritik1/returns-agent) | LLM support agent for returns and exchanges. The model only proposes a return, and code enforces the return window, customer isolation and confirmation. Includes an eval suite covering prompt injection, cross-customer access, expired windows and human handoff. | Python, FastAPI, pydantic, OpenRouter, pytest |
| [semantic-search](https://github.com/sachanritik1/semantic-search) | Document Q&A over PDFs with hybrid retrieval (vector and BM25), multi-query expansion, reranking, source-grounded answers streamed over SSE, and Langfuse tracing. | Python, FastAPI, Weaviate, PostgreSQL, TanStack Start |
| [sourcebook](https://github.com/sachanritik1/sourcebook) | Multi-tenant document research workspace with private uploads, background processing, citations validated against retrieved chunks, idempotent uploads and per-workspace rate limits. | TypeScript, Express, Next.js, PostgreSQL/pgvector, BullMQ, Docker |

## Tech

- **Languages:** TypeScript, JavaScript, Python
- **Backend:** Node.js, NestJS, Express, FastAPI
- **Data:** PostgreSQL, pgvector, Weaviate
- **Infra:** Docker, AWS (Lambda, EC2), CI/CD
- **AI:** tool calling, RAG, evals, OpenRouter, Langfuse. Currently learning LangChain and LangGraph.

## Get in touch

- LinkedIn: [linkedin.com/in/sachanritik1](https://linkedin.com/in/sachanritik1)
- Email: ritik.gcet@gmail.com
