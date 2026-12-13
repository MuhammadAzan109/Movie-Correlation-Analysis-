# Movie Industry Correlation Analysis

An exploratory data analysis (EDA) of a movies dataset that asks one question: **which features are most strongly related to a film's gross earnings?** The project cleans the data, visualises budget vs gross, and uses Pearson correlation matrices and heatmaps to compare numeric and encoded categorical features.

![Correlation heatmap of numeric movie features](visuals/correlation_heatmap_numeric.png)

## Project Overview

| | |
|---|---|
| **Goal** | Find which movie attributes correlate most with gross revenue |
| **Dataset** | `movies.csv`, about 7,668 films and 15 columns (name, rating, genre, year, released, score, votes, director, writer, star, country, budget, gross, company, runtime) |
| **Method** | Data cleaning, scatter / regression plots, Pearson correlation, heatmaps |
| **Tools** | Python, pandas, NumPy, Matplotlib, Seaborn, Jupyter |

## Key Findings

- **Budget is the strongest predictor of gross:** Pearson correlation of **0.75**.
- **Votes come second** with **0.63**: films with more IMDb-style votes tend to earn more.
- **Weaker links to gross:** release year (0.26), runtime (0.25), score (0.19).
- **Company has a low correlation with gross** (0.16 after encoding the names as numbers).
- **Top 5 highest-grossing films** in the data: Avatar (\$2.85B), Avengers: Endgame (\$2.80B), Titanic (\$2.20B), Star Wars: The Force Awakens (\$2.07B), Avengers: Infinity War (\$2.05B).

<p align="center">
  <img src="visuals/budget_vs_gross_regplot.png" width="620" alt="Budget vs gross regression plot">
</p>

Details, tables and caveats are in [`reports/project_report.md`](reports/project_report.md).

## Project Structure

```
movie-correlation-project/
├── README.md
├── requirements.txt
├── LICENSE
├── .gitignore
├── notebooks/
│   └── Movie_Correlation_Project_.ipynb   # the full analysis (unchanged)
├── data/
│   ├── raw/                               # put movies.csv.zip here
│   ├── processed/
│   └── README.md                          # data dictionary and source
├── visuals/
│   ├── budget_vs_gross_scatter.png
│   ├── budget_vs_gross_regplot.png
│   ├── correlation_heatmap_numeric.png
│   └── correlation_heatmap_encoded.png
└── reports/
    └── project_report.md                  # methodology, findings, notes & limitations
```

## Getting Started

```bash
git clone https://github.com/<your-username>/movie-correlation-project.git
cd movie-correlation-project
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

1. Download the dataset (see [`data/README.md`](data/README.md)) and place it in `data/raw/`.
2. Open `notebooks/Movie_Correlation_Project_.ipynb`. The first cell reads the file from the original author's local path (`C:\Users\...\movies.csv.zip`), so **change that one path** to `../data/raw/movies.csv.zip` (or wherever you saved it) before running.
3. Run all cells.

> The requirements pin `pandas<2.0`. The notebook calls `df.corr()` on a table that still contains text columns, which works (with a warning) in pandas 1.x but raises an error in pandas 2.x.

## Analysis Steps

1. **Load and inspect** the data (`head`, `dtypes`).
2. **Missing values:** check the share of missing values in every column.
3. **Clean:** fill missing `budget` and `gross` with 0, convert both to integers, extract `released_year` from the `released` text, sort by gross.
4. **Visualise:** scatter plot and Seaborn regression plot of budget vs gross.
5. **Correlate:** Pearson correlation matrix and heatmap for the numeric columns.
6. **Encode text columns** as category codes, rebuild the matrix, unstack it into pairs, sort and filter pairs with correlation above 0.5.

## Notes & Limitations

- About **28% of `budget` values were missing** and were filled with `0`, which pulls correlations involving budget and gross.
- Category codes for text columns (company, director, star...) are arbitrary integers, so their correlations should not be read as strength of relationship.
- Correlation does not mean causation, and Pearson only measures *linear* relationships.
- Money values are not adjusted for inflation.

See the report for the full list.

## Possible Next Steps

- Treat missing budget/gross as missing (drop or impute) instead of 0, then re-run the correlations
- Use one-hot or target encoding for genre, rating and company
- Adjust for inflation; add log-scaled budget/gross plots
- Compare average gross by genre, rating, director and decade
- Build a simple regression model to predict gross from budget and votes

## License

Released under the [MIT License](LICENSE).

## Author

**Muhammad Azan** · [LinkedIn](https://www.linkedin.com/in/muhammad-azan-114385446/) · 
