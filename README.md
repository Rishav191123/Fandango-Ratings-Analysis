
# Fandango Ratings Analysis

Does Fandango inflate its movie ratings to sell more tickets? This project explores Fandango's displayed star ratings against its true user ratings, and compares them with Rotten Tomatoes, Metacritic and IMDb.

Based on the FiveThirtyEight article "Be Suspicious Of Online Movie Ratings, Especially Fandango's" (2015) and its open dataset: https://github.com/fivethirtyeight/data

## Tools Used
Python, Pandas, NumPy, Matplotlib, Seaborn (Google Colab)

## Dataset
- `fandango_scrape.csv`: Fandango stars, rating and votes for each film
- `all_sites_scores.csv`: Rotten Tomatoes, Metacritic and IMDb scores for the same films

## What I Did
- Explored the data and extracted the release year from the film title into a new `YEAR` column
- Removed films with zero votes
- Compared displayed stars (`STARS`) with the true rating (`RATING`) using KDE and count plots
- Analysed critic vs user rating differences on Rotten Tomatoes
- Merged Fandango with the other sites and normalized all scores to a 0-5 scale
- Compared rating distributions across sites using KDE plots, histograms and a clustermap
- Looked at how the 10 lowest rated films (by RT critics) are scored on every platform

## Key Findings
- Fandango's displayed stars were rounded up compared with the true user rating
- Fandango's ratings were higher than the other sites, especially for poorly reviewed films
- Example: Taken 3 was shown with 4.5 stars on Fandango, against an average of about 1.86 on the other platforms

## Project Structure
```
Fandango-Ratings-Analysis/
├── data/
│   ├── all_sites_scores.csv
│   └── fandango_scrape.csv
├── notebook/
│   └── Fandango_Ratings_Analysis.ipynb
└── README.md
```

## How to Run
1. Open `notebook/Fandango_Ratings_Analysis.ipynb` in Google Colab or Jupyter.
2. Upload both CSV files from the `data/` folder to the same location as the notebook.
3. Run all cells in order.
