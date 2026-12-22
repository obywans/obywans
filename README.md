# Hudisteanu Marius

AI-Native Business & Technology Consultant. Corporate Intelligence, Enterprise AI, Investment Risk.

I build working systems for due diligence, agent orchestration and investment risk. Each Verbatix repository below runs from a clean Docker Compose start, has automated tests and a CI workflow, and lists its known limitations in the README.

## All public projects

| Project | Repository | Page |
|---|---|---|
| Cairward | [obywans/cairward](https://github.com/obywans/cairward) | [Project page](https://obywans.github.io/cairward/) |
| A.E.G.I.S. | [obywans/AEGIS](https://github.com/obywans/AEGIS) | [Project page](https://obywans.github.io/AEGIS/) |
| HumanTouch | [obywans/human-touch](https://github.com/obywans/human-touch) | [Project page](https://obywans.github.io/human-touch/) |
| SubtitleHub | [obywans/subtitle-hub](https://github.com/obywans/subtitle-hub) | [Project page](https://obywans.github.io/subtitle-hub/) |
| Verbatix Corporate Intelligence | [obywans/verbatix-corporate-intelligence](https://github.com/obywans/verbatix-corporate-intelligence) | [Project page](https://obywans.github.io/verbatix-corporate-intelligence/) |
| Verbatix Investment Risk | [obywans/verbatix-investment-risk](https://github.com/obywans/verbatix-investment-risk) | [Project page](https://obywans.github.io/verbatix-investment-risk/) |
| Verbatix Agentic AI Platform | [obywans/verbatix-agentic-platform](https://github.com/obywans/verbatix-agentic-platform) | [Project page](https://obywans.github.io/verbatix-agentic-platform/) |

Home page with plain-word descriptions: https://obywans.github.io/

## Verbatix platforms

| Project | What it does | Stack | Release |
|---|---|---|---|
| [Verbatix Corporate Intelligence](https://github.com/obywans/verbatix-corporate-intelligence) | Entity and ownership records, evidence-backed claims and risk signals, GLEIF and Czech and Polish registry ingestion, reports with human approval | FastAPI, PostgreSQL, Alembic, JWT, MCP server | v0.4.0 |
| [Verbatix Agentic AI Platform](https://github.com/obywans/verbatix-agentic-platform) | Agents with explicit tool permissions, MCP client, pgvector RAG, workflows with retries and human approval, run logs, evaluations | FastAPI, PostgreSQL + pgvector, MCP client and server | v0.3.0 |
| [Verbatix Investment Risk Intelligence](https://github.com/obywans/verbatix-investment-risk) | Ratios from ESEF filings, documented risk scoring, scenarios, scheduled alerts, reports that separate calculated figures from AI text | FastAPI, PostgreSQL, ECB and World Bank data, MCP server | v0.4.0 |

## Run them

- Docker images for linux/amd64 and linux/arm64 are on ghcr.io (`ghcr.io/obywans/<repository>`). They run with Docker on Linux, macOS and Windows.
- Each project has an MCP server (stdio) and an OpenAPI file, so an AI client can call the same API. The MCP servers expose no approval, user-management or delete tool.
- CI installs each project on Ubuntu (22.04, 24.04, 26.04, and 24.04 on arm64), Windows Server (2022, 2025) and macOS 15 (Intel on every push, arm64 once a week). The full test suite runs with PostgreSQL on Ubuntu 24.04, on x86_64 and on arm64. Each README lists what is and is not verified.

## How to read these repositories
- Code: architecture diagram, tests and documentation in each README.
- Behaviour: `docker compose up`, then follow the README. Verification logs with real command output are in `docs/VERIFICATION.md`.
- Engineering: each README has Security and Known limitations sections.

## All projects in plain words

For readers without technical knowledge: what each project does, who it is for, and if you can use it. A short glossary (repository, open source, plugin, Docker and more) is on https://obywans.github.io/.

| | Project | What it does | For whom | Can I use it? |
|---|---|---|---|---|
| <img src="https://obywans.github.io/img/subtitle-hub.jpg" alt="SubtitleHub" width="200"> | [SubtitleHub](https://obywans.github.io/subtitle-hub/) | Subtitles for films and series. Open the web page, add a subtitle file, then translate it, correct it or change its format. A VLC add-on finds subtitles for the film you watch. | Anyone who watches films or series with subtitles. | Yes. Open the web page. You need no account and pay nothing. Your files stay on your device. |
| <img src="https://obywans.github.io/img/human-touch.jpg" alt="HumanTouch" width="200"> | [HumanTouch](https://github.com/obywans/human-touch) | Writing instructions for AI assistants such as ChatGPT, Claude and Gemini. You give it a text. It makes the text clearer and removes empty phrases, but it keeps every fact and your own voice. In the skill version, it also removes invisible characters from a text and shows what hidden data a file holds, for example the camera data in a photo. | Anyone who writes with help from an AI assistant. | Yes, if you already use an AI assistant. The project page shows how to add it. |
| <img src="https://obywans.github.io/img/aegis.jpg" alt="A.E.G.I.S." width="200"> | [A.E.G.I.S.](https://github.com/obywans/AEGIS) | A security guard for a computer with Linux or macOS. It watches the computer and warns you when something looks suspicious. It explains each warning in simple words and gives you a step-by-step guide. When you ask, it blocks the danger. You can undo every action. Nothing leaves your computer. | People who have a Linux computer or server, or a Mac. | On Linux, and on macOS as a preview. You must install it. Windows is not supported yet. |
| <img src="https://obywans.github.io/img/verbatix-corporate-intelligence.jpg" alt="Verbatix Corporate Intelligence" width="200"> | [Verbatix Corporate Intelligence](https://github.com/obywans/verbatix-corporate-intelligence) | Checks a company before you do business with it. It shows who owns the company, which companies it is linked to and which risks exist. Each statement must point to its proof: the source and the date. A person must approve the final report. The data comes from official public registers. | Banks, investors, lawyers and consultants. | Not for home use. It is a server program for companies. |
| <img src="https://obywans.github.io/img/verbatix-investment-risk.jpg" alt="Verbatix Investment Risk" width="200"> | [Verbatix Investment Risk](https://github.com/obywans/verbatix-investment-risk) | Shows how healthy a European company is. It reads the official annual accounts and economic data from the European Central Bank and the World Bank. It calculates 20 financial indicators and a risk score from 0 to 100. It tests 'what if' cases, for example lower sales or higher interest rates. It sends an alert when a number changes. | Investors and financial analysts. | Not for home use. It is a server program for companies. |
| <img src="https://obywans.github.io/img/verbatix-agentic-platform.jpg" alt="Verbatix Agentic AI Platform" width="200"> | [Verbatix Agentic AI Platform](https://github.com/obywans/verbatix-agentic-platform) | A control room for AI assistants that do work for a company. Each assistant can use only the tools you allow and read only the documents you give it. Risky actions wait until a person approves them. The system records every step, and tests measure how well each assistant works. | Companies that use AI assistants. | Not for home use. It is a server program for companies. |
| | [Cairward](https://github.com/obywans/cairward) | An independent business advisor for any AI assistant. You describe a business idea. It asks a few questions, checks the facts it can, tries to prove that the idea fails, and gives a short verdict: for example, do not invest yet. It also says if a bank would lend. It never invents data, and it says when it has not verified something. | Anyone who thinks about starting a business or making an investment. | Yes, if you already use an AI assistant. The project page shows how to add it. |

Certain professional engagements and implementation details remain confidential under contractual and NDA obligations.

Contact: obywans@gmail.com
