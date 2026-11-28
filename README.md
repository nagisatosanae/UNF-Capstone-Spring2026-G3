# Using Yelp Data to Estimate Business Demand and Identify Key Drivers

Capstone project for the Master of Data Analytics program, University of Niagara Falls Canada (DAMO-699-1, Spring 2026).

- **Team (Group 3):** Sunghoon Ahn, Eun Soo Park, Thiri Htet Oo, Jayanthi Muthuselvan
- **Advisor:** Touraj BaniRostam
- **Stack:** Databricks, PySpark, Parquet, pandas, scikit-learn, XGBoost, LightGBM, VADER, SHAP
- **Deliverables:** five notebooks in [`code/`](code), the final feature table in [`data/yelp/`](data/yelp), and the report and poster in [`report/`](report)

---

## 1. Problem Definition

Local businesses need to understand how much customer demand they attract and what drives it, but the Yelp Open Dataset has no sales or foot-traffic data. This project estimates business-level demand from Yelp data and identifies the factors most associated with it.

- **Goal:** estimate demand for each restaurant-related business and explain which features the model relies on.
- **Demand proxy:** cumulative check-in count per business, modeled as `log(1 + count)`.
- **Decision supported:** location-based and operational decisions, such as where activity concentrates and which business characteristics go with high customer activity.

---

## 2. Dataset

