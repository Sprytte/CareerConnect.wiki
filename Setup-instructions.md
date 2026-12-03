# Local setup

## Prerequisites

- Java 17 and the Gradle wrapper included with the backend.
- Node.js 22 and npm, matching the frontend test job in CI. Use an up-to-date Node 22 release supported by the project’s Vite version.
- The team’s Auth0 development configuration for signing in.
- A Gemini API key for the two AI features. Working email notifications also need the team’s SMTP configuration.

Run these commands from the root of a local checkout in two PowerShell terminals.

## Backend

```powershell
Set-Location CareerContactAPI
.\gradlew.bat bootRun
```

The API listens at `http://localhost:8080`. The local SQLite configuration uses `db.sqlite3` relative to the backend directory. Résumé files are stored separately using the configured `resume.storage-path`. Use the team’s local demo data and keep local uploads and database changes out of commits.

For registration and login, configure the same Auth0 issuer and OAuth client on the backend that the demo tenant expects. The frontend and backend use ports `3000` and `8080` by default. The OAuth registration in this project is named `okta`. With the default Spring callback path the local callback is `http://localhost:8080/login/oauth2/code/okta`. Check the team’s tenant configuration if you use a different origin. Use your local runtime configuration for OAuth client and SMTP credentials.

## Frontend

```powershell
Set-Location frontend
npm ci
npm run dev
```

Open `http://localhost:3000`. The frontend uses `http://localhost:8080` by default. Set `VITE_BACKEND_URL` before starting Vite when the API runs elsewhere.

## Gemini configuration

Set `GEMINI_API_KEY` in the backend process environment before starting Gradle. Set `GEMINI_MODEL` if the team is using a specific model that the development key can access. Both features use this configuration. The browser calls the Spring Boot API and the API calls Gemini. Store the key in the local environment.

Use fictional résumés and postings for demos. Verify the **Resumes → Get AI feedback** and **Find jobs → Find jobs with AI** flows on a job-seeker account. Matching needs open jobs that the account has yet to apply to. See [[AI features]] for errors and behavior when there are no eligible postings.

## Email and verification

In-app notifications and email alerts are visible through different channels. Configure the backend's `spring.mail.*` settings for the team SMTP account when demonstrating email delivery. The in-app notification feed is visible through the header’s notification control.

- Backend tests from `CareerContactAPI`: `./gradlew test` or `.\gradlew.bat test` on Windows.
- Frontend tests from `frontend`: `npm test`. The production frontend build is `npm run build`.
- [Frontend README](https://github.com/Sprytte/CareerConnect/blob/main/frontend/README.md) and [API reference](https://github.com/Sprytte/CareerConnect/blob/main/docs/API.md).
