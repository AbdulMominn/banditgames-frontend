# Bandit Games Frontend

A React and TypeScript web interface for the Bandit Games platform.

## Overview

The application lets players browse games, view profiles, manage friendships and access lobbies. It connects to the platform backend and uses Keycloak for authentication.

## Technology stack

- React and TypeScript
- Vite
- TanStack Query
- Axios
- Keycloak JavaScript adapter
- React Router

## Key features

- Public landing page and authenticated home
- Game catalog and game details
- Player profiles and friendships
- Lobby pages
- Game administration interface

## Architecture

The application lives in `banditgames_frontend/`. Pages compose reusable components, while services handle backend requests. The security context initializes Keycloak and route guards control access to protected pages.

## Local setup

### Prerequisites

- Node.js and npm
- A running Bandit Games backend and Keycloak instance for integrated functionality

From the repository root

```bash
cd banditgames_frontend
npm ci
```

Configure the Vite environment for your local services. The application reads `VITE_BACKEND_URL`, `VITE_KC_URL`, `VITE_KC_REALM` and `VITE_KC_CLIENT_ID`. Keep secrets out of frontend environment variables because values prefixed with `VITE_` can be included in the browser bundle.

## Run

```bash
npm run dev
```

Open the local URL printed by Vite.

## Build and checks

```bash
npm run build
npm run lint
npm run preview
```

The build script checks TypeScript and creates a production build. Preview serves that build locally.

## Project structure

```text
banditgames_frontend/
  src/
    pages/       Route-level views
    components/  Reusable interface components
    context/     Security context
    services/    Backend HTTP integration
    hooks/       React hooks
    model/       TypeScript models
  package.json   Dependencies and scripts
  vite.config.ts Vite configuration
```
