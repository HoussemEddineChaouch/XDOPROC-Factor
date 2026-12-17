<div align="center">

<img src="docs/images/logo.png" alt="XDOPROC Factor logo" width="150"/>

# XDOPROC Factor

**A web platform for managing factoring operations and scoring member solvency with machine learning**

Final-year project · Bachelor in Business Computing (Business Intelligence) · Higher Institute of Management of Sousse (ISG Sousse), Tunisia · 2023-2024

![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=white)
![MUI](https://img.shields.io/badge/MUI-5-007FFF?logo=mui&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-Express-339933?logo=node.js&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-ORM-2D3748?logo=prisma&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL%20Server-DB-CC2927?logo=microsoftsqlserver&logoColor=white)
![Socket.IO](https://img.shields.io/badge/Socket.IO-realtime-010101?logo=socketdotio&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-ML%20API-000000?logo=flask&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-regression-F7931E?logo=scikitlearn&logoColor=white)

| 3 | 6 | 46 | 70 | 0.976 | 1.75% |
|:---:|:---:|:---:|:---:|:---:|:---:|
| user roles | Scrum sprints | user stories | API endpoints | R² of the ML model | average prediction error |

[Problem and solution](#problem-and-solution) · [Features](#features) · [Architecture](#architecture) · [ML model](#credit-scoring-model) · [Screenshots](#screenshots) · [Documentation](#documentation) · [My role](#my-role-and-what-i-learned)

<br/>

<img src="docs/images/demo.gif" alt="Demo: from the factor dashboard to the ML solvency evaluation" width="900"/>

*A quick tour: the factor's dashboard and contracts, a member's financing request, and the account manager's ML solvency evaluation.*

</div>

---

## Overview

**Factoring** is a type of financing where a company (the *member*, or *adhérent*) sells its unpaid invoices to a financial institution (the *factor*), which advances the money and then collects payment from the company's customers (the *buyers*).

The tools this project replaced had real gaps. Members had no space of their own to submit requests or track their commitments. Everything ran through a single administrator account. There were no notifications, and no data-driven way to assess a member's credit risk.

**XDOPROC Factor** brings everyone into one platform with three role-based spaces:

| Role | What they do |
|---|---|
| **Factor** (*Facteur*): the administrator | Registers members, generates and signs factoring contracts, manages account managers, assigns members to them, and monitors the whole portfolio. |
| **Account manager** (*Chargé de compte*) | Evaluates members' financing requests with the **ML credit score**, accepts or rejects them, and answers complaints. |
| **Member** (*Adhérent*) | Manages buyers and invoices, submits and tracks financing requests, files complaints, and plans key dates in a calendar. |

The project was built during an internship at a Tunisian software company, using **Scrum** over 6 sprints (about 14 weeks).

## Problem and solution

### The problem

![Limitations of the existing solutions](docs/images/overview/problem-existing-solutions.png)

A study of the factoring tools already in use found five main limitations:

1. **Overloaded factor:** a single administrator account handled every feature.
2. **No data science or risk management:** nothing helped assess a member's creditworthiness.
3. **Poor communication** between the factor, its staff and the members, with no notifications.
4. **Manual documentation** of contracts and operations.
5. **A complex, unattractive interface.**

### The proposed solution

![XDOPROC Factor proposed solution](docs/images/overview/proposed-solution.png)

XDOPROC Factor answers each of these limitations:

1. **Improved core features** for managing members, contracts, buyers and invoices.
2. **An account manager role**, which takes day-to-day work off the factor.
3. **A dedicated space for members**, so they can manage their own financial activity.
4. **A machine-learning model** that scores each member's solvency.
5. **A notification system**, both in real time and by email.
6. **Real-time dashboards** for every role.

### Objectives

![Objectives and target workflow](docs/images/overview/objectives.png)

1. A **uniform and faster** factoring process, with less workload.
2. **Better interaction** between the parties and better management of financial information.
3. **Precise solvency evaluation** and **efficient decision-making**.

### Future work

![Future evolution of the platform](docs/images/overview/future-work.png)

The diagram shows how the platform could grow. New parts are in orange: a buyer space, two-way communication, online financing and new collaboration tools.

1. **Richer dashboards**, with live correlation charts.
2. **A better prediction model**, tuned to lower the average error (MAE) further.
3. **Online financing**, so approved requests can be paid securely on the platform.
4. **A dedicated space for buyers**, to speed up transactions between members and their customers.
5. **New collaboration tools**, such as built-in chat and video meetings (Zoom-style) between members, account managers and the factor.

## Features

**Accounts and contracts**
- Secure login with a separate space for each role
- Member registration in 3 steps: personal info, business and legal info (including RIB validation by country), then account setup. Login details are sent by email automatically.
- A contract generator with multiple steps and an **electronic signature** canvas, plus contracts that can be printed
- A daily scheduled job (`node-cron`) that ends expired contracts and turns off the matching accounts

**Members' daily operations**
- Full management of buyers and invoices (paid, unpaid, paid late)
- Financing requests you can **submit, edit, cancel and restore**, with live status tracking
- Complaints, with replies from the assigned account manager
- A calendar of events (FullCalendar) for due dates and contract reviews

**Decision support**
- **Solvency evaluation**: 16 financial indicators are computed from the member's history and sent to a Flask micro-service. It returns a **credit score**, a FICO-style category and a suggested decision.
- **Real-time notifications** through Socket.IO, plus email notifications (Nodemailer) when a request is accepted, rejected or cancelled
- **Real-time dashboards** with KPIs tailored to each role (Chart.js and MUI X Charts)

## Architecture

The project uses MVC on the backend and a client-server setup with a separate machine-learning micro-service.

```mermaid
flowchart LR
    U[Browser<br/>React + MUI] -- REST API --> API[Node.js · Express]
    U <-- WebSocket --> IO[Socket.IO<br/>notifications & live KPIs]
    API --- IO
    API -- Prisma ORM --> DB[(Microsoft<br/>SQL Server)]
    API -- prediction request --> ML[Flask micro-service<br/>credit-score model]
    API -- SMTP --> MAIL[Nodemailer]
    API -. node-cron .-> DB
```

| Layer | Technology |
|---|---|
| Frontend | React 18, Material UI 5, MUI X Data Grid and Charts, Chart.js, FullCalendar, React Hook Form, react-signature-canvas, react-to-print |
| Backend | Node.js, Express 4, Prisma 5, JSON Web Tokens, bcrypt, Socket.IO 4, Nodemailer, node-cron |
| Database | Microsoft SQL Server |
| Machine learning | Python, Flask, scikit-learn, pandas, joblib |
| Tooling | VS Code, Jupyter, Postman, draw.io, Photoshop, Git and GitHub, Trello, Microsoft Teams |

![Technologies and development tools](docs/images/slides/technologies.png)

More detail is in [docs/architecture.md](docs/architecture.md) and [docs/business-process.md](docs/business-process.md).

## Credit-scoring model

The credit score comes from a **multiple linear regression** trained on a synthetic dataset of 5,000 member profiles:

$$\text{Score} = \beta_0 + \sum_{i=1}^{16} \beta_i X_i + \varepsilon$$

The 16 features describe the member's financial behaviour at the moment a request is submitted. They include paid, unpaid and late invoices, total invoice amount, accepted and rejected requests, active and inactive buyers, years in business, contract type, business sector, and the amount requested.

| Metric | Value |
|---|---|
| R² | **0.976** |
| MAE | **8.75** points (about 1.75 % of the 350-850 range) |
| RMSE | 10.46 |
| MSE | 109.32 |

The predicted score is mapped to a category, which drives the suggested decision:

| Score | < 580 | 580-669 | 670-739 | 740-798 | ≥ 799 |
|---|---|---|---|---|---|
| Category | Poor (*Mauvais*) → **rejected** | Fair (*Équitable*) | Good (*Bien*) | Very good (*Très bon*) | Exceptional |

 The full write-up (indicators, evaluation and a worked example) is in [docs/ml-model.md](docs/ml-model.md).

## Screenshots

| Factor dashboard | Account manager dashboard |
|---|---|
| ![Factor dashboard](docs/images/screenshots/dashboard-factor.jpg) | ![Account manager dashboard](docs/images/screenshots/dashboard-account-manager-1.jpg) |
| **Member dashboard** | **Solvency evaluation (ML score)** |
| ![Member dashboard](docs/images/screenshots/dashboard-member-1.jpg) | ![Solvency evaluation](docs/images/screenshots/sprint5-solvency-evaluation.jpg) |
| **Contract generator with e-signature** | **Financing requests** |
| ![Contract signature](docs/images/screenshots/sprint1-contract-signature.png) | ![Financial requests](docs/images/screenshots/sprint3-financial-requests.png) |

All the screens, grouped by sprint, are in [docs/screenshots.md](docs/screenshots.md).

> The interface is in French, as the platform was built for a Tunisian factoring context. Personal details in the screenshots are blurred.

## Documentation

| Document | Contents |
|---|---|
| [Report excerpt (FR, PDF)](docs/report/XDOPROC-Factor-Report-Excerpt-FR.pdf) | The first 13 pages of the final report: cover, dedications, acknowledgements, table of contents, lists of figures and tables, and general introduction. The full report is available on request. |
| [Presentation highlights (FR, PDF)](docs/presentation/XDOPROC-Factor-Presentation-Highlights.pdf) | 16 key slides from the final defense: context, problem, solution, objectives, architecture, ML evaluation and integration, conclusion and future work. The full 42-slide deck is available on request. |
| [Architecture](docs/architecture.md) | Logical and physical architecture, deployment diagram, request flow |
| [Business process](docs/business-process.md) | Actors, key concepts, onboarding to financing, life of a financing request |
| [ML model](docs/ml-model.md) | Indicators and their influence, evaluation, integration |
| [Agile / Scrum](docs/agile-scrum.md) | Sprint plan, Scrum boards, burndown charts |
| [Product backlog](docs/product-backlog.md) | All 46 user stories |
| [Screenshots](docs/screenshots.md) | Every screen, sprint by sprint |

## About this repository

This repository **presents** the project: its goals, design, architecture, machine-learning model, agile process and screens, along with highlights from the defense slides and an excerpt of the final report. **The source code is not published here.** The full final report (177 pages, in French) and the complete presentation are available on request.

The credit model was trained on **synthetic** data, so the scores shown are for demonstration only.

## My role and what I learned

I was the **development team** of this project: I took it from requirements to a working platform, working with the host company as Product Owner and with my two supervisors as Scrum Masters.

**What I built**
- **Analysis and design:** requirements, actors, product backlog (46 user stories) and UML design (use-case, class, sequence and deployment diagrams) for each sprint.
- **Full-stack development:** the React and Material UI interface for the three roles, and the Node.js, Express and Prisma REST API with SQL Server.
- **Real-time features:** notifications and live dashboards with Socket.IO, and automatic emails with Nodemailer.
- **Machine learning:** the credit-scoring model (multiple linear regression, R² 0.976), served through a Flask micro-service and integrated into the evaluation workflow.
- **Business intelligence:** dashboards and KPIs adapted to each role.
- **Project management:** 6 Scrum sprints tracked on Trello with sprint backlogs and burndown charts.

**What I learned**
- Turning a real business domain, factoring, into a clear data model and user flows.
- Taking an ML model from a notebook to a production-style service that a web app calls in real time.
- Designing secure, role-based access (hashed passwords, signed session tokens, protected routes).
- Delivering in short iterations and adjusting the plan with stakeholder feedback.

## Author

**Houssem Eddine Chaouch**, Bachelor in Business Computing (Business Intelligence), ISG Sousse

Academic supervisor: Dr. Zouhour Nabli · Professional supervisor: M. Selim Jouini

To request the full report or the complete presentation, or to talk about the project:

[![Portfolio](https://img.shields.io/badge/Portfolio-houssemeddinechaouch.me-223884?style=for-the-badge&logo=googlechrome&logoColor=white)](https://houssemeddinechaouch.me)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Houssem%20Eddine%20Chaouch-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/chaouch-houssem-eddine-/)
[![Email](https://img.shields.io/badge/Email-chaouch.eddinehoussem%40gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:chaouch.eddinehoussem@gmail.com)

## Copyright

© 2024 Houssem Eddine Chaouch. All rights reserved. This repository is shared for viewing only: no part of it (text, diagrams, screenshots, slides or report excerpt) may be copied, reused or published without written permission. See [LICENSE](LICENSE).

---

<details>
<summary>Résumé en français</summary>

**XDOPROC Factor** est une application web de gestion de l'affacturage et d'évaluation de la solvabilité, réalisée dans le cadre d'un projet de fin d'études (Licence en Informatique de Gestion, spécialité Business Intelligence, ISG Sousse, 2023-2024).

La plateforme réunit trois acteurs : le **Facteur** (inscription des adhérents, génération et signature des contrats, gestion des chargés de compte), le **Chargé de compte** (évaluation des demandes de financement grâce à un modèle de régression linéaire multiple, réponse aux réclamations) et l'**Adhérent** (gestion des acheteurs, des factures, des demandes financières et des réclamations). Elle intègre des notifications en temps réel (Socket.IO), des e-mails automatiques et des tableaux de bord pour chaque acteur.

Stack : React, Material UI, Node.js/Express, Prisma, SQL Server, Socket.IO, Flask et scikit-learn. Le projet a été mené avec Scrum en 6 sprints. Ce dépôt présente le projet (le code source n'est pas publié). Une sélection des diapositives de soutenance et un extrait du rapport (de la page de garde à l'introduction générale) se trouvent dans le dossier [`docs/`](docs/) ; le rapport complet et la présentation intégrale sont disponibles sur demande.
</details>
