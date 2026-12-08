# BUG-48 · Dashboard shortcuts lose their queue filters

## In plain language

Opening a work queue from the dashboard can show unrelated records.

## Technical details

**View all** in **Pending laboratory work** and **Outstanding invoices** opens an unfiltered module list. Staff following those links can see completed lab work or settled invoices mixed into the destination list.

**Evidence in the original audit** · Medium · Frontend harness confirmed

[Original audit](../audit/audit-results.md) · [Queue link generation](../../public/workspace.js#L240) · [queue filters](../../public/workspace.js#L244)
