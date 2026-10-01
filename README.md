🇫🇷 Français | 🇬🇧 [English](README.en.md)

# 👋 Bonjour, je suis Frédéric Macabiau

Développeur logiciel/web junior spécialisé principalement en **Python** et **JavaScript**, avec **3 ans d'expérience en alternance** dans le développement d'applications web, d'outils internes et de services backend.

Je m'intéresse particulièrement au développement backend, aux architectures API/microservices, à l'automatisation et aux outils permettant de résoudre des problématiques métier concrètes. Je me suis également intéressé aux applications proches de l'IA.

## 🛠️ Technologies principales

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

**DevOps & environnement**
- Docker
- Linux
- Git / GitHub
- GitHub Actions
- Swagger / OpenAPI
- Kubernetes — déploiement d'applications (manifests, environnements prod/préprod)

**Autres**
- JWT / authentification
- bcrypt
- COBOL / Mainframe — en cours d'apprentissage

## 🚀 Projets

### MyMemoMaster

Plateforme web d'apprentissage permettant notamment d'utiliser des cartes mentales, des flashcards et différents mécanismes de révision.

**Stack :** Vue.js, Node.js, Express, PostgreSQL, Sequelize, Docker.

Travail réalisé notamment sur :
- architecture frontend/backend ;
- API REST ;
- authentification JWT ;
- gestion des utilisateurs et des données ;
- déploiement conteneurisé ;
- CI/CD.

➡️ [Voir le projet](https://github.com/entrezunfredici/MyMemoMaster) · 🌐 [Démo en ligne](https://my-memo-master.com)

### Weiagen

Agent IA auto-hébergé, basé sur [Hermes Agent](https://github.com/NousResearch) (NousResearch), enrichi de plugins maison pour l'automatisation et le contrôle en entreprise.

**Stack :** Python, Docker / Docker Compose, SearXNG (recherche web auto-hébergée), SQLite, GitHub Actions.

Travail réalisé notamment sur :
- plugin **Odoo** — opérations CRUD sur les données métier via l'ERP ;
- plugin **Rights** — autorisation générique identité → rôle → ressource, deny-by-default, utilisée par tous les plugins ;
- plugin **Docs** — génération et lecture de documents bureautiques (xlsx, docx, pptx) ;
- plugin **Audit** — journal d'audit append-only et chaîné par hash de chaque appel d'outil et décision d'approbation ;
- suite de tests (~480 tests) et pipeline CI/CD GitHub Actions.

➡️ [Voir le projet](https://github.com/entrezunfredici/Weiagen)

### mircapgen

Framework Python de **microservices [MCP](https://modelcontextprotocol.io)** sécurisés pour agents IA. Le développeur écrit une fonctionnalité métier ; le framework la transforme en outil MCP exploitable de façon sécurisée (authentification, droits, filtrage), sans qu'il ait à réécrire cette infrastructure à chaque service.

**Stack :** Python 3.11+, MCP SDK, Starlette / Uvicorn, Pydantic, pytest, ruff, pyright.

Travail réalisé notamment sur :
- déclaration de fonctionnalités métier par décorateur, exposées automatiquement comme outils MCP ;
- clés d'accès, rôles/permissions (RBAC) et filtrage des fonctionnalités visibles par agent ;
- exposition HTTP et mode in-process pour les tests ;
- exemple de service (CRM) et suite de tests.

> 🚧 Prototype (v0.0) — cahier des charges rédigé, premières briques en place. Complète l'approche « droits deny-by-default » de Weiagen côté microservices.

➡️ [Voir le projet](https://github.com/entrezunfredici/mircapgen)

<!--### Outils Python

Développement d'outils Python destinés à automatiser certaines tâches de développement et à gérer des environnements locaux.

Exemples :
- lancement et arrêt d'environnements ;
- automatisation de tâches répétitives ;
- manipulation d'environnements Docker ;
- gestion de données de développement.

➡️ [Voir le projet](LIEN_DU_REPOSITORY)-->

### Autres projets & apprentissage

- 🎛️ [k8s_neon_beat](https://github.com/entrezunfredici/k8s_neon_beat) — manifestes Kubernetes pour déployer *Neon Beat* (backend Rust, 3 frontends React/Vite, CouchDB) en prod et préprod.
- 🖥️ [cobol_sandbox](https://github.com/entrezunfredici/cobol_sandbox) — bac à sable d'apprentissage COBOL / environnement Mainframe.
- 🌐 [my_memo_master_landing_page](https://github.com/entrezunfredici/my_memo_master_landing_page) — landing page de MyMemoMaster, déployée sur Cloudflare Pages (build/déploiement automatique à chaque push).

## 📚 En ce moment

Je continue principalement à approfondir :

- Python et le développement backend ;
- JavaScript / Node.js ;
- Docker et Kubernetes ;
- les architectures distribuées ;
- COBOL, JCL, DB2 et l'environnement Mainframe.

Je développe également plusieurs projets personnels afin d'expérimenter de nouvelles architectures et technologies.

## 🎯 Ce que je recherche

Je recherche principalement des opportunités de **développeur Python/backend junior**, tout en restant ouvert aux postes orientés **JavaScript/Node.js, full-stack, Odoo ou IA**.

📍 Toulouse / Occitanie

## 📫 Contact

- LinkedIn : [mon profil](https://www.linkedin.com/in/frederic-macabiau-669252273/)
- GitHub : vous êtes déjà au bon endroit 🙂