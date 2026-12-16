# 🛍️ Vrinda Store Sales Analysis Dashboard (Excel)

An Excel dashboard that analyzes 2022 sales for **Vrinda Store**, an online fashion retailer, to show who buys, what sells, where orders come from and how much revenue is lost to returns, cancellations and refunds.

---

## 📌 Executive Summary

Using pivot tables, charts and slicers, this project turns **31,047 order lines (₹21.18M in sales)** into a one-page report covering customers, products, sales channels, states and order outcomes. The main findings: women drive about two thirds of revenue, three marketplaces bring in 80% of sales, and nearly 7% of revenue is lost to returned, cancelled and refunded orders.

---

## 🎯 Key Metrics

| Metric | Value |
|---|---|
| Total sales | **₹21,176,377** (about ₹21.18M) |
| Order lines | **31,047** (28,471 unique order IDs) |
| Average value per order line | **₹682** |
| Unique customers | **28,437** |
| Orders delivered | **92.25%** |
| Revenue lost to returns, cancellations and refunds | **₹1.47M (6.92% of sales)** |

---

## 📸 Dashboard Preview

![Vrinda Store Dashboard](assets/vrinda_store_dashboard.png)

The dashboard contains:
- **Sales vs Amount:** monthly sales and order count (combo chart)
- **Gender vs Sales** and **Order: Age vs Gender**
- **Sales: Top 5 States**
- **Order vs Channel**
- **Status vs Order:** delivered, returned, cancelled, refunded
- **Slicers:** Category, Channel and Month

---

## 🔍 Key Insights

1. **Women are the core customer.** Women generate **64.05%** of sales (₹13.56M) versus 35.95% for men. Adult women alone place **34.98%** of all orders, the largest single segment.
2. **Three marketplaces dominate.** Amazon (35.51%), Myntra (23.34%) and Flipkart (21.60%) together bring in **80.45%** of sales. Ajio, Nalli, Meesho and others share the remaining ~20%.
3. **Five states drive over half of sales.** Maharashtra (₹2.99M), Karnataka (₹2.65M), Uttar Pradesh (₹2.10M), Telangana (₹1.71M) and Tamil Nadu (₹1.68M) account for **52.58%** of revenue.
4. **Sets are the high-value category.** Sets bring in **49.62% of sales from 39.91% of orders**, about ₹848 per order line versus ₹475 for kurtas. Kurtas lead on order volume (33.65% of orders) but earn less per order.
5. **Customers are spread across age groups.** Adults make up 50.7% of sales, teenagers 30.3% and seniors 19.0%.
6. **Order outcomes leak revenue.** 92.25% of orders are delivered, while **3.37% are returned, 2.72% cancelled and 1.67% refunded**, which adds up to ₹1.47M (6.92% of sales).
7. **Sales slow down through the year.** Monthly sales peak in March (₹1.93M) and fall about **16%** by November (₹1.62M).

---

## 💡 Business Recommendations

1. **Focus marketing on adult women,** the biggest and most valuable segment, and test offers for men, who are 36% of sales.
2. **Protect the top three marketplaces** (Amazon, Myntra, Flipkart) with strong listings and stock, and test Ajio and Meesho for growth.
3. **Promote Sets and bundles,** since they earn about 79% more per order line than kurtas.
4. **Reduce returns and cancellations** by improving size guidance and product photos. Returns are the largest leak after delivery.
5. **Run campaigns in the second half of the year** to stop the slide from March to November.
6. **Target the top 5 states first,** then test Delhi (5.9% of sales) and Kerala (4.8%) as next markets.

---

## 🛠️ Tools and Skills Used

- **Microsoft Excel (Excel for the web):** pivot tables, pivot charts, slicers, dashboard layout
- **Data analysis:** aggregation, percentage-of-total, segmentation by gender, age group, channel, category, state and order status
- **Data visualization:** combo, pie, bar and clustered column charts

---

## 🗂️ Dataset

Vrinda Store order data for 2022 (a practice dataset). One row per order line, with these fields:

| Column | Description |
|---|---|
| `Order_ID`, `Cust_ID` | Order and customer identifiers |
| `Gender`, `Age`, `Age Group` | Customer demographics (Teenager, Adult, Senior) |
| `Date`, `Month` | Order date (dd-mm-yyyy) and month |
| `Status` | Delivered, Returned, Cancelled or Refunded |
| `Channel` | Sales channel (Amazon, Myntra, Flipkart, Ajio, Nalli, Meesho, Others) |
| `SKU`, `Category`, `Size`, `Qty` | Product details |
| `Amount`, `currency` | Order value in INR |
| `ship_city`, `ship_state`, `ship_postal_code`, `ship_country` | Delivery location |
| `B2B` | Whether the order is business-to-business (186 orders) |

---

## ⚠️ Data Notes and Limitations

- **Sample of days, not a full year.** All orders fall on the **4th, 5th or 6th of each month** in 2022, so every month contains about three days of sales. Monthly totals compare well month to month, but the "annual" figures describe this sample, not every day of the year.
- **"Orders" are order lines.** The dashboard counts rows, which is 31,047. There are 28,471 unique order IDs because 2,576 rows share an order ID with another item in the same order.
- **Slicers are not fully connected.** This dashboard was built in Excel for the web, which does not allow editing slicer-to-chart connections. In desktop Excel, use *Slicer > Report Connections* to link every pivot table to the same slicers. This is a planned improvement.
- The source file has six empty trailing columns, which are ignored in the analysis.

---

## 📂 Repository Structure

```text
vrinda-store-excel-dashboard/
├── assets/
│   └── vrinda_store_dashboard.png        # Dashboard screenshot
├── data/
│   └── Vrinda_Store_Data_Analysis.csv    # Source dataset (31,047 rows)
├── excel/
│   └── Vrinda_Store_Dashboard.xlsx       # Excel workbook (pivot tables + dashboard)
└── README.md
```

---

## 🚀 How to Use

1. Download `excel/Vrinda_Store_Dashboard.xlsx` and open it in Excel.
2. Open the **pivot table** sheet to see the dashboard.
3. Use the Category, Channel and Month slicers to filter the pivot tables.

---

## 👤 Author

**Afroj Ahmad Khan**
LinkedIn: [linkedin.com/in/afroj-khan-5b32622b0](https://linkedin.com/in/afroj-khan-5b32622b0)
GitHub: [github.com/Afrojkhan-glitch](https://github.com/Afrojkhan-glitch)
