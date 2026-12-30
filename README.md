# Export Performance & EPCG Compliance Analytics (Power BI)

## 📌 Project Overview
An interactive **Power BI** analytics project designed to monitor **Export Performance** and **EPCG (Export Promotion Capital Goods) Compliance**. Using structured Excel datasets, Power Query transformations, and DAX measures, these dashboards track export revenue, shipment performance, duty-saved utilization, and Export Obligation (EO) fulfillment status.

> 🔗 **Related SQL Repository:** Explore the SQL database modeling, KPI queries, and SQL-connected dashboard in [Export-Performance-Compliance-SQL](https://github.com/Pooja-Parthasarathy/Export-Performance-Compliance-SQL).

---

## 📂 Repository Structure
```text
├── Excel/            # 3 source Excel (.xlsx) datasets
├── PowerBI/          # 5 Power BI (.pbix) dashboard files
├── Screenshots/      # Visual previews of the dashboards
└── README.md
```

---

## 📊 Dashboards Included (`PowerBI/`)

| # | Dashboard File | Focus Area & Key Insights |
| :--- | :--- | :--- |
| 1 | `[Dashboard_1.pbix]` | Executive Export Performance Overview – Total Export Value (INR), Shipment Volume & Trends |
| 2 | `[Dashboard_2.pbix]` | EPCG License & Duty-Saved Analysis – Duty Saved vs. EO Required, Completed & Pending |
| 3 | `[Dashboard_3.pbix]` | Compliance & Deadline Risk Monitoring – Pending EO Status, License Status (Active/Expired/Closed) & Deadlines |
| 4 | `[Dashboard_4.pbix]` | Market & Industry Insights – Top Destination Countries (USA, Germany, UAE, UK, etc.), Indian States & Product Categories |
| 5 | `[Dashboard_5.pbix]` | Company-Level Performance & Drill-Down – Top Exporters, Industry Breakdown & Shipping Bill Tracking |

---
## 📁 Source Datasets (`Excel/`)

| File / Sheet | Records | Key Columns & Description |
| :--- | :--- | :--- |
| **`Company_Master.xlsx`** | 500 rows | Company profiles (`Company_ID`, `Company_Name`, `Industry`, `State`, `Registration_Date`, `EPCG_License_No`, `License_Status` – Active/Expired/Closed) |
| **`EO_Obligations.xlsx`** | 1,000 rows | EPCG license obligations (`EO_ID`, `Company_ID`, `EPCG_License_No`, `Import_Date`, `Duty_Saved`, `EO_Required`, `EO_Completed`, `EO_Pending`, `EO_Deadline`, `EO_Status` – Completed/Pending) |
| **`Export_Transactions.xlsx`** | 1,500 rows | Export shipments (`Transaction_ID`, `EO_ID`, `Company_ID`, `Export_Date`, `Shipping_Bill_No`, `Destination_Country`, `Product_Category`, `Export_Value_INR`, `Shipment_Status`) |

*(Data model relationships connect via `Company_ID` and `EO_ID`.)*

---

## 🛠️ Tools & Techniques Used
* **BI & Visualization:** Microsoft Power BI Desktop
* **Data Cleaning & Transformation:** Power Query (merging tables, data type handling, custom columns)
* **Data Modeling:** Star schema relationships & Date table modeling
* **DAX Measures:** `CALCULATE`, `DIVIDE`, Time Intelligence, EO Fulfillment %, Duty Saved, and KPI status flags
* **Data Source:** Microsoft Excel (`.xlsx`)

---

## 🖼️ Dashboard Previews (`Screenshots/`)
<img width="1357" height="734" alt="Executive Overview png" src="https://github.com/user-attachments/assets/ef0fe3c7-448c-4c6e-aa5c-e8f5ec2c6862" />
<img width="1360" height="734" alt="Export Performance Analysis png" src="https://github.com/user-attachments/assets/c4eb1393-409d-44b9-89c6-f787c253d13e" />
<img width="1360" height="732" alt="EO   Compliance Monitoring png" src="https://github.com/user-attachments/assets/6dea7f7e-7024-4345-b03f-589ceaa46333" />
<img width="1360" height="733" alt="Detailed Analysis   Drill-through png" src="https://github.com/user-attachments/assets/03c0b3bd-2c3b-4798-95b3-6e7c79315eaf" />
<img width="1360" height="731" alt="Interactive Reporting png" src="https://github.com/user-attachments/assets/32612208-3086-4daf-9065-3f48acbd562f" />

---

## 🚀 How to Use Locally
1. Download or clone this repository.
2. Open any `.pbix` file inside the **`PowerBI/`** folder using **Power BI Desktop**.
3. If prompted to refresh data, go to **Transform data → Data source settings** and point the Excel paths to your local **`Excel/`** folder.
