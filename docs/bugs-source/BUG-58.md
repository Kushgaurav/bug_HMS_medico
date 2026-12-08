# BUG-58 · A failed demo setup leaves only some records

## In plain language

Restarting after an interrupted setup can leave the demo missing whole sections of data.

## Technical details

A failed demo seed can leave the system partially populated across restarts. A controlled failure after the patient insert left eight patients and no staff or lab orders. A fresh startup skipped the remaining records because it found patients already present. Running the existing seed routine directly filled the gaps.

**Evidence in the original audit** · Medium · Restart scenario confirmed against MongoDB

[Original audit](../audit/audit-results.md) · [Startup seed guard](../../src/config/db.js#L13) · [seed sequence](../../src/seed/demoData.js#L269) · [patient-only completion check](../../src/seed/demoData.js#L314)