[Yelp Open Dataset](https://www.yelp.com/dataset/) (April 2024 release), about 10 million records and 9.2 GB as JSON. Details and reproduction steps are in [`data/yelp/README.md`](data/yelp/README.md).

| File | Raw records | Use |
|---|---|---|
| `review.json` | 6,990,280 | review volume, ratings, text length, engagement votes, sentiment |
| `business.json` | 150,346 | categories, location, attributes, opening hours |
| `checkin.json` | 131,930 | target variable (check-in timestamps per business) |

After restricting the scope to restaurant-related businesses:

- 52,286 businesses, 4,724,684 reviews, 8,515,582 check-in events
- Final table: 52,286 rows and 42 columns, of which 34 numeric features are model inputs
- Target: `log(1 + check-in count)` per business

**Data limitations:** check-ins are a proxy for demand, not revenue. Yelp users are not representative of all customers, coverage concentrates on a few metropolitan areas, and the data is a single snapshot.

---

## 3. Data Preprocessing

All large-scale steps run in PySpark on Databricks. Intermediate results are stored as Parquet.

- Raw JSON is downloaded to a Databricks Volume and converted to Parquet.
- Reviews and check-ins are aggregated to one row per `business_id` before joining, so the join does not multiply rows.
- A left join keeps the 968 businesses with no check-in record, with a target of zero.
- Nested `attributes` and `hours` fields are flattened into numeric features. Missing values are handled per feature.
- Sentiment scores are computed with VADER over the full review set using a pandas UDF.
- Feature groups: review-based (count, length, votes, sentiment), business (stars, price range, service flags), temporal (monthly activity, weekend ratio, peak-hour ratio, opening hours), and spatial (nearby business density on a latitude and longitude grid).
- High-cardinality fields such as city, state and the full category string are excluded from the model inputs.

---

## 4. Exploratory Data Analysis (EDA)

- Check-in counts are highly right-skewed. A small number of high-traffic businesses dominate, which is why the target is log-transformed.
- Before integration, EDA checked review counts, ratings, check-in activity, missing values and inconsistent records.
- Check-in activity was examined by time of day and by weekday versus weekend, and these patterns were turned into temporal features.
- Businesses are concentrated in a small number of metropolitan areas.

Figures are in [`code/02_Cleaning_EDA_FE_Yelp.ipynb`](code/02_Cleaning_EDA_FE_Yelp.ipynb) and [`code/04_Driver_Analysis_and_Interpretation.ipynb`](code/04_Driver_Analysis_and_Interpretation.ipynb).

---

## 5. Modeling Approach

The business-level table (about 52 thousand rows) is moved from Spark to pandas for model training.

| Model | Role |
|---|---|
| Linear Regression | baseline |
| Random Forest | bagging ensemble |
| XGBoost, LightGBM | gradient boosting, default and tuned |
| MLP | neural network comparison |
| SVM | high-demand classification check |

- Split: 80% train (41,828) and 20% test (10,458), `random_state=42`
- Tuning: `RandomizedSearchCV` with 30 candidates and 5-fold cross-validation inside the training set, for XGBoost and LightGBM

---

## 6. Evaluation

Regression metrics on the held-out test set. RMSE and MAE are on the `log(1 + check-ins)` scale.

| Model | RMSE | MAE | R² |
|---|---|---|---|
| **LightGBM, tuned** | **0.3849** | **0.2948** | **0.9450** |
| XGBoost, tuned | 0.3967 | 0.3018 | 0.9416 |
| LightGBM, default | 0.4096 | 0.3170 | 0.9377 |
| XGBoost, default | 0.4151 | 0.3206 | 0.9360 |
| Random Forest | 0.4383 | 0.3334 | 0.9287 |
| MLP | 0.4845 | 0.3688 | 0.9129 |
| Linear Regression | 0.7466 | 0.5739 | 0.7931 |

As a robustness check, businesses above the 75th percentile of the training target were labeled high-demand. The tuned boosting models reached about 94% accuracy and an F1-score of about 0.88 on this task.

---

## 7. Results & Insights

- Tuned LightGBM gave the best regression performance, with tuned XGBoost close behind. Both clearly outperformed the linear and neural baselines.
- SHAP analysis (TreeExplainer on a 2,000-row test sample) ranked `monthly_activity`, `review_count`, `weekend_ratio`, `is_open` and `peak_hour_ratio` highest by mean absolute SHAP value.
- Grouped into families, temporal and review-based features contribute most, followed by business attributes, sentiment and spatial density.

**Limitations**

- Check-in count is a proxy for demand, not a direct measure of revenue or transactions.
- The results are predictive associations, not causal effects.
- The strongest temporal feature, `monthly_activity`, is derived from the same check-in history as the target. The results therefore describe observed activity and should not be read as a forecast of future demand.
- The split is random. No time-based or regional holdout was used, and errors were not evaluated on the original count scale.
- Sentiment uses the lexicon-based VADER method, which misses sarcasm and aspect-level nuance.

---

## 8. Recommendations

- Use the model as decision support for comparing customer activity across restaurant-related businesses and areas, not as a sales forecast.
- Track when customers visit, such as peak-hour and weekend share, alongside review engagement. These were the signals most associated with activity.
- Before using the approach for forecasting, rebuild the features from a past window, predict a later window, and validate against real demand outcomes.
- Future work: aspect-based or transformer-based sentiment features, richer spatial encodings, and external revenue or transaction data.

---

## 9. Project Structure

```
code/
  01_Download_Yelp_Dataset.ipynb               # ingest raw JSON into a Databricks Volume
  02_Cleaning_EDA_FE_Yelp.ipynb                # cleaning, EDA, target and feature engineering (PySpark)
  03_Modeling_Phase.ipynb                      # split, model comparison, hyperparameter tuning
  04_Driver_Analysis_and_Interpretation.ipynb  # SHAP, diagnostics, spatial views
  05_Export_Final_Dataset_CSV.ipynb            # export the business-level feature table
data/yelp/
  README.md                 # dataset details and reproduction steps
  download_and_convert.py   # download the dataset and convert JSON to Parquet
  create_sample.py          # build a small sample for quick tests
  sample/                   # small JSON sample
  business_features.csv     # final feature table (52,286 rows, 42 columns)
report/                     # proposal, literature review, methodology, final report, poster
```

The notebooks were developed and run on Databricks. To rerun them, upload the notebooks, run `01` to load the data into a Volume, then run `02` to `04` in order. `05` exports the feature table produced by `02`.

---

## Contributions

- **Eun Soo Park:** dataset research and selection, data cleaning and EDA, Databricks environment setup, download and conversion scripts, sample dataset, the combined cleaning, EDA and feature engineering notebook, and later-stage hyperparameter tuning and SHAP interpretation.
- Core modeling was led by **Sunghoon Ahn**.
