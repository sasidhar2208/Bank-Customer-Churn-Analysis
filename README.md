# Bank Customer Churn Analysis — Tableau Dashboard
Interactive Tableau dashboard analyzing bank customer churn across 10,000 customers, uncovering key drivers like complaints, product usage, and satisfaction score.


## Overview
An interactive Tableau Story analyzing customer churn patterns for a bank, 
built on a 10,000-record customer dataset. The analysis identifies key 
churn drivers across demographics, account activity, and customer 
satisfaction to support data-driven retention strategies.

## Dataset
- Source: [Bank Customer Churn dataset](https://www.kaggle.com/datasets/radheshyamkollipara/bank-customer-churn) (Kaggle)
- 10,000 customer records, 18 attributes (credit score, geography, age, 
  tenure, balance, product usage, complaints, satisfaction score, etc.)

## What's inside
- **3-part Tableau Story**: Overview → Segment Drill-down → Product/Satisfaction Drill-down
- **14 worksheets, 4 linked dashboards**
- Calculated fields: churn rate, age bins, points-earned bins
- Interactive filters and parameters for dynamic exploration

## Key finding
Customers who filed a complaint churned at a dramatically higher rate 
than the overall customer base — identifying complaint resolution as a 
high-leverage retention lever.

## Tools
Tableau Desktop/Public, Kaggle dataset

## Files
- `Bank_Customer_Churn_Story.twbx` — packaged Tableau workbook
- `Customer-Churn-Records.csv` — source dataset
