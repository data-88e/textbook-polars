# Conversion status: `datascience` to Polars

Converted from [data-88e/textbook](https://github.com/data-88e/textbook). Commit `06175a5` holds the unchanged
originals, so any page can be compared with its first version. The old built site in `docs/` was left out
because the publishing workflow rebuilds it.

| chapter | pages that use `datascience` | state |
|---|---|---|
| 0 Introduction | index | pending |
| 1 Demand | 01-demand, 02-example, 03-log-log, 04-elasticity | converted, awaiting approval |
| 2 Supply | 01-supply, 02-eep147-example, 03-sympy, 04-market-equilibria | pending |
| 3 Public | surplus | pending |
| 6 Inequality | inequality, historical-inequality | pending |
| 7 Game theory | bertrand, cournot, equilibria-oligopolies | pending |
| 11 Econometrics | single-variable, statsmodels, multivariable | pending |
| 12 Environmental | MAC, KuznetsHypothesis-Copy1 | pending |

Chapters 4, 5, 8, 9 and 10 do not import `datascience`. Their text still needs a check for mentions of it.

## Rules

- Polars 2.2.0 and matplotlib. Use `pl.col("x")` in expressions and `df["x"]` for one column.
- Change only text that the switch requires. List other errors below.
- Helper functions go in the page's first cell, copied from `conversion/helpers.py` in the course repository.
  Used so far: `plot_best_fit_line` (01-demand/02-example).
- Run the old and new pages, compare them, and save new outputs only for cells whose code changed. The book shows
  saved outputs; building it does not run the notebooks.
- Remove `datascience` from `requirements.txt` and `dev-requirements.txt` after the last chapter.

## Errors in the original

| page | problem | state |
|---|---|---|
| 01-demand/04-elasticity | The first cell imported a `utils` file that does not exist in the folder and a plot style that matplotlib renamed, so the page could not be run. | fixed |
