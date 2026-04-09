# E-Commerce Customer Transaction & Behaviour Analysis

## Project Overview
This project analyzes an e-commerce dataset to understand customer purchasing behavior, order patterns, delivery performance, and revenue generation.  
The goal is to integrate multiple datasets and generate insights that can help businesses improve operations and customer experience.

## Business Objective
E-commerce companies handle data from multiple sources such as customers, orders, products, and payments.  
This project combines these datasets to identify:
- Customer purchasing patterns
- Delivery efficiency
- Revenue performance
- Product demand trends

## Dataset Description
The project uses multiple relational datasets including:

- Customers
- Orders
- Order Items
- Payments
- Reviews
- Products
- Geolocation

These datasets were merged to create a **single analytical dataset (Golden Dataset)**.

## Tools & Technologies
- Python
- Pandas
- NumPy
- Jupyter Notebook
- Data Cleaning & Feature Engineering

## Data Processing Steps

### 1. Data Integration
Merged multiple datasets including customers, orders, payments, and product information to create a unified dataset.

### 2. Data Cleaning
- Converted timestamp columns into proper datetime format
- Handled missing values in review scores
- Removed duplicate geolocation records

### 3. Feature Engineering
Created new analytical features such as:
- Total Order Value
- Delivery Delay Days
- Customer Lifetime Revenue

### 4. Performance Analysis
Compared estimated vs actual delivery dates to evaluate delivery efficiency and identify delays.

## Key Analysis
The analysis focuses on:

- Customer transaction patterns
- Order value distribution
- Delivery performance
- Payment behavior
- Revenue contribution

## Key Insights
- Certain orders show significant delivery delays.
- High-value customers contribute a large portion of revenue.
- Freight costs vary significantly across orders.
- Some products generate high revenue but low order volume.

## Project Files
- `E-Commerce Customer Transaction & Behaviour Analysis.ipynb` – Complete analysis notebook
- `dataset files` – Raw datasets used in the project

## Future Improvements
- Build an interactive dashboard using Power BI or Tableau
- Develop a customer segmentation model
- Apply predictive analytics for demand forecasting

## Author
Sanjeev Jantwal  
Aspiring Data Analyst  
LinkedIn: (www.linkedin.com/in/sanjeev-jantwal-15254826a)
