# Hudisteanu Marius

AI-Native Business & Technology Consultant. Corporate Intelligence, Enterprise AI, Investment Risk.

I build working systems for due diligence, agent orchestration and investment risk. Each repository below runs from a clean Docker Compose start, has automated tests and a CI workflow, and lists its known limitations in the README.

- Website: [resitadata.com](https://www.resitadata.com)

## Projects

| Project | What it does | Stack | Release |
|---|---|---|---|
| [Verbatix Corporate Intelligence](https://github.com/obywans/verbatix-corporate-intelligence) | Entity and ownership records, evidence-backed claims and risk signals, GLEIF ingestion, reports with human approval | FastAPI, PostgreSQL, Alembic, JWT | v0.1.1 |
| [Verbatix Agentic AI Platform](https://github.com/obywans/verbatix-agentic-platform) | Agents with explicit tool permissions, MCP client, pgvector RAG, workflows with retries and human approval, run logs, evaluations | FastAPI, PostgreSQL + pgvector, MCP | v0.1.0 |
| [Verbatix Investment Risk Intelligence](https://github.com/obywans/verbatix-investment-risk) | Ratios from ESEF filings, documented risk scoring, scenarios, scheduled alerts, reports that separate calculated figures from AI text | FastAPI, PostgreSQL, ECB and World Bank data | v0.1.0 |

## How to read these repositories
- Code: architecture diagram, tests and documentation in each README.
- Behaviour: `docker compose up`, then follow the README. Verification logs with real command output are in `docs/VERIFICATION.md`.
- Engineering: each README has Security and Known limitations sections.

Certain professional engagements and implementation details remain confidential under contractual and NDA obligations.

Contact: obywans@gmail.com
