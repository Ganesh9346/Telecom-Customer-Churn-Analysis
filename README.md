📊 Telecom Customer Churn Analysis – Power BI
📌 Project Overview

Customer churn is a major challenge in the telecom industry, directly impacting revenue and growth. This project focuses on analyzing telecom customer churn using Microsoft Power BI to identify churn patterns, high-risk customer segments, and key factors influencing customer attrition.

The project uses multiple related datasets, integrates them into a unified data model, and presents insights through interactive dashboards to support data-driven decision-making.

🎯 Project Objectives

Analyze customer churn behavior and trends

Identify key demographic, service, and contract factors affecting churn

Evaluate the revenue impact of churn

Build an optimized data model using star schema

Create interactive and business-friendly Power BI dashboards

Dataset Integration and Data Modeling

In this project, multiple telecom-related datasets were used instead of relying on a single data source. Each dataset represents a specific business dimension, allowing a more structured and detailed analysis of customer churn.

The datasets used in this project include:

Telco_customer_churn – Core dataset containing customer churn information, tenure, charges, and revenue-related fields.

Telco_customer_churn_demographics – Customer demographic details such as gender, age, and senior citizen status.

Telco_customer_churn_location – Geographical information including city, state, and region identifiers.

Telco_customer_churn_population – Population-related data used to enhance regional analysis.

Telco_customer_churn_services – Details about telecom services, internet type, phone services, and add-on features.

Telco_customer_churn_status – Customer status classification indicating whether the customer has churned, joined, or stayed.

All datasets were provided in Microsoft Excel format and imported into Power BI. Using Power Query, the datasets were cleaned, standardized, and prepared for integration.

A data model was created by linking these datasets using common keys such as Customer ID and Location ID. The Telco_customer_churn dataset was treated as the fact table, while the remaining datasets were designed as dimension tables.

This star schema data model improves:

Query performance

Data consistency

Cross-dimensional analysis

Dashboard responsiveness

By combining multiple datasets through structured data modeling, the project enables comprehensive churn analysis across demographics, services, geography, and revenue, leading to deeper business insights and more effective decision-making.

🛠️ Data Preprocessing & Modeling

Data cleaning and transformation using Power Query

Handling missing and inconsistent values

Column renaming and data type standardization

Creation of derived columns (age groups, tenure groups, churn categories)

Implementation of a star schema with fact and dimension tables

📊 Dashboard Pages

The Power BI dashboard consists of four analytical pages:

General Insights

Overall churn rate, customer count, and revenue trends

Top churn reasons and tenure-based churn

Customer Demographics

Churn analysis by age, gender, and senior citizen status

Service and Contract Analysis

Impact of contract type, internet service, and add-on services on churn

Churn and Revenue Impact

Revenue comparison between churned and retained customers

Detailed churn categories and reasons

🔍 Key Insights

Customers on month-to-month contracts have the highest churn rate

Senior citizens are more likely to churn

Customers with fewer services are at higher churn risk

Churn leads to significant revenue loss compared to retained customers

🧠 Tools & Technologies Used

Microsoft Power BI

Power Query

DAX

Data Modeling (Star Schema)

Data Visualization

🚀 Future Enhancements

Integration of machine learning models for churn prediction

Real-time data connection with CRM systems

Customer lifetime value (CLV) analysis

Automated retention strategy recommendations
