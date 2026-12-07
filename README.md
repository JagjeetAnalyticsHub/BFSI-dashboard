# BFSI Analytics – Banking Data Analysis

## 1. Project Title / Headline

**🏦 BFSI Analytics: Banking Customer Churn, Credit Risk & Fraud Detection**

A Power BI project covering three important areas of banking analytics: customer churn, credit risk, and fraud detection. The project uses SQL Server for data cleaning and preparation and Power BI for creating interactive dashboards.

## 2. Short Description / Purpose

This project focuses on analysing banking-related datasets to understand customer behaviour, loan defaults, and fraudulent transactions.

I created three separate Power BI dashboards, each focusing on a different area of the BFSI domain. The main purpose was to practise SQL data cleaning, create meaningful KPIs, and present the analysis through interactive visualisations.

## 3. Tech Stack

The project was built using the following tools:

- **SQL Server** – Used for data cleaning, checking missing values, duplicate records, and preparing datasets.
- **SSMS** – Used to write and execute SQL queries.
- **Power BI Desktop** – Used to create the three interactive dashboards.
- **Power Query** – Used for data loading and preparation.
- **DAX** – Used to create measures, KPIs, and calculated values.
- **File Formats** – `.sql` for SQL scripts, `.pbix` for Power BI reports, and `.png` for dashboard previews.

## 4. Data Sources

All three datasets were collected from Kaggle.

**1. Customer Churn:** Bank Customer Behavior & Churn Dataset – by Đào Minh Thuân.

Contains customer information such as age, occupation, customer segment, account activity, loyalty category, and churn status.

**2. Credit Risk:** Credit Risk Dataset – by Lao Tse.

Contains loan-related information such as applicant income, employment length, loan amount, interest rate, loan grade, and loan status.

**3. Fraud Detection:** FraudShield Banking Dataset – by Zahra Nusrat.

Contains 50,000 transaction records with details about transaction amounts, dates, merchant categories, locations, card types, and fraud labels.

## 5. Features / Highlights

### A. Banking Customer Churn Analysis

**Business Problem**

Customer churn is an important concern for banks because losing customers can affect customer retention and business growth. Understanding customer behaviour can help identify patterns associated with customer attrition.

**Goal of the Dashboard**

To analyse customer churn and understand how it varies across customer segments, demographics, account activity, and loyalty categories.

**Key Visuals**
- Total Customers and Churned Customers
- Customer Churn Rate
- Churn Rate by Customer Segment
- Customer activity and loyalty analysis
- Customer-related slicers for interactive filtering

**Business Impact & Insights**

- The dataset contains 80,000 customer records.
- 14,400 customers are classified as churned.
- The overall churn rate is approximately 18%.
- The dashboard helps compare churn across different customer groups.

### B. Banking Credit Risk Analysis

**Business Problem**

Banks need to understand loan applicants and the factors associated with loan defaults. Analysing loan information can help provide a clearer picture of credit risk.

**Goal of the Dashboard**

To analyse loan applications, default patterns, interest rates, and applicant information using different loan-related attributes.

**Key Visuals**
- Total Loan Applications
- Total Defaults and Non-Defaulted Loans
- Default Rate
- Average Interest Rate
- Loan Grade Analysis
- Loan Amount and Income Analysis
- Interactive slicers for loan and applicant details

**Business Impact & Insights**

- The original dataset contained 32,581 records.
- After removing duplicate records, 32,416 records remained.
- There are 7,089 defaulted loans.
- The overall default rate is approximately 21.87%.
- The dashboard helps examine default patterns across loan grades and applicant characteristics.

### C. Banking Fraud Detection Analysis

**Business Problem**

Fraudulent transactions are a concern in the banking industry. Analysing transaction patterns can help understand how fraudulent activity appears across different transaction characteristics.

**Goal of the Dashboard**

To explore fraudulent transactions and compare fraud patterns across transaction types, merchant categories, international transactions, and other available indicators.

**Key Visuals**
- Total Transactions and Total Fraud
- Total Normal Transactions and Fraud Rate
- Fraud Rate by Transaction Type
- Fraud Rate by Merchant Category
- Fraud Transactions by International Status
- Fraud Transactions by New Merchant Status
- Fraud Rate by Previous Fraud Count
- Total Fraud by Month

**Business Impact & Insights**

- The dataset contains 50,000 transaction records.
- 2,423 transactions are labelled as Fraud.
- 47,573 transactions are labelled as Normal.
- 4 transactions have missing fraud labels.
- The fraud rate among records with known labels is approximately 4.85%.
- The dashboard helps explore fraud patterns across different transaction characteristics.

## 5. Screenshots / Demos

Show what the 1st Churn dashboard looks like. - https://github.com/JagjeetAnalyticsHub/BFSI-dashboard/blob/main/Snapshot%20of%20dashboard.png
https://github.com/JagjeetAnalyticsHub/BFSI-dashboard/blob/main/Snapshot%20of%20Credit_Risk%20Dashboard.png
---

**Note:** All datasets are sourced from Kaggle and are used for portfolio and learning purposes. They are not verified real-world banking records.
