# Cyclistic Bike-Share Analysis (Google Data Analytics Capstone)

This project is the capstone case study for the **Google Data Analytics Professional Certificate**. It analyzes 12 months of historical bike-share data (December 2025 – November 2026) to understand how **annual members** and **casual riders** use Cyclistic bikes differently, and provides data-driven recommendations to convert casual riders into annual members.

## Dataset
- **Source:** Divvy Trip Data (Dec 2025 – Nov 2026)
- **Tools Used:** Python (Pandas, Matplotlib, Seaborn), Jupyter Notebook
- **Raw Records:** 6,386,317 rows across 12 monthly CSV files
- **Cleaned Records:** 6,381,006 rows *(removed 5,299 invalid trips with duration ≤ 0 or ≥ 24 hours; note: the January 2026 archive contained a CSV labeled `202501`, verified via timestamps as January 2026 data)*

## Key Findings
- **Ride Volume:** Annual members account for **64.52%** (4,116,998 rides), while casual riders make up **35.48%** (2,264,008 rides).
- **Ride Duration:** Casual riders take significantly longer trips, averaging **17.31 minutes** (median: 10.65 min), compared to **11.81 minutes** (median: 8.47 min) for annual members.
- **Weekly Trends:** Annual members ride primarily on weekdays (peaking on **Tuesday: 677,444**), indicating commuting behavior. Casual riders peak on weekends (**Saturday: 481,571**; **Sunday: 370,478**) with average ride durations reaching **~20 minutes**.
- **Seasonal Trends:** Usage drops to its lowest in winter (Dec 2025 – Feb 2026) and surges sharply from spring through summer, peaking in **July–August 2026**.

## Visualizations

### Weekly Ride Count & Average Duration
![Weekly Analysis](cyclistic_weekly_analysis.png)

### Monthly Ride Trend
![Monthly Trend](cyclistic_monthly_trend.png)

## Recommendations
1. **Launch a Weekend & Summer Membership Campaign:** Introduce targeted promotions or discounted first-month trials during peak casual periods (weekends and May–September).
2. **Highlight Cost Savings for Longer Rides:** Use in-app messaging to show casual riders how much they would save with an annual membership based on their longer average ride duration.
3. **Target Leisure & Tourist Stations:** Place QR-code offers and digital ads at high-traffic weekend stations (parks, waterfront routes) during warmer months.
