Coffee Sales Analysis & Revenue Forecasting
Project Overview

This project focuses on analyzing real-world coffee vending machine transaction data to understand sales patterns, customer behavior, and revenue trends.

The goal was not only to explore historical data but also to build forecasting models that can predict future revenue and support business decisions such as inventory planning and restocking schedules.

The project combines Exploratory Data Analysis (EDA), time-series analysis, and machine learning forecasting into a complete end-to-end workflow.

Dataset

The dataset used in this project is available here:


Coffee sales_ (Data Analyst) (…

Data Characteristics

Transaction-level data

Over 1,100 records

Time range: March 2024 to July 2024

Daily updates

No duplicate records

Features Included

date

datetime

cash_type (cash or card)

card (anonymized customer ID)

money (transaction amount)

coffee_name

Data Cleaning & Preparation

Several preprocessing steps were performed:

Converted date and datetime into proper datetime format

Extracted new features:

Month

Day of week

Hour

Verified missing values

Identified that missing values in the card column were associated with cash transactions

Confirmed no duplicate transactions

The dataset was well-structured, requiring minimal cleaning but meaningful transformation for time-based analysis.

Exploratory Data Analysis
1. Product Popularity

Americano with Milk and Latte are the most popular products.

Espresso and Cocoa have lower demand.

Latte generates the highest overall revenue.

2. Payment Behavior

Around 92% of transactions are card payments.

Cash transactions account for a small portion of total sales.

3. Monthly Sales Trends

Sales show gradual upward movement for top products.

Americano with Milk and Latte demonstrate consistent demand growth.

4. Weekly Patterns

Tuesday has the highest transaction volume.

Other weekdays show relatively similar sales levels.

5. Hourly Distribution

Two clear daily peaks were identified:

Around 10:00 AM

Around 7:00 PM

Morning demand is particularly strong for Latte, while evening demand increases for Cappuccino, Cocoa, and Hot Chocolate.

These patterns are useful for inventory planning and vending machine restocking decisions.

Modeling & Forecasting

To predict daily revenue, multiple models were implemented:

Linear Regression

Random Forest

ARIMA (time-series model)

Evaluation Metrics

MAE (Mean Absolute Error)

RMSE (Root Mean Squared Error)

Random Forest showed improved predictive performance compared to baseline linear models.

The forecasting model helps estimate future daily sales and revenue based on historical transaction trends.

Key Business Insights

Mid-morning and evening are peak revenue periods.

A small number of products generate a majority of revenue.

Card payments dominate purchasing behavior.

Sales exhibit mild weekly seasonality.

Demand is stable but product preferences vary by time of day.

Recommendations

Increase stock for high-revenue products such as Latte and Americano with Milk.

Schedule machine refills before peak hours (morning and evening).

Use forecasting outputs for weekly inventory planning.

Run promotional offers during low-demand hours.

Monitor evening demand for specialty drinks.

Folder Contents

Jupyter Notebook (full EDA + forecasting models)

Dataset (CSV)

Project Report (PDF & DOCX)

Visualizations and charts

Feature engineering implementation

Challenges Faced

Handling time-based aggregation correctly

Avoiding data leakage in forecasting

Managing hourly and daily grouping logic

Comparing regression vs time-series approaches

Conclusion

This project demonstrates how transaction-level data can be transformed into actionable business insights.

By combining EDA, time-series aggregation, and machine learning forecasting, the analysis provides practical recommendations for inventory optimization and operational efficiency.

It highlights skills in:

Data cleaning

Time-based feature engineering

Exploratory analysis

Revenue forecasting

Model evaluation

Business interpretation
