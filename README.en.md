🇬🇧 English | 🇫🇷 [Français](README.md)

# 👋 Hi there, I'm Frédéric Macabiau

Junior software/web developer specialized mainly in **Python** and **JavaScript**, with **3 years of work-study experience** building web applications, internal tools, and backend services.

I'm particularly interested in backend development, DevOps and testing, API/microservices architectures, automation, and tools that solve concrete business problems. I've also worked on applications close to AI.

## 🛠️ Main technologies

**Backend**
- Python
- JavaScript / Node.js
- REST API
- SQL / PostgreSQL
- Odoo

**Frontend**
- Vue.js
- Angular
- HTML / CSS

**DevOps & environment**
- Docker
- Linux
- Git / GitHub
- GitHub Actions
- Swagger / OpenAPI
- Kubernetes — application deployment (manifests, prod/staging environments)
- Automated testing (pytest, Jest, Vitest, Playwright)

**Other**
- JWT / authentication
- bcrypt
- COBOL / Mainframe — currently learning
- C++ — currently learning
- Rust — currently learning

## 🚀 Projects

### MyMemoMaster

Web learning platform featuring mind maps, flashcards, and various revision mechanisms. Collaborative project of which I'm the main contributor.

**Stack:** Vue.js, Pinia, Node.js, Express, PostgreSQL, Sequelize, Redis / BullMQ, Capacitor (Android), Docker, GitHub Actions.

Work done notably on:
- frontend/backend architecture;
- REST API;
- JWT and OAuth authentication;
- user and data management;
- containerized deployment;
- AI-assisted generation of flashcards and exercises;
- guided revision and adaptive revision policy;
- gamification (badges, daily goals) and content sharing;
- end-to-end tests (Playwright) and CI/CD with automated security checks (CodeQL, gitleaks, OWASP ZAP).

➡️ [View project](https://github.com/entrezunfredici/MyMemoMaster) · 🌐 [Live demo](https://my-memo-master.com)

### Votéapol

Open source explorer for roll-call votes of the French National Assembly: find a vote, see how each political group voted, and trace it back to the official source.

**Stack:** Python (ETL), SQLite, Vue 3, TypeScript, Tailwind CSS, Cloudflare, GitHub Actions.

Work done notably on:
- ETL over official open data, with provenance tracking (source URL, SHA-256 hash);
- 16 algorithms documented one by one, then covered by tests;
- automated daily pipeline (GitHub Actions) with publication gated by human approval;
- fully static architecture (pre-computed JSON files, no API or database in production).

> 🚀 First version live — component tests and cross-browser checks still to do.

➡️ [View project](https://github.com/entrezunfredici/Vot-apol) · 🌐 [Live site](https://voteapol.vocklor.com/)

### Weiagen

Self-hosted AI agent based on [Hermes Agent](https://github.com/NousResearch) (NousResearch), extended with custom plugins for enterprise automation and control.

**Stack:** Python, Docker / Docker Compose, SearXNG (self-hosted web search), SQLite, GitHub Actions.

Work done notably on:
- **Odoo** plugin — CRUD operations on business data via the ERP;
- **Rights** plugin — generic identity → role → resource, deny-by-default authorization used across all plugins;
- **Docs** plugin — creating and reading office documents (xlsx, docx, pptx);
- **Audit** plugin — append-only, hash-chained audit log of every tool call and approval decision;
- test suite (~480 tests) and GitHub Actions CI/CD pipeline.

➡️ [View project](https://github.com/entrezunfredici/Weiagen)

### mircapgen

Python framework for secure **[MCP](https://modelcontextprotocol.io) microservices** for AI agents. The developer writes a business feature; the framework turns it into a securely usable MCP tool (authentication, permissions, filtering), so this infrastructure doesn't have to be rewritten for every service.

**Stack:** Python 3.11+, MCP SDK, Starlette / Uvicorn, Pydantic, pytest, ruff, pyright, GitHub Actions.

Work done notably on:
- declaring business features with a decorator, automatically exposed as MCP tools;
- access keys, roles/permissions (RBAC) and per-agent filtering of visible features;
- HTTP transport and an in-process mode for testing;
- example service (CRM) and test suite.

> 🚧 Prototype (v0.0) — specification written, first building blocks and CI in place. Complements Weiagen's deny-by-default rights approach on the microservice side.

➡️ [View project](https://github.com/entrezunfredici/mircapgen)

### RIVET

*Radar Integration, Verification & Evaluation Toolkit*: a Python project to practice test-driven development (TDD) and verification, based on a simple radar detection model.

**Stack:** Python, pytest, GitHub Actions (tests across several Python versions).

Work done notably on:
- simulated sensors and predefined-sequence sensors;
- monitor and target tracking;
- unit and integration tests written test-first (TDD).

> 🚧 Under active development.

➡️ [View project](https://github.com/entrezunfredici/RIVET)

<!--### Python tools

Development of Python tools to automate development tasks and manage local environments.

Examples:
- starting and stopping environments;
- automating repetitive tasks;
- managing Docker environments;
- managing development data.

➡️ [View project](REPOSITORY_LINK)-->

### Other projects & learning

- 🚀 [SPAGE](https://github.com/entrezunfredici/SPAGE) — multiphysics simulation and 3D game engine in Rust, with a custom physics engine and renderer; first *headless* version (design in progress).
- 🔌 [OMOCP](https://github.com/entrezunfredici/OMOCP) — OpenClaw plugin connecting an AI agent to Odoo through bounded, validated and auditable business actions (in progress).
- 📥 [otp](https://github.com/entrezunfredici/otp) — *odoo_task_porter*: Python CLI to import/export Odoo 19 tasks (XML-RPC) from/to Markdown files.
- 🧱 [pta](https://github.com/entrezunfredici/pta) — [Copier](https://copier.readthedocs.io) project template (Django or Express + Vue, Docker, Traefik, CI and Swarm deployment).
- 🎛️ [k8s_neon_beat](https://github.com/entrezunfredici/k8s_neon_beat) — Kubernetes manifests to deploy *Neon Beat* (Rust backend, 3 React/Vite frontends, CouchDB) to production and staging.
- ✈️ [Simairtra](https://github.com/entrezunfredici/Simairtra) — simplified air traffic simulator in C++ (design in progress).
- 🤖 [ai_sandbox](https://github.com/entrezunfredici/ai_sandbox) — sandbox to explore AI step by step, starting with linear regression.
- 🖥️ [cobol_sandbox](https://github.com/entrezunfredici/cobol_sandbox) — COBOL / Mainframe learning sandbox.
- 🌐 [my_memo_master_landing_page](https://github.com/entrezunfredici/my_memo_master_landing_page) — MyMemoMaster's landing page, deployed on Cloudflare Pages (automatic build/deploy on every push).

## 📚 Currently

I'm mainly continuing to deepen:

- Python and backend development;
- JavaScript / Node.js;
- Docker and Kubernetes;
- distributed architectures;
- testing and test-driven development (TDD);
- Rust, C++ and machine learning basics;
- COBOL, JCL, DB2, and the Mainframe environment.

I'm also building several personal projects to experiment with new architectures and technologies.

## 🎯 What I'm looking for

I'm mainly looking for junior opportunities in **Python/backend development** as well as **DevOps and testing** (CI/CD, containerization, deployment, test automation), while staying open to roles focused on **JavaScript/Node.js, full-stack, Odoo, or AI**.

📍 Toulouse, France (Occitanie)

## 📫 Contact

- LinkedIn: [my profile](https://www.linkedin.com/in/frederic-macabiau-669252273/)
- GitHub: you're already in the right place 🙂
