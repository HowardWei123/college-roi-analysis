# College ROI Analysis

**Howard Wei · Solo final project**

Four Jupyter notebooks analyze college cost, debt, completion, earnings, income differences, and missing data using the U.S. Department of Education's College Scorecard. Each notebook contains its own code, explanations, and executed results.

| Notebook | What it contains |
| --- | --- |
| [Milestone 0: dataset audit](milestone_0_dataset_audit.ipynb) | Source, optional API/CSV retrieval, all selected field definitions, data types, missingness, duplicates, and initial problems |
| [Milestone 1: cleaning and statistics](milestone_1_cleaning_statistics.ipynb) | Justified cleaning, cleaned CSV, descriptive statistics, ANOVA/Welch, regression with confidence intervals, and a chi-square test with interpretation |
| [Milestone 2: static visualizations](milestone_2_static_visualizations.ipynb) | Six PNG/PDF figures, a connected story, design rationale, accessibility, and bias critiques |
| [Milestone 3: interactive exploration](milestone_3_interactive_exploration.ipynb) | One HTML dashboard with shared filters, scatter, medians, coverage, and state comparisons |

## Run the notebooks

Use Python 3.10 or newer. From this folder in PowerShell:

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m jupyterlab
```

If the existing `.venv` reports a missing Python executable, recreate it using an installed Python version first.

Open each notebook in order, select the Python kernel, and use **Restart Kernel and Run All Cells**. You can also open them in VS Code and select `.venv` as the kernel. On macOS/Linux, use `.venv/bin/python` instead.

The prepared local data are included in the submission ZIP. Milestone 0 defaults to that saved snapshot and needs no API key. On a fresh GitHub checkout, choose `SOURCE = "csv"` and supply the official `Most-Recent-Cohorts-Institution.csv`, or choose `SOURCE = "api"` and configure `.env` with the two variables below. The API option uses `COLLEGE_SCORECARD_API_KEY` and the official `COLLEGE_SCORECARD_API_URL`; no other notebook reads credentials.

In Milestone 3, run both cells and open `interactive_charts/dashboard.html`. This single file contains all charts and shared filters, with embedded data and Plotly. It works offline without Jupyter or a server. State comparison bars replace the map.

## Files to submit

- The four notebooks above, with their saved outputs.
- `data/processed/institutions.csv`, plus the source manifest and audit tables in `data/`.
- Six PNG/PDF pairs in `figures/` and interactive exports in `interactive_charts/`.
- [Nine-page report](final_submission/final_report.pdf) and [editable report text](final_submission/final_report.md).
- [Rubric checklist](final_submission/RUBRIC_CHECKLIST.md) and [submission text](final_submission/submission_text.md).

The current snapshot contains **6,272 institutions**. Its source timestamp and hashes are in `data/manifest.json`. Recollecting data can change results; rerun the notebooks and update the report and slides before submitting a new snapshot. The optional machine-learning extension is omitted. Peer review is omitted for this solo project.

The local `submission_bundle.zip` contains the complete notebook project and prepared data, excluding `.env`, the virtual environment, and the large original backup. CSVs and local data remain gitignored. Results are institution-level associations, not causal college returns or personal salary forecasts.

## Submission status

Everything remains local. No commit or push was made. Howard Wei will prepare the eight-minute presentation separately; no generated slides or speaker notes are included. Review and push the completed work to [HowardWei123/college-roi-analysis](https://github.com/HowardWei123/college-roi-analysis), submit the repository link, and deliver the presentation. The supplied deadline is **11:59 p.m. Monday, December 7, 2026**, in the course's timezone.

MIT license: [LICENSE](LICENSE).
