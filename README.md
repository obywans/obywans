# Hudisteanu Marius

AI-Native Business & Technology Consultant. Corporate Intelligence, Enterprise AI, Investment Risk.

I build working systems for due diligence, agent orchestration and investment risk. Each repository below runs from a clean Docker Compose start, has automated tests and a CI workflow, and lists its known limitations in the README.

## Projects

| Project | What it does | Stack | Release |
|---|---|---|---|
| [Verbatix Corporate Intelligence](https://github.com/obywans/verbatix-corporate-intelligence) | Entity and ownership records, evidence-backed claims and risk signals, GLEIF and Czech and Polish registry ingestion, reports with human approval | FastAPI, PostgreSQL, Alembic, JWT, MCP server | v0.3.2 |
| [Verbatix Agentic AI Platform](https://github.com/obywans/verbatix-agentic-platform) | Agents with explicit tool permissions, MCP client, pgvector RAG, workflows with retries and human approval, run logs, evaluations | FastAPI, PostgreSQL + pgvector, MCP client and server | v0.2.4 |
| [Verbatix Investment Risk Intelligence](https://github.com/obywans/verbatix-investment-risk) | Ratios from ESEF filings, documented risk scoring, scenarios, scheduled alerts, reports that separate calculated figures from AI text | FastAPI, PostgreSQL, ECB and World Bank data, MCP server | v0.3.2 |

## Run them

- Docker images for linux/amd64 and linux/arm64 are on ghcr.io (`ghcr.io/obywans/<repository>`). They run with Docker on Linux, macOS and Windows.
- Each project has an MCP server (stdio) and an OpenAPI file, so an AI client can call the same API. The MCP servers expose no approval, user-management or delete tool.
- CI installs each project on Ubuntu (22.04, 24.04, 26.04, and 24.04 on arm64), Windows Server (2022, 2025) and macOS 15 (Intel on every push, arm64 once a week). The full test suite runs with PostgreSQL on Ubuntu 24.04, on x86_64 and on arm64. Each README lists what is and is not verified.

## How to read these repositories
- Code: architecture diagram, tests and documentation in each README.
- Behaviour: `docker compose up`, then follow the README. Verification logs with real command output are in `docs/VERIFICATION.md`.
- Engineering: each README has Security and Known limitations sections.

Certain professional engagements and implementation details remain confidential under contractual and NDA obligations.

Contact: obywans@gmail.com
