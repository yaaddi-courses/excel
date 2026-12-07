# Dynamic Array Formulas: FILTER, SORT, SORTBY, and UNIQUE

**Covers:** Dynamic array, FILTER, SORT, SORTBY, UNIQUE

## What problem does this solve?

For decades, a formula returned one value in one cell. To get a filtered list or a list of unique cities, you had to redo manual steps every time the data changed.

## Spilling results {#dynamic-array}

A **Dynamic array** formula lives in one top-left cell and **spills** its results into the empty cells next to it. When the source data changes, the spilled results change too.

## Keeping matching rows: FILTER {#filter}

**`FILTER(array, include, [if_empty])`** returns the rows of `array` where `include` is `TRUE`. Give `if_empty` a value such as `"None"` to avoid `#CALC!` when nothing matches.

## Removing repeats: UNIQUE {#unique}

**`UNIQUE(array)`** lists each different value once.

## Ordering by a column: SORT {#sort}

**`SORT(array, [sort_index], [sort_order])`** orders `array`. The second argument, `sort_index`, is the column number. The third, `sort_order`, takes `1` for ascending or `-1` for descending.

## Ordering by another range: SORTBY {#sortby}

**`SORTBY(array, by_array, [sort_order])`** orders `array` using a separate range, useful when you do not want to show the column you sort by.

## Worked example

Suppose `A2:B5` lists Items and Sales: `("Pen", 40)`, `("Bag", 120)`, `("Lamp", 150)`, `("Bag", 120)`:
1. `=FILTER(A2:B5, B2:B5>100, "None")` spills three rows starting in the formula cell: `Bag (120)`, `Lamp (150)`, and `Bag (120)`.
2. `=SORT(UNIQUE(A2:A5))` first extracts `"Pen"`, `"Bag"`, `"Lamp"` with `UNIQUE`, then sorts them alphabetically into `"Bag"`, `"Lamp"`, `"Pen"`.
3. `=SORT(A2:B5, 2, -1)` sorts by column 2 (Sales) descending, putting `Lamp (150)` at the top.

Notice that you only type the formula once in the top-left cell—the cells below or beside it show the results.

## Common mistake

If a filled or merged cell sits where the results need to go, Excel shows **`#SPILL!`**. Clear the blocking cells and the results appear.

Also, do not put a spilling formula inside a table made with `Ctrl+T`: it cannot spill there.

## Pointing at spilled results

You can refer to a whole spilled result with a `#` after its first cell. If your list starts in `D2`, then `=COUNTA(D2#)` counts every item in it, however long it grows.

## Filtering on two conditions

Multiply the conditions to require both of them. `=FILTER(A2:C10, (B2:B10="NY")*(C2:C10>100), "None")` keeps rows that pass both tests. Add the conditions with `+` instead when either one is enough.

## Which version of Excel you need

Spilling formulas need Microsoft 365 or Excel 2021 or later. In older versions these functions are not available.

## Try it yourself

Type a short list of fruits with some repeats. Show each fruit once, in alphabetical order. Then add a new fruit inside the range you referred to and watch the result change.

## Key points {#key-points}

- **Dynamic array** formulas live in the top-left cell and spill automatically; `#SPILL!` means something blocks the output range.
- Use `FILTER` to extract matching rows dynamically and `UNIQUE` to deduplicate values.
- Combine `SORT`, `SORTBY`, and `UNIQUE` to build live, self-updating lists.
