# Zomato Global Dining Insights: Power BI End-to-End Project

## 📌 Project Overview
This project analyzes the global footprint of Zomato partner restaurants, extracting actionable business intelligence regarding pricing, customer satisfaction, and service availability. The dashboard provides a comprehensive view of nearly 10,000 restaurants across the globe, identifying key market trends and customer engagement metrics.

## 🛠️ Technology Stack & Tools
* **Business Intelligence:** Power BI (Desktop & Service)
* **Data Engineering:** Power Query (ETL)
* **Calculations:** DAX (Data Analysis Expressions)
* **Relational Database Concept:** Star Schema Architecture

## ⚙️ Data Pipeline & Architecture
* **Data Cleaning & Transformation:** Handled missing numeric values by converting placeholder '0's to nulls to prevent average skewing, while retaining legitimate '0's in voting columns. Standardized boolean fields (Table Booking, Online Delivery) for clean categorical analysis.
* **Currency Standardization:** Engineered a custom mapping table to convert diverse global currencies (e.g., Turkish Lira, Botswana Pula) into a unified USD baseline using relational joins, handling text encoding anomalies during the merge.
* **Data Modeling:** Optimized the flat CSV file into a high-performance Star Schema, separating quantitative metrics into a central Fact Table (`Fact_Zomato`) and descriptive attributes into Dimension Tables (`Dim_Restaurant`, `Dim_Geography`).

## 📊 Key Business Insights
* **Market Penetration:** The dataset encompasses a massive network of ~10K global restaurants, accumulating over 1 Million total customer votes.
* **Service Accessibility:** Only 25.69% of analyzed restaurants offer online delivery, indicating a massive potential area for market expansion and digital infrastructure growth.
* **Geographic Dominance:** The Indian market, specifically New Delhi (0.63M votes) and Gurgaon (0.13M votes), drives the overwhelming majority of customer engagement on the platform.

## 📸 Dashboard Preview
<img width="1160" height="647" alt="Screenshot 2026-06-11 222827" src="https://github.com/user-attachments/assets/98757994-e85e-4079-b824-d1f65b2e1b0b" />



<img width="1162" height="739" alt="Screenshot 2026-06-11 222850" src="https://github.com/user-attachments/assets/932aeed6-e61f-45ba-8c3e-f42e0354d8a7" />
