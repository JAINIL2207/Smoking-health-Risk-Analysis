# 🚭 Smoking Health Risk Analysis Dashboard | Power BI

## 1️⃣ Short Description / Purpose

Smoking Health Risk Analysis Dashboard is an interactive **Power BI report** designed to analyze the relationship between smoking habits, patient demographics, and organ-related health conditions.

The dashboard provides an interactive view of patient count, average age, average BMI, smoking status, gender-wise smoking patterns, smoking duration, daily cigarette intake, cholesterol levels, blood-pressure risk, and organ conditions.

Users can interact with the dashboard by selecting different **organ conditions** and organ images to explore health-related patterns dynamically.

## 2️⃣ Project Purpose

The main purpose of this dashboard is to:

* ✅ Analyze smoking patterns among patients
* ✅ Monitor total patients and demographic indicators
* ✅ Compare smoking status across genders
* ✅ Analyze years of smoking and daily cigarette intake
* ✅ Analyze cholesterol and blood-pressure risk
* ✅ Compare health indicators across different age groups
* ✅ Analyze organ-specific health conditions
* ✅ Compare Healthy and Damaged organ conditions
* ✅ Provide dynamic visual insights through interactive filters
* ✅ Support data-driven healthcare risk analysis

## 3️⃣ Tech Stack

| Technology         | Usage                                                                          |
| ------------------ | ------------------------------------------------------------------------------ |
| Microsoft Power BI | Dashboard development and interactive reporting                                |
| Power Query        | Data cleaning and transformation                                               |
| DAX                | KPI calculations, measures and business logic                                  |
| Data Modeling      | Connecting healthcare, condition, organ and image datasets                     |
| Healthcare Dataset | Patient and health-related data source                                         |
| Power BI Visuals   | KPI cards, donut charts, ribbon charts, line charts, column charts and slicers |

**Key Skills Demonstrated**

* ✅ Data Cleaning
* ✅ Data Transformation
* ✅ Data Modeling
* ✅ DAX Measures
* ✅ KPI Development
* ✅ Healthcare Data Analysis
* ✅ Smoking Risk Analysis
* ✅ Data Visualization
* ✅ Interactive Dashboard Design
* ✅ Business Insight Generation

## 4️⃣ Dashboard Features

The project contains one interactive Power BI dashboard page focused on smoking and health-risk analysis.

### 📌 Page 1 — Smoking Health Risk Analysis

The main dashboard provides an interactive overview of patient health indicators, smoking behavior, organ conditions and risk factors.

### 👥 Patient & Health KPIs

The dashboard displays:

* ✅ Total Patients
* ✅ Average Age
* ✅ Average BMI
* ✅ Patient count based on selected organ condition

For example, under the **Healthy** condition, the dashboard displays:

* ✅ Total Patients: 897
* ✅ Average Age: 53.9
* ✅ Average BMI: 29.4

The values dynamically change when users interact with the organ-condition filter.

### 🚬 Smoking Status Analysis

A donut chart provides a distribution of patients according to smoking status:

* ✅ Never
* ✅ Current
* ✅ Former

Under the selected Healthy condition, the dashboard displays:

* ✅ Never: 421 patients — 46.93%
* ✅ Current: 256 patients — 28.54%
* ✅ Former: 220 patients — 24.53%

This helps identify the distribution of smoking behavior among the selected patient group.

### 👨‍⚕️ Smoking Status by Gender

A ribbon chart compares smoking status across:

* ✅ Female
* ✅ Male

The visual helps analyze whether smoking patterns differ between genders.

### 🚬 Smoking Duration & Daily Intake

The dashboard analyzes:

* ✅ Years of Smoking
* ✅ Cigarettes Per Day
* ✅ Age Group

This visualization helps identify patterns between age groups, smoking duration and daily cigarette consumption.

### 🩸 Cholesterol & Hypertension Risk

A column chart analyzes health-risk indicators across different age groups.

The visualization includes:

* ✅ Cholesterol Level
* ✅ Blood Pressure Risk
* ✅ Age Group
* ✅ Normal / Low / High risk categories

This allows users to compare health-risk patterns across different age groups.

### 🫁 Organ-Based Analysis

The dashboard provides interactive organ selection using visual organ icons.

Users can explore:

* 🫁 Lungs
* 🫀 Heart
* 🧠 Kidney
* 🫀 Liver
* 🧍 Full-body health visualization

The central image dynamically changes according to the selected organ.

### 🔄 Healthy vs Damaged Analysis

The dashboard provides an **Organ Condition** filter with:

* ✅ Healthy
* ✅ Damaged

When the condition changes, the dashboard dynamically updates the patient count, smoking analysis, risk analysis and organ visualization.

For example, under a selected Damaged condition, the dashboard can display different patient-level metrics such as:

* ✅ Total Patients: 155
* ✅ Average Age: 57.5
* ✅ Average BMI: 29.2

This demonstrates the dynamic filtering capability of the report.

## 5️⃣ Business / Healthcare Insights

### 👥 Patient Demographics

* ✅ The dashboard provides total patient counts based on selected health conditions.
* ✅ Average age helps understand the demographic distribution of the selected patient population.
* ✅ Average BMI provides an additional health-related demographic indicator.

### 🚬 Smoking Behavior

* ✅ Smoking status is divided into Never, Current and Former smokers.
* ✅ The dashboard allows comparison of smoking patterns across different patient groups.
* ✅ Years of smoking and cigarettes consumed per day provide deeper insight into smoking exposure.

