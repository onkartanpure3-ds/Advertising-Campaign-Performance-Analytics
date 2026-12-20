# Digital Advertising Campaign Performance Analytics

An end-to-end digital marketing analytics project that transforms **10,000 advertising campaign records across 45 variables** into actionable business insights using **Python, Pandas, PostgreSQL, SQL, Power Query, DAX, and Power BI**.

The project evaluates campaign performance, advertising platforms, audience behavior, financial outcomes, digital engagement, creative attributes, and technology/device performance through an interactive **8-page Power BI dashboard suite**.

---

## Table of Contents

1. [Executive Summary](#executive-summary)
2. [Business Problem](#business-problem)
3. [Project Objectives](#project-objectives)
4. [Dataset Overview](#dataset-overview)
5. [Technology Stack](#technology-stack)
6. [Project Workflow](#project-workflow)
7. [Data Cleaning and Validation](#data-cleaning-and-validation)
8. [Exploratory Data Analysis](#exploratory-data-analysis)
9. [SQL Analytics](#sql-analytics)
10. [Power BI Dashboard Suite](#power-bi-dashboard-suite)
11. [KPI Definitions and DAX Measures](#kpi-definitions-and-dax-measures)
12. [Key Business Insights](#key-business-insights)
13. [Data-Driven Recommendations](#data-driven-recommendations)
14. [Analytical Considerations](#analytical-considerations)
15. [Limitations](#limitations)
16. [Repository Structure](#repository-structure)
17. [Getting Started](#getting-started)
18. [Future Enhancements](#future-enhancements)
19. [Conclusion](#conclusion)
20. [Author](#author)

---

## Executive Summary

This project analyzes digital advertising campaign data to evaluate **revenue generation, advertising efficiency, profitability, audience performance, engagement, conversion behavior, creative performance, and platform-level outcomes**.

The analysis follows a complete workflow: data preparation and validation, exploratory analysis, SQL-based business analysis, and interactive Power BI reporting.

### Headline Results

| Metric | Value |
|---|---:|
| Campaign Records | 10,000 |
| Total Revenue | $284.16M |
| Total Ad Spend | $43.46M |
| Total Profit | $240.70M |
| Profit Margin | 84.71% |
| ROI | 553.90% |
| ROAS | 6.54 |
| Total Impressions | 705M |
| Total Clicks | 15M |
| Total Conversions | 656K |
| CTR | 2.16% |
| Conversion Rate | 4.30% |

### Key Findings

- The campaigns generated **$284.16M in total revenue** against **$43.46M in advertising spend**, resulting in **$240.70M in total profit** based on the project's KPI calculation (Revenue − Ad Spend).
- **Google Ads** generated the highest total revenue (approximately **$97.85M**) and the highest total profit (approximately **$79.84M**).
- **TikTok** recorded the highest dashboard ROAS at **11.18**, followed by Facebook at **10.39**.
- **2,169 campaigns (21.69%)** were loss-making.
- **Lead Generation** was the highest-revenue campaign objective at approximately **$109.94M**.
- The **25–34** age group generated the highest audience revenue at approximately **$87.90M**.
- **Desktop** generated the highest device-level revenue at approximately **$176.99M**.

### Business Takeaway

Scale and advertising efficiency differ across platforms. Google Ads leads on absolute revenue and profit, while TikTok leads on ROAS. Advertising performance should therefore be evaluated using a combination of **revenue, profit, ad spend, ROAS, CPA, CTR, and conversion rate** rather than relying on any single metric.

---

## Business Problem

Marketing teams spend across multiple platforms, audiences, creative formats, and devices, but a single metric rarely tells the full story. A platform with the highest revenue is not necessarily the most efficient, and a high-ROAS platform may operate at a smaller scale.

This project addresses questions such as:

- Where does revenue and profit actually come from?
- Which platforms are the most efficient relative to spend?
- Which campaigns lose money, and what do they have in common?
- Which audience segments, creative attributes, and devices are associated with stronger performance?
- How should scale and efficiency be balanced when reviewing advertising budgets?

---

## Project Objectives

- Monitor overall marketing performance through executive KPIs.
- Evaluate campaign-level performance and efficiency.
- Compare advertising platforms and channels.
- Analyze audience segments and purchase behavior.
- Measure revenue, advertising spend, profit, ROI, and ROAS.
- Analyze digital engagement and user experience.
- Evaluate performance across creative formats, emotions, and CTA presence.
- Compare performance across devices and operating systems.
- Identify high-performing and loss-making campaigns.
- Identify patterns that may support advertising budget and campaign optimization decisions.
- Convert analytical findings into data-driven marketing recommendations.
- Build an interactive and professionally designed Power BI reporting solution.

---

## Dataset Overview

The dataset contains **10,000 advertising campaign records and 45 columns**. Each record represents an advertising campaign observation with information on campaign characteristics, platforms, audience attributes, creative attributes, engagement metrics, financial metrics, and overall performance.

### Major Data Categories

| Category | Examples |
|---|---|
| Campaign information | Campaign identifiers, campaign objectives, campaign dates |
| Advertising platforms | Platform and ad placement |
| Audience characteristics | Target audience age, gender, purchase intent |
| Creative attributes | Creative format, creative emotion, CTA presence |
| Technology | Device type, operating system |
| Engagement | Impressions, clicks, conversions, session duration, bounce rate |
| Financial | Advertising spend, revenue, profit |
| Marketing KPIs | CTR, CPC, CPA, conversion rate, ROAS, ROI |

### Dataset Scale

| Metric | Value |
|---|---:|
| Campaign Records | 10,000 |
| Variables | 45 |
| Total Revenue | $284.16M |
| Total Ad Spend | $43.46M |
| Total Profit | $240.70M |
| Total Conversions | 656K |
| Total Impressions | 705M |
| Total Clicks | 15M |

---

## Technology Stack

| Technology | Purpose |
|---|---|
| **Python** | Data profiling, cleaning, validation, feature engineering, and EDA |
| **Pandas** | Data manipulation and analysis |
| **Jupyter Notebook** | Analysis and documentation |
| **PostgreSQL** | Relational database storage |
| **SQL** | Structured business and marketing analysis |
| **Power Query** | Data transformation and preparation within Power BI |
| **DAX** | Dynamic KPI and analytical measures |
| **Power BI** | Interactive dashboard development and reporting |
| **Git and GitHub** | Version control and project hosting |

### Role of Each Technology

- **Python / Pandas:** Data profiling, cleaning, validation, feature engineering, exploratory analysis, and initial pattern discovery.
- **PostgreSQL:** Relational database layer that stores the prepared marketing dataset in a structured format.
- **SQL:** Business analysis across campaign objectives, platforms, audiences, devices, and financial performance.
- **Power Query:** Data transformation and preparation inside Power BI.
- **DAX:** Reusable KPI measures that respond dynamically to dashboard filters.
- **Power BI:** Final business intelligence layer used to communicate findings through interactive reporting.

---

## Project Workflow

```
Raw Dataset (10,000 records, 45 variables)
        |
        v
Python / Pandas  ->  Profiling, cleaning, validation, feature engineering, EDA
        |
        v
PostgreSQL       ->  Structured storage of the prepared dataset
        |
        v
SQL              ->  Business analysis (platform, campaign, audience, financial)
        |
        v
Power Query      ->  Transformation and preparation inside Power BI
        |
        v
DAX              ->  Reusable KPI and financial measures
        |
        v
Power BI         ->  8-page interactive dashboard suite
        |
        v
Insights and Recommendations
```

---

## Data Cleaning and Validation

The dataset was validated using Python and Pandas before the business analysis.

### Validation Checks

- Missing-value validation
- Duplicate-record validation
- Data-type validation
- Date validation
- Clicks greater than impressions check
- Conversions greater than clicks check
- Negative revenue validation
- Negative advertising-spend validation
- Advertising-spend outlier analysis

### Validation Results

| Check | Result |
|---|---:|
| Missing values | 0 |
| Duplicate records | 0 |
| Clicks exceeding impressions | 0 |
| Conversions exceeding clicks | 0 |
| Negative revenue records | 0 |
| Negative advertising-spend records | 0 |

### Negative Profit Analysis

Negative profit was treated as a valid business outcome rather than automatically classified as a data-quality issue. **2,169 campaigns (21.69%)** recorded negative profit. These campaigns were retained because loss-making campaigns provide useful information for identifying optimization opportunities.

### Outlier Analysis

An IQR-based analysis of advertising spend identified **955 potential outlier records**. These were not automatically removed, because high advertising spend can represent legitimate high-budget campaigns. The observations were retained for further investigation.

---

## Exploratory Data Analysis

Exploratory analysis was performed across multiple dimensions to identify trends, performance differences, potential outliers, and areas that required deeper business analysis.

### Analytical Areas

- Campaign performance
- Platform performance
- Campaign objectives
- Audience characteristics
- Purchase intent
- Financial performance
- Impressions and clicks
- Conversion performance
- Device performance
- Operating system performance
- Creative formats
- Creative emotions
- CTA presence
- Engagement metrics
- Advertising spend

---

## SQL Analytics

PostgreSQL and SQL were used to perform structured business analysis across the marketing dataset.

### SQL Techniques Used

- `GROUP BY` and aggregate functions
- `CASE WHEN` logic
- Common Table Expressions (CTEs)
- Window functions
- Ranking
- Conditional aggregation
- Percentage calculations
- Platform-level, campaign-level, audience-level, and financial analysis
- Performance comparison

### Business Questions Analyzed

- Which platforms generate the highest revenue?
- Which platforms achieve the strongest ROAS?
- Which campaign objectives generate the highest revenue?
- Which audience segments contribute the most revenue?
- Which platforms generate the highest profit?
- Which campaigns are loss-making?
- How does advertising spend compare with revenue?
- Which dimensions show potential performance differences?

---

## Power BI Dashboard Suite

The Power BI solution contains **8 analytical dashboards**, each focused on a different aspect of digital advertising performance.

### 1. Executive Dashboard

An executive-level view of marketing scale, profitability, platform performance, and advertising efficiency.

- **KPIs:** Total Revenue, Total Ad Spend, Total Profit, ROAS, CTR, Conversion Rate
- **Analysis:** Revenue vs Ad Spend trend, Revenue by Platform, Profit by Campaign Objective, ROAS by Platform

### 2. Campaign Performance Dashboard

Analyzes individual campaign performance and campaign-objective efficiency.

- **KPIs:** Campaign Count, Total Revenue, Total Profit, Total Conversions, ROAS, CPA
- **Analysis:** Campaign Revenue vs Ad Spend, ROAS by Campaign Objective, Top Campaigns by Revenue, Campaign Performance Detail Table

### 3. Channel Performance Dashboard

Compares advertising performance across platforms.

- **KPIs:** Total Ad Spend, Total Revenue, ROAS, CTR, CPC, CPA
- **Analysis:** Revenue vs Ad Spend by Platform, ROAS by Platform, CTR by Platform, Conversion Rate by Platform

**Platform ROAS (dashboard values):**

| Platform | ROAS |
|---|---:|
| TikTok | 11.18 |
| Facebook | 10.39 |
| Instagram | 9.11 |
| Twitter | 8.28 |
| Google Ads | 5.43 |
| LinkedIn | 3.30 |

### 4. Audience Insights Dashboard

Analyzes performance across audience characteristics and purchase-intent levels.

- **KPIs:** Total Revenue, Total Conversions, Conversion Rate, ROAS, CTR, Total Profit
- **Analysis:** Revenue by Target Audience Age, Conversion Rate by Target Audience Age, Revenue by Target Audience Gender, Conversion Rate by Purchase Intent

### 5. Financial Performance Dashboard

Focuses on marketing profitability and financial efficiency.

- **KPIs:** Total Revenue, Total Ad Spend, Total Profit, Profit Margin, ROI, ROAS
- **Analysis:** Revenue, Ad Spend and Profit trend, Profit by Platform, ROI by Campaign Objective, Profit Margin by Platform

| Metric | Dashboard Value |
|---|---:|
| Total Revenue | $284.16M |
| Total Ad Spend | $43.46M |
| Total Profit | $240.70M |
| Profit Margin | 84.71% |
| ROI | 553.90% |
| ROAS | 6.54 |

### 6. Engagement and Digital Experience Dashboard

Analyzes digital engagement and user interaction.

- **KPIs:** Total Impressions, Total Clicks, CTR, Conversion Rate, Average Session Duration, Average Bounce Rate
- **Analysis:** Impressions and Clicks trend, Bounce Rate by Platform, Average Session Duration by Platform, Conversion Rate by Device Type

| Metric | Dashboard Value |
|---|---:|
| Total Impressions | 705M |
| Total Clicks | 15M |
| CTR | 2.16% |
| Conversion Rate | 4.30% |
| Average Session Duration | 100.96 |
| Average Bounce Rate | 52.53% |

### 7. Creative Performance Dashboard

Analyzes engagement, revenue, and conversion performance across creative characteristics.

- **KPIs:** Total Revenue, Total Ad Spend, ROAS, CTR, Conversion Rate, Total Conversions
- **Analysis:** Revenue by Creative Format, ROAS by Creative Format, CTR by Creative Emotion, Conversion Rate by CTA Presence

### 8. Technology and Device Performance Dashboard

Analyzes campaign performance across devices and operating systems.

- **KPIs:** Total Impressions, Total Clicks, CTR, Conversion Rate, Total Revenue, ROAS
- **Analysis:** Revenue by Device Type, Conversion Rate by Device Type, Revenue by Operating System, ROAS by Operating System

| Device | Revenue | Conversion Rate |
|---|---:|---:|
| Desktop | $176.99M | 6.68% |
| Mobile | $86.86M | 2.56% |
| Tablet | ~$20M | 3.93% |

---

## KPI Definitions and DAX Measures

The dashboards use reusable DAX measures to calculate core marketing and financial KPIs. All measures respond dynamically to report filters and slicers.

```DAX
Total Revenue =
SUM('Marketing Data'[revenue])

Total Ad Spend =
SUM('Marketing Data'[ad_spend])

Total Profit =
[Total Revenue] - [Total Ad Spend]

Total Impressions =
SUM('Marketing Data'[impressions])

Total Clicks =
SUM('Marketing Data'[clicks])

Total Conversions =
SUM('Marketing Data'[conversions])

Campaign Count =
DISTINCTCOUNT('Marketing Data'[campaign_id])

CTR % =
DIVIDE(
    [Total Clicks],
    [Total Impressions],
    0
)

Conversion Rate % =
DIVIDE(
    [Total Conversions],
    [Total Clicks],
    0
)

ROAS =
DIVIDE(
    [Total Revenue],
    [Total Ad Spend],
    0
)

ROI % =
DIVIDE(
    [Total Profit],
    [Total Ad Spend],
    0
)

Profit Margin % =
DIVIDE(
    [Total Profit],
    [Total Revenue],
    0
)

CPC =
DIVIDE(
    [Total Ad Spend],
    [Total Clicks],
    0
)

CPA =
DIVIDE(
    [Total Ad Spend],
    [Total Conversions],
    0
)
```

### Core Marketing KPIs

| KPI | Definition |
|---|---|
| **CTR** | Click-through rate: clicks relative to impressions |
| **CPC** | Cost per click: ad spend relative to clicks |
| **CPA** | Cost per acquisition: ad spend relative to conversions |
| **Conversion Rate** | Conversions relative to clicks |
| **ROAS** | Return on ad spend: revenue generated per unit of advertising spend |
| **ROI** | Return on investment: profit relative to ad spend |
| **Profit Margin** | Profit relative to revenue |

---

## Key Business Insights

### 1. Google Ads Generated the Highest Revenue and Profit

Google Ads generated approximately **$97.85M in revenue** and **$79.84M in profit**, making it the strongest platform in absolute revenue and profit within the observed dataset. However, it did not have the highest ROAS.

### 2. TikTok Achieved the Highest Dashboard ROAS

TikTok recorded the highest dashboard ROAS at **11.18**, followed by Facebook at **10.39**, indicating stronger observed advertising efficiency relative to spend. The highest ROAS does not automatically mean that all budget should shift to TikTok; scale, profit, spend, campaign volume, and other KPIs should also be considered.

### 3. 21.69% of Campaigns Were Loss-Making

**2,169 of 10,000 campaigns** recorded negative profit. These campaigns warrant deeper investigation by:

- Platform
- Campaign objective
- Audience
- Creative attributes
- CPC and CPA
- CTR and conversion rate
- Advertising spend

### 4. Lead Generation Generated the Highest Objective-Level Revenue

**Lead Generation** generated approximately **$109.94M**, followed by **Conversions** at approximately **$100.47M**, showing that campaign objectives differ substantially in their contribution to observed revenue.

### 5. The 25–34 Audience Generated the Highest Revenue

The **25–34** age group generated approximately **$87.90M** in revenue. This is an observed dataset-level association and should not be interpreted as evidence that age itself causes higher revenue.

### 6. Desktop Generated the Highest Device-Level Revenue

Desktop generated approximately **$176.99M** in revenue, followed by Mobile at approximately **$86.86M**. Desktop also showed the highest conversion rate (6.68%) among the three device types. Further analysis is needed to understand the underlying drivers.

### 7. Marketing Scale and Efficiency Were Not the Same

| Performance Dimension | Highest-Performing Platform |
|---|---|
| Total Revenue | Google Ads |
| Total Profit | Google Ads |
| Dashboard ROAS | TikTok |

Marketing performance should be assessed using a combination of **scale, profitability, and efficiency** metrics rather than a single KPI.

---

## Data-Driven Recommendations

1. **Evaluate platforms using multiple KPIs.** Use revenue, profit, ad spend, ROAS, CPA, CTR, and conversion rate together instead of relying on one metric.
2. **Investigate loss-making campaigns.** Analyze the 21.69% of loss-making campaigns to identify recurring patterns tied to high costs, low conversion rates, audience targeting, campaign objectives, or creative performance.
3. **Compare scale and efficiency before allocating budget.** The contrast between Google Ads' revenue and TikTok's ROAS shows why both dimensions matter.
4. **Investigate audience performance.** Combine revenue, conversion rate, ROAS, CPA, and campaign volume to identify segments that may warrant optimization.
5. **Analyze creative performance.** Compare creative format, emotion, CTA presence, revenue, ROAS, CTR, and conversion rate to identify patterns associated with stronger campaigns.
6. **Investigate device-level performance.** Compare desktop, mobile, and tablet using conversion rate, CPA, ROAS, and campaign volume rather than revenue alone.

> **Note:** These recommendations are based on the observed dataset and are not claims of measured real-world business impact.

---

## Analytical Considerations

- Negative-profit campaigns were retained because negative profit is a valid business outcome rather than necessarily invalid data.
- Potential advertising-spend outliers were investigated rather than automatically removed.
- Platform comparisons should not rely on ROAS alone.
- Revenue differences across audience groups, devices, or creative attributes are observed associations and do not establish causality.
- Campaign-level results should be evaluated alongside campaign volume, ad spend, revenue, profit, and efficiency metrics.
- Recommendations are intended as analytical decision support based on the available dataset.
- The 11.18 TikTok ROAS shown in the Channel Performance dashboard is the verified dashboard value used throughout this document.

---

## Limitations

- The dataset represents campaign-level marketing observations and may not reflect actual live advertising operations.
- The analysis is based on the available 10,000 campaign records.
- No real-world business intervention was performed to measure the impact of the recommendations.
- Customer acquisition cost and detailed attribution information were not available.
- Attribution windows and conversion-value definitions were not available.
- Observed relationships do not establish causal relationships.
- Additional historical data would support more robust time-series and trend analysis.

---

## Repository Structure

> Adjust the folder and file names below to match your actual repository.

```
digital-advertising-campaign-analytics/
|
|-- data/
|   |-- raw/                  # Original dataset
|   |-- processed/            # Cleaned and validated dataset
|
|-- notebooks/                # Jupyter notebooks for profiling, cleaning, and EDA
|
|-- sql/                      # PostgreSQL scripts for table creation and business analysis
|
|-- powerbi/                  # Power BI report file (.pbix)
|
|-- README.md
```

---

## Getting Started

### Prerequisites

- Python 3.9 or later
- Jupyter Notebook
- PostgreSQL
- Power BI Desktop

### Setup Steps

1. **Clone the repository**
   ```bash
   git clone <your-repository-url>
   cd <your-repository-folder>
   ```

2. **Install Python dependencies**
   ```bash
   pip install pandas numpy matplotlib seaborn jupyter sqlalchemy psycopg2-binary
   ```

3. **Run the data preparation notebooks**
   Open the Jupyter notebooks to reproduce the profiling, cleaning, validation, and EDA steps.

4. **Load the data into PostgreSQL**
   Create a database, create the marketing data table, and import the cleaned dataset.

5. **Run the SQL analysis scripts**
   Execute the scripts to reproduce the platform, campaign, audience, and financial analysis.

6. **Open the Power BI report**
   Open the `.pbix` file in Power BI Desktop, update the data source connection if required, and refresh the data.

---

## Future Enhancements

- Add time-series analysis and forecasting with additional historical data.
- Build a loss-making campaign diagnostic model to identify drivers of negative profit.
- Add attribution analysis when attribution windows and conversion-value definitions are available.
- Introduce budget-allocation scenarios that weigh scale against efficiency.
- Automate the data pipeline from PostgreSQL to Power BI with scheduled refreshes.

---

## Conclusion

This project demonstrates an end-to-end **digital marketing analytics workflow** using **Python, Pandas, PostgreSQL, SQL, Power Query, DAX, and Power BI**.

The analysis combines:

- Data preparation and validation
- Exploratory data analysis
- SQL-based business analysis
- KPI development
- Interactive Power BI reporting
- Quantified business insights
- Data-driven recommendations

The overall objective is to demonstrate practical analytics skills while connecting technical analysis with **marketing performance, advertising efficiency, profitability, audience behavior, engagement, creative performance, and platform-level decision-making**.

---

## Author

**Shreyas Kadam**
