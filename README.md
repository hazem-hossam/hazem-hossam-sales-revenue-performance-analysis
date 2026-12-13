# Sales & Revenue Performance Analysis

## Overview
End-to-end data cleaning, exploratory analysis, and dashboard reporting on a Superstore sales dataset covering **100 cleaned records** across **89 unique orders** (2014–2015), starting from 104 raw records.

## Data Cleaning & Preparation
- **Duplicates Removed:** Identified and removed **4 exact duplicate rows**, reducing the dataset from 104 to 100 rows.
- **Missing Values Handling:** Resolved 2 unambiguous missing `Customer ID` entries using matching `Customer Name` and `Order ID` records, while leaving uncertain fields blank rather than fabricating data.
- **Feature Engineering & KPIs:** Added `Shipping Days`, `Profit Margin %`, `Order Year`, `Category Code`, and `Discount Tier`, alongside an interactive multi-sheet Excel workbook (`CLEANED_SALES_DATA.xlsx`).

## Key KPIs
- **Total Sales:** `$48,375.05` (364 total units sold across 89 unique orders)
- **Total Profit:** `$7,189.31` (**14.86%** overall profit margin)
- **Total Shipping Cost:** `$5,955.34` (**3.71 days** average shipping time)
- **Loss-Making Records:** **27 out of 100** rows had negative profit (`-$2,615.16` total loss)

## Key Insights
- **High Discounts Drive Losses:** Orders with **0% discount** generated **`$8,022.12`** in profit, whereas orders with **>20% discount** resulted in **`-$2,416.98`** net loss. Loss-making rows averaged a **46.63%** discount compared to **6.21%** on profitable rows.
- **Strong YoY Growth:** Sales grew from **`$13,818.43`** in 2014 to **`$34,556.62`** in 2015, while profit rose from **`$1,568.30`** to **`$5,621.01`**.
- **Regional & Category Highlights:** **Japan** led in both sales (**`$7,549.20`**) and profit (**`$2,144.04`**), followed by the **United Kingdom** in profit (**`$1,739.10`**). By category prefix, **Furniture (`FUR`)** generated the highest sales (**`$20,448.99`**) and profit (**`$3,668.58`**).

## Recommendations
- Cap or review discounts above **20%** on low-margin items and re-evaluate shipping/pricing economics on loss-making orders and markets.

## Dashboard Preview
![Sales & Revenue Performance Dashboard](sales_dashboard_preview.png)

## Files in Repository
- `RAW & UNCLEANED.CSV`: Original raw dataset (104 rows).
- `CLEANED_SALES_DATA.xlsx`: Cleaned dataset, KPI summary, charts, and cleaning audit log.
- `sales_dashboard_preview.png`: Visual dashboard summary.
