
---

## 📝 Project Overview

**Objective:**  
Provide DXC Technology actionable insights on helpdesk operations and SLA performance.

**Tools Used:**  
- Python (pandas, matplotlib, seaborn) — data cleaning & analysis  
- Power BI — interactive dashboard & KPI visualization  
- SQL (optional) — querying and aggregation  

**Outcome:**  
- Clean dataset (`issues_clean.csv`) with `resolution_hours` and SLA flags  
- Detailed exploratory analysis: ticket priorities, types, status trends  
- SLA compliance analysis by priority, assignee, and project  
- Interactive dashboard with KPIs, trends, and top performers  

---

## 🔍 Key Findings (EDA & KPI Analysis)

### ✅ General Ticket Overview
- **Total tickets:** 66,691  
- **Valid tickets:** 29,309 (with `resolution_hours > 0`)  
- **Average resolution time:** 1,953 hours  
- **Median resolution time:** 266 hours  
- **SLA compliance rate:** 6.93%  

### 📊 Ticket Priorities
| Priority  | Count  | SLA Compliance (%) |
|-----------|--------|------------------|
| Blocker   | 656    | 32.38             |
| High      | 4,554  | 29.73             |
| Highest   | 2,084  | 36.32             |
| Medium    | 24,788 | 26.77             |
| Low       | 560    | 31.18             |
| Lowest    | 84     | 36.96             |
| Unknown   | 33,965 | 0.00              |

### 🏆 Top Assignees (by tickets)
| Assignee | Total Tickets | Avg Resolution (hrs) | SLA Compliance |
|----------|---------------|--------------------|----------------|
| 4pps     | 1,038         | 392.95             | 27.7%          |
| 4ihs     | 637           | 252.75             | 22.9%          |
| 4pgp     | 545           | 556.33             | 8.6%           |
| 4osr     | 507           | 532.27             | 28.2%          |
| 4lpo     | 500           | 523.97             | 34.6%          |

### 📈 Top Projects (by tickets)
| Project      | Ticket Count |
|-------------|--------------|
| C06hg2xcu   | 1,438        |
| dx8a        | 904          |
| db6         | 627          |
| t96         | 598          |
| C13ggb_0    | 564          |

### ⏱ Longest Workflow Tickets
| Issue # | Assignee | Total Workflow Time | Status |
|---------|----------|------------------|--------|
| 272     | NaN      | 350,609,086      | Closed |
| 901     | NaN      | 327,905,718      | Closed |
| 1208    | NaN      | 321,927,802      | Closed |
| 2031    | NaN      | 315,362,698      | Closed |

---

## 📊 Dashboard Overview (Power BI)

**Interactive KPIs & Visuals**
1. **KPIs (Cards)**
   - Total Tickets  
   - Valid Tickets  
   - Average & Median Resolution Time  
   - SLA Compliance (%)  

2. **Trends & Insights**
   - Monthly ticket volume trend  
   - SLA performance over time  
   - Priority-wise SLA comparison  
   - Resolution time distribution  
   - Top performers (assignees)  
   - Top projects  
   - Workflow bottlenecks  

3. **Filters & Slicers**
   - Date range  
   - Project  
   - Ticket priority  
   - Assignee  

📌 *Dashboard is interactive, drillable, and ready for executive presentation.*

---

## 💡 Key Business Insights
- SLA compliance is **low across all priorities**  
- Medium and Unknown tickets have **longest resolution times**  
- Workflow bottlenecks highlight **process inefficiencies**  
- Some projects have **high ticket volumes**, guiding resource allocation  
- Assignee workload is **uneven**, affecting SLA compliance  

**Recommendations**
- Implement automated SLA alerts and escalations  
- Review bottleneck workflows  
- Balance workload among assignees  
- Focus training on categories with poor SLA compliance  

---

## 📂 Deliverables
- `issues_clean.csv` — cleaned dataset ready for analysis  
- Jupyter notebooks (`01_data_overview.ipynb`, `02_eda.ipynb`, `03_kpi_analysis.ipynb`)  
- `DXC_Helpdesk_Dashboard.pbix` — interactive Power BI dashboard  
- Charts and screenshots for GitHub & LinkedIn  

---



