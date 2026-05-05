# prosebird-api-tests

API test suite for [Prosebird](https://prosebird.com), a web teleprompter application. Built with Postman and Newman.

I built and shipped Prosebird without a test suite, then came back to add API coverage over a weekend. The goal was to document actual endpoint behavior against existing behavior rather than a written spec. One of the endpoints had more to document than I anticipated.

**[View latest report →](https://rcdvgn.github.io/prosebird-api-tests/)**

## Tested Against

Prosebird [`df5c8ef`](https://github.com/rcdvgn/prosebird/commit/df5c8ef)

![Prosebird script editor](docs/app-screenshot.png)

## Tech stack

| Tool                      | Purpose                                   |
| ------------------------- | ----------------------------------------- |
| Postman                   | Collection authoring and manual execution |
| Newman                    | CLI runner for automated execution        |
| newman-reporter-htmlextra | Rich HTML report generation               |
| GitHub Actions            | CI pipeline (self-hosted runner)          |

## Endpoints covered

| Collection    | Method   | Endpoint                                                      | [SECURITY] |
| ------------- | -------- | ------------------------------------------------------------- | :--------: |
| 1- Auth       | GET      | `/api/auth/check-email`                                       |            |
| 2- Scripts    | POST     | `/api/scripts/create`                                         |     x     |
| 3- Recording  | POST     | `/api/session/init`, `/api/recording/save`                    |     x     |
| 4- Billing    | GET/POST | `/api/stripe/subscription-status`, `/api/stripe/check-limits` |     x     |
| 5- Usage      | GET/POST | `/api/usage`, `/api/usage/report`                             |            |
| 6- Onboarding | POST     | `/api/onboarding/check-exemption`                             |            |

> `[SECURITY]` requests call sensitive endpoints with no `Authorization` header and an arbitrary `userId`. See [Security finding](#security-finding) below.

## How to run

### Prerequisites

```bash
npm install -g newman newman-reporter-htmlextra
```

### Postman (manual)

1. Import `collections/prosebird-api.postman_collection.json`
2. Import `environments/local.postman_environment.json` and select it as the active environment
3. Run the collection or individual folders

### Newman (CLI)

```bash
npm run test:local
```

Report is written to `reports/report.html`.

## CI/CD

The GitHub Actions workflow ([`.github/workflows/api-tests.yml`](.github/workflows/api-tests.yml)) runs on `workflow_dispatch` (manual trigger). Newman requires a live application to test against, so the workflow is designed for a self-hosted runner environment. The HTML report is published to GitHub Pages on every run.

## Security finding

Most Prosebird API endpoints perform no server-side authentication. The browser app requires a Firebase session before reaching these endpoints (client-side enforcement only), but the server trusts whatever `userId` is included in the request body with no token verification. This isn't something I caught during development - Prosebird relies on Firebase client-side auth gating, which works fine for normal usage, but the API layer never independently verifies who it's talking to.

The `[SECURITY]` requests in this collection demonstrate this directly: POST to `/api/scripts/create` with `{ "userId": "{{test_user_id}}" }` and no `Authorization` header; the server creates a script under that account and returns `{ "scriptId": "..." }`. Each `[SECURITY]` assertion documents the expected status (401) versus the actual status (200), that gap is the finding.

The `/api/usage` endpoint is the single exception: it correctly verifies a Firebase ID token via `Authorization: Bearer {idToken}`. Calling it without a token returns 401. The contrast between this endpoint and all others is the clearest illustration of the inconsistency.

## Test plan

[`docs/test-plan.md`](docs/test-plan.md) - formal test plan covering scope, strategy, environment requirements, full test case table, security findings, and risk assessment.

[`docs/bug-report-template.md`](docs/bug-report-template.md) - worked bug report for the `/api/scripts/create` trust boundary finding.

## Report

The full HTML report (per-request timings, assertion results, response bodies) is published to GitHub Pages on every workflow run:

**[View latest report →](https://rcdvgn.github.io/prosebird-api-tests/)**

![Newman HTML report](docs/newman-report-screenshot.png)

### Postman collection

![Postman collection](docs/postman-collection-screenshot.png)
