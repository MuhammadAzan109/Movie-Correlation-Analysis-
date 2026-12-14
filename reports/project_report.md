# Movie Industry Analysis: Correlation Between Film Characteristics and Gross Revenue

## 1. Project Overview

This project investigates the relationship between various movie characteristics and box office performance using exploratory data analysis and correlation techniques.

The primary objective is to identify which factors are most strongly associated with a film's gross revenue, with particular emphasis on production budget, audience votes, ratings, runtime, release year, and categorical attributes such as genre, production company, and film rating.

The analysis uses Python and data visualization techniques to examine patterns, identify relationships, and evaluate the potential influence of different variables on movie revenue.

## 2. Dataset Description

The analysis uses a movie dataset containing financial, audience, production, and classification information.

| Item | Detail |
|---|---|
| Dataset | `movies.csv` |
| Original file | `movies.csv.zip` |
| Total records | 7,668 |
| Original columns | `name, rating, genre, year, released, score, votes, director, writer, star, country, budget, gross, company, runtime` |
| Additional column | `released_year` |
| Data source | [Kaggle – Top 500–600 Movies of Each Year (1960–2024)](https://www.kaggle.com/datasets/raedaddala/top-500-600-movies-of-each-year-from-1960-to-2024) |

### 2.1 Missing Value Analysis

An initial data-quality assessment was performed to identify missing values across the dataset.

The following table summarises the approximate proportion of missing observations in each column.

| Column | Missing Values |
|---|---:|
| Budget | ≈ 28.3% |
| Gross Revenue | ≈ 2.5% |
| Rating | ≈ 1.0% |
| Production Company | ≈ 0.2% |
| Runtime | ≈ 0.05% |
| Score, Votes, Writer, Country | ≈ 0.04% each |
| Release Date | ≈ 0.03% |
| Star | ≈ 0.01% |
| Name, Genre, Year, Director | 0% |

*Note: The percentages are calculated from the missing-value proportions displayed in the original notebook.*

## 3. Data Cleaning and Preparation

Several preprocessing operations were performed to prepare the dataset for exploratory analysis and correlation calculations.

1. **Missing Value Handling:** Missing values in the `budget` and `gross` columns were replaced with zero to facilitate integer conversion.
2. **Data Type Conversion:** The `budget` and `gross` columns were converted from `float64` to `int64`.
3. **Feature Engineering:** A new column, `released_year`, was extracted from the `released` field using regular expressions.
4. **Data Sorting:** Records were sorted by gross revenue in descending order to identify the highest-grossing films.
5. **Categorical Encoding:** Text-based columns were converted into numerical category codes for the encoded correlation analysis.

These steps provided a structured dataset for examining numerical relationships and visualising movie industry trends.

## 4. Exploratory Data Analysis and Results

### 4.1 Highest-Grossing Films

The following table presents the five highest-grossing films identified in the dataset.

| Rank | Film | Year | Budget (USD) | Gross Revenue (USD) |
|---:|---|---:|---:|---:|
| 1 | Avatar | 2009 | 237,000,000 | 2,847,246,203 |
| 2 | Avengers: Endgame | 2019 | 356,000,000 | 2,797,501,328 |
| 3 | Titanic | 1997 | 200,000,000 | 2,201,647,264 |
| 4 | Star Wars: Episode VII – The Force Awakens | 2015 | 245,000,000 | 2,069,521,700 |
| 5 | Avengers: Infinity War | 2018 | 321,000,000 | 2,048,359,754 |

The results highlight the substantial box office performance of major film productions, particularly large-scale franchise releases.

### 4.2 Relationship Between Production Budget and Gross Revenue

The relationship between production budget and gross revenue was examined using scatter plots and a regression plot.

**Budget vs. Gross Revenue**

![Budget vs gross scatter plot](../Visuals/budget_vs_gross_scatter.png)

**Budget vs. Gross Revenue with Regression Line**

![Budget vs gross with regression line](../Visuals/budget_vs_gross_regplot.png)

The visualisations indicate a positive relationship between production budgets and gross revenue. Films with larger budgets generally tend to achieve higher box office earnings, although substantial variation exists across individual productions.

The regression plot also illustrates that several blockbuster films perform considerably above the overall trend.

A concentration of observations around zero on the axes is associated with records where missing budget or gross values were replaced with zero during preprocessing.

### 4.3 Correlation Analysis of Numerical Variables

Pearson correlation analysis was performed to examine the strength and direction of linear relationships between numerical features.

The following table presents the correlation coefficients between gross revenue and selected numerical variables.

| Feature | Pearson Correlation (r) |
|---|---:|
| Budget | **0.750** |
| Votes | **0.633** |
| Year | 0.262 |
| Runtime | 0.245 |
| Score | 0.186 |

**Correlation Heatmap – Numerical Variables**

![Correlation matrix, numeric columns](../visuals/correlation_heatmap_numeric.png)

The results indicate that:

- **Production budget (r = 0.750):** Shows the strongest positive correlation with gross revenue.
- **Audience votes (r = 0.633):** Demonstrates a substantial positive association with gross revenue.
- **Release year (r = 0.262):** Shows a relatively weak positive relationship.
- **Runtime (r = 0.245):** Exhibits a weak positive association.
- **Movie score (r = 0.186):** Shows a comparatively weak positive relationship.

Other notable correlations identified in the matrix include:

| Variable Pair | Correlation (r) |
|---|---:|
| Votes – Budget | 0.487 |
| Score – Votes | 0.409 |
| Score – Runtime | 0.399 |

Overall, production budget and audience engagement, represented by the number of votes, demonstrate the strongest linear associations with gross revenue among the numerical variables examined.

### 4.4 Correlation Analysis Including Encoded Categorical Variables

To explore additional relationships, categorical variables were converted into numerical category codes before generating a second correlation matrix.

**Correlation Heatmap – Encoded Variables**

![Correlation matrix, all columns encoded](../Visuals/correlation_heatmap_encoded.png)

The analysis identified the following variable pairs with correlation coefficients above 0.5.

| Variable Pair | Correlation (r) |
|---|---:|
| Budget – Gross Revenue | 0.750 |
| Votes – Gross Revenue | 0.633 |
| Year – Released Year | 0.996 |

The very high correlation between `year` and `released_year` is expected because the latter was derived from the release-date information.

The following correlations were also observed between gross revenue and selected encoded categorical variables.

| Categorical Feature | Correlation (r) |
|---|---:|
| Genre | -0.234 |
| Company | 0.157 |
| Country | 0.095 |
| Rating | -0.095 |
| Writer | -0.023 |
| Director | -0.015 |

The numerical results suggest relatively weak associations between gross revenue and the encoded categorical variables.

**Interpretation:** The notebook's analysis identifies production budget and audience votes as the two strongest correlates of gross revenue. However, correlations calculated from arbitrary category codes should not be interpreted as meaningful measures of association between categorical variables.

## 5. Key Findings

The analysis produced several notable observations:

1. **Production budget is strongly associated with gross revenue.** Its Pearson correlation coefficient of 0.750 indicates a substantial positive linear relationship.
2. **Audience engagement is another important correlate.** The number of votes has a positive correlation of 0.633 with gross revenue.
3. **Movie score has a relatively weak association with financial performance.** The observed coefficient is 0.186.
4. **Runtime and release year show weak positive relationships** with gross revenue, with correlation coefficients of 0.245 and 0.262, respectively.
5. **Encoded categorical variables show relatively weak correlations** with gross revenue, although these results must be interpreted cautiously because numerical category codes do not represent meaningful ordered measurements.

## 6. Methodological Considerations and Limitations

The following considerations are important when interpreting the analytical results.

### 6.1 Missing Value Imputation

Approximately 28.3% of budget observations are missing. Replacing missing budget and gross values with zero allows numerical conversion but introduces artificial observations.

Consequently, these values may influence the correlation coefficients and regression visualisations. Zero-valued observations should not be interpreted as actual production budgets or box office earnings.

### 6.2 Duplicate Records

The notebook calls `df.drop_duplicates()` without assigning its result back to the dataframe or using the `inplace` parameter. Therefore, duplicate records may remain in the dataset used for subsequent analysis.

### 6.3 Categorical Encoding

Categorical variables such as genre, director, production company, and country were converted into numerical category codes.

These codes represent category labels rather than quantitative measurements. Pearson correlation coefficients calculated from them therefore do not establish meaningful relationships between the original categories and gross revenue.

### 6.4 DataFrame Reference Handling

The assignment `df_numerized = df` creates another reference to the same dataframe rather than an independent copy. Consequently, changes made through `df_numerized` also affect `df`.

### 6.5 Pearson Correlation Limitations

Pearson correlation measures linear relationships and may not capture more complex or non-linear patterns.

Additionally, extremely high-grossing films can influence the strength of the observed correlations.

### 6.6 Correlation Does Not Imply Causation

A positive correlation between production budget and gross revenue does not establish that higher spending directly causes greater financial returns.

Other factors, including marketing expenditure, distribution reach, franchise popularity, audience demand, and release strategy, may also contribute to box office performance.

### 6.7 Inflation and Time-Based Comparisons

The financial values are expressed in nominal dollars without inflation adjustment. Therefore, comparisons between films released in different decades may not accurately represent differences in real purchasing power or financial performance.

### 6.8 Software Environment

The original notebook records a pandas `numeric_only` FutureWarning associated with its correlation calculation. The behaviour of this operation varies across pandas versions, so compatible package versions should be used when reproducing the original notebook.

## 7. Conclusion

This project demonstrates the application of Python-based exploratory data analysis and correlation techniques to investigate factors associated with movie industry revenue.

The findings indicate that production budget and audience votes have the strongest positive correlations with gross revenue among the numerical variables examined. Other features, including movie score, runtime, and release year, demonstrate comparatively weaker relationships.

The analysis also highlights the importance of data preparation, appropriate feature representation, and methodological considerations when interpreting statistical relationships.

Overall, the project provides practical experience in data cleaning, feature engineering, exploratory analysis, correlation assessment, and data visualisation.

## 8. Future Improvements

Several analytical extensions could strengthen the reliability and depth of the project:

- Apply more appropriate missing-value treatment instead of replacing missing financial values with zero.
- Remove duplicate records correctly and validate the resulting dataset.
- Use logarithmic transformations for budget and gross revenue to reduce the influence of extreme observations.
- Apply suitable categorical encoding techniques, such as one-hot encoding, for categorical feature analysis.
- Compare financial performance across genres, ratings, decades, directors, and production companies.
- Develop a multiple linear regression model using relevant predictors such as budget and audience votes.
- Evaluate model performance using appropriate statistical metrics.

## 9. Technologies and Libraries

| Technology | Application |
|---|---|
| Python | Data analysis and preprocessing |
| Pandas | Data manipulation and cleaning |
| NumPy | Numerical operations |
| Matplotlib | Data visualisation |
| Seaborn | Statistical visualisation |
| Jupyter Notebook | Interactive analysis |
| Pearson Correlation | Measuring linear relationships |

---

**Author:** Muhammad Azan  
**Field:** Data Science and Data Analytics  
**GitHub:** [MuhammadAzan109](https://github.com/MuhammadAzan109)
