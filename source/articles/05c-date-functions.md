# Working With Dates and Workdays in Excel

**Covers:** TODAY, NOW, EDATE, EOMONTH, NETWORKDAYS

## What problem does this solve? {#today}

Counting days between two dates by hand is slow and error-prone across 30-day months, 31-day months, February, and weekends. Excel stores each date as a serial number, a count of days from a fixed start date. That is why built-in date functions can handle calendar math for you.

**`TODAY()`** returns the current system date with no time component. It takes empty parentheses `()` and recalculates whenever the workbook opens or updates.

## Live timestamps with NOW {#now}

**`NOW()`** works like `TODAY()`, except it returns both the current date and the current time. Both `TODAY()` and `NOW()` are volatile functions, meaning they always reflect the latest clock rather than staying frozen.

## Shifting by whole months: EDATE {#edate}

When you calculate warranty expirations, subscription renewals, or 6-month review dates, adding `180` days is inaccurate because months have different lengths. **`EDATE(start_date, months)`** shifts a date forward (positive) or backward (negative) by an exact number of calendar months while keeping the same day of the month.

## Finding month-end dates: EOMONTH {#eomonth}

Billing cycles and financial closes almost always land on the last day of a month. **`EOMONTH(start_date, months)`** returns the final calendar day of the month, `months` away. Passing `0` for `months` returns the last day of the starting date's own month.

## Counting business days: NETWORKDAYS {#networkdays}

**`NETWORKDAYS(start_date, end_date, [holidays])`** counts only Monday-through-Friday working days between two dates, automatically skipping Saturdays and Sundays. You can also pass an optional range of holiday dates to exclude those too.

## Worked example

Suppose `A1` holds `2026-02-10` (a Tuesday) and `B1` holds `2026-02-16` (the following Monday):
1. `=EDATE(A1, 2)` shifts Feb 10 forward by 2 months to `2026-04-10`.
2. `=EDATE(A1, -1)` shifts Feb 10 back 1 month to `2026-01-10`.
3. `=EOMONTH(A1, 0)` returns the end of February 2026: `2026-02-28` (2026 is not a leap year).
4. `=EOMONTH(A1, 1)` returns the end of March 2026: `2026-03-31`.
5. `=NETWORKDAYS(A1, B1)` counts Tue, Wed, Thu, Fri, Mon—skipping Sat and Sun—and returns `5` working days.

## Common mistake

Using `TODAY()` or `NOW()` as an invoice creation timestamp and expecting it to stay fixed is a common slip. Because both functions recalculate every time you open the file, tomorrow's date will overwrite yesterday's. If you want a permanent date stamp, freeze it with Paste Values or type `Ctrl+;`, which enters today's date as a fixed value.

## Simple date arithmetic

Because a date is a number, you can subtract one from another to get the days between them. Adding `7` to a date gives the same weekday one week later. If a result shows up as a large number such as `46000`, apply a date format to the cell.

A handy pattern finds the first day of the current month: `=EOMONTH(TODAY(), -1)+1`. It jumps to the end of last month and then steps forward one day.

## Key points {#key-points}

- `TODAY()` returns today's date; `NOW()` returns today's date and current time.
- `EDATE` shifts a date by whole months; `EOMONTH` jumps to the last day of a month.
- `NETWORKDAYS` counts Monday–Friday workdays between two dates and can exclude a holiday list.
