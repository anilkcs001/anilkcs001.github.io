---
title: GST on a purchase invoice: availment, non-availment and reverse charge, with the exact G/L entries
date: 2026-12-07
type: functional
tags: GST, India, Business Central, Purchase, Finance Basics, Functional, Reverse Charge
summary: One purchase line, five GST cases. No GST, GST with availment, GST with non-availment, and reverse charge with availment and non-availment. For each one, the exact G/L entries Business Central creates, and why.
---

A finance person once asked me a simple question.

"Same service, same vendor, same amount. Why is the expense ₹40,000 in this invoice and ₹47,200 in that invoice?"

I opened the G/L entries and both looked correct. I could not explain why. The answer was one small field on the purchase line: **GST Credit**. It was **Availment** in one invoice and **Non-Availment** in the other.

Then add **reverse charge** on top, and now there are five different patterns for the same ₹40,000 bill. In this post we take one purchase line and post it five times, one case at a time. For each case you will see the exact G/L entries and the reason behind every line.

If you haven't read my earlier post, *What happens when you post a purchase in Business Central?*, don't worry. The only rule you need is this:

- **Plus (+) amount = debit**, **minus (−) = credit**
- For one invoice, the **sum is always zero**

---

## First, two words in simple language

### Availment and non-availment

When you buy something with GST, you paid GST to the vendor. When you sell, you collect GST from your customer and pay it to the government. The government says: "You already paid GST on your purchase, so reduce that from what you pay me." That reduction is **input tax credit**.

- **Availment** = "I am taking the credit." The GST is not my cost. It is something I will get back, so it goes to a **receivable** account.
- **Non-Availment** = "I am not taking the credit." Maybe the law blocks it for this purchase (for example, some items like food and beverages or club membership are blocked, your CA knows the full list). So that GST is my **cost**. It goes into the expense.

That is the whole difference. Credit taken: receivable. Credit not taken: expense.

### Reverse charge (RCM)

Normally the **vendor** collects GST on his bill and pays it to the government.

In reverse charge, the law says: "For this type of purchase, the **buyer** pays the GST directly to the government." So the vendor's bill has **no GST** in it. The vendor gets only the base amount. We take care of the GST ourselves.

Reverse charge applies only for certain services and cases that the government has listed. It does not apply to every unregistered vendor.

---

## The one purchase line we will use

Our company gets printers serviced. The service is ₹40,000 and GST is 18% (9% CGST + 9% SGST, same state). So GST is ₹7,200.

In Business Central, the purchase invoice line is the same in all five cases:

| Field | Value |
|---|---|
| Type | G/L Account |
| No. | Printer Maintenance Expense |
| Quantity | 1 |
| Direct Unit Cost | 40,000 |
| GST Group Code | A service group (for the reverse charge cases, a group that has **Reverse Charge** ticked) |
| HSN/SAC Code | Filled |
| GST Credit | **Availment** or **Non-Availment** |

Only a few things change between the cases: the GST Group, the GST Credit field, and what the vendor writes on his bill.

---

## Case 1: No GST

The vendor is unregistered and it is not a reverse charge case, or the service is exempt. The bill is ₹40,000. Nothing else.

| G/L Account | Amount |
|---|---|
| Printer Maintenance Expense | +40,000 |
| Vendor Payables | −40,000 |

An expense went up (debit). We owe the vendor (credit). That's all.

---

## Case 2: GST with Availment

The vendor is registered. His bill is ₹40,000 + ₹7,200 GST = **₹47,200**. GST Credit = **Availment**.

| G/L Account | Amount |
|---|---|
| Printer Maintenance Expense | +40,000 |
| CGST Receivable | +3,600 |
| SGST Receivable | +3,600 |
| Vendor Payables | −47,200 |

Read it like this:

- **Expense is still ₹40,000.** GST did not make the service costlier for us.
- **CGST and SGST Receivable:** this is the credit we will get. Something we will get is an asset, so it is a debit.
- **Vendor:** we owe him the full bill, ₹47,200, so the full amount is credited.

