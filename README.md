[README.md](https://github.com/user-attachments/files/36857019/README.md)
<div align="center">

# 👥 Accenture India - HR Analytics

### 🎥 [Watch the Dashboard Video Recording](https://drive.google.com/file/d/14OuCiBUyXxj39_LoovNX2NDS09WC86mN/view?usp=sharing)

[![Video Recording](https://img.shields.io/badge/🎥_Video_Recording-Watch_Now-A100FF?style=for-the-badge)](https://drive.google.com/file/d/14OuCiBUyXxj39_LoovNX2NDS09WC86mN/view?usp=sharing)

![Power BI](https://img.shields.io/badge/Power_BI-Dashboard-F2C811?style=flat-square)
![DAX](https://img.shields.io/badge/DAX-Measures-460073?style=flat-square)
![Author](https://img.shields.io/badge/Author-Tirth-A100FF?style=flat-square)

</div>

---

## 📌 Problem Statement

HR data on employees, salaries, performance, training, recruitment and attrition sits in separate tables, so it is hard to see why people leave, how teams perform and how pay is distributed. This project combines it into one interactive Power BI dashboard.

![Workforce Overview](images/workforce_overview.png)

---

## 🎯 Objectives

- Track headcount, gender mix and tenure across departments, job levels and cities.
- Find attrition rate, attrition reasons and the departments affected.
- Analyse performance ratings, promotions and training completion.
- Compare salary and payroll by department and job level.
- Follow the recruitment funnel from application to retention.

### 📊 Key Numbers

| Metric | Value |
|---|---|
| 👥 Total Employees | 50,000 |
| 🚪 Employees in Attrition Records | 8,000 (16%) |
| ⏳ Average Tenure | 10.3 years |
| 💰 Average Base Salary | 26.48 LPA |
| ⭐ Average Performance Rating | 3.58 / 5 |
| 📈 Promotion Rate | 8.8% |
| 🎓 Training Completion | 91.9% |

![Attrition and Retention](images/attrition_retention.png)

---

## 🛠️ Tech Stack

| Technology | Use |
|---|---|
| **Power BI Desktop** | Dashboard design, maps, slicers and visuals |
| **DAX** | Attrition Rate, Promotion Rate, Total Payroll, Training Completion Rate and more |
| **Data Modeling** | Employee, department, job level, location and date tables linked with HR fact tables |

![Performance and Training](images/performance_training.png)

![Compensation Analytics](images/compensation.png)

> 🖼️ The charts above are drawn from the project's data. See the video recording for the actual dashboard.

---

## 🔄 Program Flow

```mermaid
flowchart TD
    A[📂 HR Data] --> B[🧹 Data Preparation]
    B --> C[🔗 Data Modeling]
    C --> D[🧮 DAX Measures]
    D --> E[🧭 Executive Summary]
    D --> F[👥 Workforce Overview]
    D --> G[🚪 Attrition and Retention]
    D --> H[⭐ Performance and Promotion]
    D --> I[💰 Compensation Analytics]
    E --> J[💡 HR Insights]
    F --> J
    G --> J
    H --> J
    I --> J
```

### 🖥️ Dashboard Pages

| Page | Contents |
|---|---|
| **🧭 Executive Summary** | Main KPIs, recruitment funnel, payroll by department |
| **👥 Workforce Overview** | Headcount, gender split, city map, department table |
| **🚪 Attrition & Retention** | Attrition by department, level, gender, city and reason |
| **⭐ Performance & Promotion** | Ratings, promotions, training and high performers |
| **💰 Compensation Analytics** | Salary by level, department, gender and salary band |

---

## 🚀 How to Run

1. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/).
2. Download or clone this repository.
3. Open `Accenture_India___HR_Analytics.pbix`.

---

## 👤 Author

**Tirth**

> ℹ️ This is an independent project, not an official Accenture report.

<div align="center">

⭐ If you like this project, give it a star!

</div>
