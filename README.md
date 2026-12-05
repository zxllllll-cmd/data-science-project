# Data Science Project: What Factors Influence Restaurant Tips?

## Research Question
Do total bill amount, day of week, and smoking status meaningfully influence tip size?

## Dataset
- Source: Seaborn built-in `tips` dataset (public demo dataset)
- License: Open access, no redistribution restrictions; intended for educational use only.

## Methods & Tools
- Python 3.11, pandas, seaborn, matplotlib
- Exploratory data analysis (summary statistics, grouped bar charts, scatter plots)

## Key Findings
Weekend diners (Saturday/Sunday) tend to leave higher average bills. 
Smokers show more variance in tip amount relative to bill size, though no strong causal claim can be drawn from observational data.

## Limitation
The dataset is small (244 rows) and collected from a single restaurant context, limiting generalizability.

## How to Run
1. Create a Python 3.11 environment and install the dependencies:
   ```bash
   pip install -r requirements.txt
   ```
2. Launch Jupyter and open `analysis.ipynb`:
   ```bash
   jupyter notebook analysis.ipynb
   ```
3. Run all cells in order. The notebook loads the public `tips` dataset directly via
   `seaborn.load_dataset("tips")` (no manual download needed) and regenerates both
   figures in this directory: `bill_by_day.png` and `tip_scatter.png`.

The figures are reproduced from the code in `analysis.ipynb`; the findings above are
based on the 244 records in that dataset.

## Visualizations

- `bill_by_day.png` — average total bill by day of week (bar chart).
- `tip_scatter.png` — tip amount vs total bill, coloured by smoking status.

## Author

Liu Zixuan (mc64181) — University of Macau
