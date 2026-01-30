# Quick Commerce Data Analysis

End-to-end exploratory data analysis project on quick commerce platforms using Python.

## Overview

This project analyzes order-level data from multiple quick commerce platforms to
uncover insights related to:
- Revenue and order performance
- Customer behavior
- Discount effectiveness
- City-level expansion potential
- Operational efficiency

The analysis is performed using Python, with a strong focus on clean exploratory
analysis, decision-oriented visualizations, and business-relevant insights.

---

## Objectives

The key objectives of this project are to:

- Compare platform performance based on revenue and order volume
- Understand customer purchasing patterns
- Evaluate the impact of discounts on order volume and order value
- Identify cities with strong potential for expansion
- Assess operational efficiency using delivery time and order volume

---

## Dataset Description

The dataset contains order-level data from multiple quick commerce platforms with
the following attributes:

- Order_ID: Unique identifier for each order
- Company: Quick commerce platform name
- City: City where the order was placed
- Customer_Age: Age of the customer
- Order_Value: Total value of the order
- Delivery_Time_Min: Delivery time in minutes
- Distance_Km: Distance between store and customer
- Items_Count: Number of items in the order
- Product_Category: Category of products ordered
- Payment_Method: Mode of payment
- Customer_Rating: Rating given by the customer
- Discount_Applied: Indicator for discount usage (0 = No, 1 = Yes)
- Delivery_Partner_Rating: Rating given to the delivery partner

The original dataset contains over one million records. Sampling was used during
development due to computational constraints.

---

## Tools and Libraries Used

- Python
- Pandas
- NumPy
- Matplotlib
- Plotly

---

## Data Cleaning and Preparation

Key data preparation steps included:

- Handling missing values using appropriate statistical methods
- Treating extreme outliers in order value
- Ensuring correct data types for numerical and categorical columns
- Creating derived columns only when analytically justified

---

## Analysis & Business Questions

The analysis is structured around the following business questions.

### Q1. Which platform generates the highest total revenue?

Revenue was aggregated at the platform level to identify overall revenue leaders.

### Q2. Which platform has the highest average order value?

Average order value was calculated to assess transaction-level value across platforms.

### Q3. How does customer rating vary across platforms?

Customer ratings were analyzed using distribution-based visualizations to compare
platform-level consistency and central tendency.

### Q4. Does delivery time affect delivery partner ratings?

This relationship was explored but excluded from final insights due to data
transformations that could lead to misinterpretation.

### Q5. What is the most popular product category for Swiggy Instamart customers
aged 30–40 in Mumbai?

Targeted filtering and frequency analysis were used to identify the most frequently
ordered product category for this demographic segment.

### Q6. Which cities show strong potential for expansion?

Cities were shortlisted based on the following criteria:
- Above-median order volume
- Above-median revenue
- Acceptable average delivery time

Only cities meeting all criteria were considered potential expansion candidates.

### Q7. Do discounts increase order volume or reduce order value?

Discount effectiveness was evaluated by comparing:
- Total order volume
- Average order value

This analysis helps determine whether discounts drive meaningful growth or dilute
transaction value.

### Q8. Which company demonstrates the best operational efficiency?

Operational efficiency was assessed using:
- Total orders handled
- Average delivery time

A scatter plot with a reversed delivery-time axis was used to ensure intuitive
interpretation.

---

## Performance Dashboard

A consolidated performance dashboard was created using Matplotlib to provide a
high-level summary of platform performance. The dashboard includes:

- Total orders by company
- Total revenue by company
- Average delivery time by company

The dashboard serves as a summary artifact and complements the detailed analysis
above.

---

## Sample Visual Outputs

To keep the repository concise and readable, only selected key visualizations
are included as screenshots. These represent final insights and decision-driven
outputs rather than intermediate exploratory plots.

### Platform Revenue Comparison
![Revenue by Company](outputs/q1_revenue_by_company.png)

### Discount Impact on Average Order Value
![Discount vs AOV](outputs/q7_discount_aov.png)

### Operational Efficiency Comparison
![Operational Efficiency](outputs/q8_operational_efficiency.png)


---

## Project Structure

```text
quick-commerce-data-analysis/
│
├── data/            # Raw or sampled datasets
├── notebooks/       # Jupyter notebooks
├── outputs/         # Selected visualization screenshots
├── README.md
└── requirements.txt
