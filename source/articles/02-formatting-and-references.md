# Data Entry, Formatting, and Cell References

**Covers:** AutoFill, Flash Fill, Number format, Relative reference, Absolute reference, Mixed reference

## What problem does this solve?

Typing hundreds of dates, splitting full names by hand, or rewriting the same calculation down a thousand rows wastes hours and invites typos. Excel gives you pattern tools to fill columns quickly and reference rules to control what shifts when you copy a calculation.

## AutoFill {#autofill}

**AutoFill** uses the tiny square handle at the bottom-right corner of a selected cell. Drag it to copy a calculation or continue a series like `Jan`, `Feb`, `Mar` or `1`, `2`, `3`.

## Flash Fill {#flash-fill}

**Flash Fill** (`Ctrl+E`) handles text patterns. You type one finished example in the next column, for instance `Ada` next to `Ada Lovelace`, and press `Ctrl+E`. Excel spots the pattern and fills the rest.

## Number formats: display and stored value {#number-format}

A **Number format** changes how a number looks on screen without changing the actual number stored in the cell. If a cell holds `0.25` and you apply the Percentage format, Excel displays `25%`, yet the stored value remains `0.25`.

Dates work the same way. Behind the scenes, Excel stores each date as a serial number and applies a date **Number format** on top so you can subtract two dates to count days.

## Relative references {#relative-reference}

When you copy a calculation, dollar signs (`$`) decide which parts of an address move. A **Relative reference** such as `A2` has none. Copy it down one row and it becomes `A3`; copy it right one column and it becomes `B2`.

## Absolute references {#absolute-reference}

An **Absolute reference** such as `$C$1` locks both the column and the row. Wherever you copy the calculation, it still points to `C1`.

## Mixed references {#mixed-reference}

A **Mixed reference** locks only one part: `$A2` keeps the column, and `A$1` keeps the row. While editing a reference, press `F4` to cycle through the four forms.

## Worked example

Suppose prices sit in `A2:A4` (`50`, `80`, `40`) and a single `10%` tax rate (`0.10`) sits in `C1`.

In `B2`, you write `=A2*$C$1` and drag **AutoFill** down to `B4`:
1. `B2` calculates `=A2*$C$1` -> `5.00`
2. `B3` calculates `=A3*$C$1` -> `8.00`
3. `B4` calculates `=A4*$C$1` -> `4.00`

Notice how `A2` shifted to `A3` and `A4` because it is a **Relative reference**, while `$C$1` stayed pinned to the tax rate because it is an **Absolute reference**.

## Common mistake

Forgetting `$C$1` in the example above produces `=A2*C1`. When copied to `B3`, it becomes `=A3*C2`, multiplying `80` by an empty cell `C2` and returning `0`.

Before you copy any calculation, ask yourself one question about each address in it: should this move with the row, or stay where it is? The answer tells you where the dollar signs go.

## Key points {#key-points}

- Use **AutoFill** for sequences and copying; use **Flash Fill** (`Ctrl+E`) to extract or reformat text from an example.
- A **Number format** changes visual appearance only, never the stored number.
- Use `F4` to switch between **Relative reference** (`A1`), **Absolute reference** (`$A$1`), and **Mixed reference** (`$A1` / `A$1`).
