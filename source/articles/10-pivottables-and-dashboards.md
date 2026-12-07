# PivotTables and Interactive Dashboards

**Covers:** PivotTable, Value Field Settings, Calculated Field, Slicer, Timeline, PivotChart, Sparkline

## What problem does this solve?

Writing new `SUMIFS` formulas every time someone wants sales by region, product or quarter is slow and rigid.

## PivotTables {#pivottable}

A **PivotTable** summarizes thousands of rows in seconds. You drag fields into Rows, Columns, Values and Filters, and rearrange them as the questions change.

## Value Field Settings {#value-field-settings}

A number dropped into Values is usually summed. Open **Value Field Settings** to switch to Count, Average, Min or Max, or use **Show Values As** for a share such as `% of Grand Total`.

## Calculated Fields {#calculated-field}

For a figure built from other fields, such as `Profit / Sales`, add a **Calculated Field** inside the PivotTable instead of a helper column in the source data.

## Slicers {#slicer}

A **Slicer** is a panel of filter buttons. It shows what is filtered at a glance and can control several PivotTables at once.

## Timelines {#timeline}

A **Timeline** is a date slider that filters by days, months, quarters or years.

## PivotCharts {#pivotchart}

A **PivotChart** is a chart tied to a PivotTable. Filter or rearrange the table and the chart follows.

## Sparklines {#sparkline}

A **Sparkline** is a tiny trend chart inside a single cell, handy next to a row of monthly numbers. It does not need a PivotTable.

## Worked example

Suppose you have 10,000 sales rows in an Excel Table (`Item`, `Date`, `Sales`, `Profit`):
1. Insert a **PivotTable** with `Item` in Rows and `Sales` in Values.
2. Add `Sales` to **Values** a second time. In its **Value Field Settings**, set **Show Values As** to `% of Grand Total`.
3. Add a **Calculated Field** named `Margin` defined as `=Profit / Sales`.
4. Attach a **Slicer** for `Item`, a **Timeline** for `Date`, and a **PivotChart** so readers can slice the dashboard with one click.

## Common mistake

Do not assume a PivotTable shows your latest edits. It reads from a stored copy of the data (the PivotCache). Some newer Excel versions update it by themselves with **Auto Refresh**. If yours does not, or Auto Refresh is off, click **Refresh** (or press `Alt+F5`) after source data changes.

Also, blank or merged column headers can cause errors or vague field names such as `Field2`. Keep source data in a clean Excel Table first.

## Preparing the source data

Give every column a single header and keep one record on each row. Leave out subtotal rows, because the PivotTable would add them to the real figures. If a number column shows a count where you expected a sum, look for text or blank cells in it.

## Checking a total

Double-click any value in a PivotTable and Excel lists the rows behind it on a new sheet. This helps when a figure looks too high or too low.

## Planning a dashboard

Start with the question the reader asks most often. Show that answer at the top, and add only the filters that change it. A page with two clear charts is easier to use than one with eight.

Try it: build a small list of sales with an item, a month and an amount. Summarize it by item, then move the month into Columns and see how the layout changes.

## Key points {#key-points}

- A **PivotTable** summarizes large tables without formulas; **Refresh** after source edits unless **Auto Refresh** is on.
- Use **Value Field Settings** to switch aggregations or show `% of Total`, and **Calculated Fields** for Pivot-level ratios.
- Pair **Slicers**, **Timelines**, **PivotCharts**, and **Sparklines** to build interactive dashboards.
