# European Employment by Sex

This project analyses [Eurostat employment rates](https://ec.europa.eu/eurostat/databrowser/view/tesem010__custom_21626893/default/table) for people aged 20–64. It tracks employment trends in Croatia from 2009 to 2025 and compares the gender employment gap with Germany and the EU-27.

## Key Findings

- Croatia’s gender employment gap narrowed from **12.7 to 5.0 percentage points** between 2009 and 2025.
- For both women and men, using the 2022 employment rate as a forecast produced a lower mean absolute error than linear regression on the 2023–2025 test data.

## How to Run

Install dependencies with `python -m pip install -r requirements.txt`. Place the Eurostat CSV at `data/employment_by_sex.csv` and run notebooks `01`–`04` in order from the project root.

**Tools:** Python, pandas, Matplotlib, seaborn, scikit-learn, Jupyter.