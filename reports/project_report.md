# Project Report: Movie Industry Correlation Analysis

## 1. Objective

Explore a movies dataset and identify which features are most correlated with a film's **gross earnings**, with a focus on budget, votes, score, runtime, year and (encoded) categorical fields such as company, genre and rating.

## 2. Data

| Item | Detail |
|---|---|
| File | `movies.csv` (loaded from `movies.csv.zip`) |
| Rows | 7,668 (derived from the missing-value shares in the notebook output) |
| Original columns | `name, rating, genre, year, released, score, votes, director, writer, star, country, budget, gross, company, runtime` |
| Added column | `released_year` (4-digit year extracted from `released`) |
| Source | https://www.kaggle.com/datasets/raedaddala/top-500-600-movies-of-each-year-from-1960-to-2024 |

### Missing values

The notebook prints each column's missing share. The values are **fractions** (the `%` sign in the printed text is a label only), so for example `budget - 0.283...` means about 28.3% missing.

| Column | Missing |
|---|---|
| budget | ≈ 28.3% |
| gross | ≈ 2.5% |
| rating | ≈ 1.0% |
| company | ≈ 0.2% |
| runtime | ≈ 0.05% |
| score, votes, writer, country | ≈ 0.04% each |
| released | ≈ 0.03% |
| star | ≈ 0.01% |
| name, genre, year, director | 0% |

## 3. Cleaning and Preparation

1. Filled missing `budget` and `gross` with `0` so the columns could be converted to integers.
2. Converted `budget` and `gross` from `float64` to `int64`.
3. Extracted `released_year` from the `released` text with a regular expression.
4. Sorted the table by `gross` (descending).
5. For the second correlation matrix, converted every text (`object`) column to category codes.

## 4. Results

### 4.1 Highest-grossing films

| Rank | Film | Year | Budget (USD) | Gross (USD) |
|---|---|---|---|---|
| 1 | Avatar | 2009 | 237,000,000 | 2,847,246,203 |
| 2 | Avengers: Endgame | 2019 | 356,000,000 | 2,797,501,328 |
| 3 | Titanic | 1997 | 200,000,000 | 2,201,647,264 |
| 4 | Star Wars: Episode VII, The Force Awakens | 2015 | 245,000,000 | 2,069,521,700 |
| 5 | Avengers: Infinity War | 2018 | 321,000,000 | 2,048,359,754 |

### 4.2 Budget vs gross

![Budget vs gross scatter plot](../visuals/budget_vs_gross_scatter.png)

![Budget vs gross with regression line](../visuals/budget_vs_gross_regplot.png)

The regression line slopes upwards: bigger budgets tend to go with bigger gross earnings, though the spread is wide and a few blockbusters sit far above the line. A band of points along both axes comes from rows whose missing budget or gross was filled with 0.

### 4.3 Correlation with gross (numeric columns)

| Feature | Pearson r with `gross` |
|---|---|
| budget | **0.750** |
| votes | **0.633** |
| year | 0.262 |
| runtime | 0.245 |
| score | 0.186 |

![Correlation matrix, numeric columns](../visuals/correlation_heatmap_numeric.png)

Other notable pairs in the matrix: `votes` and `budget` (0.487), `score` and `votes` (0.409), `score` and `runtime` (0.399).

### 4.4 Correlation after encoding text columns

![Correlation matrix, all columns encoded](../visuals/correlation_heatmap_encoded.png)

After converting text columns to category codes, the pairs with correlation above 0.5 were:

| Pair | r |
|---|---|
| budget – gross | 0.750 |
| votes – gross | 0.633 |
| year – released_year | 0.996 (the second column is derived from the first, so this is expected) |

Correlations with gross for some encoded columns: genre −0.234, company 0.157, country 0.095, rating −0.095, writer −0.023, director −0.015.

**Conclusion in the notebook:** votes and budget have the highest correlation with gross earnings; company has a low correlation.

## 5. Notes and Limitations

These describe how the analysis was done, so readers can interpret the numbers correctly.

1. **Missing values filled with 0.** About 28% of films have no budget, and those became `0`. Zeros are not real budgets, so correlations and the regression line that include them are affected. Re-running with missing rows dropped would show how much.
2. **Duplicates not removed.** `df.drop_duplicates()` is called but its result is not stored (and not `inplace`), so the data used afterwards still includes any duplicates. Its full printed table also makes the notebook file large (about 9.6 MB), which can make GitHub's preview slow or fail; viewing it through nbviewer or downloading it works as a fallback.
3. **Encoded categories are arbitrary.** Category codes follow alphabetical order, not any real scale, so Pearson correlations for company, director, star, genre, etc. are not meaningful measures of association.
4. **Alias, not copy.** `df_numerized = df` points to the same table, so encoding the text columns also changes `df`.
5. **Linear relationships only.** Pearson correlation can miss non-linear patterns and is sensitive to extreme blockbusters.
6. **Correlation is not causation.** High-budget films also tend to get wide releases and marketing; budget alone does not "cause" gross.
7. **No inflation adjustment.** Older and newer films are compared in nominal dollars.
8. **Environment.** The saved warnings (`numeric_only` FutureWarning) come from pandas 1.x on Python 3.10; newer pandas raises an error for the same `df.corr()` call, hence the version pin in `requirements.txt`.

## 6. Conclusions

- Budget and number of votes are the two features most strongly associated with gross earnings in this dataset (r ≈ 0.75 and 0.63).
- Score, runtime and release year show only weak positive relationships with gross.
- Text columns need proper encoding (one-hot, target encoding) before correlations can say anything about them.

## 7. Next Steps

- Handle missing budget/gross as missing rather than 0, and re-compare the correlations.
- Remove duplicates properly and re-check the results.
- Use log scales for budget and gross to reduce the effect of extreme blockbusters.
- Group by genre, rating, decade, director and company to compare average gross.
- Fit a simple regression model (gross ~ budget + votes) and evaluate it.
