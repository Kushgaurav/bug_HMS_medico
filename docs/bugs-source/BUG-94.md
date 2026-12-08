# BUG-94 · Guests see a raw Service status error

## In plain language

Opening Service status while signed out can show a technical message instead of a sign-in prompt.

## Technical details

Guests can open **Service status** from navigation. The page immediately shows the raw authentication error **No token provided**, and its retry leads to the same result. The rest of the guest workspace uses a sign-in prompt.

**Evidence in the original audit** · Low · Frontend harness and authorized-route check confirmed

[Original audit](../audit/audit-results.md) · [Route ordering](../../public/app.js#L103) · [service status error handling](../../public/app.js#L142) · [service access rule](../../src/app.js#L122)
