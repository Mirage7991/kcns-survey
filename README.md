# KCNS multilingual survey — project package

This package contains the three-language survey front end, the source-question data,
Google Apps Script backend, and an optional Cloudflare Worker CORS proxy.

## Included
- `index.html`, `styles.css`, `app.js`: responsive survey website.
- `survey-data.json`: 24 questions and source-based English/Tamil/Malayalam wording.
- `Code.gs`: Google Sheets backend with `Responses`, `Questions`, `Dashboard`, `Settings`.
- `worker.js`: optional CORS proxy for GitHub Pages → Apps Script communication.

## Important before publishing
This is a deployment-ready starting package, **not a live published survey**. It has not been connected to your Google account or GitHub account. You must configure and test the backend before sharing the link.

The Apps Script endpoint may not accept browser cross-origin requests directly from GitHub Pages. The included Worker is the recommended bridge. Deploy it and set its `GAS_URL` environment variable to your Apps Script web-app URL. Configure `app.js` to use the Worker URL by adding this line in the browser console during testing:
`localStorage.setItem('kcns-api-url','YOUR_WORKER_URL')`
For a permanent configuration, replace the `localStorage.getItem('kcns-api-url')` calls in `app.js` with your Worker URL constant.

## Setup sequence
1. Create a new Google Spreadsheet and keep it private.
2. Open Extensions → Apps Script. Replace the editor contents with `Code.gs`.
3. Save, select `setup`, and run it. Authorize the script. It creates the four tabs.
4. Populate the `Questions` tab from `survey-data.json`. This initial front end reads the bundled JSON file; the Questions tab is the intended administrative source for future dynamic editing. Dynamic sheet-to-site question syncing must be completed and tested before relying on live edits.
5. Deploy Apps Script as a Web App, executing as you, with access set to Anyone. Keep the spreadsheet itself private. Do not share its URL.
6. Deploy `worker.js` as a Cloudflare Worker; set environment variable `GAS_URL` to the Apps Script web-app URL.
7. Put `index.html`, `styles.css`, `app.js`, and `survey-data.json` in a GitHub repository. Enable GitHub Pages.
8. Set the Worker URL in `app.js` as described above.
9. Test on desktop and mobile before public release.

## Critical limitations to resolve/test before public launch
- `Questions` tab currently has its header and management structure, but `app.js` loads the bundled `survey-data.json`. Editing the sheet alone will not yet update the public questionnaire. A later integration step is required to make the Questions tab authoritative.
- The browser-side validation is implemented for required fields, but server-side validation of all 24 required/conditional questions and answer options must be added before production. Do not treat client validation as security.
- The backend has a basic duplicate token cache. Cache expiry is six hours; robust long-term idempotency should use a dedicated submission-token column or hidden ledger sheet.
- Daily backup automation, PDF export, survey close-date enforcement, and the private dashboard charts are planned but not yet implemented in this starter package.
- Draft answers are saved in local browser storage with a 7-day expiry. This is not encrypted and should not be used on shared/public devices. The draft is cleared after a confirmed submission.
- No system can guarantee 100% anonymity or zero spam. The public API endpoint requires rate limiting and monitoring.
- The reference serial counter is stored in Settings and protected by a script lock; verify it with concurrent submission tests before launch.
- The public total counter currently reports response rows; ensure only validated submissions are recorded.

## Survey rules captured
- Sections A (Q1–Q15), B (Q16–Q18), C (Q19–Q24).
- Q1, Q3, Q4, Q7–Q10, Q14, Q20 and Q24 are optional; the other questions are required.
- Q7 appears when Q6 = Yes. Q20 appears when Q19 = Yes.
- Q6 has the user-approved consistent current-residence meaning in all three languages.
- Q7 and Q20 are optional even when shown.
- No required mobile number, email or house address.
- Main language selection: English, Tamil, Malayalam; per-question language switch is included.
- Ref format: `KCNS-000001`.

### Question input types

The survey renderer supports these question types in `survey-data.json` / the planned `Questions` configuration:

- `dropdown` — single answer from a compact drop-down list.
- `select` — legacy alias for `dropdown` (existing questions continue to work).
- `select_other` — drop-down with a final “Other” option and a follow-up text field.
- `radio` — choose one visible option.
- `checkbox` — choose one or more options.
- `text` — short written answer.
- `textarea` — longer written answer.

For a dropdown, provide the choices under `options.en`, `options.ta`, and `options.ml` in the same order. The selected label is currently stored as the answer. Use equivalent translations for each language. In the Questions sheet, set the `Type` cell to `dropdown` when this format is wanted.

Note: the current public page reads `survey-data.json`; editing the Questions sheet alone will not update the live page until the planned sheet-to-site synchronization is implemented and tested.
