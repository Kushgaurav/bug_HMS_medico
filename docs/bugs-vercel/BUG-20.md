# BUG-20 · Reopening a cancelled visit can double-book a clinician

## In plain language

Putting a cancelled visit back on the schedule can reserve a time already taken.

## Technical details

**Page** · Appointments → Update visit status

**Evidence** · Two independent live API workflows using separate QA clinicians and dates. All writes were sequential. [Live page](https://hms-medico-77w5.vercel.app/#appointments)

### Reproduction

1. Create and cancel a QA visit from 10:00 to 10:30.
2. Book the same QA clinician from 10:15 to 10:45.
3. Return the cancelled visit to Scheduled and reopen both appointments.

**Expected** · Restoring the cancelled appointment is rejected because the occupied slot overlaps it.

**Actual** · The restoration succeeded. Both appointments reread as Scheduled for the same clinician.

### Verification

- **Run 1** · On 28 December 2026, creation and cancellation succeeded. Restoration returned HTTP 200 and both overlapping slots were stored as Scheduled.
- **Run 2** · On 30 December 2026, a different QA clinician and date produced the same result.
