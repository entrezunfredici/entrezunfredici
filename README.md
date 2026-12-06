🇫🇷 Français | 🇬🇧 [English](README.en.md)

# 👋 Bonjour, je suis Frédéric Macabiau

Développeur logiciel/web junior spécialisé principalement en **Python** et **JavaScript**, avec **3 ans d'expérience en alternance** dans le développement d'applications web, d'outils internes et de services backend.

Je m'intéresse particulièrement au développement backend, au DevOps et aux tests, aux architectures API/microservices, à l'automatisation et aux outils permettant de résoudre des problématiques métier concrètes. Je me suis également intéressé aux applications proches de l'IA.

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
- Tests automatisés (pytest, Jest, Vitest, Playwright)

**Autres**
- JWT / authentification
- bcrypt
- COBOL / Mainframe — en cours d'apprentissage
- C++ — en cours d'apprentissage
- Rust — en cours d'apprentissage

## 🚀 Projets

### MyMemoMaster

Plateforme web d'apprentissage permettant notamment d'utiliser des cartes mentales, des flashcards et différents mécanismes de révision. Projet collaboratif dont je suis le principal contributeur.

**Stack :** Vue.js, Pinia, Node.js, Express, PostgreSQL, Sequelize, Redis / BullMQ, Capacitor (Android), Docker, GitHub Actions.

Travail réalisé notamment sur :
- architecture frontend/backend ;
- API REST ;
- authentification JWT et OAuth ;
- gestion des utilisateurs et des données ;
- déploiement conteneurisé ;
- génération de cartes et d'exercices assistée par IA ;
- révision guidée et politique de révision adaptative ;
- gamification (badges, objectifs quotidiens) et partage de contenus ;
- tests end-to-end (Playwright) et CI/CD avec contrôles de sécurité automatisés (CodeQL, gitleaks, OWASP ZAP).

➡️ [Voir le projet](https://github.com/entrezunfredici/MyMemoMaster) · 🌐 [Démo en ligne](https://my-memo-master.com)

### Votéapol

Explorateur open source des scrutins de l'Assemblée nationale : retrouver un vote, voir comment chaque groupe politique a voté et remonter à la source officielle.

**Stack :** Python (ETL), SQLite, Vue 3, TypeScript, Tailwind CSS, Cloudflare, GitHub Actions.

Travail réalisé notamment sur :
- ETL sur les données open data officielles, avec traçabilité de la provenance (URL source, empreinte SHA-256) ;
- 16 algorithmes documentés un par un puis couverts par des tests ;
- pipeline quotidien automatisé (GitHub Actions) avec publication soumise à validation humaine ;
- architecture entièrement statique (fichiers JSON pré-calculés, ni API ni base de données en production).

> 🚀 Première version en ligne — reste notamment les tests de composants et la vérification multi-navigateurs.

➡️ [Voir le projet](https://github.com/entrezunfredici/Vot-apol) · 🌐 [Site en ligne](https://voteapol.vocklor.com/)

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

**Stack :** Python 3.11+, MCP SDK, Starlette / Uvicorn, Pydantic, pytest, ruff, pyright, GitHub Actions.

Travail réalisé notamment sur :
- déclaration de fonctionnalités métier par décorateur, exposées automatiquement comme outils MCP ;
- clés d'accès, rôles/permissions (RBAC) et filtrage des fonctionnalités visibles par agent ;
- exposition HTTP et mode in-process pour les tests ;
- exemple de service (CRM) et suite de tests.

> 🚧 Prototype (v0.0) — cahier des charges rédigé, premières briques et CI en place. Complète l'approche « droits deny-by-default » de Weiagen côté microservices.

➡️ [Voir le projet](https://github.com/entrezunfredici/mircapgen)

### RIVET

*Radar Integration, Verification & Evaluation Toolkit* : projet Python pour pratiquer le développement piloté par les tests (TDD) et la vérification, à partir d'un modèle simple de détection radar.

**Stack :** Python, pytest, GitHub Actions (tests sur plusieurs versions de Python).

Travail réalisé notamment sur :
- capteurs simulés et capteurs à séquence prédéfinie ;
- moniteur et suivi de cibles ;
- tests unitaires et d'intégration écrits en TDD.

> 🚧 En développement actif.

➡️ [Voir le projet](https://github.com/entrezunfredici/RIVET)

<!--### Outils Python

Développement d'outils Python destinés à automatiser certaines tâches de développement et à gérer des environnements locaux.

Exemples :
- lancement et arrêt d'environnements ;
- automatisation de tâches répétitives ;
- manipulation d'environnements Docker ;
- gestion de données de développement.

➡️ [Voir le projet](LIEN_DU_REPOSITORY)-->

### Autres projets & apprentissage

- 🚀 [SPAGE](https://github.com/entrezunfredici/SPAGE) — moteur de simulation multiphysique et de jeu 3D en Rust, avec moteur physique et de rendu sur mesure ; première version *headless* (en cours de conception).
- 🔌 [OMOCP](https://github.com/entrezunfredici/OMOCP) — plugin OpenClaw pour connecter un agent IA à Odoo via des actions métier bornées, validées et auditables (en cours).
- 📥 [otp](https://github.com/entrezunfredici/otp) — *odoo_task_porter* : CLI Python d'import/export de tâches Odoo 19 (XML-RPC) depuis/vers des fichiers Markdown.
- 🧱 [pta](https://github.com/entrezunfredici/pta) — template de projet [Copier](https://copier.readthedocs.io) (Django ou Express + Vue, Docker, Traefik, CI et déploiement Swarm).
- 🎛️ [k8s_neon_beat](https://github.com/entrezunfredici/k8s_neon_beat) — manifestes Kubernetes pour déployer *Neon Beat* (backend Rust, 3 frontends React/Vite, CouchDB) en prod et préprod.
- ✈️ [Simairtra](https://github.com/entrezunfredici/Simairtra) — simulateur de trafic aérien simplifié en C++ (en cours de conception).
- 🤖 [ai_sandbox](https://github.com/entrezunfredici/ai_sandbox) — bac à sable pour explorer l'IA pas à pas, en commençant par la régression linéaire.
- 🖥️ [cobol_sandbox](https://github.com/entrezunfredici/cobol_sandbox) — bac à sable d'apprentissage COBOL / environnement Mainframe.
- 🌐 [my_memo_master_landing_page](https://github.com/entrezunfredici/my_memo_master_landing_page) — landing page de MyMemoMaster, déployée sur Cloudflare Pages (build/déploiement automatique à chaque push).

## 📚 En ce moment

Je continue principalement à approfondir :

- Python et le développement backend ;
- JavaScript / Node.js ;
- Docker et Kubernetes ;
- les architectures distribuées ;
- les tests et le développement piloté par les tests (TDD) ;
- Rust, C++ et les bases du machine learning ;
- COBOL, JCL, DB2 et l'environnement Mainframe.

Je développe également plusieurs projets personnels afin d'expérimenter de nouvelles architectures et technologies.

## 🎯 Ce que je recherche

Je recherche principalement des opportunités junior en **développement Python/backend** comme en **DevOps et tests** (CI/CD, conteneurisation, déploiement, automatisation des tests), tout en restant ouvert aux postes orientés **JavaScript/Node.js, full-stack, Odoo ou IA**.

📍 Toulouse / Occitanie

## 📫 Contact

- LinkedIn : [mon profil](https://www.linkedin.com/in/frederic-macabiau-669252273/)
- GitHub : vous êtes déjà au bon endroit 🙂