# Cleaning and Slicing Text in Excel

**Covers:** TRIM, LEN, LEFT, RIGHT, MID

## What problem does this solve?

Imported data from web forms, PDFs or CSV exports often arrives with hidden spaces, or with codes like `INV-2026-NY` packed into one cell. Before you can match or summarize it, you need to clean and slice the text.

## TRIM {#trim}

**`TRIM(text)`** removes the spaces at the start and end and shrinks repeated spaces between words to one.

## LEN {#len}

**`LEN(text)`** gives the number of characters in a cell, spaces included. Comparing `LEN` before and after `TRIM` shows whether hidden spaces were there.

## LEFT {#left}

**`LEFT(text, num_chars)`** takes characters from the start.

## RIGHT {#right}

**`RIGHT(text, num_chars)`** takes characters from the end.

## MID {#mid}

**`MID(text, start_num, num_chars)`** starts at a position you choose and takes that many characters from the middle.

## Worked example

Suppose `A1` holds `"  INV-2026-09  "`, with two spaces before and two after.

1. `=LEN(A1)` returns `15`: 11 visible characters plus 4 spaces.
2. `=TRIM(A1)` returns `"INV-2026-09"`.
3. `=LEN(TRIM(A1))` returns `11`.
4. `=LEFT(TRIM(A1), 3)` returns `"INV"`.
5. `=MID(TRIM(A1), 5, 4)` starts at character 5 and returns `"2026"`.
6. `=RIGHT(TRIM(A1), 2)` returns `"09"`.

Cleaning with `TRIM` first stops `LEFT(A1, 3)` from returning two spaces and an `I`.

## Common mistake

Forgetting hidden trailing spaces is one of the most common spreadsheet bugs. Two cells that both look like `"NY"` on screen—one `"NY"` and one `"NY "`—do not match each other in formulas. Running `TRIM` on imported text columns prevents silent mismatches.

Another slip is mixing up `MID`'s third argument: it is the **length** to extract (`4`), not the ending position (`8`).

## Choosing a slicing function

Ask where the piece you want sits. If it is at the front, count from the start. If it is at the end, count from the back. If it is somewhere inside, you need a starting position as well as a length.

If you leave out the length in `LEFT` or `RIGHT`, you get a single character. That is handy for grabbing a first initial.

## Numbers that come out as text

The pieces you cut out are text, even when they look like numbers. The `"2026"` from the example will not add up with other values in a `SUM` over those cells. The `VALUE` function turns text that looks like a number into a number. Wrap the result in it when you need a real number, as in `=VALUE(MID(TRIM(A1), 5, 4))`.

## Spaces that refuse to leave

Text copied from web pages sometimes holds a non-breaking space, which looks normal but is a different character. `TRIM` leaves it in place. If `LEN` still reports more characters than you can see, this is a likely cause. `SUBSTITUTE` swaps one piece of text for another, and `CHAR(160)` produces that non-breaking space. Replace it first with `=TRIM(SUBSTITUTE(A1, CHAR(160), " "))`.

## Try it yourself

Type `  AB-1234-XY  ` into a cell. Predict its length before you check. Then pull out the four digits and the last two letters, cleaning the text first each time.

## Key points {#key-points}

- Use `TRIM` to remove leading, trailing, and repeated spaces from messy imports.
- Use `LEN` to count characters (including spaces) and verify text length.
- Use `LEFT`, `RIGHT`, and `MID` to extract fixed-length prefixes, suffixes, and middle substrings.
