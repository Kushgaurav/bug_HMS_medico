# BUG-09 · Back-to-back appointments are rejected

## In plain language

A clinician cannot start a visit exactly when the previous one ends.

## Technical details

**Page** · Appointments → Book appointment

**Evidence** · Live application API with a one-minute-gap control. Both independent runs used clean page state or distinct QA fixtures. [Live page](https://hms-medico-77w5.vercel.app/#appointments)

### Reproduction

1. Book a new QA clinician from 10:00 to 10:20 on a free date.
2. Try a second visit with the same clinician from 10:20 to 10:40.
3. Try 10:21 to 10:40 as a control.

**Expected** · Adjacent, nonoverlapping visits can share a time boundary.

**Actual** · The second booking returned a slot-conflict message. A one-minute gap allowed the booking.

### Verification

- **Run 1** · QA-Suite A on 23 December 2026 rejected 10:20 with HTTP 409 and saved the 10:21 control.
- **Run 2** · QA-Suite B on a separate clinician and date, 25 December 2026, produced the same reject and accept sequence.
