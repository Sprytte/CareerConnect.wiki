## Frontend architecture

The frontend uses React, TypeScript, and Vite. React Router maps job search, account, résumé, application, and recruiter pages. A shared session provider calls the API for identity and role. Components use this role to show the appropriate navigation and actions, and protected API operations also enforce the role.

## Backend architecture

Spring Boot controllers handle the HTTP contract and the signed-in principal. Services implement workflow rules such as ownership checks, application deadlines, posting eligibility, and response validation. Repository classes persist and query data through Spring Data JPA and SQLite. Uploaded résumé files use server-side storage. Auth0 provides authentication, Google Gemini powers the AI features, and SMTP delivers email notifications.

### Example request path

1. In **Find jobs**, the job seeker selects a saved CV and requests matches.
2. The backend checks the session and résumé ownership, then selects eligible postings from the database.
3. The matcher sends the eligible input to Gemini, validates the returned job IDs and reasons, and returns ranked postings to the frontend.
4. The frontend renders scores, explanations, and the **Save job** and **Apply now** actions.

See [[AI features]] for the behavior and tests, and the [API reference](https://github.com/Sprytte/CareerConnect/blob/main/docs/API.md) for request and response examples.
