# Optimizing Advertising Spend with Data Science & Machine Learning

**Marketing Analytics | Data Engineering | Predictive Modelling | Business Economics**

An analytical case study examining online advertising performance across campaigns, placements and banner formats. The project uses data preparation, exploratory analysis and machine learning to examine the relationship between advertising expenditure, engagement and attributed sales.

> **Implementation:** The original working files are on the repository's [master branch](https://github.com/Aperc24/Marketing-Spend-Analysis-Using-Data-Science-and-ML/tree/master). The following links point directly to that branch.

- [Analysis and modelling notebook](https://github.com/Aperc24/Marketing-Spend-Analysis-Using-Data-Science-and-ML/blob/master/Optimizing%20Advertising%20Spend%20using%20Data%20Science%20and%20Machine%20Learning.ipynb)
- [Business report](https://github.com/Aperc24/Marketing-Spend-Analysis-Using-Data-Science-and-ML/blob/master/Optimizing%20Advertising%20Spend%20with%20Data%20Science%20and%20Machine%20Learning.pdf)
- [Advertising performance dataset](https://github.com/Aperc24/Marketing-Spend-Analysis-Using-Data-Science-and-ML/blob/master/online_advertising_performance_data.csv)

## 1. Business objectives

Marketing teams must allocate finite budgets while improving engagement, conversions and commercial returns. The aim is to develop a repeatable analytical workflow that helps stakeholders compare advertising performance, investigate drivers of variation and identify opportunities to test more effective resource allocation.

**Business questions**

- Which campaigns, placements and banners generate stronger attributed sales relative to advertising costs?
- How do engagement, impressions and clicks relate to performance?
- Can a predictive model estimate advertising yield from observed campaign attributes?
- What additional evidence is needed to reallocate budgets responsibly and improve net contribution?

**Intended users:** Marketing, Product Management, Finance and executive decision-makers.

## 2. Dataset and data quality

The original notebook loads `online_advertising_performance_data.csv`, containing 15,408 records and 14 initial fields. Records describe advertising activity with month, day, campaign, engagement category, banner, placement, displays, cost, clicks, revenue, post-click conversions and post-click sales amount.

| Data engineering step | Recorded result |
|---|---:|
| Source records | 15,408 |
| Empty columns removed | 2 |
| Records missing placement removed | 413 |
| Exact duplicates removed | 5 |
| Records after initial cleansing | 14,990 |
| Final modelling dataset after additional missing-value filtering | 14,926 |

The notebook explores numerical distributions and correlations, engineers performance ratios, compares campaign/placement/banner combinations and encodes categorical fields.

Do not assume the public dataset is unrestricted for every use: confirm the original source and authorization before redistributing it or applying its licence to data.

## 3. Metrics and analytical approach

| KPI | Recommended business definition |
|---|---|
| CTR | Total clicks / total displays |
| CPC | Total advertising cost / total clicks |
| Revenue per click | Total advertising revenue / total clicks |
| Cost per conversion | Total cost / total post-click conversions |
| Post-click sales ROAS | Total post-click sales / total advertising cost |
| Net contribution after advertising | Attributable contribution before ad spend − advertising cost |

**Important distinction:** The historical notebook names its model target `ROI`, but defines it as `post_click_sales_amount / (cost + 1)`. This is a smoothed sales-yield proxy, not conventional ROAS or net-profit ROI. The notebook also uses denominator adjustments and row-level ratio averages in its exploratory charts. For management reporting, use ratio-of-sums with explicit zero-denominator handling and confirm metric definitions with Finance.

### Workflow

1. Import the CSV and inspect quality, types, missing values and duplicates.
2. Engineer cost, engagement and sales-yield metrics.
3. Visualize campaign, banner and placement performance using Matplotlib, Seaborn and Plotly.
4. Train a random forest regressor to predict the historical yield proxy using cost, clicks, displays, encoded engagement, campaign and placement.
5. Tune hyperparameters using randomized search and five-fold cross-validation.
6. Evaluate saved model performance on a 20% random holdout; examine feature importance.
7. Explore an interactive prediction example. This is a prototype, not a deployed application.

## 4. Recorded model evaluation

| Model | Holdout RMSE (yield-proxy units) | Holdout R² |
|---|---:|---:|
| Baseline random forest (100 estimators) | 71.87 | 0.4997 |
| Tuned random forest | 66.41 | 0.5728 |

The saved tuned run reduced holdout RMSE by approximately **7.6%** and improved R² by about **0.073**. The notebook also reports a mean five-fold cross-validation RMSE of **99.68**, indicating substantial uncertainty and highlighting the need for stronger out-of-time validation.

These are historical saved outputs, not new benchmarks. Predictive accuracy does not establish incremental campaign impact, and no realized marketing savings or revenue uplift is claimed.

## 5. Business recommendations and economics

The project's decision-support potential extends beyond ranking campaigns by historical yield:

- Evaluate cost efficiency and attributed sales jointly, alongside volume, uncertainty and contribution margin.
- Investigate whether high average returns persist when expenditure increases; marginal return, rather than average historical return, should govern incremental budget decisions.
- Compare budget-neutral scenarios such as retaining the current mix, reallocating a limited test budget or reducing low-value spend.
- Use randomized experiments or suitable incrementality studies to determine whether changes produce additional sales, rather than simply receiving attribution for sales that would occur anyway.
- Measure incremental contribution net of advertising and fulfilment costs, customer experience and other operational constraints.

Illustrative scenario model (proposed): maximize expected incremental contribution minus advertising cost, subject to the available budget, business constraints and evidence-based spending limits. The original notebook does not implement a constrained budget optimizer or a causal model.

## 6. Reliability, limitations and improvements

Before enterprise use:

- Correct the interactive example's model-file mismatch: the notebook saves `random_forest_modelv2.pkl` but loads `random_forest_model.pkl`. Ensure the trained model and preprocessing are persisted together.
- Replace manual category mappings with a fitted preprocessing pipeline; validate new categories, positive costs and plausible impressions/click relationships.
- Modernize deprecated scikit-learn arguments (including the RMSE API and random-forest `max_features='auto'` option where unsupported).
- Use a chronological holdout where dates can be reconstructed reliably; control for seasonality, campaign mix and other confounders. Use a simple benchmark and report MAE, RMSE and R².
- Avoid treating same-period clicks, displays or engagement as known inputs for future budget decisions. Use planned or independently forecast inputs where valid.
- For prescriptive budget optimization, fit and validate response curves with diminishing returns, quantify uncertainty and test recommendations experimentally.

## 7. Reproduction

Open the original notebook and dataset together on the master branch. Required Python libraries include pandas, NumPy, Matplotlib, Seaborn, Plotly, scikit-learn, joblib and Jupyter.

```bash
git clone --branch master https://github.com/Aperc24/Marketing-Spend-Analysis-Using-Data-Science-and-ML.git
cd Marketing-Spend-Analysis-Using-Data-Science-and-ML
python -m pip install pandas numpy matplotlib seaborn plotly scikit-learn joblib notebook
jupyter notebook "Optimizing Advertising Spend using Data Science and Machine Learning.ipynb"
```

The historical notebook may require the compatibility and model-file corrections above to run from start to finish with current dependencies. Rebuild the model locally instead of loading an unverified serialized model.

## 8. Skills demonstrated

Marketing analytics · data preparation · KPI development · exploratory analysis · random forest regression · hyperparameter tuning · cross-validation · model evaluation · economics-informed decision support

**Author:** Adewale Adeyemo | [GitHub portfolio](https://github.com/Aperc24)

See the MIT licence on the default branch for repository code licensing; confirm third-party dataset rights separately.
