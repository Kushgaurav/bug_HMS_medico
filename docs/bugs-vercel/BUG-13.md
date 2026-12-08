# BUG-13 · Dashboard totals disagree with their directories

## In plain language

The dashboard can show the wrong number of patients and care-team members.

## Technical details

**Page** · Overview → Total patients and Care team

**Evidence** · Live Edge observations in separate clean InPrivate tabs. Compared the status cards with the unfiltered module totals. Both independent runs used clean page state or distinct QA fixtures. [Live page](https://hms-medico-77w5.vercel.app/#overview)

### Reproduction

1. Open Overview and read Total patients and Care team.
2. Open Patients without filters and note the record count.
3. Open Care team without filters and note its record count.

**Expected** · Each card agrees with its corresponding list or explains a different population.

**Actual** · Both cards disagreed with their corresponding list on both passes. The second pass matched the opposite lists exactly.

### Verification

- **Run 1** · Run A displayed 117 patients and 361 care-team members on Overview, versus 361 patient records and 118 care-team records in the lists.
- **Run 2** · Run B displayed 118 patients and 361 care-team members on Overview, versus 361 patient records and 118 care-team records in the lists.
