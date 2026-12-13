# Data

The dataset is **not included** in this repository. Download it from the original source and place it in `data/raw/`:

- Source: "https://www.kaggle.com/datasets/raedaddala/top-500-600-movies-of-each-year-from-1960-to-2024"
- Expected file: `data/raw/movies.csv.zip` (the notebook reads the zipped CSV directly)

## Data dictionary

| Column | Type | Description |
|---|---|---|
| `name` | text | Film title |
| `rating` | text | Age rating (e.g. R, PG, PG-13) |
| `genre` | text | Main genre (e.g. Action, Drama, Comedy) |
| `year` | int | Year of release as given in the dataset |
| `released` | text | Release date and country, e.g. `June 13, 1980 (United States)` |
| `score` | float | Audience rating score (0 to 10) |
| `votes` | float | Number of votes behind the score |
| `director` | text | Director |
| `writer` | text | Writer |
| `star` | text | Lead actor |
| `country` | text | Country of origin |
| `budget` | float / int | Production budget in USD (missing for about 28% of films) |
| `gross` | float / int | Worldwide gross earnings in USD |
| `company` | text | Production company |
| `runtime` | float | Running time in minutes |
| `released_year` | text | **Added in the notebook:** 4-digit year extracted from `released` |
