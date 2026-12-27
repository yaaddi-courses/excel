# Reading Error Values and Rounding Numbers

**Covers:** #DIV/0!, #NAME?, #REF!, #VALUE!, ROUND

## What problem does this solve?

An error in a cell looks alarming, but it is a message. Each one points to a different kind of problem. Once you can read them, you can often fix a sheet in seconds instead of rebuilding it.

## Dividing by nothing: #DIV/0! {#div-zero}

You see `#DIV/0!` when the number you divide by is zero or the cell is empty. It often appears in a new sheet where figures have not arrived yet. Check the lower part of the division first.

## Unknown words: #NAME? {#name-error}

`#NAME?` means Excel met a word it does not know. The usual causes are a misspelled function, such as `=SUMM(A1:A3)`, or text typed without quotes. A function that your version of Excel lacks can cause it too.

## Missing cells: #REF! {#ref-error}

`#REF!` means a calculation pointed to cells that are gone, usually after a row, column or tab was deleted. Press `Ctrl+Z` straight away if you can. Otherwise, edit the calculation and point it at the right cells again.

## Wrong kind of input: #VALUE! {#value-error}

`#VALUE!` appears when a calculation gets something it cannot use. A common case is `=A1+B1` where one cell holds a word or a stray space. Check what each cell really contains.

## Rounding stored numbers: ROUND {#round}

`ROUND(number, digits)` changes the value itself. With `2` you keep two decimal places, with `0` you get a whole number, and with `-2` you round to hundreds.

This differs from formatting a cell. A cell can show `0.33` while it still holds `0.333333`. Round when later steps must use exactly what the reader sees, such as money on an invoice.

## Worked example

Suppose `A1` holds `100`, `B1` holds `3` and `C1` is empty.

1. `=A1/B1` returns `33.3333333`.
2. `=ROUND(A1/B1, 2)` returns `33.33`.
3. Multiply that rounded result by `3` and you get `99.99`, not `100`.
4. `=A1/C1` returns `#DIV/0!`, because an empty cell counts as zero here.

Step 3 shows why you should round late. Keep full values while you calculate, and round the final figure you report.

## Other signs you may see

A row of `#####` is not a calculation error. The column is just too narrow, so widen it. `#N/A` means a search found nothing.

## Common mistake

Hiding every error with a fallback value makes a sheet look clean while the cause stays. Read the message first and repair the source. Add a fallback only for a case you expect, such as figures that have not arrived.

## Try it yourself

Make each of the four errors on purpose in a blank file. Then fix them one at a time. You will recognize them much faster when they appear by accident.

## Key points {#key-points}

- Check the divisor, spelling, deleted cells and cell contents, depending on the error.
- Undo is the fastest repair after a deletion.
- Rounding changes the value, while formatting changes only its look.