### 👨‍⚕️ Gender-wise Smoking Analysis

* ✅ Smoking behavior can be compared between male and female patients.
* ✅ The gender-wise visual makes it easier to identify differences in smoking-status distribution.

### 🩸 Health Risk Analysis

* ✅ Cholesterol levels are analyzed across age groups.
* ✅ Blood-pressure risk is categorized into Normal, Low and High.
* ✅ Age-group comparison helps identify variations in health-risk indicators.

### 🫁 Organ Health Analysis

* ✅ Different organs can be selected interactively.
* ✅ Organ-specific visualizations make the dashboard easier to explore.
* ✅ Healthy and Damaged conditions can be compared through dynamic filtering.
* ✅ The central organ image changes according to the selected organ/condition.

### 📊 Interactive Analysis

* ✅ Selecting an organ changes the dashboard's visual context.
* ✅ Selecting Healthy or Damaged conditions dynamically updates the report.
* ✅ Multiple visuals respond to the user's selections.
* ✅ This provides a more engaging and exploratory way to analyze healthcare data.

## 6️⃣ Dashboard Architecture

```text
                    HEALTHCARE DATA
                          │
                          ▼
                 POWER QUERY / ETL
                          │
                          ▼
                    DATA MODELING
                          │
          ┌───────────────┼────────────────┐
          ▼               ▼                ▼
   Health Dataset    Condition Data    Organ Data
          │               │                │
          └───────────────┼────────────────┘
                          ▼
                     DAX MEASURES
                          │
                          ▼
              POWER BI INTERACTIVE REPORT
                          │
          ┌───────────────┼────────────────┐
          ▼               ▼                ▼
      KPI CARDS      HEALTH ANALYSIS   ORGAN ANALYSIS
          │               │                │
          └───────────────┼────────────────┘
                          ▼
               HEALTH RISK INSIGHTS
```

## 7️⃣ Data Model

The Power BI report contains the following major tables:

| Table                          | Purpose                             |
| ------------------------------ | ----------------------------------- |
| `health_dataset`               | Main patient and healthcare dataset |
| `condition`                    | Organ condition information         |
| `Organs (1)`                   | Organ information and icon URLs     |
| `Image Dataset`                | Dynamic organ/health images         |
| `Measures and Columns Formula` | Measures and calculated logic       |

The data model enables filtering between healthcare records, organ conditions and dynamic dashboard visuals.

## 8️⃣ Business / Healthcare Use Cases

This dashboard can be used for:

**Healthcare Analysts**

* ✅ Analyze patient health indicators
* ✅ Explore smoking-related patterns
* ✅ Compare risk factors across age groups
* ✅ Analyze organ-specific conditions

**Healthcare Researchers**

* ✅ Study smoking behavior
* ✅ Analyze smoking duration and daily intake
* ✅ Compare health indicators between patient groups
* ✅ Explore relationships between smoking and health-risk factors

**Data Analysts**

* ✅ Practice healthcare data analysis
* ✅ Build interactive Power BI dashboards
* ✅ Apply DAX-based calculations
* ✅ Develop data-driven visual storytelling

**Management / Decision Makers**

* ✅ Quickly monitor patient-level health indicators
* ✅ Identify important risk patterns
* ✅ Compare Healthy and Damaged conditions
* ✅ Explore organ-specific information interactively

## 9️⃣ Future Enhancements

Possible future improvements include:

* ✅ Smoking risk score calculation
* ✅ Patient risk segmentation
* ✅ Age-group risk scoring
* ✅ Correlation analysis between smoking and health indicators
* ✅ Time-based health-risk analysis
* ✅ Patient-level drill-through pages
* ✅ Advanced tooltip pages
* ✅ Dynamic risk alerts
* ✅ Predictive health-risk modeling
* ✅ Machine Learning integration
* ✅ Power BI Service deployment
* ✅ Automated data refresh
* ✅ Advanced healthcare KPI cards

## 🔟 Project Outcome

The Smoking Health Risk Analysis Dashboard transforms healthcare data into an interactive **Power BI Business Intelligence solution** for exploring smoking behavior, patient demographics, health-risk indicators and organ conditions.

The dashboard enables users to answer questions such as:

* ✅ How many patients belong to a selected health condition?
* ✅ What is the average age and BMI of the selected patients?
* ✅ What percentage of patients are Never, Current or Former smokers?
* ✅ How does smoking status vary by gender?
* ✅ How do years of smoking vary across age groups?
* ✅ How many cigarettes are consumed per day across different age groups?
* ✅ How do cholesterol and blood-pressure risks vary by age?
* ✅ Which organ is being analyzed?
* ✅ How do Healthy and Damaged conditions differ?
* ✅ How does the dashboard change when different organs are selected?

The result is an interactive and visually engaging **Healthcare Analytics Dashboard** that demonstrates how Power BI can be used to transform healthcare data into meaningful insights.

## 1️⃣1️⃣ Skills Demonstrated

Power BI | Power Query | DAX | Data Modeling | KPI Design | Healthcare Analytics | Smoking Analysis | Risk Analysis | Data Visualization | Interactive Dashboard Design | Business Intelligence | Data Analysis

## 👨‍💻 Author

**Jainil Mahant** — Data Analyst | Power BI | SQL | Excel | Python

* Portfolio: [Jainil Mahant](https://jainil-mahant.vercel.app/)
* GitHub: [JAINIL2207](https://github.com/JAINIL2207)

---

⭐ **If you found this project interesting, feel free to explore the dashboard and share your feedback!**
