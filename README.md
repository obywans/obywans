# Obywans

Obywans is the workshop of Hudisteanu Marius, an independent business and technology consultant. The name is a tribute to Obi-Wan Kenobi.

I work in corporate intelligence, enterprise AI and investment risk. Here I build the tools I need, and then I share the ones that can help other people.

**What to expect from every public project:**

- It is free and has no ads.
- The code is public, so you can read it and check it.
- The README explains what it does and how to use it.

[Home page](https://obywans.github.io/) · [Open tasks for volunteers](https://github.com/search?q=user%3Aobywans+label%3A%22help+wanted%22+state%3Aopen&type=issues) · [Contact](mailto:obywans@gmail.com)

## Tools for everyone

| | Project | What it does | Can I use it? |
|---|---|---|---|
| <img src="https://obywans.github.io/img/subtitle-hub.jpg" alt="" width="160"> | **[SubtitleHub](https://obywans.github.io/subtitle-hub/)**<br>[Code](https://github.com/obywans/subtitle-hub) | Translates, corrects and converts subtitles for films and series. A VLC add-on finds subtitles for the film you watch. | Yes, on the web page. Your files stay on your device. |
| <img src="https://obywans.github.io/img/radiosat.jpg" alt="" width="160"> | **[RadioSat](https://obywans.github.io/radiosat/)**<br>[Code](https://github.com/obywans/radiosat) | Live radio from the world, made for the iPhone. No account and no payments. The app adds no ads; each station may broadcast its own. | Yes. Open the web page and add it to your home screen. |
| <img src="https://obywans.github.io/img/human-touch.jpg" alt="" width="160"> | **[HumanTouch](https://obywans.github.io/human-touch/)**<br>[Code](https://github.com/obywans/human-touch) | Writing instructions for AI assistants. They make a text clearer and keep every fact and your own voice. | Yes, if you already use an AI assistant. |
| | **[Cairward](https://obywans.github.io/cairward/)**<br>[Code](https://github.com/obywans/cairward) | An independent business advisor. It tests a business idea, tries to prove that it fails and gives a short verdict. | Yes, if you already use an AI assistant. |
| <img src="https://obywans.github.io/img/aegis.jpg" alt="" width="160"> | **[A.E.G.I.S.](https://obywans.github.io/AEGIS/)**<br>[Code](https://github.com/obywans/AEGIS) | Watches a computer, explains each warning in simple words and blocks a danger when you ask. Nothing leaves the computer. | On Linux, and on macOS as a preview. Not on Windows. |

## Verbatix: programs for companies

These run on a server with Docker. They are not for home use.

| | Project | What it does |
|---|---|---|
| <img src="https://obywans.github.io/img/verbatix-corporate-intelligence.jpg" alt="" width="160"> | **[Corporate Intelligence](https://obywans.github.io/verbatix-corporate-intelligence/)**<br>[Code](https://github.com/obywans/verbatix-corporate-intelligence) | Shows who owns a company, its links and its risks. Each statement points to its source and date, and a person approves the report. |
| <img src="https://obywans.github.io/img/verbatix-investment-risk.jpg" alt="" width="160"> | **[Investment Risk](https://obywans.github.io/verbatix-investment-risk/)**<br>[Code](https://github.com/obywans/verbatix-investment-risk) | Reads the official annual accounts of European companies. It calculates ratios, a documented risk score and "what if" cases. |
| <img src="https://obywans.github.io/img/verbatix-agentic-platform.jpg" alt="" width="160"> | **[Agentic AI Platform](https://obywans.github.io/verbatix-agentic-platform/)**<br>[Code](https://github.com/obywans/verbatix-agentic-platform) | Gives AI assistants only the tools and documents you allow. Risky actions wait for a person, and every step is recorded. |

<details>
<summary><b>Technical details of the Verbatix programs</b></summary>

- **Stack:** FastAPI and PostgreSQL. Each program has an OpenAPI file and an MCP server, so an AI client can call the same API. The MCP servers have no approval, user-management or delete tool.
- **Install:** Docker images for linux/amd64 and linux/arm64 are on `ghcr.io/obywans/<repository>`. Run `docker compose up` and follow the README.
- **Tests:** CI installs each program on Ubuntu, Windows Server and macOS. The full test suite runs with PostgreSQL on Ubuntu 24.04, on x86_64 and on arm64.
- **Evidence:** real command output is in `docs/VERIFICATION.md`. Each README has Security and Known limitations sections.

</details>

## Help wanted

Each project has a few open tasks marked "help wanted", such as a test on Windows or a review by a native speaker. You can [choose one here](https://github.com/search?q=user%3Aobywans+label%3A%22help+wanted%22+state%3Aopen&type=issues).

Some professional work is confidential under contracts and NDAs, so it is not shown here.