---

## Case 3: GST with Non-Availment

Same bill, ₹47,200. But GST Credit = **Non-Availment**.

| G/L Account | Amount |
|---|---|
| Printer Maintenance Expense (base amount) | +40,000 |
| Printer Maintenance Expense (CGST) | +3,600 |
| Printer Maintenance Expense (SGST) | +3,600 |
| Vendor Payables | −47,200 |

The vendor is paid the same ₹47,200. But now there are **no receivable lines**, because we are not taking any credit. The GST has nowhere to go except the expense account.

**Important:** BC does not club the amounts. The base and each GST component are posted as **separate G/L entries**, but all of them go to the **same expense account**. So if you look at the G/L entries, you see three lines on the expense account, and the account total is **₹47,200**. The GST lines are not hidden: you can still see how much of the cost is GST.

This is the answer to my finance friend's question. Same bill, but the credit field decided how much stays as cost.

---

## Case 4: Reverse Charge with Availment

Now the vendor's bill has **no GST**. It is only **₹40,000**. We owe the government ₹7,200, and since credit is allowed, we also get ₹7,200 back as credit.

At **invoice posting**:

| G/L Account | Amount |
|---|---|
| Printer Maintenance Expense | +40,000 |
| CGST Receivable (Interim) | +3,600 |
| SGST Receivable (Interim) | +3,600 |
| CGST Payable (Interim) | −3,600 |
| SGST Payable (Interim) | −3,600 |
| Vendor Payables | −40,000 |

Read it slowly:

- **Vendor:** only ₹40,000. He did not charge GST, so we owe him only that.
- **GST Payable:** we owe ₹7,200 to the government. Something we owe is a credit.
- **GST Receivable:** we also get ₹7,200 as credit. Something we get is a debit.
- The two cancel each other. Our real cost is **₹40,000**.

### Why "Interim"?

For reverse charge services, the GST tax point is tied to the **payment** to the vendor. So BC first parks the amounts in **Interim** accounts. Nothing is final yet.

When we **pay the vendor and apply the payment** to this invoice, BC moves the amounts to the real accounts:

| G/L Account | Amount |
|---|---|
| CGST Receivable | +3,600 |
| SGST Receivable | +3,600 |
| CGST Receivable (Interim) | −3,600 |
| SGST Receivable (Interim) | −3,600 |
| CGST Payable (Interim) | +3,600 |
| SGST Payable (Interim) | +3,600 |
| CGST Payable | −3,600 |
| SGST Payable | −3,600 |

Now the liability and the credit are real. In the monthly GST settlement, we pay the ₹7,200 **in cash**, because reverse charge GST cannot be paid using credit. After that, the ₹7,200 receivable is used as normal credit. The money went out and came back.

---

## Case 5: Reverse Charge with Non-Availment

The bill is again only ₹40,000, no GST. We still owe ₹7,200 to the government. But credit is **not allowed**, so we never get it back.

At **invoice posting**:

| G/L Account | Amount |
|---|---|
| Printer Maintenance Expense (base amount) | +40,000 |
| Printer Maintenance Expense (CGST) | +3,600 |
| Printer Maintenance Expense (SGST) | +3,600 |
| CGST Payable (Interim) | −3,600 |
| SGST Payable (Interim) | −3,600 |
| Vendor Payables | −40,000 |

Look at the expense: three separate lines on the same account, total **₹47,200**. We have to pay ₹7,200 GST and cannot take it back, so it becomes our cost. And there are **no receivable lines** at all.

At **payment**, only the liability moves from Interim to the real account:

| G/L Account | Amount |
|---|---|
| CGST Payable (Interim) | +3,600 |
| SGST Payable (Interim) | +3,600 |
| CGST Payable | −3,600 |
| SGST Payable | −3,600 |

In settlement, we pay ₹7,200 in cash, and **no credit comes back**. The vendor got ₹40,000. The government got ₹7,200. Our cost is ₹47,200.

