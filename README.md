# Netflix Insight Engine 📺

**A Python exploratory data analysis project for a Netflix catalogue dataset.**

The project examines catalogue composition, release-year patterns, country and genre associations, data quality, and duration fields using Pandas and Matplotlib.

> **Scope:** this is catalogue analysis, not audience analytics. The dataset does not provide views, watch time, revenue, or actual title popularity.

## What it explores

- Movies vs TV Shows
- Missing values and duplicate rows
- Release-year distribution
- Country associations, including multi-country titles
- Genre/category associations
- Movie duration and TV show season counts
- A compact, data-driven summary

## Notebook versions

- **[Netflix Insight Engine 2.0](Netflix_Insight_Engine_2.0.ipynb)**: reproducible analysis with data upload/path handling, data-quality checks, correctly split country and genre labels, release-year analysis, separate duration analysis, and interpretation notes.
- [Original notebook](Netflix_Data_Explorer.ipynb): initial exploratory analysis.

[Open version 2.0 in Google Colab](https://colab.research.google.com/github/MithravindaU/netflix-insight-engine/blob/main/Netflix_Insight_Engine_2.0.ipynb)

## Run the notebook

1. Download a Netflix titles CSV dataset and place it beside the notebook as `netflix_titles.csv`, or upload it when prompted in Google Colab.
2. Install dependencies if needed:

   ```bash
   pip install pandas matplotlib
   ```

3. Open the notebook in Jupyter or Google Colab and run cells from top to bottom.

## Dataset documentation

The CSV is not included in this repository. Before publishing or comparing numerical results, document the exact dataset source, version/download date, and applicable license. Different snapshots can contain different rows and counts.

Expected columns include `type`, `title`, `director`, `cast`, `country`, `date_added`, `release_year`, `rating`, `duration`, and `listed_in`.

## Interpretation notes

- A title associated with multiple countries contributes to each country after the country field is split.
- A title with multiple categories contributes to each category after the genre field is split.
- Release year is not the same as the date a title was added to Netflix.
- Missing fields are analyzed rather than dropping every incomplete row.
- The dataset does not support claims about views, watch time, revenue, or viewer preferences.

## Tech stack

- Python
- Pandas
- Matplotlib
- Jupyter Notebook / Google Colab

## Author

**Mithravinda U**

[GitHub profile](https://github.com/MithravindaU)
