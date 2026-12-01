# College ROI Analysis

1. [Dataset audit](milestone_0_dataset_audit.ipynb): read the saved raw CSV, inspect types, count missing values and duplicates, and explain the columns.
2. [Cleaning and statistics](milestone_1_cleaning_statistics.ipynb): explicit pandas cleaning, descriptive statistics, ANOVA, Welch's check, formula regression, and chi-square with interpretation.
3. [Static visualizations](milestone_2_static_visualizations.ipynb): six short plotting examples, each with labels, PNG/PDF exports, and design/bias explanations.
4. [Interactive dashboard](milestone_3_interactive_exploration.ipynb): Plotly Express charts, subplots, one degree dropdown, and one HTML export.

## Run

Install Python and the packages in `requirements.txt`, then open the notebooks in Jupyter or VS Code. Run them in order from this project folder. Each notebook is independent except for its saved CSV input.

```powershell
python -m pip install -r requirements.txt
python -m jupyterlab
```

Milestones 0 and 1 read `data/Most-Recent-Cohorts-Institution.csv` directly, selecting 20 fields from its 3,379 columns. Milestone 1 writes the 15-column cleaned dataset to `data/processed/institutions.csv` and Milestones 2 to 3 read that cleaned file. Source details and hashes are in `data/manifest.json`. Keep the original CSV in the `data` folder when running the project.

Open [dashboard.html](interactive_charts/dashboard.html) in a browser after Milestone 3. The one HTML file includes all four panels and its chart library.

The current data contain 6,272 institutions. Outcomes describe different populations and cohorts; comparisons are associations, not causal college returns.
