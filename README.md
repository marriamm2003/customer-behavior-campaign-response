# Customer Behavior & Campaign Response Analysis

**From Customer Profiles to Data-Driven Campaign Targeting**

A data analysis and machine learning project developed as part of the **Data Analysis for Professionals track at the National Telecommunication Institute (NTI)**.

The project explores customer profiles, spending habits, purchasing behavior, and previous campaign responses to understand which customers are more likely to accept a marketing campaign.

## Business Objective

How can customer data help a marketing team understand campaign response behavior and prioritize customers for future marketing campaigns?

The project aims to:
- Explore customer characteristics and purchasing behavior.
- Identify patterns associated with campaign response.
- Build a classification model to estimate response probability.
- Translate model predictions into a focused customer targeting shortlist and portfolio segments.

## Dataset

**Customer Personality Analysis – Marketing Campaign Dataset**

- Original records: 2,240 customers
- Original features: 29 columns
- Records after cleaning: 2,057 customers
- Target variable: `Response`

Dataset source: [Customer Personality Analysis – Kaggle](https://www.kaggle.com/datasets/imakash3011/customer-personality-analysis)

The Kaggle dataset page lists the dataset under the CC0: Public Domain license.

## Project Workflow

1. **Data Preparation & Cleaning**
   - Missing-value handling
   - Outlier and unusual-value investigation
   - Categorical value standardization
   - Repeated-profile handling

2. **Exploratory Data Analysis (EDA)**
   - Spending and income analysis
   - Campaign acceptance history
   - Purchasing channels and household characteristics
   - Correlation analysis

3. **Predictive Modeling**
   - Logistic Regression
   - Decision Tree
   - Random Forest
   - 5-fold Stratified Group Cross-Validation

4. **Threshold Optimization**
   - Validation-based threshold selection
   - Precision, Recall, and F1 evaluation

5. **Business Analysis**
   - Campaign Targeting Report
   - Customer Portfolio Segmentation
   - Data-driven recommendations and limitations

## Model Results

Logistic Regression was selected based on its highest F1-Score during cross-validation.

The classification threshold was optimized using the validation set, with **0.80** selected for the final evaluation.

**Final Test Set Performance:**

| Metric | Score |
|---|---:|
| Accuracy | 87.0% |
| Precision | 66.1% |
| Recall | 51.4% |
| F1-Score | 57.8% |

## Campaign Targeting Insights

- 56 out of 415 test customers were selected for targeting.
- 37 of the 72 actual responders were identified.
- The selected group achieved a 66.1% response rate, compared with a 17.4% overall test response rate.
- This represents a 3.8× lift over the overall test baseline.

## Customer Portfolio Segmentation

The High Response Probability + High Spending segment contained 45 customers and achieved a **71.1% actual response rate**.

The analysis also showed that high spending alone was not sufficient to identify likely campaign responders.

## Key Limitations

- Campaign cost and revenue data were unavailable, so ROI and profitability could not be evaluated.
- Final model performance was measured on one held-out test set.
- Model predictions support prioritization but do not guarantee individual customer responses.
- Observed relationships represent associations, not causal effects.

## Tools & Technologies

Python · Pandas · NumPy · Matplotlib · Seaborn · Scikit-learn · Jupyter Notebook

## How to Run

1. Download or clone this repository.
2. Make sure `marketing_campaign.csv` is in the same folder as the notebook.
3. Install the required libraries:

   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn
   ```

4. Open `Customer_Behavior_Campaign_Response.ipynb` in Jupyter Notebook or Google Colab.
5. Run the cells in order.

**Note:** The dataset is read using a tab separator (`sep="\t"`).

---

**Project Author:** Mariam Hegazy  
**Program:** Data Analysis for Professionals – NTI
