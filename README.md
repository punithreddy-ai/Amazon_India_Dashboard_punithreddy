# Amazon India Dashboard

An easy-to-read Excel dashboard that shows how Amazon India is performing: sales, profit, products, orders, returns, payments, delivery and states, all in one place.

---

## 1. Problem Statement

Manoj works in the Amazon India business team. His manager, **Ravi**, is not from a technical background. Ravi needs to understand how the business is doing without reading raw data, running formulas or working through pivot tables.

Right now, the sales data is a spreadsheet of 10,000 order rows. It holds everything Ravi needs, but it is hard to read and slow to answer simple questions such as:

- Are sales and profit going up or down?
- Which products and categories make us the most money?
- How many orders are we losing to returns and cancellations?
- How do customers pay, and how are orders delivered?
- Which states are our biggest markets?

**Goal:** build one simple management dashboard that turns this data into clear KPIs, charts and insights. Ravi should be able to understand the business at a glance and make better decisions.

---

## 2. Business Requirements

The project brief asks for four areas.

### 2.1 Overall Sales & Profit Performance
**Business question:** How is the business performing overall?

| Required | Included |
|---|---|
| Total Sales | ✅ |
| Total Profit | ✅ |
| Total Orders | ✅ |
| Total Units Sold | ✅ |
| Average Order Value | ✅ |
| Profit Margin % | ✅ |
| Monthly Sales & Profit Trend | ✅ |

**Expected insight:** see whether sales and profit are improving or declining over time.

### 2.2 Category & Product Performance
**Business question:** Which products and categories are driving the business?

| Required | Included |
|---|---|
| Category-wise Sales | ✅ |
| Category-wise Profit | ✅ |
| Category-wise Units Sold | ✅ |
| Top 10 Products by Sales | ✅ |

**Expected insight:** find the high-performing categories and products, and the ones that need attention.

### 2.3 Order Status & Revenue Loss
**Business question:** How many orders are completed, and how many are being lost?

| Required | Included |
|---|---|
| Delivered Orders | ✅ |
| Shipped Orders | ✅ |
| Returned Orders | ✅ |
| Cancelled Orders | ✅ |
| Return Rate % | ✅ |
| Cancellation Rate % | ✅ |
| Category-wise Returns & Cancellations | ✅ |

**Expected insight:** understand how much returns and cancellations hurt the business.

### 2.4 Payment, Fulfilment & Geographic Performance
**Business question:** Which payment methods, fulfilment methods and states are generating business?

| Required | Included |
|---|---|
| Sales by Payment Method | ✅ |
| Profit by Payment Method | ✅ |
| Sales by Fulfilment Method | ✅ |
| Profit by Fulfilment Method | ✅ |
| State-wise Sales | ✅ |
| State-wise Profit | ✅ |
| State-wise Orders | ✅ |

**Expected insight:** find the most important markets, and see how each payment and delivery channel adds to the business.

---

## 3. Dataset

**File:** `data/Amazon_Sales_Data_India.xlsx` (sheet *Amazon Sales Data India*)
**Size:** 10,000 orders, one row per order
**Period:** January 2024 to August 2026 (2026 data ends on 30 August)

| Column | Meaning |
|---|---|
| Order_ID | Unique order number |
| Order_Date | Date the order was placed |
| Category | Product category (5 categories) |
| Product | Product name (25 products) |
| Quantity | Number of units ordered |
| Unit_Price_INR | Price of one unit in ₹ |
| Discount_Pct | Discount given |
| Total_Sales_INR | Order value after discount (₹) |
| Profit_INR | Profit on the order (₹) |
| Payment_Method | UPI, Credit/Debit Card, Cash on Delivery, Net Banking, Amazon Pay Later |
| Fulfillment | Amazon (FBA), Seller Flex, Merchant (FBM) |
| Order_Status | Delivered, Shipped, Returned, Cancelled |
| Ship_State | State the order was shipped to (10 states) |

The data has no missing values. Returned and cancelled orders show ₹0 profit.

---

## 4. Approach

1. **Understand the brief:** list every KPI and chart the manager asked for.
2. **Explore the data:** check columns, date range, categories, states and data quality.
3. **Build the calculations:** work out every KPI with plain Excel formulas (`SUMIFS`, `COUNTIFS`, `INDEX`/`MATCH`), so they update automatically.
4. **Add filters:** dropdowns for **Year**, **Category** and **State** that control the whole dashboard.
5. **Design the dashboard:** KPI cards and simple charts, grouped into the four business areas, in Amazon colours.
6. **Check the numbers:** compare the totals with the original pivot table and test the filters.
7. **Write the insights:** explain the results in simple language for a non-technical reader.

---

## 5. Dashboard Overview

The workbook `Amazon_India_Dashboard.xlsx` has three sheets.

| Sheet | Purpose |
|---|---|
| **Dashboard** | What the manager sees: filters, KPI cards, charts and a one-line summary |
| **Calc** | All the calculations, as normal Excel formulas (easy to check) |
| **Data** | The 10,000 orders, plus helper columns for Year and Month |

