# Orienta — Frontend

Orienta is a career-orientation platform that helps students discover study specialties that match their interests. Users complete a RIASEC interest assessment, receive personalized specialty recommendations, and follow gamified learning paths with XP, levels and badges. This repository contains the web client, a single-page application built with React and Vite that consumes the Orienta REST API.

## Screenshots

### Landing page

![Landing page](docs/screenshots/landing.png)

### Dashboard

![Dashboard](docs/screenshots/dashboard.png)

### Career recommendations

![Career recommendations](docs/screenshots/recommendations.png)

### Specialties catalog

![Specialties catalog](docs/screenshots/specialties.png)

## Tech stack

- **React 19**
- **Vite 8** (dev server and build tool, with `@vitejs/plugin-react`)
- **Material UI (MUI) 9** with Emotion and MUI Icons
- **React Router 7** for client-side routing, including protected routes
- **Axios** for API calls, with a JWT bearer-token interceptor
- **Oxlint** for linting

## Key features

- **Landing page** presenting the platform.
- **Authentication** — registration and login pages; the JWT returned by the API is stored and attached to requests automatically, and expired sessions redirect back to the login page.
- **Onboarding** — guided first-run flow for new users.
- **RIASEC assessment** — interactive interest test with a dedicated results page.
- **Personalized recommendations** — ranked specialties with match scores from the backend recommendation engine.
- **Specialties catalog** — browse specialties and open a detail page for each one.
- **Learning paths** — step-by-step path view with progress tracking.
- **Dashboard & profile** — overview of progress, XP and badges, plus profile management.

## Project structure

```text
src/
├── api/          Axios instance and API service modules (auth, assessment,
│                 recommendations, specialties, learning paths, gamification…)
├── components/   Shared UI components (layout, protected route, dialogs…)
├── context/      React context providers (authentication)
├── pages/        Route pages (landing, login, dashboard, assessment,
│                 recommendations, specialties, learning path, profile…)
└── theme/        MUI theme configuration
```

## Getting started

### Prerequisites

- Node.js and npm
- The Orienta backend running locally (see the backend repository below)

### Install and run

```bash
npm install
npm run dev
```

Vite prints the local development URL in the terminal (by default `http://localhost:5173`).

### Backend connection

The API base URL is configured in `src/api/axiosInstance.js` and points to `http://localhost:8081/api` by default, so start the backend first (it listens on port `8081`). If your backend runs elsewhere, update the `baseURL` there.

### Other scripts

```bash
npm run build    # production build
npm run preview  # preview the production build
npm run lint     # run Oxlint
```

## Backend

The REST API for this client lives in the companion repository:
[ORIENTA-BACK-END](https://github.com/othman-khalfaoui/ORIENTA-BACK-END)

## Author

**Othman Khalfaoui** — Software Engineering student at EMSI Casablanca.

- GitHub: [@othman-khalfaoui](https://github.com/othman-khalfaoui)
- LinkedIn: [othman-khalfaoui](https://www.linkedin.com/in/othman-khalfaoui-6a196b278/)
