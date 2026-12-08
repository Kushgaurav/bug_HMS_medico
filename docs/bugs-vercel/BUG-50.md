# BUG-50 · Every service response time shows 0 ms

## In plain language

The status page gives staff no meaningful timing for any of its services.

## Technical details

**Page** · Service status → Response time

**Evidence** · Live Edge observations in two separate browser states. Both independent runs used clean page state or distinct QA fixtures. [Live page](https://hms-medico-77w5.vercel.app/#services)

### Reproduction

1. Open Service status and wait for the service table to finish loading.
2. Read the Response time column for all nine rows.
3. Start a fresh tab and repeat the check.

**Expected** · The column shows measured per-service timings or a marker that no timing is available.

**Actual** · All nine services showed 0 ms on both completed checks.

### Verification

- **Run 1** · Run A opened Service status through navigation. The finished table showed nine online and nine zero timings.
- **Run 2** · Run B opened the same live route in a clean InPrivate tab and again showed nine online and nine zero timings.
