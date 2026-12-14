# Retail-revenue-analysis
What drives revenue in this retail store ? EDA + ML on 1,000 transactions
# What Drives Revenue in This Retail Store?

Using EDA and Machine Learning on 1,000 Retail Transactions (2023-2024)

## 1. Problem
Store knows TOTAL sales, but not WHAT drives them. Monthly revenue was volatile (23,620 to 53,150) with no growth trend. All 1,000 customers bought only once.

## 2. EDA Findings
- Total Revenue: 456,000 | Average: 456.00 | Median: 375.00 | Range: 25 - 2,000
- Distribution is right-skewed: most spend small, few big spenders pull average up
- Category: Electronics highest total (156,905), Beauty highest average (467.47), Clothing most transactions (351)
- Gender: Female 456.90 vs Male 455.10 - no difference
- Age: r = 0.02 - no influence
- Drivers: Price per Unit r = 0.62, Quantity r = 0.55

## 3. Machine Learning
- Target: Total Amount
- Models: Linear Regression vs Random Forest
- Linear Regression explains 86% of revenue (R2 = 0.86)
- Random Forest Feature Importance: Price per Unit and Quantity are most important
- Actual vs Predicted plot: predictions closely follow actual values

## 4. Conclusion
Spending is driven by WHAT customers buy and HOW MANY, not WHO they are.

## 5. Recommendations
1. Promote higher Price per Unit items + bundle deals to increase Quantity
2. Don't segment by Gender/Age - focus on basket size
3. Balance promotions across all 3 categories
4. Plan for volatility - stock for peak months
5. Fix retention - loyalty programme, since 0 repeat customers

## 6. Files
- `Retail ML models.ipynb` - EDA + ML code
- `retail_sales.csv` - Dataset

## 7. How to run
pip install pandas scikit-learn
jupyter notebook