**Dashboard layout**
- **Top:** title, three filter dropdowns (Year, Category, State) and an automatic one-line summary of the business
- **Section 1:** six KPI cards, a year-on-year comparison and the monthly sales and profit trend
- **Section 2:** category sales and profit, category units sold, and the top 10 products
- **Section 3:** order status cards, return and cancellation rates, revenue lost, a status pie chart, and returns and cancellations by category
- **Section 4:** payment method chart, fulfilment method chart, state sales and profit, state orders, and a state summary table
- **Bottom:** short notes on how each number is calculated

---

## 6. Key Insights

| Area | What we found |
|---|---|
| **Overall** | ₹15.58 Cr in sales and ₹3.32 Cr in profit from 10,000 orders and 24,926 units |
| **Profit margin** | 21.3%: the business keeps about ₹21 for every ₹100 sold |
| **Average order value** | about ₹15,579 per order |
| **Growth** | Jan–Aug 2026 sales are up 7.5% and profit up 9.6% on Jan–Aug 2025. 2025 was nearly flat against 2024 (+0.7%) |
| **Top category** | Electronics & Mobiles brings in most of the sales and profit |
| **Top products** | Laptop Backpack, Power Bank 20000mAh, 5G Smartphone, Wireless Earbuds, Smartwatch |
| **Smaller categories** | Pantry & Groceries and Beauty & Personal Care sell often but bring in little money |
| **Order status** | 8,147 delivered (81.5%), 868 shipped, 485 returned, 500 cancelled |
| **Lost revenue** | Return rate 4.9% and cancellation rate 5.0%. Together they cost ₹1.56 Cr, about 10% of sales |
| **Payments** | UPI is used for about half of all orders, followed by cards and Cash on Delivery |
| **Fulfilment** | Amazon (FBA) handles about 70% of orders |
| **Top states** | Maharashtra, Karnataka and Delhi are the biggest markets. Kerala and Rajasthan are the smallest |

---

## 7. Recommendations

1. **Grow Electronics & Mobiles further.** It is the main source of money, so keep stock of the top products and promote them.
2. **Cut returns and cancellations.** Together they remove about 10% of sales. Look at the categories with the highest rates and check product descriptions, sizing guides and delivery times.
3. **Push digital payments.** UPI already leads. Encouraging prepaid payments over Cash on Delivery can lower cancellations.
4. **Use FBA more.** Amazon-fulfilled orders make up most of the business. Moving more sellers to FBA can improve delivery speed and reliability.
5. **Invest in the top states, and grow the smaller ones.** Protect Maharashtra, Karnataka and Delhi, and run targeted offers in Kerala and Rajasthan.

---

## 8. How to Use the Dashboard

1. Open `Amazon_India_Dashboard.xlsx` in Microsoft Excel.
2. Go to the **Dashboard** sheet.
3. Pick a **Year**, **Category** or **State** from the yellow boxes at the top.
4. Every number, chart and the summary line update on their own.
5. Set all three boxes back to **All** to see the full picture again.

> Note: the category charts always show all five categories so you can compare them. The year-on-year comparison uses January to August only, because the 2026 data ends in August.

---

## 9. KPI Definitions

| KPI | How it is calculated |
|---|---|
| Total Sales | Sum of Total_Sales_INR (after discount), all orders |
| Total Profit | Sum of Profit_INR |
| Total Orders | Number of orders |
| Units Sold | Sum of Quantity |
| Average Order Value | Total Sales ÷ Total Orders |
| Profit Margin % | Total Profit ÷ Total Sales |
| Return Rate % | Returned orders ÷ Total Orders |
| Cancellation Rate % | Cancelled orders ÷ Total Orders |
| Revenue Lost | Sales value of returned + cancelled orders |

₹1 Crore (Cr) = ₹1,00,00,000 · ₹1 Lakh (L) = ₹1,00,000

---

## 10. Tools Used

- **Microsoft Excel:** dashboard, formulas, charts, dropdown filters
- **Python (pandas, openpyxl):** to check the data and build the workbook

---

## 11. Repository Structure

```
amazon-india-dashboard/
├── Amazon_India_Dashboard.xlsx      # The dashboard (open this)
├── build.py                         # Script that builds the dashboard from the data
├── README.md                        # This file
└── data/
    ├── Amazon_Sales_Data_India.xlsx # Original sales data (10,000 orders)
    └── Business_Requirements.pdf    # Project brief
```

---

## 12. Rebuild the Dashboard (optional)

```bash
pip install pandas openpyxl
python build.py
```

Then open `Amazon_India_Dashboard.xlsx` in Excel, and the formulas will calculate.

---

## 13. Conclusion

The dashboard turns 10,000 rows of raw data into one clear page. In a few seconds, the manager can see that the business is profitable and growing, that Electronics & Mobiles leads, that returns and cancellations cost about 10% of sales, and that Maharashtra, Karnataka and Delhi are the key markets. This supports faster and better business decisions.
