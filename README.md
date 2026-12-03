# Bank Marketing Data Analysis

This repository contains an **Exploratory Data Analysis (EDA)** notebook on a direct marketing campaign dataset (via phone calls) from a Portuguese banking institution. The primary objective of this analysis is to understand the factors influencing customers' decisions to subscribe to a term deposit product (`response`).

##   Dataset
The dataset used in this analysis is sourced from the [UCI Machine Learning Repository (Bank Marketing Dataset)](https://archive.ics.uci.edu/ml/datasets/Bank+Marketing), publicly hosted on a GitHub repository.

- **Number of Rows:** ~45,161 customer records (after cleaning).
- **Number of Columns:** 19 initial attributes including socio-demographic information, campaign contact history, and final customer response outcomes.

##  ️ Key Analysis Features
The analysis in this notebook covers various end-to-end data science processes:
- **Explicit Data Cleaning:** Handling double header rows in the raw dataset.
- **Feature Engineering:**
  - Splitting the combined `jobedu` column into separate columns: `job` and `education`.
  - Converting time units from the `duration` column (a mix of string seconds/minutes formats) into standardized numerical values in minutes (`duration_minutes`).
  - Transforming binary categorical variables (`yes`/`no`) such as `targeted`, `default`, `housing`, and `loan` into numerical flag formats (`0` and `1`).
- **Missing Data Imputation:** Detecting missing values in the `age` and `response` columns, and imputing the `month` column using the mode.

##   Findings & Visualizations
Several key visualizations were generated in this analysis:
1. **Demographic Profile Analysis:** Customer age distribution, most common job types, marital status, and average education level.
2. **Financial vs. Response Correlation:** Analysis of the relationship between housing loan ownership (`housing_flag`) and personal loan ownership (`loan_flag`) on the customer response conversion rate (`response_rate`).
3. **Categorical Correlation Matrix Analysis (Pivot Heatmap):**
  - The relationship between job (`job`) & marital status (`marital`) on positive customer response rates.
  - The relationship between education level (`education`) & previous campaign outcomes (`poutcome`) on financial product subscription decisions.

##   Technologies Used
- **Language:** Python 3
- **Data Analysis Libraries:** `pandas`, `numpy`
- **Visualization Libraries:** `matplotlib`, `seaborn`
