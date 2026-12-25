# Customer Behavior Analysis & Segmentation

Analysis of shopping data from 3,900 customers to understand revenue, loyalty, discounts and subscription behaviour.

## Tools
Python (Pandas, Scikit-learn, Matplotlib), MySQL, Power BI

## Workflow
1. Cleaned the data and created new features in Python
2. Segmented customers using K-Means
3. Tested Logistic Regression and Random Forest for subscription prediction
4. Answered business questions using SQL
5. Built an interactive Power BI dashboard

## Key Findings
- **Segments:** loyal regulars (1,681), developing regulars (1,647)
  and annual buyers (572)
- **Weak separation:** silhouette score of 0.25 for 3 clusters
- **Subscriptions:** every subscriber in the data is male and used a
  discount. Without these two features, ROC-AUC fell from about 0.90
  to about 0.47, so the other features could not predict subscription.

## Files
- `customer_shopping_behavior_analysis.ipynb`: cleaning and ML models
- `customer_behavior_sql.sql`: SQL queries
- `customer_behavior_dashboard.pbix`: Power BI dashboard
