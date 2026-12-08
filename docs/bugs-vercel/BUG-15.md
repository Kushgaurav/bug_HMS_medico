# BUG-15 · The patient directory starts at Page 0

## In plain language

The first page looks as though it comes before page one.

## Technical details

**Page** · Patients → Unfiltered directory

**Evidence** · Live Edge observations in separate InPrivate page states. Both independent runs used clean page state or distinct QA fixtures. [Live page](https://hms-medico-77w5.vercel.app/#patients)

### Reproduction

1. Start in a clean browser tab.
2. Open the unfiltered Patients directory.
3. Read the pagination label before navigating to the next page.

**Expected** · The first page is labeled Page 1.

**Actual** · The directory labeled its first page Page 0.

### Verification

- **Run 1** · Run A showed 361 records and Page 0.
- **Run 2** · Run B used a separate clean tab and showed Page 0 with Previous disabled and Next enabled.
