[Uploading README.md…]()
# 📊 Accenture India – HR Analytics Dashboard

An interactive **Power BI** dashboard that gives a complete view of the Accenture India workforce: headcount, attrition, compensation, performance and promotions, and an executive-level summary. Data is as of **30 Apr 2025**.

👩‍💻 **Author:** Lisa Patel

🎥 **Demo Video:** [Watch the dashboard walkthrough](https://drive.google.com/file/d/1QM2dRsPQk8LXXGa--EBbfCbzLRZMOtpm/view?usp=drive_link)

> 📁 **File:** `Accenture_India_Dashboard.pbix`
> 🛠️ **Tool:** Microsoft Power BI Desktop
> 📈 **Scale:** 50,000 employees · 15 departments · 12+ Indian cities

---

## 📑 Table of Contents

1. [Project Overview](#-project-overview)
2. [Demo Video](#-demo-video)
3. [Dashboard Pages](#-dashboard-pages)
   - [Output Screenshots](#-output-screenshots)
4. [Key Insights](#-key-insights)
5. [Data Model](#-data-model)
6. [Filters and Navigation](#-filters-and-navigation)
7. [How to Use](#-how-to-use)
8. [Known Issues](#-known-issues)
9. [Future Improvements](#-future-improvements)

---

## 🎯 Project Overview

The goal of this project is to help HR leaders and executives answer questions such as:

- 👥 How big is the workforce, and how is it distributed across departments, locations and gender?
- 🚪 Where is attrition highest, and which segments are at risk?
- 💰 How are salaries and payroll spread across departments, job levels and locations?
- ⭐ How are employees performing, being promoted, and completing training?
- 🩺 How healthy is the organisation overall, from hiring through retention?

The report has **5 pages** connected by a left-hand navigation bar, with slicers and a **Clear Filters** button on each page.

---

## 🎥 Demo Video

See the dashboard in action, including navigation, slicers and drill-downs:

▶️ **[Watch the demo video on Google Drive](https://drive.google.com/file/d/1QM2dRsPQk8LXXGa--EBbfCbzLRZMOtpm/view?usp=drive_link)**

---

## 🖼️ Dashboard Pages

### 1️⃣ 👥 Workforce Overview
*Overall workforce distribution, hiring trends and key HR metrics.*

![Workforce Overview](Outputs/Workforce Overview.jpg)

- **KPIs:** Total Employees, Active Employees, Attrition Rate, Average Tenure, Gender Ratio
- **Visuals:** Employee Distribution by Department (bar), Distribution by Location (map), Workforce Composition (donut), Workforce Summary by Business Unit and Department (table), Hiring Trend (line)
- **Filters:** Year, Quarter, Department, Location, Job Level, Gender

### 2️⃣ 📉 Attrition & Retention
*Deep dive into attrition trends and retention drivers.*

![Attrition & Retention](Outputs/Attrition & Retention.jpg)

- **KPIs:** Total Attritions, Attrition Rate, Retention Rate, Average Exit Tenure
- **Visuals:** Attrition by Department (bar), Attrition by Age Group (column), Attrition Trend (line), High-Risk Employee Segment Analysis (treemap), Attrition by Location (map), Attrition Detail by Department (table)
- **Filters:** Year, Department, Location, Job Role, Gender

### 3️⃣ 💰 Compensation & Salary Analytics
*Compensation trends and salary insights.*

![Compensation Analytics](Outputs/Compensation Analytics.jpg)

- **KPIs:** Total Payroll, Average Salary (LPA), Highest Salary (LPA), Median Salary (LPA), Employees Covered
- **Visuals:** Salary Distribution (column), Average Salary by Department and by Job Level, Salary by Location (map), Salary by Gender (donut), Compensation Summary by Department and Job Level (matrix with total, average, median, min and max)
- **Filters:** Department, Job Level, Grade, Location

### 4️⃣ 🏆 Performance & Promotion Analytics
*Employee performance, promotions and learning effectiveness.*

![Performance & Promotion](Outputs/Performance &Promotion.jpg)

- **KPIs:** Average Performance Rating, Promotion Rate, High Performers, Training Completion %
- **Visuals:** Performance Rating Distribution, Promotion by Department, Training Completion Analysis (donut), Performance by Location (map), Promotion Trend (drill down: Year > Quarter > Month), Talent Scorecard (drill down: Department > Team)
- **Filters:** Department, Location, Grade, Job Level

### 5️⃣ 🧭 Executive HR Summary
*Strategic overview of workforce health and HR performance.*

![Executive Summary](Outputs/Executive Summary.jpg)

- **KPIs:** Total Employees, Attrition Rate, Average Salary, Promotion Rate, High Performers
- **Visuals:** Employee Lifecycle Funnel (Applied > Interviewed > Offered > Joined > Retained), Workforce Cost by Department (treemap), Attrition % vs Average Salary (scatter), Employee Distribution by Location (map), department scorecard with status indicators

---

## 📸 Output Screenshots

| Page | Preview |
|---|---|
| 👥 Workforce Overview | ![Workforce Overview](screenshots/Workforce_Overview.jpg) |
| 📉 Attrition & Retention | ![Attrition & Retention](screenshots/Attrition___Retention.jpg) |
| 💰 Compensation Analytics | ![Compensation Analytics](screenshots/Compensation_Analytics.jpg) |
| 🏆 Performance & Promotion | ![Performance & Promotion](screenshots/Performance__Promotion.jpg) |
| 🧭 Executive Summary | ![Executive Summary](screenshots/Executive_Summary.jpg) |

---

## 💡 Key Insights

Headline figures shown in the dashboard (compared with the previous year, PY):

| Metric | Current | vs PY |
|---|---|---|
| 👥 Total Employees | 50,000 | ▲ 11.67% (PY: 44,775) |
| ✅ Active Employees | 48,006 | ▲ 11.49% |
| 📉 Attrition Rate | 16% | ▼ 1.7 pp (PY: 17.7%) |
| 🤝 Retention Rate | 84.0% | |
| ⏳ Average Tenure | 10.26 years | ▲ 0.5 years |
| ⚖️ Gender Ratio (M : F) | 60 : 40 | |
| 💵 Total Payroll | ₹16,530 Cr | ▲ 12.35% |
| 💰 Average Salary | ₹33.1 LPA | ▲ 12.50% |
| 📊 Median Salary | ₹33.0 LPA | ▲ 13.51% |
| 🥇 Highest Salary | ₹62.7 LPA | ▲ 10.64% |
| ⭐ Average Performance Rating | 3.6 / 5 | ▲ 0.1 |
| 🚀 Promotion Rate | 24.5% | ▲ 1.0 pp |
| 🌟 High Performers | 22,659 | ▲ 13.49% |
| 🎓 Training Completion | 92.0% | ▲ 2.5 pp |

Other takeaways highlighted on the pages:

- 🏢 **SAP** (3,477) and **PMO** (3,417) are the largest departments, together about 13.79% of the workforce.
- 📍 **Bengaluru** has the largest employee base (3,020), followed by Hyderabad (1,920) and Mumbai (1,680).
- 🔥 **SAP** has the highest attrition count (575), and Bengaluru the highest attrition by location.
- 🚪 Total attritions reached **8,000**, and average exit tenure is about 10.3 years.

---

## 🗄️ Data Model

The report uses a **star schema** with dimension and fact tables:

| Type | Table | Purpose |
|---|---|---|
| 🔹 Dimension | `DimDate` | Calendar (year, quarter, month) |
| 🔹 Dimension | `DimDepartment` | Department / business unit |
| 🔹 Dimension | `DimEmployee` | Employee attributes (gender, age, etc.) |
| 🔹 Dimension | `DimJobLevel` | Job level / grade |
| 🔹 Dimension | `DimLocation` | City / location |
| 🔸 Fact | `FactWorkforce` | Headcount and tenure |
| 🔸 Fact | `FactAttrition` | Exits and exit tenure |
| 🔸 Fact | `FactCompensation` | Salary and payroll |
| 🔸 Fact | `FactPerformance` | Ratings and promotions |
| 🔸 Fact | `FactTraining` | Training completion |
| 🔸 Fact | `FactRecruitment` | Hiring funnel (applied to retained) |

Open **Model view** in Power BI Desktop to see the relationships.

---

## 🧭 Filters and Navigation

- 🎛️ **Slicers** at the top of each page filter the visuals on that page.
- 🧹 **Clear Filters** resets all slicers with one click.
- 🗂️ The **left navigation panel** switches between the five pages.
- 🔍 Tables and charts support **sorting, filtering and drill-down** where indicated.

---

## ▶️ How to Use

1. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free, Windows).
2. Open `Accenture_India_Dashboard.pbix`.
3. Use the left navigation to move between pages and the slicers to explore the data.
4. If prompted, click **Refresh** to reload the data.

---

## ⚠️ Known Issues

A few visuals appear to need fixing, based on the current screenshots:

- 📊 **Attrition by Age Group** and **Attrition Trend** show 8,000 for every bar or point, so the measure is likely ignoring the age or date context.
- ⭐ **Performance Rating Distribution** shows 50,000 for every rating, and the **Promotion Trend** shows a flat 13,407. Both look like the same context issue.
- 🔢 **Attrition Rate** is displayed as `0.16` in the KPI cards instead of `16%`. Apply percentage formatting.
- 💰 **Average Salary by Department** and **by Job Level** use axes that do not match the ₹ LPA values in the KPI cards (for example, values near 114,947 against an axis ending at 20).
- 🔻 The Executive Summary lifecycle funnel shows rounded figures (69K, 28K, 13K, 10K, 6K).
- 🏷️ Some KPI card titles carry stray suffixes (for example "Total Payroll 1", "Employees Covered 1", "Promotion Rate 5").
- 🌟 The High Performers figure on the Talent Scorecard total (27,223) differs from the KPI card (22,659).

---

## 🚀 Future Improvements

- 🛠️ Fix the measures listed above and add data validation checks.
- 💬 Add tooltips and bookmarks for guided storytelling.
- 🔮 Add a forecasting view for attrition and hiring.
- 🔐 Add row-level security for department or region heads.
- ☁️ Publish to the Power BI Service with scheduled refresh.

---

## 📂 Repository Contents

```
├── Accenture_India_Dashboard.pbix
├── screenshots/
│   ├── Workforce_Overview.jpg
│   ├── Attrition___Retention.jpg
│   ├── Compensation_Analytics.jpg
│   ├── Performance__Promotion.jpg
│   └── Executive_Summary.jpg
└── README.md
```

---

## 👩‍💻 Author

**Lisa Patel**

*Dashboard created for portfolio and learning purposes. Data shown is for illustration and may be synthetic.* ✨
