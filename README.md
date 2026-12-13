# retail-eda-project-
Exploratory data analysis of 100,000 retail orders: univariate, bivariate and multivariate analysis, outlier detection, correlation, skewness and kurtosis, in Python.
# Exploratory Data Analysis of Large-Scale Retail Transaction Data

Univariate, bivariate and multivariate EDA on 100,000 retail orders (18 variables), built for the NextHikes IT Solutions project.

## What is covered
- Data quality checks (missing values, duplicates, formula validation)
- Univariate analysis (numerical and categorical)
- Outlier detection: boxplots, IQR method, Z-score method
- Bivariate analysis: Pearson correlation, group comparisons, hypothesis tests (ANOVA, chi-square, t-test)
- Correlation heatmap and multicollinearity check
- Multivariate analysis (category x discount, segment x age, shipping x delivery x returns)
- Skewness and kurtosis interpretation

## Key findings
- Clean data: 100,000 rows, 0 missing values, 0 duplicates.
- `final_price` is right-skewed (skew 0.93); mean about 64.2k vs median about 49.8k. All other numeric variables are uniform.
- Outliers appear only in `final_price` (1.3% by IQR); all are quantity-4, high-price orders, so they were kept.
- Spend is driven by price (r = 0.73) and quantity (r = 0.58); discount lowers it (r = -0.14).
- Discounts do not increase quantity, so deeper discounts reduce revenue per order.
- Return rate is 14.8% and is not explained by category, segment, payment method, shipping type or delivery time.

## Project structure
Retail_EDA.ipynb              main notebook (code, charts and insights)
Retail_EDA_Report.docx        written report
Retail_EDA_Presentation.pptx  presentation
data/                         retail_large_dataset.csv
images/                       charts exported by the notebook
requirements.txt              libraries needed

## How to run
pip install -r requirements.txt
jupyter notebook Retail_EDA.ipynb

## Libraries
NumPy, Pandas, Matplotlib, Seaborn, SciPy
