# Zepto_Data_Analysis_Using-SQL

An end-to-end data analytics project on Zepto's quick-commerce product catalog. Raw CSV data was cleaned and analyzed using PostgreSQL, and key insights were visualized in a multi-sheet Excel dashboard.

## 📊 Dataset Overview

| Metric | Value |
|--------|-------|
| Total SKUs | 3,732 |
| Product Categories | 14 |
| In Stock | 3,279 |
| Out of Stock | 453 |
| Avg MRP | ₹156.80 |
| Avg Discount | 7.6% |

### Data Cleaning
- Removed products where `mrp = 0` (invalid entries)
- Converted prices from paise to rupees (`/ 100.0`)
- Checked for NULL values across all key columns

### Business Questions Answered

| # | Question |
|---|----------|
| Q1 | Top 10 best-value products by discount percentage |
| Q2 | High-MRP products that are out of stock (MRP > ₹300) |
| Q3 | Estimated revenue per category |
| Q4 | Premium products (MRP > ₹500) with low discount (< 10%) |
| Q5 | Top 5 categories by average discount offered |
| Q6 | Price per gram for products above 100g — best value sort |
| Q7 | Product segmentation by weight: Low / Medium / Bulk |
| Q8 | Total inventory weight per category |


## 🔍 Key Insights

- **Fruits & Vegetables** offers the highest average discount at **15.5%**
- **Biscuits** has the highest out-of-stock rate at **28.6%**
- **Personal Care** carries the highest average MRP at ₹207
- **Munchies** and **Cooking Essentials** are the largest categories with 514 SKUs each
- Top discounts reach up to **51%** (Dukes Waffy range) and **50%** (Chef's Basket Pasta)

---

## 🛠️ Tools Used

- **PostgreSQL** — data modeling, cleaning, and analysis
- **Microsoft Excel** — dashboard and data visualization
- **CSV** — raw data source



