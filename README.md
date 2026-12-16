# IPL Data Analysis (Python)

## Overview
A Python/Jupyter notebook for exploratory analysis of IPL player batting statistics for a season. It focuses on individual player metrics and is separate from the IPL Power BI dashboard project covering 2008–2025.

## Data
The notebook reads `IPL Data Set.xlsx`, which is not included in this repository. Reproducing the analysis requires supplying that workbook. The notebook's saved output shows 133 player rows and 14 columns, including matches, innings, not-outs, runs, highest score, average, balls faced, strike rate, centuries, half-centuries, fours and sixes.

## How it was built
The notebook loads the spreadsheet with pandas, then uses filtering, sorting, grouping and calculated columns to explore player statistics. It imports NumPy, pandas, Matplotlib and Seaborn for data work and visualizations.

## Questions explored
- Who played the most matches, and how many appearances did players make?
- How do runs, averages and strike rates compare?
- Which players scored centuries or multiple half-centuries?
- How much of a player's total came from boundaries, and how often were they not out?
- How do runs relate to balls faced?

## Findings
In the notebook's saved output, the maximum number of matches is 17. Four players are listed at that mark: Shikhar Dhawan, Shreyas Iyer, Marcus Stoinis and Kagiso Rabada. The workbook is absent from the repository, so these saved results cannot be reproduced from the committed files alone.

## Impact
The notebook provides player-level comparisons and visualizations for batting volume and efficiency. It is distinct from the separate multi-season Power BI dashboard.

## Tools
- Python and Jupyter Notebook
- NumPy
- pandas
- Matplotlib
- Seaborn
