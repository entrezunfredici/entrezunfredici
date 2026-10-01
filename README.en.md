🇬🇧 English | 🇫🇷 [Français](README.md)

# 👋 Hi there, I'm Frédéric Macabiau

Junior software/web developer specialized mainly in **Python** and **JavaScript**, with **3 years of work-study experience** building web applications, internal tools, and backend services.

I'm particularly interested in backend development, API/microservices architectures, automation, and tools that solve concrete business problems. I've also worked on applications close to AI.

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

**Other**
- JWT / authentication
- bcrypt
- COBOL / Mainframe — currently learning

## 🚀 Projects

### MyMemoMaster

Web learning platform featuring mind maps, flashcards, and various revision mechanisms.

**Stack:** Vue.js, Node.js, Express, PostgreSQL, Sequelize, Docker.

Work done notably on:
- frontend/backend architecture;
- REST API;
- JWT authentication;
- user and data management;
- containerized deployment;
- CI/CD.

➡️ [View project](https://github.com/entrezunfredici/MyMemoMaster) · 🌐 [Live demo](https://my-memo-master.com)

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

**Stack:** Python 3.11+, MCP SDK, Starlette / Uvicorn, Pydantic, pytest, ruff, pyright.

Work done notably on:
- declaring business features with a decorator, automatically exposed as MCP tools;
- access keys, roles/permissions (RBAC) and per-agent filtering of visible features;
- HTTP transport and an in-process mode for testing;
- example service (CRM) and test suite.

> 🚧 Prototype (v0.0) — specification written, first building blocks in place. Complements Weiagen's deny-by-default rights approach on the microservice side.

➡️ [View project](https://github.com/entrezunfredici/mircapgen)

<!--### Python tools

Development of Python tools to automate development tasks and manage local environments.

Examples:
- starting and stopping environments;
- automating repetitive tasks;
- managing Docker environments;
- managing development data.

➡️ [View project](REPOSITORY_LINK)-->

### Other projects & learning

- 🎛️ [k8s_neon_beat](https://github.com/entrezunfredici/k8s_neon_beat) — Kubernetes manifests to deploy *Neon Beat* (Rust backend, 3 React/Vite frontends, CouchDB) to production and staging.
- 🖥️ [cobol_sandbox](https://github.com/entrezunfredici/cobol_sandbox) — COBOL / Mainframe learning sandbox.
- 🌐 [my_memo_master_landing_page](https://github.com/entrezunfredici/my_memo_master_landing_page) — MyMemoMaster's landing page, deployed on Cloudflare Pages (automatic build/deploy on every push).

## 📚 Currently

I'm mainly continuing to deepen:

- Python and backend development;
- JavaScript / Node.js;
- Docker and Kubernetes;
- distributed architectures;
- COBOL, JCL, DB2, and the Mainframe environment.

I'm also building several personal projects to experiment with new architectures and technologies.

## 🎯 What I'm looking for

I'm mainly looking for **junior Python/backend developer** opportunities, while staying open to roles focused on **JavaScript/Node.js, full-stack, Odoo, or AI**.

📍 Toulouse, France (Occitanie)

## 📫 Contact

- LinkedIn: [my profile](https://www.linkedin.com/in/frederic-macabiau-669252273/)
- GitHub: you're already in the right place 🙂
