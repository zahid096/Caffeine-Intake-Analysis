# ☕ University Student Caffeine Intake Analysis

Excel-based socio-demographic and psychological data analysis of university students' caffeine consumption patterns.

---

## 📖 Table of Contents

- [Dataset](#-dataset)
- [Tools Used](#️-tools-used)
- [What I Did](#-what-i-did)
- [Key Insights](#-key-insights)
- [Project Structure](#-project-structure)
- [Skills Demonstrated](#-skills-demonstrated)
- [Author](#-author)

---

## 📊 Dataset

**File:**
`A Socio-Demographic Study of University Students' Perceptions, Psychological Health, and Patterns of Caffeine Intake.xlsx`

**Scope:**
- **601 respondents** across **31 universities** in Bangladesh (public, private, and international)
- **57 survey variables** covering demographics, caffeine habits, and psychological health

**Contents include:**
- Demographic information (Age, Gender, Faculty, Year of Study, Marital Status, Institution, Residence, Income, Employment)
- Caffeine consumption habits (Type, Frequency, Quantity, Time of intake, Reasons for use)
- Psychological health indicators — **GAD-7** (Generalized Anxiety Disorder scale) and **PHQ-9** (Patient Health Questionnaire for depression)
- Students' attitude (13 items) and perception (6 items) toward caffeine use

**Data Source:**
Survey-based data collected from university students using a structured questionnaire.

---

## ⚙️ Tools Used

- **Microsoft Excel**
  - PivotTables and Slicers for summary statistics and interactive dashboards
  - Charts (Bar, Pie, Line) for visual representation
  - Conditional Formatting for highlighting trends
  - Excel formulas (AVERAGE, STDEV, COUNTIF, SUMIFS, IF, etc.)
  - Data Cleaning tools (Remove Duplicates, Filters, Text-to-Columns, etc.)
  - Chi-square testing performed directly with Excel formulas

- **Reports & Visualizations**
  - Exported PDF dashboards and charts for each section (A–E)
  - Chi-square test results showing statistical associations

---

## 🧩 What I Did

### ✅ Data Cleaning & Preparation
- Removed duplicates, blanks, and inconsistent entries across 601 responses
- Fixed category labels (e.g., beverage type, frequency terms)
- Converted qualitative responses into numeric/categorical codes for easier analysis
- Ensured proper formatting for demographic and psychological data

### ✅ Exploratory Data Analysis (EDA)
- Created PivotTables to summarize caffeine intake by demographic groups
- Calculated mean and standard deviation of GAD-7 (anxiety) and PHQ-9 (depression) scores
- Identified associations between caffeine intake and psychological health
- Visualized gender-based, age-based, and institution-based consumption trends

### ✅ Statistical Analysis
- Performed Chi-square tests to examine relationships between caffeine consumption frequency and:
  - Anxiety level (GAD-7 severity)
  - Depression level (PHQ-9 severity)
  - Gender, Age, and Year of Study
- Interpreted p-values and highlighted statistically significant associations

### ✅ Dashboard Development
- Designed an interactive Excel dashboard with slicers and dynamic charts to visualize:
  - Overall caffeine consumption distribution
  - Psychological health comparison (high vs. low intake)
  - Attitude and perception variations across demographics

---

## 📈 Key Insights

- Of 601 respondents, **434 (72%)** consume caffeine regularly, mainly tea and coffee.
- **Caffeine consumption frequency is significantly associated with depression severity** (χ² = 36.32, df = 12, p = 0.000288).
- **Caffeine consumption frequency is significantly associated with anxiety severity** (χ² = 24.72, df = 12, p = 0.0033).
- **Caffeine consumption frequency differs significantly by gender** (χ² = 13.44, p = 0.037).
- No statistically significant association was found between consumption frequency and **age** (p = 0.248) or **year of study** (p = 0.164).

---

## 📂 Project Structure

```
university-student-caffeine-intake-analysis/
├── Projects Outputs/
│   ├── Chi-square of Section A (Demographic Characteristics).pdf
│   ├── Chi-square of Section C (Anxiety & Depression).pdf
│   ├── Section A - Demographic Characteristics.pdf
│   ├── Section A - Pie chart.pdf
│   ├── Section B - Bar chart.pdf
│   ├── Section B - Pattern of Caffeine intake.pdf
│   ├── Section C - Anxiety & Depression.pdf
│   ├── Section C - Anxiety & Depression (Generalized Anxiety Disorder).pdf
│   ├── Section C - Anxiety & Depression (Patient Health Questionnaire).pdf
│   ├── Section C - Avg & SD.pdf
│   ├── Section D & E - Bar chart.pdf
│   ├── Section D - Attitude Toward Caffeine.pdf
│   ├── Section D - Avg & SD.pdf
│   ├── Section E - Avg & SD.pdf
│   └── Section E - Perception Toward Caffeine.pdf
├── A Socio-Demographic Study of University Students' Perceptions, Psychological Health, and Patterns of Caffeine Intake.csv
├── A Socio-Demographic Study of University Students' Perceptions, Psychological Health, and Patterns of Caffeine Intake.xlsx
└── README.md
```

---

## 🧰 Skills Demonstrated

- Data Cleaning & Validation in Excel
- Exploratory Data Analysis (EDA)
- Statistical Testing (Chi-square)
- Data Visualization & Dashboard Design
- Analytical Interpretation of Socio-Demographic and Psychological Data

---

## 👨‍💻 Author

**Md. Zahid Hasan**
📧 mdzahidhasan096@gmail.com
📍 Data Analyst | Excel Enthusiast | Research-driven Learner


