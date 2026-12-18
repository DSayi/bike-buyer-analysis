[README.md](https://github.com/user-attachments/files/36558819/README.md)
# Bike Buyer Analysis: Excel Dashboard Project

![Microsoft Excel](https://img.shields.io/badge/Tool-Microsoft%20Excel-217346?logo=microsoftexcel&logoColor=white)
![Analysis](https://img.shields.io/badge/Analysis-Descriptive-blue)
![Records](https://img.shields.io/badge/Cleaned%20records-1%2C000-lightgrey)

An Excel analysis of customer demographics and bike purchasing behaviour, covering data cleaning, calculated fields, PivotTables and an interactive dashboard with slicers.

## Dashboard

<!-- Confirm this path matches the file's real location and exact (case-sensitive) name in your repository. -->
![Bike Buyer Analysis dashboard](03_Screenshots/Bike Analysis.png)<img width="444" height="509" alt="Bike Analysis" src="https://github.com/user-attachments/assets/b4fb783e-b447-44ea-8287-787a8545ad07" />


*The screenshot shows the dashboard with slicers set to Female, North America and Married customers (124 customers, 51 buyers, 73 non-buyers, 41.1% purchase rate). With no slicers applied, it shows all 1,000 customers.*

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Project Overview](#2-project-overview)
3. [Business Problem](#3-business-problem)
4. [Project Objectives](#4-project-objectives)
5. [Dataset Overview](#5-dataset-overview)
6. [Data Dictionary](#6-data-dictionary)
7. [Data Cleaning and Preparation](#7-data-cleaning-and-preparation)
8. [Feature Engineering](#8-feature-engineering)
9. [KPI Definitions](#9-kpi-definitions)
10. [Dashboard Design and Functionality](#10-dashboard-design-and-functionality)
11. [Key Findings](#11-key-findings)
12. [Business Recommendations](#12-business-recommendations)
13. [Tools and Technologies](#13-tools-and-technologies)
14. [Repository Structure](#14-repository-structure)
15. [How to Use the Project](#15-how-to-use-the-project)
16. [Limitations and Considerations](#16-limitations-and-considerations)
17. [Conclusion](#17-conclusion)
18. [Author](#18-author)

---

## 1. Executive Summary

The original dataset held 1,026 customer records. After removing 26 exact duplicate rows, 1,000 unique customers remained, of whom 481 had purchased a bike and 519 had not. The overall purchase rate is **48.1%**.

Purchase rates differ across customer segments:

- **Age:** highest at 25-39 (55.7%) and lowest at 55+ (31.2%).
- **Commute distance:** highest at 2-5 miles (58.6%) and lowest at 10+ miles (29.7%).
- **Region:** highest in the Pacific (58.9%) and lowest in North America (43.3%).
- **Occupation:** highest for Professional (54.3%) and lowest for Management (42.2%).
- **Income:** highest in the 40,000-60,000 band (53.2%), with no steady rise as income increases.
- **Gender:** similar (Female 48.9%, Male 47.4%).

These are descriptive associations. The data cannot explain why customers did or did not buy, and no statistical significance testing is included in this project.

## 2. Project Overview

| Item | Detail |
|---|---|
| Topic | Customer demographics and bike purchasing behaviour |
| Tool | Microsoft Excel |
| Data | 1,026 original records, 13 columns; 1,000 records after cleaning |
| Techniques | Data cleaning, calculated columns, PivotTables, PivotCharts, slicers |
| Output | A one-page interactive dashboard |
| Analysis type | Descriptive |

## 3. Business Problem

The dataset does not identify a company, client or commercial setting, so none is assumed. The project addresses a general question:

> Which customer characteristics are associated with a higher or lower rate of bike purchasing?

## 4. Project Objectives

1. Measure overall purchasing: total customers, buyers, non-buyers and purchase rate.
2. Compare purchase rates by age group, income band, commute distance, occupation, region and gender.
3. Let users explore customer segments through interactive slicers.
4. Report patterns as descriptive findings, with their limits stated.

## 5. Dataset Overview

| Item | Detail |
|---|---|
| Original file | `Excel_Project_Dataset.xlsx` (one worksheet, `bike_buyers`) |
| Original size | 1,026 records, 13 columns |
| Missing values | None found in any column |
| Duplicates | 26 exact duplicate rows |
| Cleaned size | 1,000 records, 1,000 unique customer IDs |
| Bike buyers / non-buyers | 481 / 519 |
| Origin | Obtained from the internet |

**Provenance and licensing.** The dataset's original publisher, collection method, sampling approach and licence terms have **not been established**. Do not assume it is open-source or free to redistribute. Verify the redistribution permissions before sharing the dataset publicly.

## 6. Data Dictionary

| Column | Type | Description | Values |
|---|---|---|---|
| ID | Integer | Customer identifier | 11000 to 29447 |
| Marital Status | Text | Coded | M, S |
| Gender | Text | Coded | F, M |
| Income | Number | Income as recorded; currency and period not stated | 10,000 to 170,000 |
| Children | Integer | Number of children | 0 to 5 |
| Education | Text | Education level | Partial High School, High School, Partial College, Bachelors, Graduate Degree |
| Occupation | Text | Occupation group | Clerical, Manual, Skilled Manual, Professional, Management |
| Home Owner | Text | Home ownership | Yes, No |
| Cars | Integer | Number of cars | 0 to 4 |
| Commute Distance | Text | Distance band | 0-1, 1-2, 2-5, 5-10, 10+ Miles |
| Region | Text | Customer region | Europe, North America, Pacific |
| Age | Integer | Age in years | 25 to 89 |
| Purchased Bike | Text | Target variable | Yes, No |

The codes in Marital Status (M, S) and Gender (F, M) are interpreted as Married/Single and Female/Male. The dataset does not include a definition for them.

## 7. Data Cleaning and Preparation

| Step | Action | Result |
|---|---|---|
| 1 | Preserved the original dataset and worked on a separate copy | Source unchanged |
| 2 | Removed exact duplicate rows (all 13 columns identical) | 26 removed; 1,000 remain |
| 3 | Checked customer ID uniqueness | 1,000 unique IDs |
| 4 | Created calculated fields | See Section 8 |

The duplicates were exact copies of other rows, so keeping them would have counted some customers twice. Removing them changed the overall purchase rate only slightly, from 48.2% to 48.1%.

No missing-value treatment was needed because no values were missing. No outliers were removed, and no statistical tests were performed.

## 8. Feature Engineering

| Field | Values | Purpose |
|---|---|---|
| Purchase Flag | 1 = Yes, 0 = No | Lets purchase rate be calculated as an average |
| Age Group | 25-39, 40-54, 55+ | Compares purchasing across age ranges |
| Income Band | 10,000-30,000; 40,000-60,000; 70,000-90,000; 100,000+ | Groups income recorded in steps of 10,000 |
| Commute Group | 0-1, 1-2, 2-5, 5-10, 10+ Miles (ordered) | Keeps distance bands in logical order in charts |
| Gender Label | Female, Male | Readable labels |
| Marital Label | Married, Single | Readable labels |

**Age Group.** Ages begin at 25 and the median is 43. The cut-offs at 40 and 55 give two 15-year groups and an open-ended group. The groups hold 384, 427 and 189 customers.

**Income Band.** Income values are multiples of 10,000. The bands hold 282, 359, 254 and 105 customers. The few top values (150,000 to 170,000, ten customers in total) are merged into the 100,000+ band. The unit of income is unknown: the source file displays values with a `$` number format, but this formatting alone does not establish the currency, and the reporting period (annual, monthly or other) is not stated. The cut-offs are analyst choices and different boundaries could change the rates.

**Reference formulas.** Examples use Excel Table structured references with semicolons as argument separators. Other regional settings use commas, so replace the separators if Excel rejects a formula.

```excel
Purchase Flag:  =IF([@[Purchased Bike]]="Yes";1;IF([@[Purchased Bike]]="No";0;NA()))

Age Group:      =IF([@Age]<=39;"25-39";IF([@Age]<=54;"40-54";"55+"))

Income Band:    =IF([@Income]<=30000;"1) 10k-30k";IF([@Income]<=60000;"2) 40k-60k";IF([@Income]<=90000;"3) 70k-90k";"4) 100k+")))
```

<!-- Confirm each formula against the workbook before publishing. Add the Commute Group, Gender Label and Marital Label formulas exactly as they appear in Bike_Buyer_Analysis_Final.xlsx. -->

## 9. KPI Definitions

The analysis compares **purchase rates**, not buyer counts, because group sizes differ.

| KPI | Definition |
|---|---|
| Total Customers | Number of customer records after cleaning (1,000) |
| Bike Buyers | Customers with Purchased Bike = Yes (481) |
| Non-buyers | Total Customers minus Bike Buyers (519) |
| Purchase Rate | Bike Buyers ÷ Customers in the group × 100 |

In a PivotTable, the average of the 1/0 Purchase Flag equals the purchase rate of each group. The Grand Total gives the overall rate; group rates are not averaged to obtain it.

## 10. Dashboard Design and Functionality

The dashboard, titled *Bike Buyer Analysis: Customer Behaviours & Purchase Insights*, has four KPI cards, six charts and three slicers.

**KPI cards:** Total Customers, Bike Buyers, Non-buyers, Purchase Rate.

**Slicers:** Gender, Region and Marital Status (labelled *Gender Label*, *Region* and *Marital Label* on the dashboard). In the supplied screenshot, the slicers filter the KPI cards and all six charts.

| # | Visualisation | Measure | Purpose |
|---|---|---|---|
| 1 | Bike Purchase Rate by Age Group | Purchase rate | Compare purchasing across age ranges |
| 2 | Bike Purchase Rate by Income Band | Purchase rate | Check whether purchasing changes with income |
| 3 | Bike Purchase Rate by Commute Distance | Purchase rate | Compare purchasing by distance band |
| 4 | Bike Purchase Rate by Occupation | Purchase rate | Compare occupation groups |
| 5 | Bike Purchase Rate by Region | Purchase rate | Compare regions |
| 6 | Bike Purchase by Gender (doughnut) | Sum of Purchase Flag | Show the gender composition of bike buyers |

**Reading the gender chart.** The doughnut chart shows the distribution of the 481 bike buyers by gender (with no slicers applied): 239 Female (49.7%) and 242 Male (50.3%). It is **not** a purchase rate. The purchase rate within each gender is 48.9% for Female customers (489 customers) and 47.4% for Male customers (511 customers). The near-even buyer split largely reflects a near-even customer base.

## 11. Key Findings

All rates use the 1,000 cleaned records. Overall purchase rate: **48.1%**.

### Age Group

| Age group | Customers | Purchase rate |
|---|---:|---:|
| 25-39 | 384 | 55.7% |
| 40-54 | 427 | 48.7% |
| 55+ | 189 | 31.2% |

### Income Band

| Income band | Customers | Purchase rate |
|---|---:|---:|
| 10,000-30,000 | 282 | 40.1% |
| 40,000-60,000 | 359 | 53.2% |
| 70,000-90,000 | 254 | 49.6% |
| 100,000+ | 105 | 48.6% |

### Commute Distance

| Distance | Customers | Purchase rate |
|---|---:|---:|
| 0-1 miles | 366 | 54.6% |
| 1-2 miles | 169 | 45.6% |
| 2-5 miles | 162 | 58.6% |
| 5-10 miles | 192 | 39.6% |
| 10+ miles | 111 | 29.7% |

### Occupation

| Occupation | Customers | Purchase rate |
|---|---:|---:|
| Professional | 276 | 54.3% |
| Clerical | 177 | 49.7% |
| Manual | 119 | 46.2% |
| Skilled Manual | 255 | 45.1% |
| Management | 173 | 42.2% |

### Region

| Region | Customers | Purchase rate |
|---|---:|---:|
| Pacific | 192 | 58.9% |
| Europe | 300 | 49.3% |
| North America | 508 | 43.3% |

### Gender

| Gender | Customers | Purchase rate | Share of the 481 buyers |
|---|---:|---:|---:|
| Female | 489 | 48.9% | 49.7% |
| Male | 511 | 47.4% | 50.3% |

### Observations

- Customers aged 25-39 have a higher purchase rate than those aged 55+ (55.7% against 31.2%).
- Income shows no steady trend. The lowest band has the lowest rate (40.1%), while the three higher bands lie within about five percentage points of each other.
- Commute distance shows no simple pattern. The highest rate is at 2-5 miles, and the lowest at 10+ miles.
- Occupation rates fall between 42.2% and 54.3%, a smaller spread than for age or commute distance.
- The Pacific region has the highest rate and North America the lowest, a gap of 15.6 percentage points.
- Gender rates differ by 1.5 percentage points.

These variables may overlap. For example, a regional difference could partly reflect differences in age, income or commute patterns between regions. This project does not separate those effects, and none of these characteristics can be said to cause bike purchasing.

## 12. Business Recommendations

These are hypotheses suggested by the patterns above, to be tested rather than treated as conclusions. The dataset has no sales, price or campaign data, so it cannot estimate the effect of any action.

1. **Test messaging on the 25-39 group**, which has the highest purchase rate, and investigate whether customers aged 55+ face particular barriers.
2. **Look further at commute distance.** Customers commuting 10+ miles have the lowest rate and those commuting 2-5 miles the highest. More data would be needed to understand why.
3. **Review the North America region.** It has the largest customer group (508) and the lowest rate (43.3%). Region-specific tests could show whether this gap persists once other factors are considered.
4. **Do not target by gender on this evidence**, as purchase rates are similar.
5. **Treat income and occupation with caution**, as the differences are modest or lack a clear trend.
6. **Collect richer data** (transaction dates, prices, product types, sales channel) to support analysis of revenue and trends.

## 13. Tools and Technologies

- Microsoft Excel: Excel Tables, calculated columns, PivotTables, PivotCharts and slicers
- Excel functions: `IF`, `NA` and structured references <!-- add any others used -->
- GitHub for version control and documentation

## 14. Repository Structure

```text
[repository-root]/
├── README.md
├── 01_Dataset/
├── 02_Excel_Workbook/
│   └── Bike_Buyer_Analysis_Final.xlsx
├── 03_Screenshots/
│   └── Excel_dashboard.png
└── 04_Documentation/
```

| Folder | Contents |
|---|---|
| [`01_Dataset/`](01_Dataset/) | Original dataset (subject to the licensing note in Section 5) |
| [`02_Excel_Workbook/`](02_Excel_Workbook/) | Analysis workbook: [`Bike_Buyer_Analysis_Final.xlsx`](02_Excel_Workbook/Bike_Buyer_Analysis_Final.xlsx) |
| [`03_Screenshots/`](03_Screenshots/) | Dashboard screenshot |
| [`04_Documentation/`](04_Documentation/) | Project documentation |

## 15. How to Use the Project

1. Download [`Bike_Buyer_Analysis_Final.xlsx`](02_Excel_Workbook/Bike_Buyer_Analysis_Final.xlsx) and open it in desktop Microsoft Excel. If it opens in Protected View, choose *Enable Editing*.
2. Open the dashboard worksheet.
3. Click a slicer button (Gender, Region or Marital Status) to filter the KPI cards and charts. Hold Ctrl to select several values.
4. Use each slicer's clear-filter button to reset. With all slicers cleared, the dashboard shows 1,000 customers, 481 buyers, 519 non-buyers and a 48.1% purchase rate.

**Reading filtered views.** Filtering by a variable that is also charted (for example, Region) reduces that chart to the selected category, and the gender doughnut becomes a single ring when one gender is selected. Combined slicers can leave very small groups. In the supplied screenshot's Female, North America and Married view, the Manual occupation group has only 2 customers, so its rate is not meaningful. Check customer counts before drawing conclusions.

## 16. Limitations and Considerations

- **Provenance and licence are unknown.** The data came from the internet; its original publisher, sampling method and licence terms are not established, and results may not represent any wider population.
- **Income currency and reporting period are unknown.** Income values should be read as relative levels only.
- **Key transaction data is missing.** There are no transaction dates, bike prices, revenue or product categories, so trends, revenue and product analysis are not possible.
- **The analysis is descriptive.** It shows associations, not causes. Customers who differ on one characteristic may differ on others.
- **No inferential statistical testing is included**, so small differences (such as by gender) should not be over-interpreted.
- **Group boundaries are analyst choices.** Age and income cut-offs influence the rates shown, and some groups are small (for example, 105 customers in the 100,000+ income band).
- **The meaning of "Purchased Bike" is not defined** in the dataset (for example, the time period covered).
- **Category codes are interpreted.** M/S and F/M are read as Married/Single and Female/Male.

## 17. Conclusion

In this dataset, 481 of 1,000 customers (48.1%) purchased a bike. Purchase rates were highest among customers aged 25-39, those commuting 2-5 miles and those in the Pacific region, and lowest among customers aged 55+ and those commuting 10+ miles. Gender and income showed smaller or less consistent differences. The project demonstrates an end-to-end Excel workflow of cleaning, feature engineering, rate-based analysis and an interactive dashboard. The findings are descriptive, and further data would be needed before using them to support business decisions.

## 18. Author

**Divine Sayi**

- GitHub: [github.com/DSayi](https://github.com/DSayi)
- LinkedIn: [linkedin.com/in/divine-sayi-51b792181](https://www.linkedin.com/in/divine-sayi-51b792181)
- Email: divinesayi98@gmail.com
