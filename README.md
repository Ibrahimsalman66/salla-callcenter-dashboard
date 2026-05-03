# 📞 Salla Call Center Performance Dashboard

An interactive **Power BI** dashboard designed to monitor and analyze the operational performance of a call center, built for **Salla** — a leading Saudi e-commerce platform.

---

## 📊 Dashboard Overview

The dashboard provides real-time visibility into key call center KPIs across agents, projects, and time periods. It supports dynamic filtering by **Agent Name**, **Project**, and **Month**.

![Dashboard Preview](assets/dashboard_preview.png)

---

## 🔑 Key Metrics (KPIs)

| Metric | Value | Description |
|---|---|---|
| **Handling Calls Ratio** | 98.7% | Percentage of incoming calls successfully handled |
| **Service Level** | 91.06% | Calls answered within the target threshold |
| **Abandonment Rate** | 1.3% | Calls dropped before being answered |
| **Average of ASA** | 9.22 sec | Average Speed of Answer |
| **Forecast Accuracy** | 71.6% | Accuracy of call volume predictions |

---

## 📈 Visualizations

### 1. Average of ASA by Month
A bar chart showing the monthly trend of Average Speed of Answer:
- **February:** 5.8 sec
- **March:** 14.4 sec *(peak)*
- **April:** 7.1 sec

### 2. Average of ASA by Agent Name
A ranked bar chart displaying individual agent performance on ASA, from highest to lowest, covering agents: Dina, Youssef, Huda, Rania, Fatma, Tariq, Omar, Ahmed, Khaled, Hassan, Nour, Sara, Samir, Mona, Ali, Laila.

### 3. Efficiency by Project
A donut chart breaking down efficiency across three projects:
- **Project C:** 34.46%
- **Project A:** 33.1%
- **Project B:** 32.44%

### 4. Efficiency by Month
A donut chart comparing monthly efficiency distribution:
- **February:** 34.63%
- **April:** 34.33%
- **March:** 31.04%

---

## 🎛️ Filters / Slicers

| Filter | Options |
|---|---|
| Agent Name | All / Individual agents |
| Project | All / Project A / Project B / Project C |
| Month | All / February / March / April |

---

## 🗂️ Project Structure

```
salla-callcenter-dashboard/
│
├── assets/
│   └── dashboard_preview.png       # Dashboard screenshot
│
├── data/
│   └── Sallah call Center Data Base - Feb.xlsx        # Source data file
|       Sallah call Center Data Base - Mar.xlsx
|       Sallah call Center Data Base - Apr.xlsx
│
├── Salla_CallCenter_Performance.pbix   # Main Power BI report file
│
└── README.md
```

---

## 🛠️ Tools & Technologies

- **Power BI Desktop** — Dashboard development & data modeling
- **DAX** — Custom measures and KPI calculations
- **Power Query (M)** — Data transformation and cleaning
- **Microsoft Excel / CSV** — Source data format

---

## 🚀 Getting Started

1. Clone or download this repository
2. Open `Salla_CallCenter_Performance.pbix` in **Power BI Desktop**
3. Connect to your data source via **Transform Data → Data Source Settings**
4. Refresh the data and interact with the slicers

> **Requirements:** Power BI Desktop (latest version recommended)

---

## 📌 Insights & Observations

- **March** recorded the highest ASA (14.4 sec), suggesting a surge in call volume or staffing issues that month.
- **Abandonment Rate is low (1.3%)**, reflecting strong handling capacity.
- **Service Level (91.06%)** is above the common industry benchmark of 80/20.
- Efficiency is evenly distributed across all three projects (~33% each), indicating balanced workload allocation.
- Top-performing agents by lowest ASA can be identified directly from the agent bar chart.

---

## 👤 Author

**Ibrahim**
- Built as part of a data analytics & BI reporting project
- Focused on call center operations and workforce performance analysis

---

