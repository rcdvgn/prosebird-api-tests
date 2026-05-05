# Test Plan - Prosebird REST API

**Version:** 1.0  
**Date:** 2026-05-03  
**Author:** Ricardo Vigliano  
**Project:** prosebird-api-tests

---

## 1. Overview

Prosebird is a web teleprompter application that lets users write scripts, record takes, and manage their content. This test plan covers black-box API testing of Prosebird's REST endpoints, with a focus on functional validation and identification of authentication deficiencies.

---

## 2. Scope

### In scope

| Collection | Endpoints |
|-----------|-----------|
| Auth | `/api/auth/check-email` |
| Scripts | `/api/scripts/create` |
| Recording | `/api/session/init`, `/api/recording/save` |
| Billing | `/api/stripe/subscription-status`, `/api/stripe/check-limits` |
| Usage | `/api/usage`, `/api/usage/report` |
| Onboarding | `/api/onboarding/check-exemption` |

### Out of scope

- Stripe webhook endpoints (require live Stripe events)
- Firebase Authentication REST API (third-party service)
- Frontend / browser behaviour (covered by `prosebird-e2e`)
- Load and performance testing

---

## 3. Test Strategy

**Black-box REST API testing** using Postman as the authoring environment and Newman as the CLI runner. Each request validates:

1. HTTP status code
2. Response time (< 2000ms default; < 3000ms for Stripe calls; < 5000ms for external API calls)
3. Response body structure and values

**Edge case validation:** Each endpoint is tested with missing or invalid input to verify server-side error handling.

**Security testing:** `[SECURITY]` requests call sensitive write endpoints with no `Authorization` header and an arbitrary `userId`. These cases document the trust boundary violation described in Section 7. They are run against the local (unpatched) version of the application only, never against production.

---

## 4. Test Environment

| Item | Value |
|------|-------|
| Application URL | `http://localhost:3000` |
| Application branch | `main` (unpatched, no server-side token verification) |
| Test runner | Newman + newman-reporter-htmlextra |
| Test account (Pro) | `vigliano.it@gmail.com` |
| Test account (no subscription) | `rrpvigliano@gmail.com` |

---

## 5. Entry and Exit Criteria

**Entry criteria:**
- Prosebird is running on `localhost:3000`
- Newman and newman-reporter-htmlextra are installed globally
- Firebase test accounts are active

**Exit criteria:**
- All functional tests (non-`[SECURITY]`) pass
- All `[SECURITY]` tests fail in the expected way (server returns 200 where 401 is required, this is the documented vulnerability, not a test suite failure)
- HTML report generated and reviewed

---

## 6. Test Cases Summary

### Collection 1: Auth (4 tests)

| # | Name | Method | Input | Expected |
|---|------|--------|-------|----------|
| 1.1 | Check existing email | GET | `email=vigliano.it@gmail.com` | 200, `exists: true` |
| 1.2 | Check new email | GET | `email=api-test-newuser@example.com` | 200, `exists: false` |
| 1.3 | Check invalid email format | GET | `email=invalid` | 200 `{ exists: false }`, endpoint does not validate email format |
| 1.4 | Check empty email | GET | _(no email param)_ | 200 `{ exists: false }`, endpoint does not validate missing param |

### Collection 2: Scripts (4 tests)

| # | Name | Method | Input | Expected |
|---|------|--------|-------|----------|
| 2.1 | Create script | POST | `{ userId }` | 200, `{ scriptId }` |
| 2.2 | Create script (missing userId) | POST | `{}` | 500 (no input validation) |
| 2.3 | Create script (no subscription) | POST | `{ userId: no-sub-uid }` | 403, `{ error: "Subscription required" }` |
| **2.4** | **[SECURITY] Create script (no auth token)** | **POST** | **`{ userId }`, no token** | **Expected: 401. Actual: 200** |

### Collection 3: Recording (4 tests)

| # | Name | Method | Input | Expected |
|---|------|--------|-------|----------|
| 3.1 | Init session | POST | `{ userId }` | 200, returns AssemblyAI token |
| 3.2 | Init session (missing userId) | POST | `{}` | 401 `{ error: "Unauthorized" }`, validation check, not token enforcement |
| 3.3 | Save recording | POST | `{ userId, scriptId, takeData }` | 200, `{ takeId }` |
| **3.4** | **[SECURITY] Init session (no auth token)** | **POST** | **`{ userId }`, no token** | **Expected: 401. Actual: 200** |

### Collection 4 - Billing (5 tests)

