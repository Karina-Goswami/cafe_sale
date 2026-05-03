#  Cafe Sales Analysis Dashboard

An interactive **Power BI dashboard** built to analyze cafe sales performance, customer behavior, revenue trends, and item-wise insights across different months, payment methods, and day types.

---

##  Dashboard Preview

<img width="1335" height="740" alt="image" src="https://github.com/user-attachments/assets/8f671da2-bcf8-45bd-a388-95bb096638ea" />

---

##  Project Overview

Managing a cafe requires a clear understanding of what sells, when sales peak, and how customers prefer to pay. This project analyzes cafe transaction data to help cafe owners and managers make smarter business decisions — from menu planning to staffing and promotions.

The **Power BI dashboard** gives a complete picture of sales performance in a single view, making it easy to track trends and act on insights quickly.

---

##  Problem Statement

Cafes generate daily sales data but rarely have a structured way to analyze it. Without visibility into which items drive the most revenue, which months are slow, or how customers prefer to pay, business owners make decisions based on guesswork rather than data.

This project answers key business questions like:

> **Which items sell the most? When is revenue highest? Do weekdays outperform weekends? What payment method do customers prefer?**

The goal is to help cafe owners **maximize revenue, reduce slow periods, and better understand their customers** through data-driven insights.

---

##  Dataset Features

| Feature | Description |
|---|---|
| `Transaction_ID` | Unique transaction identifier |
| `Date` | Date of the transaction |
| `Month` | Month of the transaction |
| `Day_Type` | Weekday or Weekend |
| `Item` | Item purchased (Salad, Sandwich, Smoothie, Cake, Juice, Coffee, Tea, Cookie) |
| `Quantity` | Number of items purchased |
| `Price_Per_Item` | Price of individual item |
| `Total_Amount` | Total revenue from the transaction |
| `Payment_Method` | Cash, Credit Card, or Digital Wallet |

---

##  Dashboard Features

###  KPIs
- **Total Customers** — 9,006
- **Total Revenue** — $80K
- **Average Revenue** — $8.88
- **Total Quantity** — 27K

###  Visuals
-  **Revenue by Item** — Salad leads at $15K, followed by Sandwich and Smoothie at $12K each
-  **Revenue by Payment Method** — Digital Wallet dominates at 54%, Credit Card 23%, Cash 23%
-  **Price Per Item** — Salad is the most expensive at $5; Cookie is the cheapest at $1
-  **Revenue by Month** — Line chart showing monthly revenue trends across all 12 months
-  **Revenue by Day Type** — Weekdays generate $57K vs Weekends $23K
-  **Total Customer by Item** — Juice has most customers (1,063); Missing data has least (859)

###  Filters / Slicers
- Month (January to December)
- Item (Select All, Cake, Coffee, Cookie, Juice, Missing, Salad, Sandwich, Smoothie, Tea)

---

##  Key Insights

###  Revenue by Item
- **Salad** is the top revenue-generating item at **$15K** — likely due to its higher price ($5) and strong demand.
- **Sandwich** and **Smoothie** both contribute **$12K** each — strong mid-range performers.
- **Cake** and **Juice** both generate **$9K** — consistent but lower performing.
- **Cookie** is the cheapest item at **$1** and likely relies on high volume for revenue.

###  Payment Method
- **Digital Wallet** is the most preferred payment method at **54%** (43K transactions) — showing that customers prefer cashless payments.
- **Credit Card** and **Cash** are almost equal at around **23% each** (18K transactions).
- This insight suggests the cafe should ensure smooth digital payment infrastructure.

###  Weekday vs Weekend
- **Weekdays generate $57K** — more than double the weekend revenue of **$23K**.
- This indicates the cafe likely serves a working crowd — office goers, students, and professionals.
- Weekend promotions or special offers could help boost weekend sales.

###  Monthly Revenue Trend
- Revenue is **not consistent** across months — there are visible peaks and dips throughout the year.
- **October** appears to be a peak month based on the line chart.
- **March and June** show dips — these could be targeted with promotions or seasonal menu changes.

###  Customer Count by Item
- **Juice** attracts the most customers (1,063), followed closely by **Coffee (1,048)** and **Cake (1,042)**.
- Despite Juice having the most customers, **Salad generates more revenue** — because of its higher price point.
- This shows the difference between **popularity** and **profitability**.

###  Price Per Item
- Items range from **$1 (Cookie)** to **$5 (Salad)**.
- Higher priced items like Salad and Sandwich drive more revenue even with moderate customer counts.
- Lower priced items like Cookie and Tea depend on **volume** to contribute meaningfully to revenue.

---


##  Technologies Used

| Category | Tools |
|---|---|
| Dashboard | Power BI |
| Data Handling | Microsoft Excel / CSV |
| Design | Power BI Custom Themes |
---

## Future Enhancements

- Add **hourly sales analysis** to identify peak hours during the day
- Build a **sales forecasting model** using Python or Power BI forecasting
- Add **customer loyalty tracking** for repeat visitors
- Include **profit margin analysis** per item after accounting for costs
- Deploy as **Power BI Service** for live sharing with the team

This project is for educational purposes. Feel free to fork and build on it.
