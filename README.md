# A/B Test Analysis for E-commerce Website
*A statistical inference project completed as part of the Udacity Big Data Analyst Nanodegree.*

## 📌 Project Overview
The goal of this project is to analyze the results of an A/B test run by an e-commerce website. The company has developed a new web page and wants to determine if it leads to a higher conversion rate compared to the old page. 

The analysis aims to provide a data-driven recommendation: should the company implement the new page, keep the old one, or extend the experiment?

## 📊 Methodology & Research Questions
I used three different approaches to validate the results:

1. **Probability Analysis:** Calculated the raw conversion rates for the control and treatment groups to observe the baseline performance.
2. **Inference (A/B Test):** 
   - Simulated a sampling distribution under the **Null Hypothesis ($H_0$)** where $p_{new} = p_{old}$.
   - Performed 10,000 iterations to create a normal distribution of the differences.
   - Calculated the **p-value** and **Z-score** to determine the statistical significance of the observed difference.
3. **Logistic Regression:** Implemented a regression model to confirm the results and explore the impact of additional factors like user location.

## 🛠️ Technical Stack
- **Language:** Python 3.9
- **Libraries:** 
  - **Pandas (1.3.5):** Data wrangling and group aggregation.
  - **NumPy (1.26.4):** Stochastic simulations and mathematical operations.
  - **Statsmodels (0.14.0):** Statistical tests (Z-test) and Logistic Regression.
  - **Matplotlib:** Visualization of the sampling distribution.

## 🗂️ Repository Structure
- `/source`: Contains the Jupyter Notebook (`analyze_ab_test.ipynb`).
- `/data`: Includes the datasets `ab_data.csv` and `countries.csv`.
- `environment.yml` & `requirements.txt`: Environment configuration for reproducibility.

## 📈 Key Insights & Conclusions
*   **Statistical Result:** The analysis yielded a **p-value of ~0.90** and a **Z-score** that did not exceed the critical threshold of 1.64. 
*   **Interpretation:** With a p-value much higher than the standard Alpha threshold ($\alpha = 0.05$), I **fail to reject the null hypothesis**. The observed difference (11.9% for the new page vs 12% for the old) is likely due to random sampling noise.
*   **Business Recommendation:** Based on these results, the new page does not show a statistically significant improvement. I recommend **keeping the old page** to save development and deployment costs.

## 🚀 Getting Started
To replicate this analysis:

**with Anaconda**
```bash
conda env create -f environment.yml
conda activate udacity_bda_ABtest
```

**with Pip**
```bash
pip install -r requirements.txt
```



