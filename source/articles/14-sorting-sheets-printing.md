# Sorting, Moving Between Sheets and Printing

**Covers:** Custom Sort, Freeze Panes, Sheet reference, Print Area, Print Titles

## What problem does this solve?

A list is easy to read when it fits on one screen. Once it runs to hundreds of rows, you lose track of the headings, you cannot find the biggest value, and a printout spills across pages with no labels. A few settings fix all of this. None of them changes the values you typed.

## Ordering rows with Custom Sort {#custom-sort}

Click one cell inside your list, then open **Custom Sort** from the Data tab. Choose a column and an order. Add a second level when you want ties broken, for example by city first and then by amount.

Excel moves whole rows, so each name stays with its own figures. Be careful if you select a single column first. Excel will ask whether to expand the selection, and you should normally say yes.

## Keeping headings in view with Freeze Panes {#freeze-panes}

Open the View tab and pick **Freeze Panes**. The quickest choice is to freeze the top row. To freeze both headings and a name column, click the cell just below and to the right of what you want to keep, then freeze. This changes only what you see.

## Reading another tab with a Sheet reference {#sheet-reference}

A summary tab often needs figures that live elsewhere. A **Sheet reference** names the tab, adds `!` and then the cell, as in `=Sales!B2`. If the tab name contains a space, wrap it in single quotes: `='Q1 Sales'!B2`. You can also type `=`, click the other tab, click the cell and press Enter.

## Choosing what prints: Print Area {#print-area}

Select the cells you want on paper, then set the **Print Area** from the Page Layout tab. Notes and scratch work outside it stay off the page. Clear the setting when your list grows, or new rows will be missed.

## Repeating headings: Print Titles {#print-titles}

Open **Print Titles** on the Page Layout tab and choose the rows to repeat at the top. Every page then starts with your headings. Press `Ctrl+P` to check the preview before you use any paper.

## Worked example

You have 120 orders on a tab called `Orders`, with headings in row 1.

1. Freeze the top row so the headings stay while you scroll.
2. Run a custom sort by `City` from A to Z, then by `Amount` from largest to smallest.
3. On a second tab, type `=Orders!C2`, where column C holds `Amount`, to show the first amount after sorting.
4. Set row 1 to repeat on each printed page and preview the result.

Notice that step 3 reads a position, not a particular order. If you sort again, a different order may sit in `C2`.

## Common mistake

Freezing the top row does not repeat it on paper. People often see the headings on screen and expect them on page two. Screen and print are set separately, so set both when you need both.

## Key points {#key-points}

- Click one cell before sorting so whole rows move together.
- Freezing keeps headings on screen only.
- Use `!` after a tab name to read a cell from another tab.
- Set repeating rows for printed headings, and preview first.
