# Textbook for Data 88E: Economic Models at UC Berkeley (Polars Edition)

This edition uses [Polars](https://pola.rs) for tables. The original edition, which uses the `datascience`
library from Data 8, is at [data-88e/textbook](https://github.com/data-88e/textbook).

Conversion status is in [CONVERSION.md](CONVERSION.md).

Content is stored in the content folder. Order of textbook can be changed from the `myst.yml` file.

To build the textbook, run
```
jupyter-book build .
```

This will output HTML to `_build/html`.


# NOTE: Chapter 4 - shifts.ipynb
The figures generated in this notebook are Plotly-based javascript-enbedded html files. The script portion of each figX.html file messes with the Jupyter Books ability to render the Latex symbols. You can see I commented out the creation of the html files(e.g fig1.html, etc). Then I went into each html file and commented out the script section. Then went back to the notebook and ran the cell to display the figure. There has to be an easier way!

# Publishing
The book is live at https://data88e.org/textbook-polars/. Every push to `main` publishes it again, which takes
about a minute. The Actions tab shows whether the "Jupyter Book (via myst) GitHub Pages Deploy" workflow succeeded.

The build does not run the notebooks. Run a notebook and save it before pushing, so that its new outputs appear in the book.
