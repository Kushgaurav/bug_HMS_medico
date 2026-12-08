# BUG-63 · Invalid sign-in values can produce a server error

## In plain language

The user can get a generic server failure where the form should tell them what to correct.

## Technical details

A malformed login field can surface as an internal service failure. A numeric password from a synthetic API client returned 500 before the controller could produce normal validation feedback. The production-mode reply was generic.

**Evidence in the original audit** · Medium · MongoDB and HTTP confirmed

[Original audit](../audit/audit-results.md) · [Authentication routes](../../src/modules/auth/routes/authRoutes.js#L7) · [login handler](../../src/modules/auth/controllers/authController.js#L45)
