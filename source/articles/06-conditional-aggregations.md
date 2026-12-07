# Conditional Aggregations and Wildcards

**Covers:** SUMIF, SUMIFS, COUNTIF, COUNTIFS, AVERAGEIF, AVERAGEIFS, Wildcard

## What problem does this solve?

`SUM` and `COUNT` work on a whole column. Real reports need filtered totals: sales for New York, or how many orders were over $50.

## Adding with one condition: SUMIF {#sumif}

`=SUMIF(A2:A10, "NY", B2:B10)` looks for `"NY"` in `A2:A10` and adds the matching rows of `B2:B10`.

## Counting with one condition: COUNTIF {#countif}

`=COUNTIF(A2:A10, "NY")` tells you how many cells in `A2:A10` equal `"NY"`.

## Averaging with one condition: AVERAGEIF {#averageif}

`=AVERAGEIF(A2:A10, "NY", B2:B10)` gives the mean of `B2:B10` for the rows where `A2:A10` is `"NY"`.

## Adding with several conditions: SUMIFS {#sumifs}

With two or more conditions, switch to **`SUMIFS`**. The argument order changes: the range to add comes **first**, followed by pairs of range and condition:

```excel
=SUMIFS(C2:C10, A2:A10, "NY", B2:B10, ">50")
```

## Counting with several conditions: COUNTIFS {#countifs}

**`COUNTIFS`** takes only pairs of range and condition, because there is nothing to add: `=COUNTIFS(A2:A10, "NY", B2:B10, ">50")`.

## Averaging with several conditions: AVERAGEIFS {#averageifs}

**`AVERAGEIFS`** follows the `SUMIFS` order: the range to average first, then the pairs.

## Partial matching with Wildcards {#wildcard}

A **Wildcard** lets you match partial text inside criteria:
- `*` (asterisk) matches **zero or more** characters (`"Pro*"` matches `"Pro1"`, `"Pro2"`, and `"Pro Max"`).
- `?` (question mark) matches **exactly one** character (`"B?g"` matches `"Bag"` and `"Big"`, not `"Brag"`).

## Worked example

Suppose `A2:A5` is Region (`NY`, `CA`, `NY`, `NY`), `B2:B5` is Plan (`Pro1`, `Pro2`, `Lite`, `Pro2`) and `C2:C5` is Sales (`100`, `200`, `50`, `300`).

1. `=SUMIFS(C2:C5, A2:A5, "NY", B2:B5, "Pro*")` matches rows 2 and 5 and returns `400`.
2. `=COUNTIFS(A2:A5, "NY", C2:C5, ">150")` matches row 5 only and returns `1`.

## Common mistake

Putting `sum_range` last in `SUMIFS` (copying `SUMIF`'s order) is a classic slip that makes Excel reject the formula or return a wrong number. Always remember: `SUMIF` puts `sum_range` last; `SUMIFS` puts `sum_range` first.

## Writing conditions

A condition is usually text inside quotes. `">50"` means more than fifty, and `"<>NY"` means anything except `NY`. To compare with a number held in another cell, join the sign and the cell: `">"&E1`. Matching ignores capital letters, so `"ny"` also finds `NY`.

If you need to find a real asterisk or question mark, put a tilde in front of it, as in `"~*"`.

## Reading surprising results

A result of `0` often means nothing matched. Look for stray spaces or a spelling difference in the data. An average with no matching rows gives `#DIV/0!` instead, because there is nothing to divide by.

Keep all the ranges the same size. If one covers rows 2 to 10 and another rows 2 to 9, a multi-condition formula returns `#VALUE!`.

## Try it yourself

List five orders with a city and an amount. Work out one city's total by hand first, then write the formula and compare the two answers.

## Key points {#key-points}

- Use `SUMIF`, `COUNTIF`, and `AVERAGEIF` for a single condition.
- Use `SUMIFS`, `COUNTIFS`, and `AVERAGEIFS` for multiple conditions, putting `sum_range`/`average_range` first.
- Use **Wildcard** `*` for any number of characters and `?` for one character.
