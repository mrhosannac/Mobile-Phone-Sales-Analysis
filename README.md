# Velocity Phone Inc. — Mobile Phone Sales Analysis

**FY 2024 | Excel Capstone Project | TDI Sapphire Cohort**

A full end-to-end data analytics project on a fictional mobile phone distributor operating across four markets. Covers data cleaning, pivot analysis, dashboard design, and a stakeholder-ready executive summary.

---

## Project Overview

Velocity Phone Inc. distributes mobile phones across India, Turkey, Bangladesh, and Pakistan through three sales channels — Online, Retail Store, and Partner. This project analyses their FY 2024 transaction data to identify revenue trends, assess brand and product performance, evaluate channel effectiveness, and profile their customer base.

| | |
|---|---|
| **Dataset** | 366 transaction records, FY 2024 |
| **Markets** | India · Turkey · Bangladesh · Pakistan |
| **Brands** | Apple · Samsung · OnePlus · Google · Xiaomi |
| **Channels** | Online · Retail Store · Partner |
| **Tool** | Microsoft Excel |

---

## Dashboard Preview

### Page 1 — Executive Overview
![Executive Overview](screenshots/dashboard-1.jpg)

### Page 2 — Sales Performance
![Sales Performance](screenshots/dashboard-2.jpg)

### Page 3 — Channel & Transaction Analysis
![Channel Analysis](screenshots/dashboard-3.jpg)

### Page 4 — Customer Demographics
![Customer Demographics](screenshots/dashboard-4.jpg)

### Page 5 — Geographic Analysis
![Geographic Analysis](screenshots/dashboard-5.jpg)

---

## Key Findings

### Financial Performance
- **Total Revenue:** ₦14,525,413
- **Total Units Sold:** 18,548
- **Total Transactions:** 366
- **Avg Revenue per Transaction:** ₦39,687
- **Peak Month:** January — ₦1,414,647
- **Trough:** September — ₦988,344
- **Pattern:** Q1 Strong → Q2 Weak → Q3–Q4 Stable. Revenue never recovers to Q1 levels, suggesting a seasonal demand cycle worth addressing with mid-year promotions.

### Brand Performance
| Brand | Revenue | Share |
|-------|---------|-------|
| Apple | ₦3,642,888 | 25.1% |
| Samsung | ₦3,481,021 | 23.9% |
| OnePlus | ₦3,027,365 | 20.8% |
| Google | ₦2,554,132 | 17.6% |
| Xiaomi | ₦1,820,007 | 12.5% |

> Apple leads on revenue — a premium pricing advantage, not a volume one. Android dominates overall at 75% of revenue vs iOS at 25%, but iOS punches well above its transaction weight.

### Top Models by Revenue
| Rank | Model | Revenue |
|------|-------|---------|
| 1 | Samsung Z Fold 6 | ₦1,681,917 |
| 2 | Galaxy S25 Ultra | ₦1,277,620 |
| 3 | Pixel 9 Pro | ₦1,266,632 |
| 4 | OnePlus 12 Pro | ₦1,255,362 |
| 5 | OnePlus 11R | ₦948,013 |
| 6 | iPhone 15 Pro | ₦903,603 |

### Market & Channel Performance
- **India** — ₦6,969,334 (48% of revenue), 169 transactions
- **Turkey** — ₦5,421,852 (37%), 136 transactions
- **Bangladesh** — ₦1,751,919 (12%), 51 transactions
- **Pakistan** — ₦382,308 (3%), 10 transactions *(critically underrepresented)*
- **Online Channel** — ₦9,052,789 (62%) — the clear strategic priority
- **EMI** is the top payment method at ₦3,891,415 — instalment financing drives premium purchases

### Customer Profile
- **Female** customers: 52% of transactions (191/366), leading by both volume and revenue
- **Male** customers: 39% of transactions (143/366)
- **26–33 age group** is the highest-value segment at ₦3,107,919
- **42–49** is a strong second at ₦2,968,782
- The highest-value customer profile: female, aged 26–33, buying online via EMI in India or Turkey

---

## Data Cleaning Process

Performed in Microsoft Excel:

- Fixed data types — `Units_Sold` column had a general type that would cause calculation errors
- Added a `Total_Revenue` calculated column (`Price × Units_Sold`)
- Verified no empty cells using `COUNTBLANK`
- Checked for duplicates using Remove Duplicates — none found
- Retained but excluded `Latitude`, `Longitude`, and `End of Month` columns from analysis (irrelevant to scope or derivable from existing data)
- Flagged 63 non-unique Transaction IDs as a data integrity issue for finance team review

---

## Analysis Process

All analysis was done using **Pivot Tables and Pivot Charts** in Excel:

- Revenue by Brand, Country, Sales Channel, Payment Type
- Monthly Revenue Trend (FY 2024)
- Top 10 Models by Revenue
- Revenue by Operating System, Storage Size, and Colour
- Customer segmentation by Gender and Age Group

---

## Dashboard Design Process

1. Wireframed the 5-page dashboard layout in Microsoft PowerPoint
2. Built the full dashboard in Excel using Pivot Charts from the analysis
3. Applied consistent formatting, KPI cards, and a multi-page navigation structure
4. Dashboard pages: Executive Overview · Sales Performance · Channel & Transaction Analysis · Customer Demographics · Geographic Analysis

---

## Strategic Recommendations

1. **Resolve 63 duplicate Transaction IDs** — data integrity risk before any FY 2025 planning
2. **Expand Pakistan market presence** — 10 transactions in a country of 220M people is underinvestment, not a weak market
3. **Counter the Q2 revenue dip and September trough** with mid-year promotions and trade-in campaigns
4. **Deepen the online-first advantage** — push from 62% toward 70% online revenue share
5. **Build a 26–33 loyalty programme** — highest-value cohort, most brand-aspirational, most EMI-engaged
6. **Audit the Partner Channel** — at 12% of revenue, ROI needs formal review

---

## Executive Summary Presentation

The full 7-slide executive summary presentation is included in this repository. It covers all findings with stakeholder-ready framing, data-backed recommendations, and a proposed accountability framework for next steps.

![Presentation Cover](screenshots/slide-1.jpg)

---

## Files in This Repository

```
├── Mobile_Phone_Sales_Analysis_Clean_Dataset.xlsx   # Cleaned dataset with Total_Revenue column
├── Mobile_Phone_Sales_Analysis_Dashboard.pptx       # 5-page Excel dashboard (exported)
├── Mobile_Phone_Sales_Analysis_Presentation.pptx    # 9-slide executive summary presentation
├── screenshots/                                      # Dashboard and presentation slide images
└── README.md
```

---

## Tools Used

- **Microsoft Excel** — data cleaning, pivot tables, pivot charts, dashboard design
- **Microsoft PowerPoint** — dashboard wireframing

---

## About

**Obinna Hosanna Chinaecherem**  
Data Analytics Fellow — 3MTT NextGen Cohort 4 | TDI Sapphire Cohort  
[LinkedIn](https://linkedin.com/in/mrhosannacc) · [X / Twitter](https://x.com/mrhosannac)
