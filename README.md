# 🏨 AtliQ Hospitality Enterprise Performance & Revenue Analytics

[![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=power-bi&logoColor=black)](https://powerbi.microsoft.com/)
[![DAX](https://img.shields.io/badge/DAX-Data_Analysis_Expressions-blue?style=for-the-badge)](https://learn.microsoft.com/en-us/dax/)
[![Data Analytics](https://img.shields.io/badge/Domain-Hospitality_Revenue_Management-orange?style=for-the-badge)]()

## 📌 Executive Summary

AtliQ Hospitality, a premier hotel chain operating across major tier-1 urban centers in India, faces declining market share and revenue leakage due to strategic competitive pressure and dynamic market shifts. 

This enterprise Business Intelligence solution addresses critical operational bottlenecks by providing real-time visibility into revenue metrics, capacity utilization, channel effectiveness, and customer satisfaction metrics. Designed for C-suite decision-makers and revenue management teams, this dashboard translates raw transactional data into actionable strategic intelligence.

---

## 📸 Interactive Dashboard Architecture

### 1. Central Navigation & Executive Summary
Provides high-level strategic summaries across key operational dimensions including properties, geographic performance, category distributions, and distribution channel contribution.

![Home Page Page](./Home.png)

### 2. Granular Analysis & Operational Performance
Enables property-level performance auditing, yield management trends (RevPAR vs. ADR vs. Occupancy %), and distribution platform efficiency metrics.

![Detailed Analysis Report](./Report.png)

### 3. Strategic Key Performance Indicators (KPIs)
Offers deep-dive visibility into high-level business performance, revenue streams by room class, yield metrics, and city-level cancellation distribution.

![Key Metrics Dashboard](./keymetrics.png)



---

## 📈 Strategic Business Insights & Findings

### 💰 Revenue & Portfolio Performance
* **Gross Portfolio Revenue:** Generated **$1.7 Billion** in revenue against **133K successful bookings** from a total inventory capacity of **230K room nights**.
* **Regional Market Dominance:** **Mumbai** leads total revenue generation at **₹669M**, followed by **Bangalore** (**₹420M**) and **Delhi**.
* **Property Leadership:** 
  * **AtliQ Exotica** emerged as the primary revenue generator (**₹320M**) with a **57.26%** occupancy rate.
  * **AtliQ Palace** demonstrated strong yield performance (**₹304M**) with a **60.00%** occupancy rate.
  * **AtliQ Seasons** represents the lowest-performing revenue asset (**₹66M**) with a **44.62%** occupancy rate, signaling a need for operational restructuring or re-flagging.

### 📊 Yield & Operations
* **Category Dynamics:** Luxury class properties outpaced Business class properties in Realization Percentage (**80.41%** vs. **79.83%**), while maintaining higher customer satisfaction scores (**3.62** vs. **3.61**).
* **Geographic Rating Variance:** **Delhi** achieved the portfolio’s highest average guest satisfaction rating (**3.78**), whereas **Bangalore** recorded both lower average ratings and the lowest occupancy rate (**55.77%**).
* **Channel Distribution:** Direct online bookings account for **9.94%** of inventory sales, while Third-Party OTAs (Online Travel Agencies) drive **40.91%** of overall bookings, highlighting an opportunity to shift bookings to direct channels to reduce commission costs.

---

## 🧮 Data Dictionary & KPI Framework

| KPI / Metric | Calculation / DAX Logic | Business Impact / Use Case |
| :--- | :--- | :--- |
| **RevPAR** *(Revenue Per Available Room)* | `Total Revenue / Total Capacity` | Measures the core revenue generation efficiency per available room unit. |
| **ADR** *(Average Daily Rate)* | `Total Room Revenue / Sold Rooms` | Identifies average pricing strength and room rate realization. |
| **Occupancy %** | `Total Booked Rooms / Total Capacity` | Tracks inventory utilization across property classes and regions. |
| **Realisation %** | `Checked-out Bookings / Total Bookings` | Evaluates net operational conversion by accounting for cancellations and no-shows. |
| **DSRN** *(Daily Sellable Room Nights)* | `Capacity / Total Days` | Establishes the daily supply baseline for room inventory. |
| **DBRN** *(Daily Booked Room Nights)* | `Booked Rooms / Total Days` | Monitors daily booking velocity across channels and properties. |
| **DURN** *(Daily Utilized Room Nights)* | `Checked-in Rooms / Total Days` | Quantifies actual daily room utilization by guests. |

---

## 🛠️ Technical Architecture & Data Pipeline

1. **Data Ingestion & Transformation:** Raw operational datasets ingested into **Power Query**, cleansed, normalized, and mapped for star-schema relational integrity.
2. **Data Modeling:** Implemented a robust dimensional model separating Fact Tables (Bookings, Aggregated Bookings) from Dimension Tables (Date, Rooms, Hotels).
3. **DAX Logic Engineering:** Custom measures implemented for time-intelligence, dynamic yield metrics, conditional color formatting, and dynamic switching parameters.
4. **UI/UX Optimization:** High-contrast layout designed with distinct visual hierarchy, intuitive drill-through pathways, and cross-filtering mechanisms.

---
