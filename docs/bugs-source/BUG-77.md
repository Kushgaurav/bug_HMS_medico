# BUG-77 · An availability slot can end before it starts

## In plain language

A reversed time range can be saved without showing whether it is meant to cross midnight.

## Technical details

A weekly availability entry with an end time earlier than its start time saved without warning or an explicit overnight setting. The saved fields cannot distinguish an intended overnight shift from an inverted time entry.

**Evidence in the original audit** · Medium · MongoDB confirmed, overnight policy to review

[Original audit](../audit/audit-results.md) · [Availability validation](../../src/modules/doctors/validators/doctorValidator.js#L29) · [weekly schedule model](../../src/modules/doctors/models/Doctor.js#L3)
