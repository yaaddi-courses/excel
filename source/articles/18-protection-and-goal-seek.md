# Protecting a Sheet and Using Goal Seek

**Covers:** Protect Sheet, Cell lock, Goal Seek

## What problem does this solve?

A sheet that other people fill in can break in one keystroke, when someone types over a calculation. And sometimes you know the result you want, but not the input that produces it.

## Which cells can be edited: Cell lock {#cell-lock}

Every cell has a **Cell lock** setting, and it is on by default. It does nothing special until the tab is protected. So the work happens in this order: first unlock the cells people should fill in, then protect.

To unlock, select the input cells, press `Ctrl+1`, open the Protection tab and clear the Locked box.

## Switching protection on: Protect Sheet {#protect-sheet}

Open the Review tab and choose **Protect Sheet**. You can add a password and choose what people may still do, such as selecting cells.

Treat this as a guard against accidents, not as security. Do not rely on it to keep private information safe. If you set a password, keep a note of it somewhere sensible.

## Working backwards: Goal Seek {#goal-seek}

Open the Data tab, choose What-If Analysis, then **Goal Seek**. You fill in three boxes:

- Set cell: the cell with the result, which must hold a calculation.
- To value: the number you want it to show.
- By changing cell: the single input Excel may adjust.

Excel tries values until the result reaches your target, or tells you it could not.

## Worked example

Suppose `A1` holds a price of `20`, `B1` holds `100` units and `C1` holds `=A1*B1`, which shows `2000`.

1. You want sales of `3000`.
2. Run the tool with set cell `C1`, value `3000` and changing cell `B1`.
3. Excel changes `B1` to `150`.
4. Now unlock `A1` and `B1`, leave `C1` locked, and protect the tab.
5. You can still change price and units, but typing over `C1` is refused.

## Common mistake

Protecting the tab without unlocking anything leaves nobody able to type. If that happens, remove protection from the Review tab, unlock the inputs and protect again.

With the target tool, remember that it overwrites the input cell. Press `Ctrl+Z` if you want your old value back.

## When to use which

Reach for protection when a form or template goes to other people. Reach for the target tool when you are planning: how many units to break even, or what score you need on a last test.

## Try it yourself

Build a small loan or savings sheet with one result cell. Ask for a target and see which input Excel changes. Then protect the result and try typing over it.

## Before you send it

Test the file as if you were the person filling it in. Click every input and type a value. Then try to type over each result. If a result accepts your typing, its setting was cleared by mistake. If an input refuses you, it was never unlocked.

Color the input boxes so people can see where to type. A short note at the top saying what to fill in saves questions later.

## Key points {#key-points}

- Unlock input cells before protecting.
- Protection prevents accidents; it is not strong security.
- The target tool changes one input to reach one result.
- The result cell must contain a calculation.
