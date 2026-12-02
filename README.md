# Trend Analysis

This repository contains a small, browser-based spatial binning exercise for exploring how a variable's local mean and standard deviation change across coordinate bins.

## Files

- [`spatial_bin_explorer.html`](spatial_bin_explorer.html): interactive local analysis tool for CSV and Excel workbooks. Choose X, Y, and optional Z fields, select a pair of axes, set bin width and minimum pair count, and inspect mean and standard-deviation maps and trends.
- [`proportional_effect_practice.xlsx`](proportional_effect_practice.xlsx): simulated coordinate and gold sample data with editable bin width and separate X/Y bin-start columns.
- [`proportional_effect_pivot_example.xlsx`](proportional_effect_pivot_example.xlsx): the same exercise with an Excel PivotTable and a mean-versus-variance scatter plot.

## Open the HTML tool

Open `spatial_bin_explorer.html` in a modern browser. CSV files can be read offline. Excel file support loads the SheetJS browser library from its official CDN when needed; the workbook itself is processed locally and is not uploaded.

The HTML tool starts with a simulated worked example. You can load your own file, choose coordinate fields, choose the two axes to bin, set the bin width and minimum pair count, hover over bins for details, and export summary or sample data with bin identifiers.
