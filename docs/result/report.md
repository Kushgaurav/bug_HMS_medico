Of 25 bugs verified twice on live Vercel, five are detailed below.

**Expired medicine is dispensed** (Pharmacy, Dispensing)  
1) Create an expired QA medicine with five units. 2) Dispense one unit to a QA patient.  
**Expected** Rejection and unchanged stock. **Actual** The dispense saved and stock fell to four.

**A second prescription removes the first** (Medical records)  
1) Add a prescription to a fresh QA visit. 2) Reopen and confirm it. 3) Add another prescription and reopen.  
**Expected** Both prescriptions remain. **Actual** Only the second remained after two successful saves.

**Visit orders are missing from Laboratory** (Medical records, Add lab order)  
1) Add a test to a fresh QA visit. 2) Reopen the visit and check the same patient's Laboratory queue.  
**Expected** The order appears in both places. **Actual** The visit retained the order, but the queue omitted it.

**One receipt counts twice** (Billing, Record payment)  
1) On a QA invoice for 100, record a manual payment of 25. 2) Repeat it with the same reference.  
**Expected** One ledger entry and 75 due. **Actual** Two entries and 50 due.

**Invoice total ignores quantity** (Billing, Create invoice)  
1) Create a QA invoice with quantity three and unit price 50. 2) Save and reopen it.  
**Expected** The line amount, total and balance are 150. **Actual** Each was 50.

Additional findings are documented in [this repository](https://github.com/Kushgaurav/bug_HMS_medico) in the [live Vercel](../bugs-vercel/) and [source and local](../bugs-source/) folders.