| # | Name | Method | Input | Expected |
|---|------|--------|-------|----------|
| 4.1 | Get subscription status | GET | `?userId=` | 200, status + usage |
| 4.2 | Check limits - script type | POST | `{ userId, type: "script" }` | 200, `{ allowed, current, limit }` |
| 4.3 | Check limits - take type | POST | `{ userId, type: "take", fileSize }` | 200, `{ allowed, current, limit }` |
| 4.4 | Check limits - missing type | POST | `{ userId }` | 400 |
| **4.5** | **[SECURITY] Get subscription - another user's UID** | **GET** | **`?userId=other-uid`, no token** | **Expected: 403. Actual: 200** |

### Collection 5 - Usage (3 tests)

| # | Name | Method | Input | Expected |
|---|------|--------|-------|----------|
| 5.1 | Get usage (authenticated) | GET | `Authorization: Bearer {idToken}` | 200, `{ storageBytes, scriptCount, takeCount }` |
| 5.2 | Report usage | POST | `{ userId, seconds: 1 }` | 200, `{ success: true }` |
| 5.3 | Get usage - no auth token | GET | _(no token)_ | **401** (this endpoint correctly enforces server-side verification) |

### Collection 6 - Onboarding (2 tests)

| # | Name | Method | Input | Expected |
|---|------|--------|-------|----------|
| 6.1 | Check exemption - non-exempt email | POST | `{ email }` | 200, `{ exempt: false }` |
| 6.2 | Check exemption - missing body | POST | `{}` | 400 `{ error: "Missing email or userId" }` |

---

## 7. Security Findings

### Finding: Missing server-side authentication on most API endpoints

**Severity:** High  
**Category:** Broken Access Control (OWASP A01:2021)  
**Status:** Open (present in tested version)

#### Description

The majority of Prosebird's API endpoints accept requests containing a `userId` parameter without verifying that the caller holds a valid Firebase ID token for that user. The browser application enforces authentication client-side (users must be signed in before the app calls these endpoints), but the server performs no independent verification.

Any caller who knows a user's Firebase UID (which is not a secret and is obtainable through public client-side JavaScript, the Firebase Console, or the sign-in flow) can impersonate that user at the API layer.

#### Affected endpoints

| Endpoint | Vulnerability |
|---------|--------------|
| `POST /api/scripts/create` | Creates script for arbitrary userId |
| `POST /api/session/init` | Returns AssemblyAI token for arbitrary userId |
| `POST /api/recording/save` | Creates take record for arbitrary userId |
| `GET /api/stripe/subscription-status` | Exposes subscription data for any UID |
| `POST /api/stripe/check-limits` | Exposes usage limits for any UID |
| `POST /api/usage/report` | Increments usage counters for arbitrary userId |
| `POST /api/onboarding/check-exemption` | Queries onboarding state for arbitrary userId |

#### Unaffected endpoint (correct implementation)

`GET /api/usage` verifies `Authorization: Bearer {idToken}` via Firebase Admin SDK. Returns 401 without a valid token. This is the reference implementation for the fix.

#### Steps to reproduce

```
POST /api/scripts/create HTTP/1.1
Host: localhost:3000
Content-Type: application/json

{ "userId": "{{test_user_id}}" }
```

No `Authorization` header. Expected: `401 Unauthorized`. Actual: `200 OK` with `{ "scriptId": "..." }`.

#### Impact

- **Data exposure:** Subscription status, usage metrics, and recording session tokens are accessible for any known UID.
- **Data mutation:** Scripts can be created and recordings can be initiated on behalf of any user.
- **Resource exhaustion:** Attackers can consume AssemblyAI transcription tokens (a paid resource) by repeatedly calling `/api/session/init` with a target user's UID.

#### Recommended fix

Verify the Firebase ID token on all sensitive endpoints using `auth.verifyIdToken(token)` from the Firebase Admin SDK. Extract the `uid` from the verified token; reject any request where the provided `userId` does not match the token's `uid`.

```typescript
const token = req.headers.authorization?.split('Bearer ')[1];
if (!token) return res.status(401).json({ error: 'Unauthorized' });
const decoded = await auth.verifyIdToken(token);
if (decoded.uid !== req.body.userId) return res.status(403).json({ error: 'Forbidden' });
```

The pattern is already implemented in `/api/usage`; applying it to all other endpoints is the fix.

---

## 8. Risk Assessment

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|-----------|
| Test writes leave Firestore data behind | Medium | Low | Cleanup steps in Collections 2 and 3 delete created scripts and takes |
| AssemblyAI token consumed by [SECURITY] test | High | Low (dev env) | Run [SECURITY] cases locally only, never against production |
| Firebase test account credentials exposed | Low | Medium | Credentials in gitignored `.env` file (not committed) |
| Production domain unavailable for CI | High | Low | CI workflow uses self-hosted runner with local instance |
