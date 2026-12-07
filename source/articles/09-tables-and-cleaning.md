# Excel Tables and Data Cleaning Tools

**Covers:** Excel Table, Structured reference, AutoFilter, Remove Duplicates, Text to Columns, Conditional Formatting, Data Validation

## What problem does this solve?

A plain range like `A2:D50` does not grow when you add rows next month, and imported data often has duplicates, packed columns and inconsistent entries.

## Excel Tables {#excel-table}

Press `Ctrl+T` to turn a range into an **Excel Table**. It grows when you type a new row below it and copies formulas down every row.

## Structured references {#structured-reference}

Inside a Table, formulas use names, such as `=SUM(Sales[Amount])` instead of `=SUM(D2:D50)`. These **Structured references** are easier to read and grow with the data.

## AutoFilter {#autofilter}

**AutoFilter** adds dropdown arrows to your headers (`Ctrl+Shift+L`). Filtering only hides rows; nothing is deleted.

## Remove Duplicates {#remove-duplicates}

**Remove Duplicates** deletes repeated rows for good, judging by the columns you tick.

## Text to Columns {#text-to-columns}

**Text to Columns** splits one column, such as `Ada,Lovelace`, into separate columns, by a delimiter or a fixed width.

## Conditional Formatting {#conditional-formatting}

**Conditional Formatting** colors cells, or adds data bars and icons, when a rule is met, for example red for a negative profit.

## Data Validation {#data-validation}

**Data Validation** limits what can be typed into a cell. Its most common use is a dropdown list.

## Worked example

Imagine an order sheet turned into a Table named `Orders`, with `Sales`, `Cost` and `Status` columns.

1. Add a `Profit` column with `=[@Sales]-[@Cost]`; every row fills in. `[@Sales]` means the Sales value in the same row.
2. Apply **Conditional Formatting** to the `Profit` column to color values below `0` light red.
3. Apply **Data Validation** (`List`) to the `Status` column to allow only `Open`, `Paid` and `Closed`.

## Common mistake

Running **Remove Duplicates** directly on your only copy of raw data deletes rows permanently. If you want a non-destructive list of distinct values while keeping the raw rows intact, use `UNIQUE` instead.

## A safe order for cleaning

Work on a copy of the raw data. First, turn it into a table so every column has a clear name. Next, filter each column and scan the dropdown list for odd spellings. Fix those before removing duplicates, because `Paris` and `Paris ` with a trailing space count as different entries.

## Limits worth knowing

Check the columns to the right before you split a column, since the new pieces can overwrite what is there. A dropdown list also has a gap: someone can paste a value over the cell and get past the rule. Filter the column now and then to catch entries that slipped through.

A table can show totals too. Press `Ctrl+Shift+T` to add a total row under it, then choose a calculation for each column. The total changes when you filter, so it always matches the rows you can see.

## Key points {#key-points}

- Use `Ctrl+T` to turn raw ranges into an **Excel Table** with auto-expanding **Structured references**.
- Use **AutoFilter** to hide rows, **Remove Duplicates** to delete repeats, and **Text to Columns** to split packed columns.
- Use **Conditional Formatting** to highlight patterns and **Data Validation** to guard cell inputs with dropdowns.
