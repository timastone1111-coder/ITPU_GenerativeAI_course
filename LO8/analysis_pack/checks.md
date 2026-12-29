# 60-Second Check — Homework 8

## 1. Row Counts & Cleaning Log
- Input file: `northstar_2025_EN.xlsx` (preserved, not overwritten).
- Original Sales rows (excluding header): 1,261
- Original Reviews rows (excluding header): 357
- Cleaning corrections applied to Sales:
  1. Removed 1 exact duplicate row (rows 265 and 266 were identical: 72 orders, revenue 3,890.50, ad spend 958.51).
  2. Standardized date format in row 444 (`10/05/2025` -> `2025-05-10`).
  3. Kept valid zero `ad_spend` rows for Email and Organic.
  4. Kept North/Electronics/N2 high-return rows (Sep–Dec) for investigation.
- Cleaned Sales rows (excluding header): 1,260

## 2. Chart Revision Check (Before vs. After)
- Revised chart: `roas_search_social.png` -> `roas_search_social_after.png`
- Checked point 1 (Search ROAS, Jan 2025): **5.39x / 5.39x** (matches cleaned Sales / `analysis.xlsx`: **5.39x**).
- Checked point 2 (Social ROAS, Dec 2025): **2.00x / 2.00x** (matches cleaned Sales / `analysis.xlsx`: **2.00x**).

## 3. What Each Metric / Percentage Is Calculated From
- **Ad Return (ROAS):** `SUM(revenue) / SUM(ad_spend)` (not an unweighted average of daily ROAS). When `ad_spend = 0`, shows `N/A`.
- **Return Rate:** `SUM(returns) / SUM(orders)` (denominator is total **orders**, not the number of rows).
- **December vs. January / November Revenue Change:** `(Dec revenue - Base revenue) / Base revenue`.

## 4. One Plausible Claim the Data Does NOT Prove
- **Claim:** "Social ads stopped working because a new competitor launched in July."
- **Why the data does not prove it:** The dataset only shows that Social ROAS dropped from July onward. It contains no information about competitors, ad creative changes, audience targeting, or market conditions.
