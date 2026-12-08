# Citizen Safety: Responder Dashboard

The web dashboard for **Citizen Safety**, used by emergency services and administrators to review, validate and act on the incidents, emergencies and alerts that citizens report through the mobile app.

**Live demo:** [citizen-safety.netlify.app](https://citizen-safety.netlify.app/auth/login)

The project was developed as my MSc Cyber Security dissertation, *A Software for Citizen Safety*, at Nottingham Trent University (2025), supervised by Dr Richard Otuka. It was designed with security and privacy built in from the start.

## The Citizen Safety platform

| Repository | Role |
|---|---|
| [citizen-safety_mobile_app](https://github.com/Ridwan-Ahmad-Alli/citizen-safety_mobile_app) | React Native app used by citizens to report incidents and emergencies |
| [citizen-safety_backend](https://github.com/Ridwan-Ahmad-Alli/citizen-safety_backend) | FastAPI and PostgreSQL REST API that stores reports and enforces access control |
| **citizen-safety_admin_web** (this repository) | Angular dashboard used by emergency services and administrators |

## Features

- **Secure sign-in:** login, forgot-password and reset-password pages. Every dashboard page is protected by a route guard, and an HTTP interceptor adds the user's token to each API request.
- **Overview:** counts of pending incidents, dispatched alerts, and validated and rejected reports, with a list of the most recent pending incidents.
- **Incidents:** list and detail views, with actions to validate or reject a report and record the reason.
- **Emergencies:** list and detail views for urgent reports, with validate, action-taken and reject actions.
- **Alerts:** list and detail views, with status changes such as resolved and cool-down.
- **Live map:** a Google Map showing the locations of incidents, alerts and emergencies.
- **Real-time notifications:** new reports appear as they arrive, through a WebSocket connection to the backend.

## Tech stack

- [Angular](https://angular.dev) 19 with standalone components
- Tailwind CSS 4 and Font Awesome
- `@angular/google-maps`
- RxJS
- Hosted on Netlify

## Project structure

```
src/app/auth, login, forgot-password, reset-password   Sign-in pages
src/app/main                     Layout shell with navigation
src/app/dashboard                Overview page
src/app/incident-list, incident-detail
src/app/emergency-list, emergency-detail
src/app/alerts-list, alerts-detail
src/app/map-view                 Live map
src/app/services                 API services (auth, incidents, emergencies, alerts, map, notifications)
src/app/guards/auth.guard.ts     Blocks dashboard pages for signed-out users
src/app/interceptors/            Adds the auth token to requests
src/app/shared                   Modals used across pages
src/environments/                API address per environment
netlify.toml                     Single-page app routing on Netlify
```

## Getting started

You will need Node.js 18 or later and the Angular CLI.

```bash
git clone https://github.com/Ridwan-Ahmad-Alli/citizen-safety_admin_web.git
cd citizen-safety_admin_web
npm install
npm start
```

Open `http://localhost:4200`.

### Pointing the dashboard at a backend

The API address is set in `src/environments/environment.ts` (production) and `src/environments/environment.development.ts` (local development):

```ts
apiUrl: 'https://citizen-safety-backend.onrender.com/api/',
```

To use a backend running on your own computer, change it to `http://localhost:8000/api/`.

### Google Maps key

The map loads the Google Maps JavaScript API from `src/index.html`. Use your own key, restricted in Google Cloud Console to your site's address.

### Production build

```bash
npm run build
```

The output is written to `dist/`. On Netlify, `netlify.toml` sends every route to `index.html` so that page links and refreshes work.

## Security and privacy

- Dashboard pages cannot be opened without signing in.
- The backend checks each user's role, so only emergency services and administrators can validate, reject or act on reports.
- All traffic to the hosted backend uses HTTPS.
- The design follows the principles of the Nigeria Data Protection Act 2023, showing responders only the data they need to act on a report.

## Testing

The system passed all 29 of its functional test cases during the dissertation evaluation. In user acceptance testing with 18 participants, all rated it reliable and 17 (94%) said it served its purpose.

## Author

**Ridwan-Ahmad Opeyemi Alli**, MSc Cyber Security, Nottingham Trent University
GitHub: [@Ridwan-Ahmad-Alli](https://github.com/Ridwan-Ahmad-Alli)
