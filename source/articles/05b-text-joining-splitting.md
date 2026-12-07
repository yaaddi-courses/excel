# Joining and Splitting Text Around Delimiters

**Covers:** TEXTJOIN, CONCAT, TEXTBEFORE, TEXTAFTER

## What problem does this solve?

Fixed-width slicing fails when names, cities or email addresses have different lengths: `LEFT(A1, 3)` cannot get the username from both `ada@mail.com` and `alexander@company.org`. These functions work with a separator instead.

## Joining with a separator: TEXTJOIN {#textjoin}

**`TEXTJOIN(delimiter, ignore_empty, text1, ...)`** combines cells using a separator such as `", "` or `"-"`. Set `ignore_empty` to `TRUE` to skip blank cells instead of adding extra separators.

## Joining without a separator: CONCAT {#concat}

When you want to glue cells together directly with no delimiter between them—such as combining a prefix code in `A1` and an ID number in `B1`—use **`CONCAT(text1, ...)`**. Unlike the older `CONCATENATE` function, `CONCAT` accepts full cell ranges like `A1:C1` as well as individual cells.

## Text before a character: TEXTBEFORE {#textbefore}

**`TEXTBEFORE(text, delimiter)`** gives you everything that comes **before** the delimiter.

## Text after a character: TEXTAFTER {#textafter}

**`TEXTAFTER(text, delimiter)`** gives you everything that comes **after** the delimiter.

## Worked example

Suppose `A1` holds `"ada@mail.com"`, `B1` holds `"INV-2026-NY"`, and `C1:E1` hold `"NY"`, `""` (blank), and `"USA"`:
1. `=TEXTBEFORE(A1, "@")` reads up to `"@"` and returns `"ada"`.
2. `=TEXTAFTER(A1, "@")` reads everything past `"@"` and returns `"mail.com"`.
3. `=TEXTBEFORE(B1, "-")` returns `"INV"`, while `=TEXTAFTER(B1, "-")` returns `"2026-NY"`.
4. `=TEXTJOIN(", ", TRUE, C1:E1)` skips the blank cell `D1` and returns `"NY, USA"`.
5. `=CONCAT(C1, E1)` joins without a separator and returns `"NYUSA"`.

Notice how `TEXTBEFORE` and `TEXTAFTER` adapt automatically even if the username grows from 3 letters to 15 letters.

## Common mistake

Passing `FALSE` to `TEXTJOIN`'s `ignore_empty` argument leaves double separators such as `"NY, , USA"` whenever a cell in the range is blank. Keep `TRUE` unless you intentionally want empty slots visible.

Another slip is forgetting quotes around the delimiter (`@` instead of `"@"`), so Excel refuses the formula when you press Enter.

## When the separator appears more than once

By default, both splitting functions act on the **first** match. An optional third argument picks a different one. For `"red-green-blue"`, `=TEXTAFTER(A1, "-", 2)` returns `"blue"`. A negative number counts from the end, so `=TEXTAFTER(A1, "-", -1)` also returns `"blue"`.

## When the separator is missing

If the delimiter is not in the text, you get `#N/A`. That is useful, because it points at rows that do not follow the expected pattern. Look at those rows before you decide to hide the error.

## Which version of Excel you need

`TEXTBEFORE` and `TEXTAFTER` need Microsoft 365 or Excel 2024. If a colleague with an older version opens your file, these formulas will not work for them. Check this before you share a sheet.

## Try it yourself

Put a first name in `A1` and a last name in `B1`. Join them with one space between. Then take your joined result and split it back into the two names. If you get the originals back, you have used both ideas correctly.

## Key points {#key-points}

- Use `TEXTJOIN` to combine cells with a separator while skipping blanks (`TRUE`).
- Use `CONCAT` to join cells or ranges directly with no delimiter.
- Use `TEXTBEFORE` and `TEXTAFTER` to split emails, URLs, or hyphenated codes around any delimiter.
