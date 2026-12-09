An end-to-end Business Intelligence solution built in Microsoft Power BI to analyze historical retail transaction data for DMart. The goal of this project is to uncover actionable insights into sales trends, customer purchasing behavior, pricing/discount effectiveness, and fulfillment operations to support data-driven strategic decisions

Business Objectives & Key Questions

This dashboard is designed to answer critical business questions across five core areas:
• Sales & Revenue Trends: How do monthly and yearly sales figures compare, and what is the revenue contribution across product categories (Branded, Local, Imported)?
• Customer Demographics & Behavior: What is the customer distribution by age and gender, and how do website engagement metrics (clicks, time spent on site) impact conversions?
• Product & Pricing Insights: Which products drive the highest revenue and receive the steepest discounts, and do discounts correlate with better customer ratings or repeat purchases?
• Operational Performance: Which shipping modes (Free, Priority, Express plus) are most common, how fast are they, and what is the overall order cancellation/return rate?
• Payment & Order Status: What is the breakdown of payment methods (UPI, Credit, Debit, Netbanking, COD), and are specific product categories more prone to pending or cancelled orders?

Dataset Overview

The underlying dataset contains 25,000+ retail transactions spanning 2021 to 2023 across key Indian states (Maharashtra, Gujarat, Telangana, Andhra Pradesh).

Customer & Subscription	Customer ID, Customer Age, Gender, Subscription (Freepass, Premium, Premium Plus)
Product & Pricing	Product ID, Product Name, Category (Local, Branded, Imported), MRP, Discount Price, Rating
Geography & Timeline	State, City, Pin Code, Order Date, Delivery Date, Cancellation Date, Year, Month
Marketing & Engagement	Marketing/Advertisement (Instagram, Facebook, Friends, TV, Other), Time Spent on Website, No of Clicks
Operations & Payments	Ship Mode, Shipping Charges, Order Status (Delivered, Shipped, Cancelled, Returned), Payment Method, Payment Status, Total Order Value

Tools & Power BI Techniques Used

• Power Query (ETL): Cleaned data types, handled text values (Cancelled/Returned) in numeric columns (Total Order Value, Shipping Charges), and standardized date formats.
• Data Modeling: Built a clean analytical model with a dedicated Date table for time-intelligence calculations.
• DAX (Data Analysis Expressions): Created custom calculated columns and reusable measures for KPIs including Total Revenue, Average Order Value (AOV), Discount Percentage, Delivery Lead Time (Delivery Date - Order Date), and Cancellation/Return Rates.
• Interactive UI/UX: Implemented multi-page navigation, dynamic slicers (Year, State, Category, Subscription tier), and custom tooltips.
