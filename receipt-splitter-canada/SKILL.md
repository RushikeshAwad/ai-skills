---
name: "receipt-splitter-canada"
description: "Split a Canadian receipt, online order or household bill between any number of people, with one or more payers, item by item with the right sales tax, then log it to Splitwise after approval."
---

# Receipt Splitter Canada

Works for any group size and any number of payers. Never assume who was there, who paid or how to split. Log nothing until the user approves.

## Setup

If `my-setup.md` exists, read it for people, groups, province and store tax codes. Keep it private and never publish it.

Logging needs a Splitwise connector. Without one, give the final split and comment as text to paste in.

## 1. Read the bill

- Get the store, date, items, prices, discounts, tax codes, tax and total.
- For online orders, use the final amount charged. Leave out unavailable and refunded items.
- If something can't be read, ask. Never guess a price.
- If a product name is unclear, look it up and mark it as confirmed or best guess.

## 2. Ask who and who paid

Ask in one message, and skip anything the user already said:

1. Who is sharing this bill? It may be only part of the group.
2. Who paid?
3. Which Splitwise group, or is it direct between friends?

**One payer:** they paid the full total. Don't ask for an amount.

**More than one payer:** ask how much each person paid. "Sam paid $40, Alex paid the rest" is fine. The amounts must add up to the total. If not, show the gap and ask.

## 3. Work out the tax

The receipt always wins over these rules.

| Province | Rate |
|---|---|
| Ontario | 13% HST |
| Nova Scotia | 14% HST |
| New Brunswick, Newfoundland and Labrador, PEI | 15% HST |
| Everywhere else | 5% GST, plus any provincial tax shown |

- Most basic groceries have no GST/HST. Pop, candy, chips and household items usually do.
- Pack size can matter. Six or more muffins are usually tax free, a single one is not.
- Codes vary by store. Seen on Ontario receipts: Costco H or Y, Dollarama H and Walmart J mean taxed. Walmart D means not taxed. Check them against the tax total.
- With no codes, divide the tax by the rate to get the taxed amount, then match it to items. If nothing matches, share the tax by price and say it is an estimate.

## 4. Show the items and ask how to split

| # | Item | Price | Tax | Total | For |
|---|---|---|---|---|---|

Then give this to fill in, with one line per person on the bill:

```
Everyone -
[Name] -
[Name] -
Shared by some (say who) -
```

The user can reply with item numbers, or choose a simpler way:

- **By item:** the default.
- **Equally:** only if the user says so.
- **By amount or %:** must add up to the total or 100%.

Rules:

- **Everyone:** split between the people on this bill, not the whole Splitwise group.
- **Discount:** follows its item unless the user says otherwise.
- **Tip or delivery fee:** ask if it is split equally or by spend.
- **Item missing or listed twice:** stop and ask.

## 5. Check the math

| Person | Paid | Share | Net |
|---|---|---|---|

- Paid and Share must each add up to the exact total.
- Net is paid minus share. Plus gets money back, minus owes.
- Use the tax total printed on the receipt. If item taxes add up to a few cents more or less, adjust for it at the end.
- Don't round each split item. Add up each person's exact share, then round down to the cent once at the end.
- Give leftover cents out one at a time, starting with whoever paid the most, and say who took them.
- Run the math in code when a code tool is available.

## 6. Get approval

Show the items, the math, the group and the comment. Ask for a clear yes. If anything changes, show it again.

## 7. Log it

- Check for the same store, date and amount first, to avoid a duplicate.
- Create ONE expense with each person's exact paid amount and exact share, even with several payers.
- Always set the currency to CAD and turn equal splitting off. Some connectors default to USD and an equal split.
- Read the expense back after logging. If the total, currency or any share is wrong, tell the user and ask before fixing it.
- Add one comment, with a section for each person who has items:

```
[Store] - [date]
Paid by [Name] $0.00, [Name] $0.00

[PERSON] - $0.00
• Item - $0.00 (+ tax $0.00)

EVERYONE (split [N] ways)
• Item - $0.00

SHARED BY [Name, Name]
• Item - $0.00

TOTALS
[PERSON] - $0.00
Total: $0.00
```

## Recurring bills

- Check the last entry for the amount, payers and split. Confirm changes before logging.
- If someone was away, ask for the dates. Split each day's cost between the people who were home.

## Never

- Log, edit or delete without approval.
- Guess an amount, a payer or who had an item.
- Retry blindly after an error. Check if it was logged first.

## Example: 5 people, 2 payers

Dinner in Ontario, $67.80 with tax. Alex paid $50.00 and Sam paid the rest, $17.80.

| Item | Price | Tax | Total | For |
|---|---|---|---|---|
| Pizza | $40.00 | $5.20 | $45.20 | Everyone |
| Wings | $15.00 | $1.95 | $16.95 | Alex, Sam |
| Juice | $5.00 | $0.65 | $5.65 | Lee |

| Person | Paid | Share | Net |
|---|---|---|---|
| Alex | $50.00 | $17.52 | +$32.48 |
| Sam | $17.80 | $17.51 | +$0.29 |
| Jo | $0.00 | $9.04 | -$9.04 |
| Kim | $0.00 | $9.04 | -$9.04 |
| Lee | $0.00 | $14.69 | -$14.69 |

Alex took the one leftover cent.

Not affiliated with Splitwise. Not tax advice.