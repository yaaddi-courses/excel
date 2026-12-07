# Conditional Logic and Error Handling

**Covers:** IF, AND, OR, IFS, SWITCH, IFERROR, IFNA

## What problem does this solve?

Real spreadsheets rarely do the exact same math on every row. You often need rules like "mark scores 60 or higher as Pass, otherwise Fail" or "show 0 instead of an ugly `#DIV/0!` error when revenue is zero."

## Two outcomes with IF {#if}

The **`IF`** function tests one condition, then gives you one answer if it is true and another if it is false:

```excel
=IF(A2>=60, "Pass", "Fail")
```

## Requiring every test with AND {#and}

Put **`AND`** inside `IF` when all tests must pass. `=AND(A2>0, B2>0)` is `TRUE` only if both are true.

## Accepting any test with OR {#or}

Use **`OR`** when one passing test is enough. `=OR(A2>10, B2>10)` is `TRUE` if either is true.

## Several branches with IFS {#ifs}

Nesting three or four `IF` functions is hard to read. **`IFS`** checks condition and result pairs in order and returns the first match:

```excel
=IFS(A2>=90, "A", A2>=80, "B", TRUE, "C")
```

## Exact matches with SWITCH {#switch}

When you compare one cell with exact values rather than ranges like `>=90`, **`SWITCH`** is shorter:

```excel
=SWITCH(A2, 1, "Low", 2, "Medium", 3, "High", "Unknown")
```

## Catching any error with IFERROR {#iferror}

Formulas fail when you divide by zero (`#DIV/0!`) or look up a missing ID (`#N/A`). **`IFERROR(value, fallback)`** catches **any** error and returns your fallback.

## Catching only #N/A with IFNA {#ifna}

**`IFNA(value, fallback)`** catches **only** `#N/A`, so real problems like `#DIV/0!` or `#NAME?` stay visible.

## Worked example

Suppose `A2` is `85`, `B2` is `10`, and `C2` is `0`:
1. `=IF(AND(A2>=80, B2>0), "Bonus", "None")`: both `85>=80` and `10>0` are true, so it returns `"Bonus"`.
2. `=IFS(A2>=90, "A", A2>=80, "B", TRUE, "C")`: `A2>=90` is false, so Excel moves to `A2>=80` and returns `"B"`.
3. `=IFERROR(B2/C2, 0)`: `10/0` produces `#DIV/0!`, which `IFERROR` catches and replaces with `0`.
4. `=IFNA(B2/C2, 0)`: since `#DIV/0!` is not `#N/A`, `IFNA` lets `#DIV/0!` appear so you notice the division by zero.

## Common mistake

Wrapping an entire complex model in `IFERROR(..., 0)` can silently hide typos (`#NAME?`) or broken cell references (`#REF!`) as zeros. Prefer `IFNA` around lookups so only missing-item `#N/A` results are replaced.

## What happens when nothing matches

Think about the value you did not plan for. If no condition in `IFS` is true, you get `#N/A`. Ending with `TRUE` and a final result gives every other case a home. `SWITCH` behaves the same way unless you add a default as its last argument.

Order matters too. Suppose you test `A2>=60` before `A2>=90`. A score of `95` passes the first test, so it never reaches the second one. Put the strictest threshold first and work downwards.

Try it: write a rule that labels stock as `"Out"` at zero, `"Low"` under ten and `"OK"` otherwise. Then test it with `0`, `9` and `10`, the values most likely to expose a mistake.

## Key points {#key-points}

- Use `IF` for two branches, `AND` when all tests must pass, and `OR` when any test suffices.
- Use `IFS` for ordered range thresholds and `SWITCH` for exact value matching.
- Use `IFERROR` for general error fallbacks and `IFNA` when you want to catch only `#N/A`.
