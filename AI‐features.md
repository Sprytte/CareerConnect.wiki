# AI features

CareerConnect uses Google Gemini for two job-seeker workflows. The Spring Boot backend sends the requests using the model selected by its `GEMINI_MODEL` configuration and a server-side `GEMINI_API_KEY`. See [[Setup instructions]] for the environment configuration.

| Feature | User flow | Output |
| --- | --- | --- |
| Résumé feedback · US-10 | Open **Resumes** and request **AI feedback** on a PDF or DOCX, including a supported résumé already saved to the account. | A summary, strengths, and suggested improvements. |
| AI-assisted job search · US-16 | Open **Find jobs → Find jobs with AI**. Choose a saved CV or upload a new one, then select **Find my matches**. | Up to five ranked postings, each with a score, reasons, and actions to save or apply. |

## Résumé feedback

The API accepts a PDF or DOCX of up to 5 MB. The backend checks ownership for saved files. PDF input is sent as a document and DOCX text is extracted on the server. The Gemini request puts the career-coach instructions in the system field and the résumé in the user content. The reply must match the expected summary, strengths, and improvements fields.

A user can correct an invalid file or try another résumé if a DOCX has no readable text. Provider errors, busy responses, and timeouts have their own error handling. The format check verifies structure. Users should check the content and decide which suggestions fit their experience.

- [Feature PR #100](https://github.com/Sprytte/CareerConnect/pull/100), [saved résumé API](https://github.com/Sprytte/CareerConnect/blob/main/docs/API.md#request-feedback-on-a-saved-resume), and [validation follow-up #106](https://github.com/Sprytte/CareerConnect/issues/106).
- [PR #125](https://github.com/Sprytte/CareerConnect/pull/125) documents the design change, regression tests, and examples from the development check.

## AI job matching

The backend retrieves the account’s chosen CV, the titles of up to ten saved or applied-to jobs as context, and up to forty recent eligible postings. An eligible posting is open, is not archived, and has no existing application from the job seeker. With zero eligible jobs, the API returns an empty result before contacting Gemini.

The Gemini prompt requests a structured list of job IDs, scores, and reasons. The API checks returned IDs against the eligible set, removes repeated entries and entries without reasons, limits scores to 0–100, and sorts the results by score. The UI shows a loading state with **Cancel**, then the matches or a message for an empty result or failure. Match scores express model-estimated fit and may change between runs.

- [Backend PR #139](https://github.com/Sprytte/CareerConnect/pull/139) and [frontend PR #140](https://github.com/Sprytte/CareerConnect/pull/140).
- [Backend matching tests](https://github.com/Sprytte/CareerConnect/tree/main/CareerContactAPI/src/test/java/com/example/careercontactapi/JobMatchingManagement), [frontend matching tests](https://github.com/Sprytte/CareerConnect/blob/main/frontend/tests/jobMatchesView.test.ts), and [manual acceptance evidence #141](https://github.com/Sprytte/CareerConnect/issues/141).

## How we checked the outputs

Automated tests use a stand-in provider for request construction, response parsing, eligibility, and error handling. Browser checks with fictional inputs verify user-visible behavior. In the captured live job-matching run, two relevant postings returned scores of 95 and 85, and the reasons referenced skills in the sample résumé and postings. The [acceptance issue](https://github.com/Sprytte/CareerConnect/issues/141) records which cases were checked by hand.

Both features send the selected résumé content to the configured AI provider. Job matching additionally sends job context. Use fictional fixtures for test and demo runs.
