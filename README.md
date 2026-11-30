# College ROI Analysis

**Howard Wei — solo CS133 final project**

The project uses one notebook per milestone, written in the same step-by-step style as the CS133 pandas, Matplotlib, Plotly Express, and dashboard examples.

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

The notebooks read `data/raw/institutions.csv`, the saved College Scorecard snapshot. They do not retrieve live API data or read `.env`. The original source and timestamp remain in `data/manifest.json`. Milestone 1 writes a simple 15-column cleaned dataset to `data/processed/institutions.csv`.

Open [dashboard.html](interactive_charts/dashboard.html) in a browser after Milestone 3. The one HTML file includes all four panels and its chart library. Hover, zoom, and the degree dropdown work offline. There is no custom JavaScript template, server, or Streamlit app.

## Deliverables

- Four executed notebooks and the cleaned CSV.
- Six PNG/PDF figures in `figures/`.
- One complete dashboard in `interactive_charts/dashboard.html`.
- [Final report](final_submission/final_report.pdf), [editable report](final_submission/final_report.md), [rubric checklist](final_submission/RUBRIC_CHECKLIST.md), and [submission draft](final_submission/submission_text.md).

The current data contain 6,272 institutions. Outcomes describe different populations and cohorts; comparisons are associations, not causal college returns. Peer review and optional machine learning are omitted. Howard Wei will make the slides separately.

GitHub is unchanged. Review and push the completed work to [the repository](https://github.com/HowardWei123/college-roi-analysis), submit the assignment, and deliver the presentation by the course deadline. See [LICENSE](LICENSE).
