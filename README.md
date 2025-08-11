# 📢 Instagram & Facebook Ad Campaign Dashboard – Power BI

## 📌 Overview
This project is a **Power BI dashboard** built to analyze Instagram and Facebook advertising campaigns.  
It helps marketers track ad performance, measure engagement, calculate ROI, and optimize campaign strategies.

---

## 📂 Data Source
- **Source Type:** CSV / Excel / Meta Ads Manager Export
- **Dataset Name:** `social_media_ads_data`
- **Date Range:** * Jan 2024 – Jul 2024

**Key Columns:**
| Column Name       | Description                                             | Example Value       |
|-------------------|---------------------------------------------------------|---------------------|
| Campaign Name     | Name of the ad campaign                                 | Summer_Sale_2024    |
| Platform          | Platform of the campaign (Instagram/Facebook)          | Instagram           |
| Ad Set Name       | Name of the ad set within the campaign                  | IG_Story_Video      |
| Ad Name           | Specific ad creative name                               | Story_Video_1       |
| Start Date        | Campaign start date                                     | 2024-06-01          |
| End Date          | Campaign end date                                       | 2024-06-15          |
| Impressions       | Number of times the ad was shown                        | 250,000             |
| Reach             | Number of unique users who saw the ad                   | 150,000             |
| Clicks            | Number of times the ad was clicked                      | 5,200               |
| CTR (%)           | Click-through rate                                      | 2.08                |
| Conversions       | Number of purchases/signups attributed to the ad        | 820                 |
| CPC (₹)           | Cost per click                                          | 5.20                |
| CPM (₹)           | Cost per thousand impressions                           | 104.50              |
| Spend (₹)         | Total ad spend                                          | 27,040              |
| Revenue (₹)       | Revenue generated from the ad                           | 75,000              |
| ROI (%)           | Return on investment                                    | 177.36              |

---

## 📊 Dashboard Features
- **Campaign Performance Overview:** Total spend, impressions, clicks, conversions, and ROI.
- **Platform Comparison:** Compare Instagram vs. Facebook KPIs.
- **Engagement Insights:** CTR, CPC, CPM, and top-performing creatives.
- **Conversion Analysis:** Conversion rate and revenue attribution.
- **Time Trends:** Daily/weekly spend and performance trends.
- **Audience Targeting:** Insights by age, gender, and location.

---

## 🛠 Data Transformation in Power BI
- Cleaned and standardized column names
- Converted date fields to proper date formats
- Calculated new KPIs:
  - `CTR (%) = (Clicks / Impressions) × 100`
  - `CPC = Spend / Clicks`
  - `CPM = (Spend / Impressions) × 1000`
  - `ROI (%) = ((Revenue - Spend) / Spend) × 100`
- Filtered out incomplete and test campaigns
- Created DAX measures for dynamic KPI cards

---

## 📌 How to Use
1. Open **Power BI Desktop**
2. Go to **File → Open** and select `social_media_ads_dashboard.pbix`
3. Update the dataset path in **Transform Data** if necessary
4. Click **Refresh** to load the latest ad campaign data

---

