# Rapidmate | Product and business operations
**Harshit Kumar · Product & Growth Intern · MBA, IIT (ISM) Dhanbad**

How should a delivery platform explain a price that can change after courier assignment? And how can an operations team tell what a customer still owes?

I worked with engineering on user stories, product requirements, checkout and payment flows, and invoice design. This portfolio reconstructs selected decisions using fictional data. The demo combines two workflows for illustration. It does not process payments or issue real invoices.

## Product requirements and acceptance criteria

I used these documents to turn operational questions into rules that engineers and testers could verify. Each link downloads the original Word document.

### [Stripe payments · User stories and acceptance criteria](https://github.com/harshitkumar5681-boop/Rapidmate_work_portfolio/raw/refs/heads/main/requirements/Stripe-User-Stories-and-Acceptance-Criteria.docx)

**What if Stripe sends the same payment confirmation twice?** AC-1.5 uses the event ID to recognise a retry and process the payment once. AC-3.13 covers a different case where the enterprise makes a partial payment and the outstanding balance must remain visible.

This version ties courier settlement to invoice payment. [How the design evolved](#how-the-design-evolved) explains the later move to weekly payouts.

### [Multi-drop tracking · Product requirements document](https://github.com/harshitkumar5681-boop/Rapidmate_work_portfolio/raw/refs/heads/main/requirements/Multi-Drop-Tracking-PRD.docx)

**What should the third recipient see while the courier is at the first stop?** Each recipient gets an individual tracking link when the courier is assigned. Waiting recipients can check their estimated arrival time without seeing the courier’s live location or another customer’s details. The live map becomes available when their delivery leg is active.

### [Order assignment · Competitor analysis and product requirements](https://github.com/harshitkumar5681-boop/Rapidmate_work_portfolio/raw/refs/heads/main/requirements/Order-Assignment-and-Competitor-Analysis.docx)

**Who gets the order when two couriers are equally close?** I reviewed public material from Uber, Zomato and Rapido, then proposed a tie-break rule for Rapidmate based on recent workload and time since the last assignment. If two couriers accept simultaneously, the server must award the order to only one. The document distinguishes published competitor practices from my proposed rules.

## Team coordination

I used Notion and Microsoft Planner to coordinate the team’s work and track tasks alongside my product requirements and prototype work.

## Interactive demo · Admin billing prototype V2.7

[**Download the main prototype**](https://github.com/harshitkumar5681-boop/Rapidmate_work_portfolio/raw/refs/heads/main/Rapidmate_Admin_Prototype_V2_7.html) · [View HTML source](Rapidmate_Admin_Prototype_V2_7.html)

Open the downloaded HTML file in a browser. The demo uses fictional records and simulates billing actions locally.

1. Select **Create Billing Run** and keep Maison Express and the default weekly period.
2. Choose **Review invoice drafts**. Seven services produce four invoice drafts because the system groups charges by supplier, service type and tax treatment.
3. Use **Preview** to trace an invoice back to the underlying services. Confirm the validation checkbox, then select **Confirm & Issue**.
4. Inspect the statement. It brings separate invoices together for the customer. Repeat the same billing run to check that issued services stay out of the next batch.

## Stripe workflows · Why the business rules matter

[**Payment flowchart · Pay Now and Pay Later**](workflows/Payment-Flowchart.pdf) · [**Delivery partner onboarding and payouts**](workflows/DP-Flowcharts.pdf)

The design separates three questions. Can the booking proceed? Has the customer paid? Has the courier received the money? A completed delivery can still have an unpaid invoice or a failed bank payout.

| Decision | Business rule | Why it matters |
| --- | --- | --- |
| Pay Now · page 1 | Confirm the order after payment succeeds. A failed attempt returns to payment recovery. | A declined payment should not trigger dispatch. |
| Pay Later · page 2 | Allow an eligible enterprise to book with payment pending. Invoice after completion. | An agreed credit period should not block delivery. |
| Courier verification | Activate the courier after approval. Route missing documents back for correction. | The courier needs a clear path to become eligible for work. |
| Transfer and payout | Track the connected account balance separately from bank credit. | A transfer to the courier balance can succeed while a bank payout fails. |
| Failed payout | Identify the cause, correct the details or escalate for review, then retry the payout. | Retrying a bank payout should never generate a second earnings credit. |

### How the design evolved

The original Pay Later diagram waits for the customer to pay before transferring courier earnings. It leaves overdue invoices open for discussion. That creates a problem if a customer pays late. Should the courier have to wait?

The later design schedules eligible courier payouts weekly, independently of enterprise collections. If a customer pays only part of an invoice, the remaining balance stays open while the courier follows the weekly schedule. This protects payout predictability and requires the platform to fund the gap and track overdue balances.

The PDFs preserve the original design. The splits, payment terms and payout intervals are illustrative and vary across iterations. These prototypes do not connect to a live Stripe account.

## Secondary demo · Checkout and partial payments

[Open index.html](index.html), choose **Download raw file**, then open the downloaded file in a browser. No installation or account is required.

1. Start with an unassigned courier. The order shows €10 before tax and the invoice button stays disabled.
2. Choose **Assigned · VAT applies** and issue the sample €12 invoice.
3. Record €5. The balance drops to €7. Try entering €8, then pay €7 to settle it.
4. Reset and choose the exempt courier to see why the same order now totals €10.40.

All figures and tax assumptions are illustrative. Changes stay in the browser until reset or refresh.

## 01 · Checkout transparency

**Problem.** A buyer can mistake a pre-tax estimate for the final charge. Showing a single total too early makes a later adjustment difficult to explain.

**Decision.** Separate the delivery and service amounts, label pending tax explicitly, and show the final amount once the missing information is known. In the demo, issuing the invoice locks that amount.

**How I would evaluate it.** Compare checkout completion and price-related support contacts per 1,000 orders before and after the change. Segment by whether the courier was known at checkout.

## 02 · Enterprise billing and reconciliation

**Problem.** A completed delivery, an issued invoice and a received payment are three different events. Treating any one as proof of the others can obscure outstanding balances.

**Design.** Keep delivery records traceable to invoice lines. For consolidated billing, let the reviewer inspect the underlying orders. Record each payment against the invoice and calculate the balance in cents.

| Event | Expected behaviour |
| --- | --- |
| Invoice issued | Full amount remains outstanding |
| Partial payment | Preserve the payment history and show the balance |
| Amount exceeds balance | Reject the entry without changing the ledger |
| Final payment | Mark paid and disable further entries |

**How I would evaluate it.** Track reconciliation time and the share of invoices requiring manual correction.

## 03 · Payment recovery

I mapped success and failure scenarios for a Stripe payment integration. A key design question was what the customer should see when confirmation is delayed.

| Scenario | Proposed customer experience | Verification |
| --- | --- | --- |
| Payment confirmed | Show a receipt | Match the payment to one order |
| Payment declined | Offer another attempt | Keep the order unpaid |
| Confirmation delayed | Show a pending state | Check the previous attempt before retrying |
| Duplicate confirmation | Keep the existing receipt | Verify only one payment was recorded |

## 04 · Fleet pricing

A useful boundary test for a distance-based quote is to compare the price just below, exactly at and just above the included distance. A small increase in distance should never make the trip cheaper under a non-decreasing tariff.

For a fictional €6 base covering 2 km and €1 per additional kilometre, the quotes at 1.99, 2.00 and 2.01 km are €6.00, €6.00 and €6.01. I would repeat this check for each vehicle type and customer rate card.

---

These are portfolio examples. Evaluation metrics are proposed measures, not reported business results. Original company documents and customer records are excluded.
