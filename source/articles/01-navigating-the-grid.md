# Navigating the Excel Grid

**Covers:** Workbook, Worksheet, Cell, Cell range, Formula, Formula Bar, Name Box

## What problem does this solve?

When you open Excel, you see a huge grid of boxes. Without clear names for the file, the tabs and the boxes inside them, it is hard to follow any formula or work with a teammate.

## Workbooks {#workbook}

A **Workbook** is the entire `.xlsx` file saved on your computer. Think of it as a physical binder: you open it, save it and send it as one thing.

## Worksheets {#worksheet}

Inside that binder, each tab along the bottom is a **Worksheet**. A Workbook can hold a single Worksheet for a quick list, or dozens, for example one tab per month plus a yearly summary.

## Cells {#cell}

Inside each Worksheet, columns are labeled with letters (`A`, `B`, `C`) and rows with numbers (`1`, `2`, `3`). A **Cell** is the single box where one column and one row meet, such as `A1` or `C4`.

## Cell ranges {#cell-range}

Often you want a whole block at once rather than one box. A **Cell range** is written with a colon between its top-left and bottom-right corners, such as `A1:B5`.

## Formulas {#formula}

Suppose cell `B4` shows `450`. Did someone type it, or did Excel work it out? A **Formula** is how you ask Excel to work it out, and it always starts with `=`. Without the `=`, typing `SUM(B1:B3)` just stores text.

## The Formula Bar {#formula-bar}

The **Formula Bar** is the wide strip above the column letters. Click `B4` and it shows what is really inside, such as `=SUM(B1:B3)`, while the cell itself shows the result, `450`.

## The Name Box {#name-box}

To the left of the Formula Bar sits the **Name Box**. It shows the address of the cell you are on. You can also type an address like `Z100` into it and press Enter to jump straight there.

## Worked example

Imagine a monthly expense **Workbook** named `Expenses.xlsx` with a **Worksheet** tab called `Q1`:

| | A | B |
|---|---|---|
| **1** | Month | Cost |
| **2** | Jan | 100 |
| **3** | Feb | 150 |
| **4** | Mar | 200 |
| **5** | Total | `=SUM(B2:B4)` |

- Clicking cell `B5` shows `B5` in the **Name Box**.
- The grid displays `450` in `B5`, while the **Formula Bar** displays `=SUM(B2:B4)`.
- The **Cell range** `B2:B4` covers three cells: `B2`, `B3`, and `B4`.

## Common mistake

A common slip is typing over a calculated cell without checking the **Formula Bar** first. If you type `450` over `=SUM(B2:B4)`, you erase the live calculation. When January later changes from `100` to `120`, the total stays at `450` instead of becoming `470`.

## Try it yourself

Open a blank file and type `5` in `A1` and `7` in `A2`. In `A3`, type `=A1+A2` and press Enter. Now click `A3` and look in two places: the box on the left shows where you are, and the strip beside it shows what you typed. Change `A1` to `10` and watch the answer update on its own.

## Key points {#key-points}

- A **Workbook** (`.xlsx`) holds one or more **Worksheet** tabs.
- A **Cell** (`B4`) is one box; a **Cell range** (`B2:B4`) is a rectangular block.
- Every **Formula** starts with `=`; check the **Formula Bar** to see it and the **Name Box** to see your current address.
