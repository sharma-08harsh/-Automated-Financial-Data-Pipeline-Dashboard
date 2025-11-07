# USA Financial Data Automation & Insights
Welcome to the GitHub repository for the USA Financial Data Analysis & Automation Project.
This project focuses on streamlining financial data workflows and surfacing actionable insights for the U.S. government client. The work involves automation of daily data pipelines, creation of interactive dashboards, and advanced credit & age-behavior analytics.
# Project Background
Our team is responsible for analyzing daily financial survey data submitted across multiple U.S. regions. The dataset contains critical details on income, credit usage, payment delays, balances, investments, and loan activity.

### Initial Business Challenge:

* Daily at 3 PM, ~25 files were received from survey teams via email.

* By 8 PM, these had to be cleaned, consolidated, and used to generate a financial dashboard for stakeholders.


### Problems with the manual process:

*  Time-consuming: Downloading, combining, and cleaning files manually.

*  Costly: Two hires added at $12,000/month to meet deadlines.

*  Error-prone: High manipulation errors affecting accuracy.

* Productivity hit: Other projects delayed due to excessive workload.


### Solution Implemented:
 Automated pipeline to:

1) Outlook + Power Automate → Email ingestion & file extraction

2) Python (pandas, numpy, seaborn) → Data cleaning, merging, validation

3) API Integration → Additional financial datasets

4) Power BI Dashboard → Automated, real-time reporting



# Data Structure & Initial Checks
The main dataset is structured around customers and their financial activity, with fields covering:

* Demographics: Age, age groups, credit mix categories.

* Financial Behavior: Annual income, monthly balances, investments, payment delays.

* Credit Usage: Credit scores, utilization, inquiries, credit cards, loans.

* Campaign/Dashboard Metrics: Aggregated KPIs for dashboard reporting.


# Executive Summary
## Key Takeaways for Stakeholders

* Automation reduced turnaround time from ~5 hours to <30 minutes, eliminating manual errors and cutting monthly costs.

* Age-based credit insights revealed strong relationships between age groups and credit behaviors, aiding targeted loan strategies.

* LTV segmentation provided a foundation for rolling out tailored promotions, increasing customer engagement opportunities.


# Insights Deep Dive
## Category 1: Financial Health Metrics
* Average Annual Income, Monthly Balance, Payment Delays, and Credit Utilization were computed per age group.

* Younger age groups (19–25) showed higher credit utilization but lower balances, signaling riskier profiles.

* Older adults (>45) maintained stable balances and fewer delays, indicating reliability.

  <img width="875" height="462" alt="image" src="https://github.com/user-attachments/assets/3db2854d-1d0a-40be-8bae-357d66a9febd" />


## Category 2: Age & Credit Behavior

* Correlation between age and credit limits: Younger demographics received more adjustments, reflecting evolving financial profiles.

* Credit mix & payment behavior: Mortgage-heavy groups had fewer delays, while revolving credit users showed frequent late payments.

* Distribution plots highlighted customer base concentration in 25–35 and 35–45 ranges.

  <img width="872" height="383" alt="image" src="https://github.com/user-attachments/assets/7ce588de-8af8-460a-ad53-77a687749f72" />


## Category 3: Age Group Segmentation

### Customers categorized into:

* Teen (14–19)

* Young Adult (19–25)

* Old Adult (25–35)

* Old1 (35–45)

* Old2 (>45)

Credit score distributions across these age groups showed higher “Good” scores in Old1/Old2, versus mixed scores in younger cohorts.

Potential customers identified where average inquiries > 7.5, flagging intent-heavy demographics for targeted outreach.

<img width="877" height="500" alt="image" src="https://github.com/user-attachments/assets/e3284cf7-032f-4d5e-aee5-e960b9c1fc95" />


## Category 4: LTV Analysis & Promotions

### LTV Formula Applied:

LTV = (0.3 * Avg Annual Income) 
     - (0.15 * Avg Payment Delays) 
     + (0.4 * Avg Credit Score) 
     + (0.075 * Avg Investments) 
     + (0.075 * Avg Monthly Balance)


### Promotional Strategy by Segment:

* LTV > 80,000 → “30% off on online purchases + home loan at 4% interest”

* 60,000–80,000 → “15% off + $10,000 gift hampers”

* 50,000–60,000 → “Any loan at 5% interest”

This segmentation enabled data-driven marketing campaigns tailored to maximize ROI.

<img width="376" height="417" alt="image" src="https://github.com/user-attachments/assets/5ed33e2f-530a-489b-8dc4-811b92832831" />


# Recommendations

1) Fully automate data ingestion & cleaning to eliminate manual steps and reduce costs further.

2) Reallocate financial products towards high-LTV customers while managing risks in low-score, high-utilization segments.

3) Introduce targeted loan/credit products for 25–35 age group, identified as high potential.

4) Refine risk models around inquiries >7.5 to balance opportunity with default risk.

5) Visualize loan distribution trends regularly to track demand and roll out competitive offers.

# Assumptions and Caveats:

* During data cleaning, missing or irregular values in certain columns were imputed using the median instead of the mean. This decision was made because the data distributions were skewed and contained outliers, making the mean less representative of the central tendency.

* Using the median helped preserve robustness of the analysis and avoided distortion of campaign performance metrics.

* COVID-era anomalies flagged but not used for baseline trends.
