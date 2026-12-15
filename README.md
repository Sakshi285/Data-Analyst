# Bike Sales Customer Segmentation & Dashboard (Excel)

## Project Overview
An end-to-end customer segmentation and sales conversion analysis built in **Microsoft Excel** to identify demographic, income, and commuting patterns that influence bike purchases across **1,000 unique customer records** spanning **North America**, **Europe**, and **Pacific** regions.

![Bike Sales Dashboard](dashboard_preview.png)

---

## Key Business Metrics
* **Total Cleaned Customer Records:** 1,000 (deduplicated from 1,026 raw entries)
* **Overall Bike Purchase Conversion Rate:** 48.1% (481 Buyers | 519 Non-Buyers)
* **Average Annual Income:** $56,360 overall ($57,963 for Bike Buyers vs. $54,875 for Non-Buyers)
* **Highest-Converting Age Group:** Middle Age (31–54 years), accounting for 70.1% of the customer base and a 54.6% purchase rate
* **Top Commute Distance Segment:** Short-to-moderate commuters (`0–1 Miles` at 200 buyers / 54.6% conversion, and `2–5 Miles` at 58.6% conversion)
* **Regional Distribution:** North America (508 customers), Europe (300 customers), Pacific (192 customers)

---

## Workbook Structure
The workbook (`Bike Sales.xlsx`) follows a clean raw-to-dashboard pipeline across four worksheets:
* **`bike_buyers`:** Raw transactional/customer dataset (1,026 rows, 13 columns) containing customer demographics, income, children, education, occupation, home ownership, cars owned, commute distance, region, age, and bike purchase status.
* **`Working Sheet`:** Cleaned and transformed dataset (1,000 deduplicated records, 14 columns) with standardized text labels (`M`/`F` → `Male`/`Female`, `M`/`S` → `Married`/`Single`, `10+ Miles` → `More than 10 Miles`) and engineered `Age Brackets` (`Adolescent`, `Middle Age`, `Old`).
* **`Pivot Table`:** Multi-dimensional summary tables analyzing average income by gender and purchase status, customer age bracket distribution, and commute distance vs. bike purchase behavior.
* **`Dashboard`:** Executive visual dashboard combining Pivot Charts (Average Income by Gender & Purchase, Customer Age Brackets, Customer Commute Distance) with interactive slicers (`Marital Status`, `Region`, `Education`) for dynamic filtering.

---

## Key Insights & Recommendations
1. **Target Middle-Aged Buyers (31–54):** Middle-aged customers represent ~80% of all bike buyers (383 of 481 purchases) and convert at 54.6%, compared to 35.5% for Adolescents and 31.2% for Older customers. Marketing campaigns should prioritize commuter and lifestyle messaging tailored to this age bracket.
2. **Focus on Short-to-Moderate Commuters (≤ 5 Miles):** Purchase intent drops sharply once commutes exceed 5 miles (from 58.6% at `2–5 Miles` down to 29.7% at `More than 10 Miles`). Local promotions near residential hubs within a 5-mile radius of workplaces or transit stations offer the highest conversion potential.
3. **Leverage Higher-Income Segments:** Across both genders, bike buyers earn higher average incomes than non-buyers ($60,124 vs. $56,208 for men; $55,774 vs. $53,440 for women), indicating strong responsiveness to mid-to-premium bike models and financing options.

---

## Excel Skills & Techniques Demonstrated
* **Data Cleaning:** Removed 26 duplicate customer records using Excel's Remove Duplicates tool and standardized categorical abbreviations via Find & Replace.
* **Feature Engineering:** Created customer `Age Brackets` using nested `IF` logic (`Adolescent` < 31, `Middle Age` 31–54, `Old` ≥ 55) and formatted currency fields.
* **Interactive Reporting:** Built Pivot Tables, Pivot Charts, and connected Slicers (`Marital Status`, `Region`, `Education`) across dashboard visuals.