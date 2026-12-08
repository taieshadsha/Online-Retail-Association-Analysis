# Online Retail Association Analysis

*Academic Project | Business Analytics & Market Basket Analysis*

![R](https://img.shields.io/badge/R-183D32?style=for-the-badge)
![RStudio](https://img.shields.io/badge/RStudio-50735F?style=for-the-badge)
![Market Basket Analysis](https://img.shields.io/badge/Market_Basket_Analysis-183D32?style=for-the-badge)

---

## 1. Problem Statement

Identify products that are frequently purchased together to better understand customer purchasing behavior and identify opportunities for cross-selling, product recommendations, and merchandising strategies.

## 2. Data Source and Description

The Online Retail dataset was obtained from the UCI Machine Learning Repository and contains historical transactions from a UK-based online retailer.

| Dataset Metric | Count |
|---|---:|
| Original Transaction Records | 541,909 |
| Cleaned Transaction Records | 524,878 |
| Unique Invoices | 19,960 |
| Unique Products | 4,015 |

## 3. Data Preparation and Methodology

- Removed canceled transactions and duplicate records.
- Removed missing product descriptions.
- Retained transactions with positive quantities and prices.
- Grouped products by invoice number to create shopping baskets.
- Performed exploratory data analysis.
- Applied the Apriori algorithm.
- Evaluated association rules using support, confidence, and lift.

## 4. Model Parameters

| Parameter | Value |
|---|---:|
| Minimum Support | 1% |
| Minimum Confidence | 50% |
| Minimum Rule Length | 2 |
| Association Rules Generated | 825 |

## 5. Key Findings

The strongest association rule identified a purchasing relationship between parsley, rosemary, and thyme herb markers.

**Parsley + Rosemary → Thyme**

| Performance Metric | Result |
|---|---:|
| Support | 1.02% |
| Confidence | 94.42% |
| Lift | 79.52 |
| Supporting Transactions | 203 |

The analysis also demonstrated that the most frequently purchased individual product does not necessarily have the strongest purchasing relationship with other products.

## 6. Business Recommendations

- Bundle complementary products.
- Recommend related products during online checkout.
- Develop targeted cross-selling strategies.
- Test promotional strategies before broader implementation.

## 7. Project Files

- [R Markdown Code](Online%20Retail%20Association%20Analysis.Rmd)
- [Completed Analysis Report](Online-Retail-Association-Analysis.docx)

## Tools and Technologies

- R
- RStudio
- R Markdown
- arules
- Market Basket Analysis
- Apriori Algorithm
- Data Visualization

## Data Reference

[UCI Machine Learning Repository - Online Retail Dataset](https://archive.ics.uci.edu/dataset/352/online+retail)
