 <div align="center">

# 🩺 DiaInsight
### Diabetes Risk & Prevention Intelligence System

**Turning Data into Diabetes Prevention Insights**

*Where should Egypt focus diabetes prevention and early detection to prevent the most cases at the lowest cost?*

[![Python](https://img.shields.io/badge/Python-Data%20Analysis-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![MySQL](https://img.shields.io/badge/MySQL-Database%20%26%20SQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)](https://www.mysql.com/)
[![Power BI](https://img.shields.io/badge/Power%20BI-Business%20Intelligence-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)](https://powerbi.microsoft.com/)
[![Tableau](https://img.shields.io/badge/Tableau-Data%20Visualization-E97627?style=for-the-badge&logo=tableau&logoColor=white)](https://www.tableau.com/)
[![Streamlit](https://img.shields.io/badge/Streamlit-Web%20Application-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)](https://streamlit.io/)

**1990–2022 | 196 Countries | 181,104 Records | 7 Public Data Sources**

</div>

---

## 📌 Project Overview

DiaInsight is an end-to-end **Data Analytics and Business Intelligence project** that investigates global diabetes trends, risk factors, treatment gaps, and healthcare indicators across 196 countries over 33 years (1990–2022).

The project combines Python, MySQL, Tableau, Power BI, and Streamlit to transform multiple public datasets into meaningful insights and actionable recommendations, with a particular focus on Egypt.

**The central question:**

> Where should Egypt focus diabetes prevention and early detection to prevent the most cases at the lowest cost?

### 🎯 Main Objectives

- Analyze global and Egyptian diabetes trends.
- Identify major diabetes risk factors.
- Examine untreated diabetes cases and healthcare coverage.
- Explore relationships between obesity, income, diet, and diabetes.
- Build an analytical database using SQL.
- Develop interactive dashboards for decision-making.
- Provide data-driven recommendations for diabetes prevention in Egypt.

---

## 🔗 Project Resources

Explore the complete project files and deliverables:

| Resource | Description | Repository |
|---|---|---|
| 📄 Project Documentation | Complete project documentation | [Documentation](Documentation/) |
| 📊 Project Presentation | Final PowerPoint presentation | [Presentation](Presentation/) |
| 📁 Datasets | Raw and processed datasets | [Data](Data/) |
| 🐍 Python Analysis | Data collection, cleaning, preprocessing, EDA, and application | [Python](Python/) |
| 🗄️ SQL Scripts | Database design, data cleaning, and analytical queries | [SQL](SQL/) |
| 📊 Power BI Dashboard | Interactive Power BI report | [PowerBI](PowerBI/) |
| 📈 Tableau Dashboard | Interactive Tableau dashboards | [Tableau](Tableau/) |

**GitHub Repository:** [Risk & Prevention Intelligence Platform](https://github.com/MohamedRadwan5/Risk-Prevention_Intelligence_Platform)

---

## 📑 Table of Contents

1. [Headline Numbers](#-headline-numbers)
2. [Why It Matters](#-why-it-matters)
3. [The Data](#-the-data)
4. [Methodology and Workflow](#-methodology-and-workflow)
5. [The Data Model](#-the-data-model)
6. [Dashboards](#-dashboards)
7. [Key Findings](#-key-findings)
8. [Recommendations for Egypt](#-recommendations-for-egypt)
9. [Repository Structure](#-repository-structure)
10. [How to Run the Project](#-how-to-run-the-project)
11. [Limitations](#-limitations)
12. [Team and Credits](#-team-and-credits)

---

## 📊 Headline Numbers

Key statistics from the project's analysis:

| Indicator | Finding |
|---|---:|
| Adults with diabetes worldwide (2022) | **820 million** |
| Adults with diabetes worldwide (1990) | 196 million |
| Adults with diabetes in Egypt (2022) | **17.8 million** |
| Adults with diabetes in Egypt (1990) | 2.6 million |
| Egypt's age-standardised diabetes rate | **27.6%** |
| Egypt's global ranking | **7th out of 196 countries** |
| Egyptian patients aged 30+ receiving no treatment | **56.2% (8.3 million)** |
| Untreated Egyptian patients aged 30–59 | **77% of all untreated patients** |
| Egyptian adults with obesity (2022) | **43.1%** |
| Egyptian adults with obesity (1990) | 19.6% |

---

## 🌍 Why It Matters

Diabetes is growing faster than the world's population: the number of adults living with it rose about four times between 1990 and 2022.

When it is not treated, it can lead to serious complications, including heart disease, kidney failure, blindness, and amputations.

Egypt is one of the hardest-hit countries. About one adult in four has diabetes, more than twice the world median of 12.3%.

The rate rose from 10.6% in 1990 to 27.6% in 2022, the 4th fastest increase in the world.

Resources are limited, so knowing **who to reach first** matters as much as knowing how big the problem is.

---

## 📂 The Data

The project dataset contains **181,104 rows and 22 columns**, built from seven public sources through their official APIs.

Each demographic record represents one country, one year, one sex, and one age group.

### Dataset Coverage

| Dimension | Coverage |
|---|---:|
| Countries | 196 |
| Years | 33 (1990–2022) |
| Sexes | 2 |
| Age groups | 14 (18–19 to 80+) |
| Records | 181,104 |
| Columns | 22 |
| Public data sources | 7 |

### Data Sources

| Source | Data Provided |
|---|---|
| [NCD-RisC](https://ncdrisc.org) (The Lancet, 2024) | Diabetes rates and treatment by country, year, sex, and age |
| [World Bank WDI API](https://datahelpdesk.worldbank.org/knowledgebase/articles/889392) | Population, income per person, and health spending |
| WHO Global Health Estimates via [Our World in Data](https://ourworldindata.org) | Diabetes deaths (2000–2021) |
| WHO and NCD-RisC via Our World in Data | Obesity and Universal Health Coverage index |
| FAO Food Balance Sheets via Our World in Data | Share of calories from sugar and starchy foods |
| World Bank historical classification via Our World in Data | Country income groups |
| [UN Comtrade](https://comtradeplus.un.org) | Insulin imports and exports |

### Data Categories

The dataset columns fall into three main categories:

- **Keys:** Country, region, year, sex, and age group.
- **Demographic counts:** Population, people with diabetes, and untreated patients.
- **Country indicators:** Diabetes rate, obesity, diet, income, healthcare spending, health coverage, deaths, and insulin trade.

---

## ⚙️ Methodology and Workflow

The project follows an end-to-end data analytics workflow. Each technology has a specific role, and the dashboards use the analytical data produced through the SQL stage.

```mermaid
flowchart TD
    A["7 Public Data Sources"] --> B["Python: Data Collection and Cleaning"]
    B --> C["SQL: Database Design and Analysis"]
    C --> D["Tableau Dashboards"]
    C --> E["Power BI Reports"]
    C --> F["Streamlit Web Application"]
    D --> G["Insights and Recommendations for Egypt"]
    E --> G
    F --> G
```

### 1. 🐍 Python — Data Collection and Preparation

Python was used to:

- Collect data from seven public sources.
- Merge datasets into a unified dataset.
- Clean and preprocess the data.
- Fix data types and inconsistent values.
- Identify and flag missing values as Known or Unknown.
- Perform exploratory data analysis (EDA).
- Generate an HTML analysis report.

### 2. 🗄️ SQL — Database Design and Analysis

MySQL was used to:

- Create the analytical database.
- Design the star-schema data model.
- Perform data quality checks.
- Validate row counts, totals, and missing keys.
- Identify impossible values.
- Execute 16 analytical queries to answer research questions.

### 3. 📈 Tableau — Interactive Visualization

Tableau was used to develop five dashboards:

- Home
- Global Overview
- Risk
- Youth Trend
- Egypt

The dashboards include interactive filters for region, country, and year.

### 4. 📊 Power BI — Business Intelligence

Power BI was used to build an 8-page analytical report featuring:

- DAX measures.
- Interactive visualizations.
- Correlation heat map.
- Synchronized filters.
- Healthcare and diabetes indicators.
- Egypt-focused analytical insights.

### 5. 🌐 Streamlit — Interactive Web Application

Streamlit was used to build a Python-based web application that presents the analytical findings through an interactive browser interface.

The application includes eight pages, and its results were checked against Power BI.

---

## 🏗️ The Data Model

The analytical database uses a star-schema design with one central fact table and three dimension tables.

### Database Components

| Component | Purpose |
|---|---|
| **Country** | Stores country information |
| **Healthcare** | Stores healthcare-level classifications |
| **Demographic Group** | Stores sex and age-group information |
| **Diabetes Health** | Stores diabetes measurements and country indicators |

### Entity Relationship Diagram

```mermaid
erDiagram
    Country ||--o{ Diabetes_Health : "country_key"
    Healthcare ||--o{ Diabetes_Health : "healthcare_key"
    Demographic_Group ||--o{ Diabetes_Health : "demographic_group_key"

    Country {
        int country_key PK
        string country_code
        string country
        string region
    }

    Healthcare {
        int healthcare_key PK
        string healthcare_level
    }

    Demographic_Group {
        int demographic_group_key PK
        string sex
        string age_group
    }

    Diabetes_Health {
        bigint diabetes_health_id PK
        int year_value
        string record_level
        bigint population
        bigint diabetes_patients
        bigint untreated_patients
        decimal diabetes_rate_age_standardized_pct
        decimal obesity_rate_pct
        decimal sugar_starch_pct_of_calories
        decimal gdp_per_capita_ppp
        decimal health_coverage_index
        bigint country_diabetes_deaths
    }
```

### Record Levels

- `record_level = Demographic`: Rows hold one country × year × sex × age group.
- `record_level = Country`: Rows hold country indicators once per country and year.

### Data Quality Rules

Three important rules help maintain data consistency:

1. **Country values are stored once**, preventing country-level indicators from being incorrectly aggregated across demographic records.
2. **Age-standardised rates are used** when comparing countries, reducing the impact of differences in population age structures.
3. **Missing values remain missing, never zero.** Known / Unknown flags identify data availability.

---

## 📊 Dashboards

The project includes three visualization interfaces.

### Power BI

An 8-page report built using the SQL analytical model, DAX measures, and interactive filters.

### Tableau

Five interactive dashboards covering global trends, risk factors, youth trends, and Egypt.

### Streamlit

An interactive Python web application that provides browser-based access to the project's analytical findings.

**Explore the visualization files:**

- [Power BI Files](PowerBI/)
- [Tableau Files](Tableau/)
- [Python and Streamlit Files](Python/)

---

## 🔍 Key Findings

### 1. The Scale Is National

17.8 million Egyptian adults had diabetes in 2022, seven times the 2.6 million of 1990. Egypt ranks 7th of 196 countries (27.6%).

### 2. Obesity Is the Strongest Link

43.1% of Egyptian adults are obese, twice the world median of 21.8%.

Across countries, obesity is the factor most closely tied to diabetes (r = 0.53). Sugar and starch on their own show no direct link, suggesting diet may act through weight gain.

In Egypt, 72% of calories come from sugar and starchy foods.

### 3. Most Patients Are Not Treated

56.2% of Egyptian patients aged 30+ receive no treatment, about 8.3 million people.

Across countries, the gap shrinks as health coverage grows (ρ = −0.82).

### 4. The Gap Is Biggest Among Younger Adults

77% of untreated Egyptian patients are aged 30–59 (6.4 million people).

At ages 30–34, 86% get no treatment.

### 5. Health Coverage Is Associated with Better Outcomes

Countries with the lowest coverage lose 4.2 patients per 1,000 to diabetes each year, against 1.9 in the highest-coverage group (2015–2019).

Egypt stood at 1.52 in 2021, below the world median of 2.95.

### 6. Wealth Is Not Protection

The rate peaks in lower-middle-income countries (19.5%), Egypt's own group, and is lowest in high-income ones (9.4%).

---

## 🇪🇬 Recommendations for Egypt

The biggest return comes from two actions:

> **Preventing obesity through food policy, and a yearly blood-sugar check for every adult aged 30–59.**

| Problem | Cause | Recommendation |
|---|---|---|
| The rate nearly tripled since 1990 (10.6% to 27.6%) | Obesity doubled (19.6% to 43.1%); 72% of calories from sugar and starch | A national obesity programme: clear food labels, a tax on sugary drinks, and healthier school meals |
| 56.2% of patients aged 30+ get no treatment | No routine screening for working-age adults; 86% untreated at ages 30–34 | Yearly blood-sugar checks for ages 30–59 at workplaces and primary-care units |
| Limited health coverage (UHC index 71 of 100) | Coverage explains much of the treatment gap between countries | Expand universal health insurance; subsidise testing and insulin |
| Progress is hard to track | Only national averages are published | National yearly targets by age, sex, and governorate, benchmarked against peer countries |

---

## 📁 Repository Structure

The repository is organized into the following main folders:

```text
Risk-Prevention_Intelligence_Platform/
│
├── Data/
│   └── Raw and processed datasets
│
├── Documentation/
│   └── Project documentation
│
├── PowerBI/
│   └── Power BI dashboard files
│
├── Presentation/
│   └── Project presentation
│
├── Python/
│   └── Python analysis and application files
│
├── SQL/
│   └── SQL scripts and database analysis
│
├── Tableau/
│   └── Tableau dashboard files
│
└── README.md
```

### Quick Access

| Folder | Contents |
|---|---|
| [Data](Data/) | Raw and processed datasets |
| [Documentation](Documentation/) | Project documentation |
| [PowerBI](PowerBI/) | Power BI report files |
| [Presentation](Presentation/) | Project presentation |
| [Python](Python/) | Python analysis and application |
| [SQL](SQL/) | SQL scripts and database analysis |
| [Tableau](Tableau/) | Tableau workbooks and dashboards |

---

## 🚀 How to Run the Project

### 🐍 Python

1. Open the Python analysis notebook in Jupyter Notebook or Google Colab.
2. Install the required dependencies.
3. Run the notebook cells in sequence.

The Python folder contains the project's Python-related files and application.

### 🗄️ SQL — MySQL

1. Open the SQL script using MySQL Workbench (MySQL 8).
2. Configure the database connection.
3. Follow the SQL workflow.

The SQL workflow includes:

- Database initialization.
- Data loading.
- Data cleaning.
- Star-schema creation.
- Data quality checks.
- Analytical queries.

**Important:** If using `LOAD DATA LOCAL INFILE`, update the file path to match the location of your raw dataset and enable local file loading in your MySQL connection.

### 📈 Tableau

1. Open the Tableau workbook using Tableau Desktop.
2. Update the data source path if necessary.
3. Explore the interactive dashboards.

### 📊 Power BI

1. Open the Power BI project using Power BI Desktop.
2. Update the relevant data source paths if they differ from your local machine.
3. Refresh the report.

### 🌐 Streamlit

The Streamlit application is included among the Python project files.

1. Install the required Python packages.
2. Navigate to the application's directory.
3. Run the application using Streamlit.

---

## ⚠️ Limitations

The data describes countries and age groups, not individual people. A relationship between two measures does not prove that one causes the other.

- Undiagnosed cases and physical activity have no open data, so untreated patients are used as the closest available measure.
- Treatment data starts at age 30; rates under 30 have wide confidence ranges in the source.
- Deaths are country totals for 2000–2021 only, with no split by sex.
- 80+ is the average of the source's 80–84 and 85+ groups, and 18–19 is 40% of the 15–19 population.
- Insulin exports can include re-exports, so they are only a rough sign of local production.
- About 20 small islands are missing because the diet source does not cover them.

**Missing data policy:** No missing value was filled with an average. Missing values remain empty and are marked Known or Unknown.

---

## 👥 Team and Credits

### Project Team

| Name | Role |
|---|---|
| **Mohammed Saber** | Team Leader |
| Ziad Amr | Data Analyst |
| Elsayed Ibrahem | Data Analyst |
| Ali Ahmed | Data Analyst |
| Islam Mohammed | Data Analyst |

**Supervisor:** Dr. Amal Mahmoud, YAT Learning Centers

**Program:** Digital Egypt Pioneers Initiative (DEPI), Ministry of Communications and Information Technology, Egypt.

### Data Credits

This project uses publicly available data from:

- NCD-RisC
- World Bank
- World Health Organization (WHO)
- Food and Agriculture Organization (FAO)
- UN Comtrade
- Our World in Data

All data is public. Please cite the original sources when reusing it.

---

<div align="center">

## 🩺 DiaInsight

**Turning Data into Diabetes Prevention Insights**

*From global data to actionable decisions for Egypt.*

[⬆ Back to Top](#-diainsight)

</div>
