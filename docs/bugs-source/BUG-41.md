# BUG-41 · Account forms can get stuck before submitting

## In plain language

Sign-in and other account forms can stop at Please wait without completing.

## Technical details

In ordinary authentication mode, submitting the sign-in, registration, password recovery, or new-password form stops before sending a request. The error message element is outside the form, but the submit handler searches inside it and throws after disabling the button. Each affected form stayed on **Please wait…** in the harness.

**Evidence in the original audit** · **High** · Frontend harness confirmed

[Original audit](../audit/audit-results.md) · [Authentication markup](../../public/app.js#L90) · [submit handler](../../public/app.js#L352)
