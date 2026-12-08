# BUG-89 · Spaces around email can interfere with registration

## In plain language

An account can retain invisible spaces in its email address.

## Technical details

API registration accepts an email address with surrounding spaces and stores those spaces. Sign-in with the regular address then rejects the correct password for that account.

**Evidence in the original audit** · Medium · MongoDB confirmed

[Original audit](../audit/audit-results.md) · [Registration and sign-in](../../src/modules/auth/controllers/authController.js#L21) · [account email field](../../src/modules/auth/models/User.js#L4)
