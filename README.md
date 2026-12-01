# College ROI Analysis

1. [Dataset audit](milestone_0_dataset_audit.ipynb): read the saved raw CSV, inspect types, and count missing values and duplicates.
2. [Cleaning and statistics](milestone_1_cleaning_statistics.ipynb): pandas cleaning, descriptive statistics, ANOVA, Welch's check, regression, chi-square, Pearson correlations, and a residual plot.
3. [Static visualizations](milestone_2_static_visualizations.ipynb): nine short plotting examples with labels and PNG/PDF exports, including state comparisons and earnings distributions.
4. [Interactive dashboard](milestone_3_interactive_exploration.ipynb): six Plotly panels, separate education-level and state dropdowns, and one HTML export.

Graduate-only institutions have no published net price in this file, so their price/earnings scatter has no valid pairs; the dashboard reports the available pair count.

## Run

Install Python and the packages in `requirements.txt`, then open the notebooks in Jupyter or VS Code. Run them in order from this project folder. Each notebook is independent except for its saved CSV input.

```powershell
python -m pip install -r requirements.txt
python -m jupyterlab
```

Milestones 0 and 1 read `data/Most-Recent-Cohorts-Institution.csv` directly, selecting 20 fields from its 3,379 columns. Milestone 1 writes the 15-column cleaned dataset to `data/processed/institutions.csv` and Milestones 2 to 3 read that cleaned file. Source details and hashes are in `data/manifest.json`. Keep the original CSV in the `data` folder when running the project.

Open [dashboard.html](interactive_charts/dashboard.html) in a browser after Milestone 3. The one HTML file includes all six panels and its chart library.

The current data contain 6,272 institutions. Outcomes describe different populations and cohorts; comparisons are associations, not causal college returns.
