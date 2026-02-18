Sales & Profit Analysis Dashboard - Power BI
📌 Project Overview

This project is an end-to-end Sales & Profit analytical dashboard built using Power BI.

The objective was to transform raw transactional data into meaningful business insights by applying data cleaning, modeling, and advanced DAX calculations.

The dashboard provides visibility into Sales performance, Profitability, Quantity trends, and Regional analysis.

🎯 Business Questions Addressed

What is the total Sales, Profit, and Quantity over time?

Which states generate the highest revenue?

What is the profitability percentage?

Which stock items contribute most to revenue?

How does performance vary yearly?

What is the average delivery duration?

🔄 Data Process (End-to-End Workflow)
1️⃣ Data Understanding

Explored raw transactional dataset

Identified fact and dimension tables

Understood relationships between Customers, Employees, Stock Items, Cities, and Dates

2️⃣ Data Cleaning & Transformation (Power Query)

Removed null and unnecessary columns

Standardized data types

Built proper date columns

Performed data shaping for better modeling

3️⃣ Data Modeling

Implemented a Star Schema Model:

Fact Table (Sales Transactions)

Dimension Tables:

Customer

Employee

Date

City

Stock Item

Created proper One-to-Many relationships to optimize performance and accuracy.

4️⃣ DAX Calculations

Built advanced DAX measures including:

Total Sales

Total Profit

Total Quantity

Profitability %

Average Delivery Duration

Conditional Measures

Filtering logic for business scenarios

Used:

CALCULATE

SUMX

IF

DIVIDE

Variables

Context Transition concepts

📈 Key KPIs

💰 Total Sales: 19.9M+

📦 Total Quantity: 1M+

📊 Profitability: ~49%

🌎 Sales by State

📈 Yearly Trend Analysis

📦 Stock Item Performance Ranking

📊 Dashboard Features

Interactive slicers (Employee, Customer, City, Buying Group)

Year-over-Year analysis

Item-level performance breakdown

Regional contribution visualization

Profit vs Sales comparison

Master detail view for deep dive analysis

🛠️ Tools & Technologies

Power BI Desktop

Power Query

DAX

Data Modeling (Star Schema)

Business KPI Design

💡 Key Insights

Revenue peaked in 2015 before declining in 2016

Certain states contribute disproportionately to total sales

Profitability close to 50% indicates stable cost control

Few stock items drive majority of revenue (Pareto effect)

📁 Repository Contents

PBIX File

Screenshots of Dashboard

Sample Dataset (if applicable)

🚀 What I Learned

Through this project, I learned how to:

Transform raw data into analytical insights

Design proper star schema data models

Write advanced DAX measures

Answer real business questions with data

Build executive-level dashboards

Think from a business perspective, not just a reporting perspective# Sales-Profit-PowerBI-Dashboard
End-to-end Power BI dashboard analyzing Sales &amp; Profit with data modeling and advanced DAX
