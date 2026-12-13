# Paid Advertising Campaign Performance Analysis | ROAS Optimization

## Project Overview

This project focuses on analyzing paid advertising campaign performance using Microsoft Excel. The objective is to evaluate campaign effectiveness, measure advertising efficiency, understand audience performance, and identify opportunities for marketing optimization.

The analysis uses historical advertising data from August 17 to August 30, 2017, covering three campaigns. Key marketing metrics such as Click-Through Rate (CTR), Cost Per Click (CPC), Conversion Rate (CVR), Customer Acquisition Cost (CAC), and Return on Ad Spend (ROAS) are used to evaluate performance.

## Project Objectives

- Evaluate the performance of individual advertising campaigns.
- Measure advertising efficiency using key marketing KPIs.
- Compare impressions, clicks, spending, and conversions across campaigns.
- Analyze audience performance across different age groups and genders.
- Identify high-performing campaigns and audience segments.
- Develop data-driven recommendations for campaign optimization.

## Tools & Technologies

- Microsoft Excel
- Pivot Tables
- Excel Formulas
- Data Analysis
- KPI Tracking
- Marketing Performance Analysis

## Dataset Overview

The dataset contains 761 advertising records and 16 columns.

Key attributes include:

| Column | Description |
|---|---|
| ad_id | Unique advertisement identifier |
| reporting_start | Start date of reporting |
| reporting_end | End date of reporting |
| campaign_id | Campaign identifier |
| fb_campaign_id | Facebook campaign identifier |
| age | Audience age group |
| gender | Audience gender |
| interest1, interest2, interest3 | Audience interest categories |
| impressions | Number of times ads were displayed |
| clicks | Number of clicks received |
| spent | Advertising expenditure |
| total_conversion | Total conversions |
| approved_conversion | Approved conversions |
| Revenue | Calculated revenue |

**Revenue Calculation:**

Revenue = Approved Conversions × 50

The value of 50 represents the assumed revenue per approved conversion for this analysis.

## Key Performance Indicators (KPIs)

| KPI | Formula |
|---|---|
| CTR | (Clicks / Impressions) × 100 |
| CPC | Advertising Spend / Clicks |
| CVR | (Approved Conversions / Clicks) × 100 |
| CAC | Advertising Spend / Approved Conversions |
| ROAS | Revenue / Advertising Spend |
| Lead to Sale Rate | (Approved Conversions / Total Conversions) × 100 |

## Workbook Structure

The workbook consists of three sheets:

**1. Data**
- Contains the original advertising dataset.
- Includes campaign information, audience demographics, impressions, clicks, spending, conversions, and calculated revenue.

**2. Executive Summary**
- Provides an overview of overall advertising performance.
- Compares performance across campaigns.
- Presents key marketing KPIs.
- Includes age-wise and gender-wise audience breakdowns.

**3. Insights**
- Highlights key findings from the analysis.
- Identifies high-performing and low-performing campaigns.
- Presents audience performance observations.
- Provides marketing recommendations based on the findings.


## Key Findings

### 1. Budget Misallocation Across Campaigns

- **Campaign 1178** consumed **84.5% of total advertising spend** ($16,577.16 out of $19,620.24), yet delivered the lowest ROAS of **1.14x** and the highest CAC of **$43.85**.
- **Campaign 916** achieved the highest ROAS of **8.02x** and the lowest CAC of **$6.24**, indicating significantly higher advertising efficiency.
- **Campaign 936** delivered a ROAS of **3.16x**, making it the second-best campaign in terms of return on ad spend.

### 2. Strongest Audience Segment: Ages 30–34

- The **30–34 age group** generated **56% of all approved conversions (328 out of 585)** at the lowest acquisition cost.
- **Females aged 30–34** delivered the highest audience-level efficiency, achieving a **7.12x ROAS** and a **$7.02 CAC**.
- **Males aged 30–34** generated the highest revenue of **$14,250**, with a ROAS of **1.93x**.

### 3. Underperforming Older Audience: Ages 45–49

- The **45–49 age group** accounted for $2,443.87 in advertising spend but delivered relatively weak returns.
- **Females aged 45–49** recorded a ROAS of **0.86x** and a CAC of **$57.92**, indicating that advertising spend exceeded the revenue generated under the assumed conversion value.
- **Males aged 45–49** achieved a ROAS of **1.05x**, indicating marginal revenue efficiency.

## Actionable Marketing Recommendations

### 1. Reallocate Budget Toward High-Performing Campaigns

- Consider shifting **25–30% of daily advertising spend** away from Campaign 1178, which recorded a ROAS of 1.14x.
- Gradually test increased budget allocation toward Campaign 916 (8.02x ROAS) and Campaign 936 (3.16x ROAS).
- Monitor marginal CAC and ROAS during scaling to ensure that increased spending does not reduce campaign efficiency.

### 2. Scale High-Performing Audiences and Optimize Underperforming Segments

- Increase testing and budget allocation for **females aged 30–34**, who achieved a 7.12x ROAS.
- Explore further scaling opportunities among **males aged 30–34**, who generated the highest audience-level revenue.
- Consider pausing or refreshing creatives targeting **females aged 45–49**, following further validation of performance, to reduce inefficient advertising spend.

### 3. Optimize the Post-Click Conversion Funnel

- Campaign 1178 recorded a lower click-to-approved-conversion rate of **3.95%**, compared with **21.24%** for Campaign 916.
- Review Campaign 1178's landing page experience, audience targeting, ad messaging, and conversion funnel.
- Identify potential drop-off points between clicks and approved conversions.
- Test improvements to landing page relevance and user experience to increase conversion efficiency.

## Conclusion

The analysis highlights significant differences in campaign efficiency and audience performance.

While Campaign 1178 generated the highest revenue and conversion volume, Campaign 916 delivered the strongest ROAS and lowest acquisition cost. The 30–34 age group emerged as the strongest audience segment, with females in this group demonstrating particularly high advertising efficiency.

These findings highlight opportunities to improve budget allocation, refine audience targeting, and optimize the post-click conversion funnel.

The recommendations are intended as testable optimization strategies rather than guaranteed performance improvements.
