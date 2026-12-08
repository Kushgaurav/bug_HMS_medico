# BUG-45 · Signing out on one browser can disrupt a newer sign-in

## In plain language

Ending an old session can prevent the newer session from renewing.

## Technical details

Signing out from an older browser session can interrupt a newer sign-in on another browser. The newer session continued loading its profile but could no longer renew after the older session signed out. The server clears a credential at the account level for either session.

**Evidence in the original audit** · Medium · MongoDB confirmed

[Original audit](../audit/audit-results.md) · [Sign-in session storage](../../src/modules/auth/controllers/authController.js#L45) · [renewal and sign-out](../../src/modules/auth/controllers/authController.js#L74)
