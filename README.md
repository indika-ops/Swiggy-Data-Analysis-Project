# Swiggy Data Analysis & Business Intelligence Dashboard

## 🎯 Project Overview
This project executes an end-to-end data analysis workflow using Swiggy's transactional food delivery records. The goal is to uncover business-critical trends, operational efficiencies, regional demand variations, and customer preferences.

## 📂 Data Architecture & Decoupling
To adhere to modern industry data standards, the initial monolithic workbook was refactored and decoupled into a **3-tier modular system** located inside the `analysis/` directory:
1. **Data Layer:** Contains clean, structured source transactional records.
2. **Analysis Layer:** Houses dynamic pivot transformations, complex formulas, and core business aggregations.
3. **Dashboard Layer:** An interactive reporting interface consisting of KPI cards and visual insights for high-level stakeholders.

## 📊 Core Business KPIs Identified
- **Total Revenue (Sales):** ₹53,012,505.77
- **Total Orders Volume:** 197,430 orders
- **Average Order Value (AOV):** ₹268.51
- **Average Customer Rating:** 4.34 / 5

  
  <img width="905" height="535" alt="Screenshot 2026-04-14 225613" src="https://github.com/user-attachments/assets/c9439e69-4fc8-4fae-8948-e0a19cb27be1" />


## 🛠️ Tools & Technologies
- Advanced Excel (Data Architecting, Formulas & Pivot Modeling)
- Git & GitHub (Version Control & Project Deployment)
