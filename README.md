
# 🛍️ What Drives Revenue in This Retail Store?

> Using EDA and Machine Learning on 1,000 Retail Transactions (2023-2024)

![Python](https://img.shields.io/badge/Python-3.10-blue)
![Pandas](https://img.shields.io/badge/Pandas-EDA-green)
![Scikit-Learn](https://img.shields.io/badge/ML-Scikit--Learn-orange)
![Status](https://img.shields.io/badge/Project-Complete-brightgreen)

---

## 🎯 1. Problem

The store knows **TOTAL** sales, but not **WHAT** drives them.
- Monthly revenue volatile: **23,620 to 53,150** — no growth trend
- All **1,000 customers bought only once** — retention problem

---

## 📊 2. EDA Findings

| Metric | Value |
| :--- | :--- |
| Total Revenue | 456,000 |
| Average Sale | 456.00 |
| Median Sale | 375.00 |
| Range | 25 - 2,000 |

**Key Insights:**
- 📈 Distribution is **right-skewed**: most spend small, few big spenders pull average up
- 🏆 Category: Electronics highest total (156,905) | Beauty highest average (467.47) | Clothing most transactions (351)
- 👥 Gender: Female 456.90 vs Male 455.10 — **no difference**
- 🎂 Age: r = 0.02 — **no influence**
- 🔑 Drivers: **Price per Unit (r = 0.62)** | **Quantity (r = 0.55)**

---

## 🤖 3. Machine Learning

- **Target:** Total Amount
- **Models:** Linear Regression vs Random Forest
- **🏆 Linear Regression explains 86% of revenue (R² = 0.86)**
- **Feature Importance:** Price per Unit and Quantity are most important
- **Actual vs Predicted:** Predictions closely follow actual values

---

## ✅ 4. Conclusion

> **Spending is driven by WHAT customers buy and HOW MANY, not WHO they are.**

---

## 💡 5. Recommendations

1. Promote higher Price per Unit items + bundle deals to increase Quantity
2. Don't segment by Gender/Age — focus on basket size
3. Balance promotions across all 3 categories
4. Plan for volatility — stock for peak months
5. Fix retention — loyalty programme, since 0 repeat customers

---

## 📁 6. Files

- `Retail EDA.ipynb` — Exploratory Data Analysis: revenue, category, gender, age, monthly trend, correlations.
-` Retail ML models.ipynb`
- `retail_sales.csv` — Dataset

## ▶️ 7. How to run

```bash
pip install pandas scikit-learn jupyter
jupyter notebook

Author : Mohlakoana Mokoena
