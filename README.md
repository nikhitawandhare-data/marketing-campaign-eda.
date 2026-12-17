# marketing-campaign-eda.
Exploratory Data Analysis of marketing campaign results using Python, Pandas and Excel to understand customer behaviour, spending patterns and campaign performance.
# Marketing Campaign Performance & Customer Behaviour Analysis

## Project Overview

This project explores customer purchasing behaviour and marketing campaign performance using Python.

The objective is to identify valuable customer segments, understand product spending patterns, analyse campaign acceptance and develop data-driven business recommendations.

The analysis focuses on customer demographics, income, product spending, purchase frequency and campaign response behaviour.

## Project Objectives

- Understand customer demographics and purchasing behaviour.
- Analyse customer spending across different product categories.
- Evaluate marketing campaign acceptance.
- Identify patterns that can help improve marketing decisions.
- Present meaningful business insights from the data.
## Dataset

- **Source:** Maven Analytics Data Playground
- **Dataset:** Marketing Campaign Results
- **Total Records:** 2,240 customers
- **Original Features:** 28 columns

The dataset contains customer demographics, income details, product spending, purchasing behaviour, shopping channels and marketing campaign responses.

Dataset source: https://mavenanalytics.io/data-playground

## Tools and Technologies

- **Python:** Data analysis and manipulation
- **Pandas:** Data cleaning and analysis
- **NumPy:** Numerical operations
- **Matplotlib:** Data visualization
- **Seaborn:** Statistical visualization
- **Google Colab:** Notebook development
- **GitHub:** Version control and project documentation

## Key Business Findings

### 1. Customer Income and Spending
- Very High income customers show the highest average spending across product categories.
- Income is strongly associated with customer spending patterns.

### 2. Product Performance
- Wines generated the highest total spending: 680,816.
- Meat products ranked second: 373,968.
- Together, wines and meat products contributed approximately 77.3% of total product spending.

### 3. Customer Segmentation
- The Very High Income + Medium Purchase Frequency segment contains 323 customers.
- This segment showed a 43.03% historical campaign acceptance rate.

### 4. Purchase Behaviour
- High-frequency customers had the highest average spending: 1,275.76.
- They also showed the highest latest campaign acceptance rate: 22.02%.

### 5. Age-Based Analysis
- Customers aged 26–35 showed the highest latest campaign acceptance rate: 18.65%.
- Customers aged 36–45 formed the largest age group.

## Data Visualizations

### 1. Campaign Response Rate by Income and Purchase Frequency
![Campaign Response Heatmap](visualizations/campaign_response_heatmap.png)

### 2. Average Product Spending by Income Group
![Average Product Spending](visualizations/average_product_spending_by_income%20(1).png)
### 3. Campaign Acceptance Rate by Age Group
![Campaign Response by Age](visualizations/campaign_response_by_age_group.png)

### 4. Average Spending by Purchase Frequency
![Average Spending by Frequency](visualizations/average_spending_by_purchase_frequency.png)

### 5. Total Spending by Product Category
![Product Category Spending](visualizations/total_spending_by_product_category.png)

### 6. Campaign Acceptance by Purchase Frequency
![Campaign Acceptance by Frequency](visualizations/campaign_acceptance_by_purchase_frequency.png)

## Business Recommendations

- Prioritize high-value customer segments through personalized marketing campaigns.
- Introduce loyalty strategies to encourage repeat purchases.
- Develop targeted re-engagement campaigns for low-frequency customers.
- Maintain strong-performing product categories while testing promotions for lower-spending categories.
- Use customer segmentation to improve marketing relevance and engagement.

## Project Structure


marketing-campaign-eda/
│
├── notebook/
│   └── Marketing_Campaign_EDA.ipynb
│
├── visualizations/
│   ├── campaign_response_heatmap.png
│   ├── average_product_spending_by_income.png
│   ├── campaign_response_by_age_group.png
│   ├── average_spending_by_purchase_frequency.png
│   ├── total_spending_by_product_category.png
│   └── campaign_acceptance_by_purchase_frequency.png
│
├── reports/
│
├── README.md
└── requirements.txt


## Limitations

- The analysis uses historical customer data.
- Campaign costs and profit margins were not available.
- Campaign exposure information was unavailable.
- Correlation and observed patterns do not establish causation.
- Transaction-level purchase history was unavailable.



## Project Workflow

1. Data understanding
2. Data cleaning
3. Exploratory Data Analysis (EDA)
4. Data visualisation
5. Business insights and recommendations
6. Final documentation

## Current Progress

- [x] Dataset understanding
- [x] Initial Excel cleaning
- [x] Python setup and data loading
- [x] Exploratory Data Analysis (EDA)
- [x] Data cleaning and feature engineering
- [x] Customer segmentation
- [x] Campaign performance analysis
- [x] Data visualizations (6 charts)
- [x] Business insights and recommendations
- [x] Project conclusion and limitations
- [x] README documentation
- [x] Final repository review

## Project Status

**Completed**

This project involved data cleaning, exploratory data analysis, customer segmentation, marketing campaign analysis, data visualization and business recommendations using Python.
