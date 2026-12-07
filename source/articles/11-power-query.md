# Automating Data Prep with Power Query

**Covers:** Power Query, Unpivot, Merge Queries, Append Queries

## What problem does this solve?

Every week or month, messy CSV exports arrive: wrong date types, blank summary rows, months spread across columns, or 12 regional files. Cleaning them by hand repeats the same work every time.

## Recording your steps {#power-query}

**Power Query** (on the Data tab, under Get & Transform) records your cleaning steps as a repeatable recipe. Point it at the new file, click **Refresh**, and it replays every step without changing the original files.

## Reshaping wide reports: Unpivot {#unpivot}

Many exported reports put months across the top as separate columns (`Jan`, `Feb`, `Mar`). That wide layout is hard to summarize in a PivotTable.

**Unpivot** turns those wide column headers into two tidy columns: `Attribute` (the month name) and `Value` (the sales figure). Every PivotTable and chart works cleanly on tall, unpivoted data.

## Joining side by side: Merge Queries {#merge-queries}

**Merge Queries** joins two tables using a shared key column, much like `XLOOKUP` or a SQL `JOIN`, and brings extra columns into your main table.

## Stacking rows: Append Queries {#append-queries}

**Append Queries** puts the rows of one table under another when they share the same columns, such as 12 monthly files combined into one.

## Worked example

Suppose you receive `Jan_Sales.csv` and `Feb_Sales.csv` (each with columns `Item`, `Region_ID`, `Q1`, `Q2`), plus `Regions.xlsx` mapping `Region_ID` to `Region_Name`:
1. Use **Append Queries** in **Power Query** to stack `Jan_Sales` and `Feb_Sales` into one vertical table.
2. Select `Q1` and `Q2` and choose **Unpivot** so quarters become rows, then rename `Attribute` to `Quarter` and `Value` to `Amount`.
3. Use **Merge Queries** on `Region_ID` to pull `Region_Name` from `Regions.xlsx` side by side.
4. Load the clean result into an Excel Table and refresh with one click next month.

## Common mistake

Confusing **Merge Queries** with **Append Queries** is a common slip. Remember: **Merge** makes a table *wider* by matching a key column; **Append** makes a table *taller* by stacking rows from tables with matching headers.

## Seeing and changing your steps

The Query Settings pane lists your **Applied Steps** in order. Click a step to see the data as it looked at that moment. You can delete or rename a step if it no longer helps. Name steps in plain words so you can follow them later.

## Check the data types

Look at the type icon beside each column name. A date read as text will not sort by date, and a number read as text will not add up. Set the types before you load the result into your workbook.

## When a refresh fails

A refresh often stops because a column was renamed or a file was moved. Open the query, go through the steps until one shows an error, and fix that step. Agreeing on fixed column names with whoever sends the files prevents most of these breaks.

Try it: make two small files with the same two headers. Stack them, then add a row to one file and refresh.

## Key points {#key-points}

- **Power Query** automates repeatable ETL (extract, transform, load) steps read-only from external files.
- Use **Unpivot** to turn wide month-by-month columns into tall, PivotTable-ready rows.
- Use **Merge Queries** to join columns side by side and **Append Queries** to stack matching tables vertically.
