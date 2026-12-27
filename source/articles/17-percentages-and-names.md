# Percentages and Named Ranges

**Covers:** Percent of total, Percentage change, Named range

## What problem does this solve?

Raw figures rarely answer the question people ask. A reader wants to know how big a share something is, or how much it grew since last time. And once a sheet grows, addresses like `$B$6` stop telling you what they hold.

## Shares of a whole: Percent of total {#percent-of-total}

Divide the part by the whole. If rent is in `B2` and the total of all costs is in `B6`, type `=B2/$B$6`. The dollar signs keep the total fixed when you copy the calculation down.

Excel gives you a decimal such as `0.4`. Apply the percentage format to show `40%`. Do not also multiply by 100, or the format will multiply a second time and show `4000%`.

## Growth and decline: Percentage change {#percentage-change}

Take the new value, subtract the old one, and divide by the old one: `=(B2-A2)/A2`. A positive result is a rise and a negative result is a fall.

The base matters. Going from 40 to 50 is a rise of 25%. Going back from 50 to 40 is a fall of 20%, because the starting point is now 50. To raise a price by 10%, multiply it by `1.1`. To cut it by 10%, multiply by `0.9`.

## Readable addresses: Named range {#named-range}

Select a cell or block, click in the Name Box, type a name such as `TaxRate` and press Enter. This creates a **Named range**. You can now write `=A2*TaxRate` instead of `=A2*$C$1`.

Names cannot contain spaces, and they cannot look like a cell address. Use the Name Manager, opened with `Ctrl+F3`, to see, edit or remove them.

## Worked example

Suppose `B2:B4` holds costs of `400`, `250` and `150`, and `B5` holds `=SUM(B2:B4)`.

1. `B5` returns `800`.
2. In `C2`, type `=B2/$B$5` and copy it down. You get `0.5`, `0.3125` and `0.1875`.
3. Format column C as a percentage to read them as shares.
4. Name `B2:B4` as `Costs`, then `=SUM(Costs)` returns `800` too.
5. If a cost of `400` becomes `460`, the change is `=(460-400)/400`, which is `15%`.

## Common mistake

Dividing the difference by the new value is a frequent slip. It gives a smaller figure for rises and a larger one for falls. Always ask what you started with.

A second slip is a zero starting value. You cannot measure growth from nothing, and Excel shows a division error.

## Try it yourself

Write down what you spent on food last week and this week. Work out the change by hand first. Then build the calculation and compare. After that, add two more kinds of spending and find the share of each.

Finally, check your shares. Together they should add up to 100%, allowing for small rounding differences. If they do not, one of your cells is probably missing from the total, or the total has moved when you copied the calculation.

## Key points {#key-points}

- Part divided by whole gives a share.
- Change is measured against the old value.
- The percentage format already multiplies by 100.
- Names make calculations easier to read.