Compare with Case 3. Both have a cost of ₹47,200, and in both the GST appears as separate lines on the expense account. The difference is **who we paid** the GST to: the vendor in Case 3, the government in Case 5.

---

## All five side by side

| Case | Expense | GST Receivable | GST Payable | Vendor gets | Our final cost |
|---|---|---|---|---|---|
| 1. No GST | 40,000 | - | - | 40,000 | 40,000 |
| 2. GST, Availment | 40,000 | 7,200 | - | 47,200 | 40,000 |
| 3. GST, Non-Availment | 47,200 | - | - | 47,200 | 47,200 |
| 4. RCM, Availment | 40,000 | 7,200 (interim, then final) | 7,200 (interim, then final) | 40,000 | 40,000 |
| 5. RCM, Non-Availment | 47,200 | - | 7,200 (interim, then final) | 40,000 | 47,200 |

If you remember only two rules, remember these:

1. **Credit allowed (Availment):** GST goes to a receivable. Credit not allowed (Non-Availment): GST goes into the expense.
2. **Normal GST:** GST is in the vendor's bill. **Reverse charge:** GST is not in the vendor's bill, and we show it as a payable.

---

## Inter-state and TDS

- **Inter-state purchase:** instead of CGST + SGST, you get one **IGST** line of ₹7,200. The pattern is the same in all five cases.
- **TDS:** if TDS applies, it does not change the expense or the GST lines. It only reduces what the vendor gets, and adds a **TDS Payable** line. For example, with 10% TDS on ₹40,000 in Case 2, the vendor gets ₹43,200 and TDS Payable is ₹4,000.

---

## How to check this in your own invoice

1. Post the invoice.
2. Open it and choose **Find Entries** (or open the posted invoice and use Navigate).
3. Look at the **G/L Entries**. Check the sum is zero.
4. Open the **Detailed GST Ledger Entries** to see each GST component, with the base amount and whether it is availment.
5. For reverse charge, apply the payment to the invoice and look at the G/L entries again. You will see the interim amounts move.

If the expense account total is ₹47,200 and you expected ₹40,000, open the G/L entries and look for the extra GST lines on the same account. Then check the **GST Credit** field on the purchase line. It is the first thing I check now.

---

## What I want you to remember

- **Availment** means GST is a receivable. **Non-Availment** means GST is a cost. BC shows it as separate GST lines on the same expense account, not one clubbed amount.
- In **reverse charge**, the vendor's bill has no GST. We pay it to the government, in cash.
- Reverse charge uses **Interim** accounts first. They move to the real accounts when we pay the vendor.
- Reverse charge with **availment**: the payable and the receivable cancel each other, and the cost stays ₹40,000.
- Reverse charge with **non-availment**: only a payable. The GST becomes cost.
- The **GST Credit** field on the purchase line, plus the **Reverse Charge** tick on the GST Group, decide everything.

*Account names and setups are different in every company, and GST rules keep changing. Which services come under reverse charge, and which credits are blocked, is a question for your CA. Always check with your finance team before changing the GST setup in production.*

---

### Sources

- [Purchase from registered vendors, Microsoft Learn](https://learn.microsoft.com/dynamics365/business-central/localfunctionality/india/gst-purchase-from-registered-vendor)
- [Purchase from an unregistered vendor (reverse charge), Microsoft Learn](https://learn.microsoft.com/dynamics365/business-central/localfunctionality/india/gst-purchase-from-unregistered-vendor-rcm)
- [GST credit and GST liability adjustment for open reverse charge invoices, Microsoft Learn](https://learn.microsoft.com/dynamics365/business-central/localfunctionality/india/gst-gst-credit-and-liability-adjustment-for-reverse-charge-service-invoice)
- [Calculation of TDS and GST on purchase transactions, Microsoft Learn](https://learn.microsoft.com/dynamics365/business-central/localfunctionality/india/gst-tds-and-gst-on-purchase)
