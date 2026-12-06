<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/banner-dark.svg">
  <img src="docs/assets/banner-light.svg" width="100%" alt="Smart Matching: service marketplace with LLM-ranked matching">
</picture>

**[Overview](#overview) · [Architecture](#architecture) · [Branches](#where-the-code-lives) · [Run it](#run-it) · [API](#api-main-branch) · [Limitations](#limitations)**

> **My role:** team project. My work: the React Native mobile app, a first skeleton of the admin web app, and the voice-request flow with its small transcription backend. Teammates built the main API and the matching engine.

## Overview

Finding a home-service provider usually means calling around. Smart Matching lets a client describe a job (by form or by voice), and matches it with approved providers. Three roles: client, provider and administrator. The project was ranked first among MedTech senior projects.

## Architecture

```mermaid
flowchart LR
    M["Mobile app<br/>Expo · React Native · TypeScript"] -->|REST| API["App service<br/>Express"]
    ADM["Admin web<br/>React · Vite"] --> API
    API --> DB[("MongoDB")]
    API --> C["Cloudinary<br/>uploads"]
    M -->|audio| V["Voice backend<br/>Express"] --> T["AssemblyAI<br/>transcription"]
    API -.->|"final branch"| G["Gemini<br/>provider ranking"]
```

## Where the code lives

The branches of this repository diverged during the project and have not been reconciled:

| Branch | Contents |
|---|---|
| `main` | Mobile app, admin web, voice backend, API for accounts, profiles and service requests |
| [`final`](../../tree/final) | Team's integrated version, including job and match handling and Gemini-based provider ranking |
| `matching-model` | Experimental CatBoost ranking demo on synthetic data; not integrated into the app |

## Project layout

| Path | Purpose |
|---|---|
| `frontend-mobile/` | Client and provider app, including voice requests |
| `frontend-admin/` | Administrator dashboard |
| `App-Service/` | Main REST API |
| `voice-test-backend/` | Transcription and request parsing ([details](voice-test-backend/README.md)) |
| `docs/diagrams/` | Deployment diagram (PlantUML) |

## Run it

Requirements: Node.js, npm, and MongoDB for the API. Each part runs on its own.

```bash
cd App-Service && npm ci && cp .env.example .env && npm run dev
```

```bash
cd frontend-admin && npm ci && npm run dev
```

```bash
cd frontend-mobile && npm ci && cp .env.example .env && npm start
```

```bash
cd voice-test-backend && npm ci && cp .env.example .env && npm run dev
```

The mobile app can run without any backend: its services have mock implementations, selected through the variables in [`frontend-mobile/.env.example`](frontend-mobile/.env.example).

## API (main branch)

| Area | Endpoints |
|---|---|
| Accounts | `POST /user/register` · `POST /user/login` · `POST /user/logout` |
| Profile | `PATCH /profile` and photo update |
| Service requests | `POST, GET /service-requests` · `GET, DELETE /service-requests/:id` · `PUT /service-requests/:id/status` |
| Administration | `GET /admin` · `GET /admin/providers` · `GET /admin/clients` · `GET /admin/:id` · `PATCH /admin/provider/:id/approve` · `PATCH /admin/provider/:id/reject` |

## Limitations

- No automated tests or CI yet.
- `main` does not contain the matching engine (see the branch table).
- Parts of the mobile and admin apps use mock data.
- `EXPO_PUBLIC_*` variables are bundled into the app, so a Gemini key set there is readable by users. Keep model keys on a server.
