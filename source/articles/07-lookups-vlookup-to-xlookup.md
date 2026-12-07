# Lookups: From VLOOKUP and INDEX/MATCH to XLOOKUP

**Covers:** VLOOKUP, HLOOKUP, INDEX, MATCH, XLOOKUP

## What problem does this solve?

In real workbooks, product prices sit on one sheet while orders sit on another. Instead of copying values by hand, lookup functions search for a matching ID and pull the related field automatically.

## Searching down: VLOOKUP {#vlookup}

**`VLOOKUP(lookup_value, table_array, col_index, FALSE)`** searches down the **leftmost** column of a table and returns the value `col_index` columns across. It cannot look to the left, and inserting a column can make it return the wrong data.

## Searching across: HLOOKUP {#hlookup}

**`HLOOKUP`** does the same job sideways: it searches the **top** row and returns a value from a row below.

## Finding a position: MATCH {#match}

**`MATCH(lookup_value, lookup_array, 0)`** searches a row or column and tells you the **position** of the match, such as 2 for the second item.

## Fetching by position: INDEX {#index}

**`INDEX(array, row_num)`** returns the value at that position. Because `MATCH` and `INDEX` use separate ranges, the pair can look left or right and copes with inserted columns.

## The modern choice: XLOOKUP {#xlookup}

**`XLOOKUP(lookup_value, lookup_array, return_array, [if_not_found])`** does both jobs in one readable function:

- Separate `lookup_array` and `return_array` let it search in any direction.
- It matches exactly unless you say otherwise, so there is no `FALSE` to forget.
- The optional `if_not_found` argument handles a missing ID without `IFERROR`.

## Worked example

Suppose `A2:A4` holds names (`Ada`, `Bob`, `Cai`), `B2:B4` holds IDs (`101`, `102`, `103`) and `D2` holds `102`. The name you want sits to the **left** of the ID.

1. `VLOOKUP` cannot do this with `A2:B4`, because the ID is not in the leftmost column.
2. `=INDEX(A2:A4, MATCH(D2, B2:B4, 0))`: `MATCH` returns position `2`, and `INDEX` returns `"Bob"`.
3. `=XLOOKUP(D2, B2:B4, A2:A4, "Missing")` returns `"Bob"` directly.

## Common mistake

Omitting the `FALSE` (or `0`) fourth argument in `VLOOKUP` or the `0` third argument in `MATCH` defaults to an approximate match, which returns wrong results on unsorted IDs. Prefer `XLOOKUP`, where exact match is the default.

## Things every lookup shares

If the value you search for appears twice, you get the first match only. Check that your IDs are unique before you trust the answer.

A number stored as text does not match a real number. If a lookup fails although you can see the ID in the list, compare how the two cells are stored.

## Which one should you use?

Use `XLOOKUP` when everyone who opens the file has Microsoft 365 or Excel 2021 or later. For older versions, `INDEX` with `MATCH` is the safer choice. You will still meet `VLOOKUP` in files other people built, so learn to read it.

Try it: make a three-row price list. Look up one product, then insert a new column in the middle and see which of your formulas still gives the right answer.

## Key points {#key-points}

- `VLOOKUP` and `HLOOKUP` are legacy functions limited by search direction and hardcoded column numbers.
- `INDEX` + `MATCH` looks in any direction by separating position lookup from value retrieval.
- `XLOOKUP` is the modern default: exact match by default, bidirectional, and includes a built-in fallback.
