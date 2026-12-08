# BUG-34 · Changing a lab result can remove its saved note

## In plain language

Replacing a result can erase a note from the previous entry even when nobody asks to remove it.

## Technical details

**Page** · Laboratory → Enter lab result

**Evidence** · Live application API and two independent synthetic runs. [Live page](https://hms-medico-77w5.vercel.app/#lab)

### Reproduction

1. Collect the sample for a fresh QA order. Save a result and a note.
2. Reopen the order to confirm both values.
3. Save a different result without supplying a replacement note, then reopen.

**Expected** · An untouched note remains attached or the previous result and note remain visible as a revision.

**Actual** · The updated result saved successfully and the saved order no longer contained the prior note.

### Verification

- **Run 1** · QA-Suite A verified the first result and note, then saved a replacement with HTTP 200. The note disappeared.
- **Run 2** · QA-Suite B repeated the sequence on another newly created order with the same note loss.
