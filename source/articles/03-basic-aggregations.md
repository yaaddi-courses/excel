# Basic Aggregations and Freezing Values

**Covers:** AutoSum, SUM, AVERAGE, COUNT, COUNTA, MIN, MAX, Paste Values

## What problem does this solve?

Adding a column with `=B2+B3+B4+...` is slow to type and misses rows you insert later, and counting entries by hand invites errors. Built-in functions summarize a whole range in one short expression.

## AutoSum {#autosum}

**AutoSum** is the fastest start: click the empty cell below a column of numbers and press `Alt+=`. Excel writes a `SUM` formula over the numbers above.

## SUM {#sum}

`SUM(range)` adds the numbers in a range and skips text and blank cells.

## AVERAGE {#average}

`AVERAGE(range)` gives the mean of the numbers in a range. Blank cells and text are left out; they are not treated as zero.

## COUNT {#count}

`COUNT(range)` tells you how many cells hold numbers. Dates count too, because Excel stores them as numbers.

## COUNTA {#counta}

`COUNTA(range)` counts every cell that is not empty, whether it holds a number, text or an error. Use it for a column of names.

## MIN {#min}

`MIN(range)` finds the lowest number, such as the cheapest price in a list.

## MAX {#max}

`MAX(range)` finds the highest number, such as the top score in a class.

## Paste Values {#paste-values}

Sometimes you calculate a column of totals and then need to delete the helper columns or send a snapshot that will not recalculate. **Paste Values** replaces live formulas with their static calculated results. After copying, pasting as Values leaves plain numbers in the cells so deleting upstream columns cannot break them.

## Worked example

Suppose `A1:A5` holds `10`, `"Absent"`, `20`, an empty cell and `30`.

1. `=SUM(A1:A5)` adds `10 + 20 + 30` and returns `60`.
2. `=AVERAGE(A1:A5)` divides `60` by the `3` numbers and returns `20`.
3. `=COUNT(A1:A5)` counts the numeric cells and returns `3`.
4. `=COUNTA(A1:A5)` counts every non-empty cell and returns `4`.
5. `=MIN(A1:A5)` returns `10`.
6. `=MAX(A1:A5)` returns `30`.

Copy the `SUM` result and use **Paste Values** on it: the Formula Bar now shows `60` instead of `=SUM(A1:A5)`.

## Common mistake

Confusing `COUNT` with `COUNTA` is a frequent slip. If you run `=COUNT(B2:B50)` on a column of customer names, Excel returns `0` because names are text, not numbers. Use `COUNTA` whenever you want to count text entries.

Similarly, assuming `AVERAGE` treats blank cells as `0` leads to wrong expectations: if you want a missing score to count as `0`, you must type `0` into that cell.

## Choosing the right function

Start from the question you want answered. "How much altogether?" calls for a sum, and "what is typical?" calls for an average. "How many?" calls for a count, while "what is the extreme?" calls for the smallest or largest value.

You can also check an answer without writing anything. Select a block of numbers and look at the bar along the bottom of the window. Excel usually shows the average, count and sum of your selection there. It is a quick way to catch a total that covers the wrong rows.

## Key points {#key-points}

- Press `Alt+=` for **AutoSum** to total a column or row quickly.
- `SUM`, `AVERAGE`, `COUNT`, `MIN`, and `MAX` operate on numbers; `COUNTA` counts all non-empty cells.
- Use **Paste Values** when you want to lock calculated results into static numbers.
