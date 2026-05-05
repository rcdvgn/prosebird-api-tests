# Bug Report: Unauthenticated Script Creation via `/api/scripts/create`

**ID:** BUG-001  
**Date:** 2026-05-03  
**Reporter:** Ricardo Vigliano  
**Severity:** High  
**Priority:** High  
**Status:** Open  
**Environment:** Development - `localhost:3000` (main branch, unpatched)

---

## Summary

The `/api/scripts/create` endpoint creates a script under any provided `userId` without verifying that the caller holds a Firebase ID token for that user. A caller who knows any valid Firebase UID can create scripts in another user's account with no authentication.

---

## Steps to reproduce

1. Obtain any valid Firebase UID (e.g., visible in client-side JavaScript, Firebase Console, or Auth response)
2. Send the following request (no `Authorization` header):

```
POST /api/scripts/create HTTP/1.1
Host: localhost:3000
Content-Type: application/json

{ "userId": "<target_uid>" }
```

3. Observe the response

---

## Expected result

**HTTP 401 Unauthorized**

The server should verify the caller's Firebase ID token before taking action. Without a valid token proving ownership of the `userId`, the request should be rejected.

---

## Actual result

**HTTP 200 OK**

```json
{ "scriptId": "<new_script_id>" }
```

The server creates a new script document in Firestore under the target user's account and returns the new script ID.

---

## Evidence

Reproduced by the Newman test case `[SECURITY] Create script - no auth token` in Collection 2 of this suite. The test assertion explicitly documents the discrepancy:

```javascript
pm.test("[SECURITY] Server should require auth token - currently does not", function () {
    // Expected: 401 Unauthorized
    // Actual: 200 OK, server created script for userId with no token verification
    pm.response.to.have.status(200);
    pm.expect(pm.response.json()).to.have.property("scriptId");
});
```

---

## Impact

| Dimension | Detail |
|-----------|--------|
| **Scope** | All Prosebird user accounts |
| **Data mutated** | Firestore `scripts` collection - new documents created without user consent |
| **Auth bypass** | Complete - no token required, only a UID |
| **UID exposure risk** | UIDs are non-secret: visible in client JS, Firestore paths, and Firebase Console |

---

## Root cause

`/api/scripts/create` checks subscription status (via Stripe) but does not verify the caller's identity. The handler trusts the `userId` from the request body at face value. Client-side auth (Firebase session required by the browser app) provides no server-side protection.

Reference: `/api/usage` correctly implements server-side token verification via `auth.verifyIdToken(token)` from Firebase Admin SDK, and returns 401 without a valid token. That pattern is not applied elsewhere.

---

## Recommended fix

```typescript
// In /api/scripts/create handler, before any Firestore writes:
const token = req.headers.authorization?.split('Bearer ')[1];
if (!token) return res.status(401).json({ error: 'Unauthorized' });

const decoded = await auth.verifyIdToken(token);
if (decoded.uid !== req.body.userId) {
  return res.status(403).json({ error: 'Forbidden' });
}
```

Apply the same pattern to: `/api/session/init`, `/api/recording/save`, `/api/stripe/subscription-status`, `/api/stripe/check-limits`, `/api/usage/report`, `/api/onboarding/check-exemption`.

---

## Related

- [`docs/test-plan.md`](test-plan.md) - Section 7: Security Findings
- Newman collection: `Collection 2 - Scripts > [SECURITY] Create script - no auth token`
