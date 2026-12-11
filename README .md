# OTT Viewer Engagement & Churn Analysis

**Streamlining Subscriber Retention, Content Strategy & Streaming Quality Using Tableau**

- **Live Interactive Dashboard Demo:** https://adityapoonia0102-dev.github.io/OTT-Viewer-Engagement-Churn-Analysis/
- **GitHub Repository:** https://github.com/adityapoonia0102-dev/OTT-Viewer-Engagement-Churn-Analysis
- **Demo Video Walkthrough:** `[Paste your Google Drive / YouTube Unlisted video link here]`

---

## 1. Problem Understanding & Business Context

### Business Problem Statement
India's Over-The-Top (OTT) streaming sector spans major platforms including **Netflix, Amazon Prime, JioHotstar, SonyLiv, and ZEE5**. Intense competition, price sensitivity across subscription tiers, billing friction, and uneven network Quality of Experience (QoE) have pushed portfolio churn to **12.80%** (128 churned subscribers out of 1,000 analyzed users generating **₹ 97,48,787.36** in cumulative revenue). Because acquiring a new streaming subscriber costs 4x to 5x more than retaining an existing one, unifying retention, content, and network telemetry is critical to preventing subscriber attrition.

### Stakeholder Business Requirements
| Stakeholder Persona | Role | Core Analytical Focus |
| :--- | :--- | :--- |
| **Priya Sharma** | Subscription Retention Manager | Benchmark churn across 5 OTT platforms and 10 Indian cities; quantify the impact of subscription tiers, payment delays, failed payments, and satisfaction scores on retention. |
| **Rajesh Kumar** | Content Strategy Director | Identify top-retaining genres and regional languages; evaluate monthly watch time and content completion rates across age groups. |
| **Dr. Neha Patel** | Data Analytics & Infra Lead | Analyze how registered devices (`Mobile`, `Smart TV`, `Laptop`, `Tablet`, `Desktop`) and network types (`WiFi`, `4G`, `5G`, `3G`) impact buffering, playback errors, and churn. |

### Literature Survey & Social / Business Impact
- **Literature Benchmark:** Media subscription studies establish that involuntary billing failures, engagement decay (declining watch minutes and low completion rates), and streaming buffering are the primary leading indicators of OTT churn.
- **Business Impact:** Reducing churn from **12.80%** to below **9.0%** protects **~₹ 3.7 Lakhs** in recurring revenue per 1,000 subscribers and improves Family/Basic tier lifetime value.
- **Social Impact:** Insights guide adaptive bitrate streaming optimization for 3G/4G users and expand regional catalog curation across 9 Indian languages.

---

## 2. System Requirements & Technical Architecture

- **Tools Used:** Tableau Desktop / Tableau Public, Microsoft Excel, Python (`pandas`, `matplotlib`, `python-pptx`, `openpyxl`), Git & GitHub, and Windows Screen Recorder.
- **Pipeline Architecture:**
  1. **Raw Data Ingestion:** `Churn_Dataset.csv` (1,000 customer records × 44 dimensions covering 2023–2024).
  2. **Data Cleaning & Feature Engineering:** Trimmed header whitespace, stripped embedded currency/unit suffixes (`₹`, `min`, `days`, `nos`, `%`), standardized `DD-MM-YYYY` dates to ISO `YYYY-MM-DD`, and engineered 5 composite metrics (`Churn_Status`, `Total_Technical_Issues`, `Payment_Friction_Score`, `Engagement_Tier`, `Net_Sentiment_Ratio`).
  3. **Visual Analytics & Story:** Built 7 Tableau Calculated Fields, 9 unique visualization types, 2 responsive dashboards with global filters, and a 5-scene Tableau Story.

---

## 3. Exploratory Data Analysis & Key Findings

| Platform | Subscribers | Churned | Churn Rate % | Avg Monthly (INR) | Total Revenue (INR) | Avg Watch (Min) | Avg Satisfaction |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Netflix** | 267 | 37 | 13.86% | ₹ 348.81 | ₹ 25,94,816.07 | 898.1 | 2.96 / 5.0 |
| **Amazon Prime** | 252 | 24 | 9.52% | ₹ 330.70 | ₹ 24,57,852.88 | 856.8 | 3.07 / 5.0 |
| **JioHotstar** | 237 | 38 | 16.03% | ₹ 343.94 | ₹ 24,26,807.52 | 900.9 | 2.90 / 5.0 |
| **SonyLiv** | 131 | 15 | 11.45% | ₹ 339.15 | ₹ 12,45,361.94 | 865.7 | 3.12 / 5.0 |
| **ZEE5** | 113 | 14 | 12.39% | ₹ 336.57 | ₹ 10,23,948.95 | 951.7 | 3.05 / 5.0 |
| **Total / Avg** | **1,000** | **128** | **12.80%** | **₹ 340.44** | **₹ 97,48,787.36** | **890.2** | **3.00 / 5.0** |

### Key Insights
1. **Platform & Tier Risk:** **JioHotstar** has the highest churn (**16.03%**), whereas **Amazon Prime** retains best (**9.52%**). **Family plans** suffer the highest tier churn (**21.65%**) despite generating the highest ARPU (**₹ 647.98/mo**).
2. **Satisfaction Score Cliff:** Subscribers scoring satisfaction at **1 or 2** churn at **26.32%** and **28.35%**—over 4x higher than those scoring **3 (7.38%)** or **4 (6.22%)**.
3. **Billing Friction Escalation:** A single failed payment triples churn from **8.50%** (0 failures) to **26.67%** (1 failure).
4. **Regional, Content & Technical QoE:** **Mumbai (17.58%)** and **Kolkata (16.30%)** lead metro churn. **Thriller (6.06% churn)** and **Comedy (6.54%)** retain best, whereas **Sports (18.18%)** churns post-tournament. **Desktop** users churn at **20.00%**, and **3G** users incur **5.18** average technical issues.

---

## 4. Repository Structure

```text
OTT-Viewer-Engagement-Churn-Analysis/
├── index.html                                         # Live interactive dashboard & 5-scene story (GitHub Pages)
├── README.md                                          # Complete project documentation
├── OTT_Churn_Dataset_Cleaned.csv                      # Cleaned 1,000-row × 49-column dataset
├── OTT_Churn_Dataset_Cleaned.xlsx                     # Formatted Excel dataset with KPIs & Data Dictionary
├── OTT_Churn_Analysis_Workbook.xlsx                   # Multi-sheet stakeholder analysis & Tableau build guide
├── OTT_Viewer_Engagement_Churn_Documentation.docx     # Full Word project report & 3-minute video script
├── OTT_Project_Demo_Presentation.pptx                 # 10-slide executive presentation with speaker notes
├── OTT_Churn_Analysis.twbx                            # Tableau Packaged Workbook
└── charts/                                            # High-resolution EDA & dashboard charts
```

---

## 5. Strategic Recommendations

1. **Automated Payment Retry & Grace Windows:** Trigger instant UPI/card retry reminders and 7-day grace periods upon the first failed payment to cut churn from **26.67%** toward the **8.50%** baseline.
2. **Proactive Outreach for Satisfaction ≤ 2:** Route low-satisfaction subscribers immediately to priority support or targeted renewal offers.
3. **Family Plan Perks & Post-Sports Bundles:** Add multi-profile benefits for Family users (**21.65% churn**) and cross-recommend Thriller/Comedy series to Sports viewers after live tournaments conclude.
4. **Adaptive Bitrate & Desktop Player Optimization:** Improve low-bandwidth streaming on 3G networks and resolve Desktop web playback errors (**20.00% churn**).
