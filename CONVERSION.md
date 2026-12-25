# Conversion status: `datascience` to Polars

Converted from [data-88e/textbook](https://github.com/data-88e/textbook). Commit `06175a5` holds the unchanged
originals, so any page can be compared with its first version. The old built site in `docs/` was left out
because the publishing workflow rebuilds it.

All pages are converted. Nothing in the book imports `datascience` or pandas.

| chapter | pages converted |
|---|---|
| 0 Introduction | index |
| 1 Demand | 01-demand, 02-example, 03-log-log, 04-elasticity |
| 2 Supply | 01-supply, 02-eep147-example, 03-sympy, 04-market-equilibria, utils.py |
| 3 Public | surplus |
| 4 Production | textbook_utils.py (unused imports only) |
| 5 Utility | utility, budget-constraints (unused imports only) |
| 6 Inequality | inequality, historical-inequality |
| 7 Game theory | bertrand, cournot, equilibria-oligopolies, python-classes (text), players.py |
| 11 Econometrics | single-variable, statsmodels, multivariable |
| 12 Environmental | MAC, KuznetsHypothesis-Copy1 |

Chapters 8, 9 and 10 needed no change. 10-finance/options downloads live prices and was not run.
players.py is not used by any page and was not run.

## Rules

- Polars 2.2.0 and matplotlib. Use `pl.col("x")` in expressions and `df["x"]` for one column.
- Change only text that the switch requires. List other errors below.
- Helper functions go in the page's first cell, copied from `conversion/helpers.py` in the course repository.
  Used: `plot_best_fit_line` (01-demand/02-example), `plot_lines` (06-inequality/historical-inequality),
  `plot_scatter_by_group` (12-environmental/KuznetsHypothesis-Copy1).
- Run the old and new pages, compare them, and save new outputs only for cells whose code changed. The book shows
  saved outputs; building it does not run the notebooks.
- `requirements.txt` lists every package the pages import. `datascience` used to install several of them silently.

## Results that differ from the original

- 11-econometrics/single-variable: the bootstrap draws different random samples, so its standard error is 0.00146
  instead of 0.00159 (true value 0.00144) and the text now says so. The confidence interval moves slightly too.
- Pages with Plotly figures keep their original saved figures. In 03-public/surplus only the slider labels were corrected.
- 11-econometrics/single-variable: the second example's slope is now 1.604 instead of 1.559.

## Errors in the original

| page | problem | state |
|---|---|---|
| 01-demand/04-elasticity | The first cell imported a `utils` file that does not exist in the folder and a plot style that matplotlib renamed, so the page could not be run. | fixed |
| 11-econometrics/single-variable | The second example draws new `x` and `y` but computes the slope from the first example's standard units. | fixed |
| 03-public/surplus | The label under the consumer surplus slider adds up the producers' surplus (`for person in producers`) for every price except the starting one. | fixed |
| 00-introduction/index | The text calls the CS lines yellow, but they are drawn in brown, orange and purple. | fixed |
| 06-inequality/historical-inequality | Plots of the top 10% income share are labeled "Gini Coefficient". | fixed |
| 07-game-theory/python-classes | Two versions of `Car.drive` gave a wrong error message: one used `self.miles`, which does not exist, and the other printed the mileage instead of the miles requested. | fixed |
| 07-game-theory/equilibria-oligopolies | A leftover note, "old plot code -- this cell is removed", still shows on the page. | fixed |
| deploy.yml | The workflow asked for Node 18, but the current builder says it needs Node 22. | fixed |
