# RepayFlow domain rules

The money rules every part of RepayFlow follows. When a test surprises me, I check it against this file first.

## 1. Loans

A loan has a principal (the amount borrowed), an APR (yearly interest rate; 0% is allowed and common in buy-now-pay-later), a term in months, and a start date. The first installment is due one month after the start date, not on it.

## 2. Schedules

A loan produces a schedule: one installment per month for the length of the term. Each installment has a due date and three parts: principal, interest and fee. The installment's total is the sum of the three.

## 3. Money

Money is always Decimal, built from a string (Decimal("10.00")), never from a float. Amounts are rounded to two decimal places with half-up rounding. When an amount does not split evenly, the leftover cents go on the last installment, so the parts always add up exactly to the total.

## 4. Payments and allocation

A payment can be smaller than one installment, exactly one installment, or large enough to cover several. Money always goes to the oldest unpaid installment first. Inside each installment it pays the fee first, then interest, then principal. A payment larger than everything still owed is rejected; the customer is never left with a credit.

## 5. Late fees

An installment is late when it is more than 10 days past its due date and still has interest or principal unpaid. Day 10 is free; day 11 is charged. The fee is 5% of the unpaid interest plus principal, capped at 25.00. Each installment gets at most one late fee, ever. The fee is stored as that installment's fee part, so rule 4 makes the next payment clear it first.

## 6. Idempotency

Every payment request carries an idempotency key. If the same request arrives twice (for example, a retry after a timeout), the second call returns the result of the first and charges nothing. If the same key arrives with a different amount or loan, that is a client bug and the request is rejected.

## 7. Payment states

A payment is pending until the outcome is known, then moves to succeeded or failed. A succeeded payment can later move to refunded. Every other move (failed to succeeded, refunded to anything, pending straight to refunded) is an error.

## 8. Ledger

Every change to what the customer owes is recorded as a new ledger entry; entries are never edited or deleted. Amounts are always positive, and the entry's kind decides the direction:

Kind	Effect on what the customer owes
principal_disbursed	increases
interest_accrued	increases
fee_charged	increases
payment_applied	decreases
refund (merchant refund)	decreases

The balance is calculated by adding up the ledger. It is never stored as a field and edited.

Questions I had while reading the rules
Can a payment pay part of a fee? Yes. Allocation takes as much as it can from each part in order, so a small payment may pay only part of the fee.
Does the late fee grow if the installment stays unpaid? No. One fee per installment, charged once.
Is the late fee based on the original amount or what is still unpaid? What is still unpaid (interest plus principal), at the moment it is charged.
What if a customer pays exactly what is owed? Allowed. Only paying more than what is owed is rejected.
Is a 0% loan a special case? Only in that interest is zero; the schedule is just the principal split evenly with split_evenly.
Examples: split_evenly(total, parts)

Splits total into parts amounts that add up exactly to the total. Each part except the last is the total divided by parts, rounded down to the cent; the last part takes whatever is left.

total	parts	expected result	why
100.00	3	33.33, 33.33, 33.34	100 / 3 = 33.333…; the leftover 0.01 goes last
0.01	3	0.00, 0.00, 0.01	a cent cannot be split; two parts are zero and the last gets the cent
10.00	1	10.00	one part is the whole total; checks the function does not break on the simplest case
90.00	3	30.00, 30.00, 30.00	divides evenly; no remainder, the last part is not special
0.10	3	0.03, 0.03, 0.04	remainder of one cent on a small amount
1.00	7	0.14, 0.14, 0.14, 0.14, 0.14, 0.14, 0.16	0.14 × 7 = 0.98; the remainder is two cents, not one, all on the last part
100.00	12	eleven × 8.33, then 8.37	a typical 12-month term; 8.33 × 12 = 99.96, so the last part takes 0.04
100	3	33.33, 33.33, 33.34	an int total is accepted and treated as 100.00
33.335	1	33.34	a total with more than two decimals is rounded half-up first
100.00	0	raises ValueError	zero parts has no sensible answer
100.00	-2	raises ValueError	negative parts makes no sense either
0.1 (a float)	3	raises TypeError	floats are rejected; money is built from strings
