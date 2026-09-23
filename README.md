#  Global Billionaires Analysis (Excel)

An Excel analysis of **475 of the world's wealthiest people**, exploring where billionaires live, which industries build the largest fortunes, how many are self-made, and how wealth is concentrated at the very top.


## Project Overview

This project cleans a billionaire dataset and summarizes it with PivotTables and charts to answer questions about global wealth: who holds it, where it comes from, and what the wealthiest individuals have in common.

**Questions answered**

1. Which industries and countries produce the most billionaires and the most wealth?
2. How concentrated is wealth among the very richest?
3. How many billionaires are self-made versus inherited?
4. What does the gender and age profile of billionaires look like?
5. Where are billionaires most common relative to population?

---

##  Dataset

| Property | Detail |
|---|---|
| File | `Dataset.xlsx` |
| Raw records | 481 rows |
| Clean records | **475 billionaires** |
| Countries | 39 |
| Cities | 221 |
| Industry categories | 18 |
| Net worth range | $5.3B to $211B |

**Person-level fields:** rank, category, personName, country, city, source (company), industries, selfMade, gender, lastName, firstName, finalWorth, birthYear, birthMonth, birthDay

**Country-level fields:** cpi_country, gdp_country, life_expectancy_country, tax_revenue_country_country, total_tax_rate_country, population_country

> `finalWorth` is in **millions of USD** (for example, 211,000 = $211 billion).

---

##  Workbook Structure

| Sheet | Purpose |
|---|---|
| `Sheet1` | Raw data (481 rows) |
| `Sheet2` | Cleaned data (475 rows), the source for all PivotTables |
| `Sheet8` | PivotTables: billionaire counts by category, country, and source |
| `Sheet5` | Dashboard with column charts |

> *Tip: renaming these sheets (for example `Raw_Data`, `Clean_Data`, `Pivots`, `Dashboard`) makes the workbook easier for others to follow.*

---

## Data Cleaning

- Removed **6 duplicate rows** (for example, Sun Piaoyang appeared three times), leaving 475 unique billionaires
- Standardized gender labels from `M` / `F` to **Male** / **Female**
- Confirmed there are **no missing values** and no duplicate names in the cleaned sheet
- Checked that every ranked person in the raw sheet is present in the clean sheet

---

## Dashboard Contents

- Column charts of billionaire counts by **industry category** and by **source of wealth**
- Supporting PivotTables breaking each category down by **country**

---

## Key Findings

**Combined wealth: $7.04 trillion · Average net worth: $14.8B · Median net worth: $8.2B**

1. **Wealth is heavily top-weighted.** The average ($14.8B) is well above the median ($8.2B). The top 10 people hold **17%** of the group's total wealth and the top 50 hold **42%**, while 64% of billionaires are worth under $10B.
2. **Finance has the most billionaires, but Technology holds the most wealth.** Finance & Investments has the highest headcount (77), but Technology's 62 billionaires hold **$1.30T (18.5%)**, followed by Fashion & Retail at $1.16T (16.5%).
3. **Some industries are driven by a few giants.** Fashion & Retail averages $21.5B but has a median of only $9.5B, pulled up by the world's richest person. Automotive has the highest average among large categories ($24.8B).
4. **The United States and China dominate.** The US accounts for **40% of billionaires (190) and 45% of wealth ($3.15T)**. China is next with 73 (15%). Together they hold 55% of all billionaires in the dataset.
5. **Per person, small wealthy countries stand out.** Adjusted for population, Switzerland (2.1 per million people), Singapore (1.2), and Denmark (1.0) lead among countries with at least 5 billionaires, ahead of the United States (0.6).
6. **65% are self-made, and it barely changes their wealth.** Self-made and inherited billionaires have almost the same average net worth (about $14.8B). Technology is 90% self-made, while Fashion & Retail is only 44%.
7. **Gender gap:** Women are **14% of billionaires and 13% of wealth**. Their average net worth is lower ($13.2B vs $15.1B for men), and only **18% of women are self-made versus 73% of men**.
8. **Billionaires skew older.** The median birth year is 1955, and only 22 billionaires (5%) were born in 1980 or later.

---

## Takeaways

- Billionaire wealth is concentrated in a handful of industries (Technology, Fashion & Retail, Finance) and two countries (the US and China).
- Being self-made is common, but wealth levels are similar to inherited fortunes, so origin matters less to size than the industry does.
- The gender gap is largely a pathway gap: most women on the list inherited their wealth.

---

## Data Notes

- This is a **subset of the wealthiest individuals** (ranks 1 to 497, with ties sharing a rank), not the full population of billionaires. Findings describe this dataset only.
- Country-level indicators (GDP, tax rate, population, and so on) repeat for every person from the same country, so they should be counted once per country when analyzed.
- The dataset's snapshot date is not stated, so ages are shown as birth years rather than current ages.

---

## Tools & Skills Demonstrated

- **Microsoft Excel:** PivotTables, charts, data cleaning, duplicate removal
- **Exploratory data analysis** and **data standardization**
- **Turning data into clear, business-style insights**

---

## How to Use

1. Download `Dataset.xlsx`
2. Open it in Microsoft Excel
3. Review the clean data, PivotTables, and dashboard sheets

---


Data Analyst · [GitHub @ChidinmaIwundu](https://github.com/ChidinmaIwundu)

*If you found this project useful, feel free to ⭐ the repo.*
