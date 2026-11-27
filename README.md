# Bollywood Box Office Analysis

An analytics project that explores which factors relate to a movie's box office collection, using **Python (EDA and regression)** and an interactive **Power BI** dashboard.

## Dashboard preview

![Power BI dashboard](Movie%20Dashboard/Screenshot%202025-05-30%20111043.png)

## Highlights

- Explored **10,000 movie records** (15 columns, no missing values) covering genre, director, lead actor, budget, ratings, runtime, language, release month and certification.
- Visualized box office distribution, budget vs revenue, ratings vs revenue, genre and language mix, runtime, release month and a correlation heatmap.
- Found that **budget is the strongest driver of box office** (correlation of about 0.71), while IMDb rating, TMDB rating and runtime show almost no relationship.
- Built a **Linear Regression** model to predict `BoxOffice_INR`, evaluated on a held-out 20% test set against a baseline:

| Model | R² | Mean absolute error |
|---|---|---|
| Baseline (predict the average) | about 0.00 | about ₹17.9 crore |
| Linear Regression | about 0.50 | about ₹11.8 crore |

- Built a **Power BI** dashboard with Genre, Director and Release Month slicers.

## Tech stack

| Area | Tools |
|---|---|
| Language | Python |
| Data handling | Pandas, NumPy |
| Visualization | Matplotlib, Seaborn, Power BI |
| Modelling | scikit-learn (LinearRegression) |

## Dataset

- A publicly available Bollywood movie dataset, included in this repo as `bollywood_movie_analytics.csv`.
- 10,000 rows and 15 columns: `Title`, `Year`, `Genre`, `Director`, `Lead_Actor`, `Budget_INR`, `BoxOffice_INR`, `IMDb_Rating`, `TMDB_Rating`, `BoxOfficeMojo_Score`, `Duration_Minutes`, `Language`, `Production_House`, `Release_Month`, `Certification`.
- **Note:** the data appears to be synthetic. It contains only 29 unique titles repeated with different years, genres and ratings, and the ratings are essentially random. This project therefore demonstrates the **analytics workflow and tooling**, not real industry conclusions.

## Key findings (from this dataset)

- **Budget matters most:** budget and box office have a correlation of about 0.71. Roughly 11% of movies earn less than their budget.
- **Ratings do not explain revenue here:** IMDb and TMDB ratings both have a correlation of about 0 with box office, and runtime is also about 0.
- **Genre and release month differences are small:** average box office by genre ranges only from about ₹27 to ₹28.5 crore, and May is the highest month by a small margin.
- **Directors and lead actors:** average box office per director or actor varies only slightly (roughly ₹26 to ₹30 crore), so no strong star effect is visible.

## Approach

1. **Load and inspect:** check shape, data types and missing values.
2. **EDA:** distributions, scatter plots, line plots, box plots and a correlation heatmap.
3. **Modelling:** one-hot encode `Genre`, use `Budget_INR`, `IMDb_Rating`, `TMDB_Rating` and `Duration_Minutes` as features, split 80/20, and train Linear Regression.
4. **Evaluate:** R², MAE and MSE on the test set, compared with an average-value baseline.
5. **Dashboard:** summarize genre, director, language, budget and rating views in Power BI.

## Project structure

```
.
├── Movie.py/
│   └── ProjDA.py                   # EDA and regression script
├── Movie Dashboard/
│   ├── Movie.pbix
│   └── Screenshot 2025-05-30 111043.png
├── Movie PPT/                      # project presentation (PDF and PPTX)
├── bollywood_movie_analytics.csv
└── README.md
```

## How to run

```bash
# 1. Clone the repository
git clone https://github.com/Sakshi-hub24/DAMajorproject--bollywood-box-office-analysis
.git
cd DAMajorproject--bollywood-box-office-analysis


# 2. Install dependencies
pip install pandas numpy scikit-learn matplotlib seaborn

# 3. Run the analysis
python "Movie.py/ProjDA.py"
```

The script reads `bollywood_movie_analytics.csv`, so run it from a folder where that path is valid, or update the file path at the top of the script. To explore the dashboard, open `Movie.pbix` in Power BI Desktop.

## Limitations

- The dataset looks synthetic, so findings should not be treated as real-world insights.
- Only a single linear model is used, with one train/test split and no cross-validation.
- Only `Genre` is encoded as a category. Director, actor, language, month and certification are not used by the model.
- Linear Regression is likely to underestimate high-grossing films.

## Future improvements

- Compare **Random Forest** and **Gradient Boosting** against Linear Regression, with cross-validation.
- Add an **ROI** measure (box office ÷ budget) to the dashboard and analysis.
- Include more categorical features (language, month, certification, director) in the model.
- Repeat the analysis on a real dataset, for example by pulling data from the IMDb or TMDB APIs.

## Author

**Sakshi Ambali**: [LinkedIn](https://linkedin.com/in/sakshi-ambali-83b0873a4) | [GitHub](https://github.com/Sakshi-hub24)
