# BUG-72 · Try again interrupts chart keyboard tabs

## In plain language

Arrow navigation can land on an error retry button where it should move to the next chart tab.

## Technical details

A temporary patient-chart error adds a Try again button that participates in tab arrow navigation. Pressing Right Arrow on the last chart tab moved focus to the retry button instead of wrapping to the first tab. The retry then replaces the error panel.

**Evidence in the original audit** · Low · Frontend harness confirmed

[Original audit](../audit/audit-results.md) · [Chart retry rendering](../../public/workspace.js#L119) · [tab keyboard handler](../../public/workspace.js#L309)
