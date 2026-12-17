# Architecture

## Architecture générale de l'application

![General architecture of the application](images/slides/architecture-overview.png)

The general architecture of the application has two levels: the **logical (software) architecture**, which explains how the code is organized, and the **physical (hardware) architecture**, which shows where each part runs and how the servers talk to each other.

### 1. Logical architecture (software): MVC

![Logical architecture: MVC](images/slides/architecture-logical.png)

The application follows the **Model-View-Controller** pattern. The view alerts the controller when an event happens (1). The controller queries the model (2), the model sends back the response (3), and the controller updates the view (4).

| Layer | In this project |
|---|---|
| **Model** | 11 Prisma models mapped to SQL Server. This layer holds the data and keeps it consistent. |
| **Controller** | The controllers hold the business rules (registering members, generating contracts, evaluating requests, computing KPIs). Express routes map HTTP endpoints to controller functions. |
| **View** | The React app. It has one set of pages per role and talks to the API through REST and WebSockets. |

### 2. Physical architecture (hardware)

![Physical architecture: deployment diagram](images/slides/architecture-physical.png)

| Node | Role |
|---|---|
| User PC (browser) | Runs the React single-page app |
| Node.js web server | Express REST API. It also hosts the **Socket.IO** server used for real-time notifications and live dashboard updates. |
| SQL Server | Stores all the data. The API reaches it through Prisma. |
| SMTP server | Sends emails through Nodemailer: login details for new members, and decisions on requests |
| Flask server | Hosts the trained credit-score model and returns a prediction for each evaluation |

```mermaid
flowchart TB
    subgraph Client
        R[React 18 + MUI]
    end
    subgraph "Node.js server"
        E[Express REST API]
        S[Socket.IO server]
        C[node-cron<br/>daily contract check]
    end
    DB[(SQL Server)]
    F[Flask<br/>credit-score model]
    M[SMTP · Nodemailer]
    R -- HTTPS --> E
    R <-- WebSocket --> S
    E -- Prisma --> DB
    C -- Prisma --> DB
    E -- prediction request --> F
    E --> M
```

## Request lifecycle: evaluating a financing request

This is the main flow of the platform. It connects the three roles and the ML service.

```mermaid
sequenceDiagram
    actor A as Member (Adhérent)
    participant W as React app
    participant API as Express API
    participant DB as SQL Server
    participant ML as ML service
    actor C as Account manager
    A->>W: Submit financing request (amount, reason)
    W->>API: submit request
    API->>DB: save request (pending)
    API-->>C: Socket.IO notification
    C->>W: Open the request, click "Évaluer"
    W->>API: evaluate request
    API->>DB: load the member's history
    API->>API: build the 16 features
    API->>ML: send the 16 indicators
    ML-->>API: score, category, suggested decision
    API->>DB: save score, request under evaluation
    API-->>A: Socket.IO notification "en évaluation"
    C->>W: Accept or reject
    W->>API: accept or reject
    API->>DB: save decision
    API-->>A: Socket.IO notification + email
```

## Security

- Passwords are stored as salted hashes, never in plain text.
- Sessions use signed tokens kept in secure cookies, and every protected action checks them.
- Each role only reaches its own space and its own data.
- Secrets such as database and email credentials stay outside the code, in environment configuration.

## Background jobs

A scheduled job runs every night. It marks contracts whose end date has passed as expired. When a member has no active contract left, it turns off their user account.

## Diagrams

| Global use-case diagram | Final class diagram |
|---|---|
| ![Use case](images/diagrams/use-case-global.png) | ![Class diagram](images/diagrams/class-diagram-final.png) |

The diagrams for each sprint are in [`images/diagrams/`](images/diagrams/).
