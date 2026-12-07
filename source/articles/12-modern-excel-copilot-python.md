# Modern Excel: Copilot and Python in Excel

**Covers:** Copilot in Excel, Python in Excel, xl() function

## What problem does this solve?

Sometimes you need a complex formula drafted quickly or statistical analysis and plots that go beyond standard Excel functions. Modern Microsoft 365 Excel brings AI assistance and native Python execution directly into the spreadsheet grid.

## Copilot in Excel {#copilot-in-excel}

**Copilot in Excel** is an AI assistant that reads your data, drafts formulas, points out unusual values and builds summary charts from plain-English requests. Whether you have it depends on your Microsoft 365 plan and your organization's settings.

It reads data best with clear column headers and boundaries. An **Excel Table** (`Ctrl+T`) is a reliable way to give it that; a clean range with one header row and no merged cells can also work. Check every formula or insight before you rely on it.

## Python in Excel {#python-in-excel}

**Python in Excel** lets you run Python, including Pandas, a toolkit for working with tables, inside worksheet cells using **`=PY`**. The code runs in Microsoft's cloud, so you do not install Python yourself.

## Reading cells with xl() {#xl-function}

Inside a `=PY` cell, the **`xl()` function** reads a cell, range or table into Python, for example as a DataFrame, which is the Pandas name for a table:

```python
df = xl("SalesTable[#All]", headers=True)
df.groupby("Item")["Sales"].sum()
```

You can return a Python object, shown as a compact card, or spill its values into the grid.

## Worked example

Suppose an Excel Table named `SalesTable` holds `Item` and `Sales` columns:
1. Ask **Copilot in Excel**: *"Add a column categorizing Sales above 500 as High and others as Standard."* Copilot suggests an `IF` formula column for your Table.
2. In cell `E2`, type `=PY` to switch the Formula Bar into Python mode, then run:
   - `df = xl("SalesTable[#All]", headers=True)`
   - `df["Sales"].describe()`
3. **Python in Excel** uses Pandas to count the values, average them and show how widely they spread, then returns that summary to the sheet.

## Common mistake

Blindly trusting AI-generated formulas from **Copilot in Excel** without checking cell references or edge cases can introduce silent errors. Treat Copilot as a fast drafter and inspect every generated formula.

For **Python in Excel**, forgetting `headers=True` inside `xl("A1:C10", headers=True)` causes Pandas to treat your column names as the first row of data.

## Asking Copilot well

Name the columns you mean and say what result you want. "Add a column with Sales minus Cost" works better than "calculate the profit stuff". If the first answer misses, narrow the request instead of repeating it. Test any new formula on a few rows you can work out by hand.

## What to know about Python cells

Python cells run in order across the sheet, left to right and then top to bottom. Define a variable before the cell that uses it. Because the code runs in the cloud, it needs a connection and cannot open files on your computer. It also needs a Microsoft 365 plan that includes the feature.

## Choosing a tool

Use an ordinary formula when it does the job, because anyone can read and check it. Reach for Python when you need a statistic or a chart that would take many formulas.

## Key points {#key-points}

- Give **Copilot in Excel** clean data, ideally an **Excel Table** (`Ctrl+T`), and always verify what it produces.
- Use `=PY` for **Python in Excel** to run Pandas analysis in Microsoft's cloud.
- Use the **`xl()` function** with `headers=True` to load ranges and tables into DataFrames.
