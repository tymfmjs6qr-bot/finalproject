# Sedentary Digital Habits: The Impact of Screen Time on Adolescent BMI Percentiles

## Student Information
* **Name:** 許皓崴 (Hao-Wei Xu)
* **Student ID:** 112370236

## Project Repository
* **URL:** https://github.com/tymfmjs6qr-bot/finalproject.git

## Presentation Video
* **URL:** https://youtu.be/P9arjGDsjds?si=4W7O3GyMh9_qA0sd
---

## 📌 Project Overview & Research Question
Sedentary digital habits represent an escalating public health concern for modern youth. The core objective of this study is to evaluate the precise predictive power of screen media immersion on physical body mass development.

* **Core Research Question:** To what extent does cumulative daily recreational screen time—aggregated from television watching and computer utilization—predict Body Mass Index (BMI) percentiles among adolescents?
* **Data Source:** Microdata extracted from the 2007 dataset of the CDC's **Youth Risk Behavior Surveillance System (YRBSS)**.
* **Final Analytical Sample Size ($n$):** **12,844 valid student observations** (established following structured listwise deletion for missing observations to preserve data integrity).

---

## 💻 Technical Workflow & Python Coding
The complete data engineering, modeling, and plotting pipelines were developed inside a Jupyter Notebook environment using standard data science libraries:

1. **Feature Engineering:** I combined TV and computer time into a single variable for screen time to represent cumulative sedentary behavior.
2. **Statistical Modeling:** I used the `statsmodels` library to run the Ordinary Least Squares (OLS) Linear Regression model and get the regression summary.
3. **Data Visualization:** I used `seaborn` and `matplotlib` to create the regression lines and show the visual trends on my dashboard.

---

## 📊 Core Empirical Findings

### 1. Basic Exploratory Data Analysis (EDA)
* **Screen Time Profile:** High school students in the sample spend an average of **7.29 hours** on screens daily.
* **BMI Distribution:** The sample median BMI sits at the **70.20th percentile**, suggesting that high sedentary behavior aligns tightly with heavier body mass profiles.

### 2. Core OLS Regression Results
* **Overall Model Fitness:** Highly statistically significant ($F = 71.07$, $p < 0.001$), allowing for a confident rejection of the null hypothesis.
* **Model Explanatory Power:** $R^2 = 0.006$ (0.6% of the variance in BMI percentile is explained by screen time, which represents a standard baseline in behavioral microdata).
* **Baseline Intercept ($\beta_0$):** **59.69** ($p < 0.001$), which is the predicted baseline BMI percentile for a student with zero screen hours.
* **Regression Slope ($\beta_1$):** **+0.7058** ($p < 0.001$).
  * **Key Finding:** Each additional hour of daily recreational screen time predicts a **0.71 percentage point increase** in an adolescent's BMI percentile.

### 3. Advanced Gender Subgroup Trends
By executing a sex-stratified regression analysis, I discovered a prominent gender gap regarding sedentary risk:
* **Male adolescents exhibit a substantially steeper regression slope** compared to female students, indicating a heightened sensitivity to extreme digital immersion.
* While females display a slightly higher baseline BMI percentile at zero screen hours, the predicted BMI for male teenagers escalates at a much faster rate and **officially overtakes females beyond the threshold of 11 to 12 hours of daily screen time**.

---

## 🏁 Practical Conclusions
1. **Sedentary Risk:** The data science workflow successfully validated that recreational screen reliance operates as a statistically significant predictor of elevated adolescent body mass outcomes.
2. **Gender Vulnerability:** Public health interventions must incorporate sex-specific considerations, given that male teenagers show higher vulnerability under heavy digital screen exposure.
3. **Observation Limit:** This study establishes a compelling predictive association; however, because the YRBS dataset is observational, absolute causal mechanisms cannot be strictly concluded.