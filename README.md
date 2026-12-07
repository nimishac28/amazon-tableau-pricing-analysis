# Amazon India: Pricing & Discount Analysis (Tableau)

An interactive Tableau dashboard on **1,351 Amazon India products** (1,465 listings). It answers three questions:

1. **Where are the products?** Which categories and price bands dominate.
2. **Who discounts most?** Which brands discount more or less than their category average.
3. **Does discounting pay off?** Do bigger discounts or premium brands earn better ratings?

🔗 **[View the interactive dashboard on Tableau Public](https://public.tableau.com/app/profile/nimisha.chandra7423/viz/AmazonIndiaPricingDiscountAnalysis/Amazon_Pricing_Dashboard)**

![Dashboard](screenshots/dashboard.png)

---

## Key findings

| # | Finding | Why it matters |
|---|---|---|
| 1 | **3 categories hold 97% of all products:** Electronics (36%), Home & Kitchen (33%) and Computers & Accessories (28%). | Any pricing strategy is really about these three. |
| 2 | **Over half of products sell for under ₹1,000.** | The catalogue is mostly low-ticket, high-volume items. |
| 3 | **Wearable and audio brands discount the most:** in Electronics (average 51%), FIRE-BOLTT discounts about 80%, BOAT about 66% and NOISE about 57%, while SAMSUNG (about 34%) and REDMI (about 26%) discount far less. | Heavy discounting is a category habit for wearables, not for phones. |
| 4 | **Big brands discount less in Home & Kitchen:** every top-5 brand sits below the 40% category average, PHILIPS lowest at about 16%. Weighting every brand equally lifts the average to 46%. | A few large brands pull the category average down. |
| 5 | **Deeper discounts don't earn better ratings:** discount vs rating has R² ≈ 0.02. | Discounting isn't buying customer satisfaction. |
| 6 | **Mass-market brands discount more than premium brands (50% vs 40%) yet rate slightly lower (4.07 vs 4.17).** | Premium brands hold ratings without deep discounts. |

---

## Dashboard features
- **Filter action:** click a category to see its top brands and its own scatter.
- **Highlight action:** click Premium or Mass to highlight those brands in the discount vs rating scatter.
- Each chart's title states the finding, so the dashboard reads top to bottom as a story.

## How it was built

**Data cleaning (calculated fields)**
- Converted price and discount text (e.g. "₹1,099", "64%") into numbers.
- Split the category path into a main category and fixed inconsistent labels with aliases.
- Extracted the brand from the product name and grouped brand spellings.

**Analysis techniques**
- **LOD expressions:**
  - `FIXED`: each category's average discount on every brand row, used for the reference line, plus each brand's product count within a category.
  - `INCLUDE`: brand-weighted category averages (every brand counts equally).
  - `EXCLUDE` vs `FIXED`: how each behaves with normal and context filters.
- **Sets:** premium vs mass-market brands (average price ≥ ₹5,000 = premium).
- **Parameters:** a Top N brands control with a dynamic title.
- **Table calculations:** % of total, and a rank to keep the top 5 brands per category.
- **Bins and histogram** for price bands; **trend line with R²** for discount vs rating.
- **Reference lines** per pane, and context filters.

## How to open
- **No install:** use the Tableau Public link above.
- **Desktop:** download `Amazon_Pricing_Analysis.twbx` from this repo and open it in [Tableau Public Desktop](https://www.tableau.com/products/public/download) (free).

## Data source
Amazon product listings dataset (prices, discounts, ratings, categories) from Kaggle.

## Tools
Tableau Public · calculated fields · LOD expressions · sets · parameters · dashboard actions

---
**Author:** Nimisha Chandra · [GitHub](https://github.com/nimishac28)
