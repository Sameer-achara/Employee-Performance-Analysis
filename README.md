# 📊 Employee Performance Analysis

A multi-page Streamlit dashboard built as an internship project. It analyses salary, attendance and performance patterns across departments, cities and education levels.
## 🚀 Live Demo

👉 **[Open the App](https://numpy-app-plotlyexpressapporbuiltaspartofmyinternshipprojecton.streamlit.app/)**

## Overview

HR teams need to know which factors (experience, education, attendance, department) relate to performance and pay. The data cleaning and EDA were first done in a Jupyter Notebook and then turned into an interactive app. The app has global filters, data-quality checks, more than 15 Plotly charts, automatic insights and a CSV export.

**Dataset:** `employee_dataset_powerbi.csv`, with 791 rows × 9 columns: `age`, `years_experience`, `education_level`, `department` (Finance, HR, Tech, Sales), `performance_score`, `performance_category`, `City` (10 cities), `Attendance_Percentage`, `Salary`.

## Key Features

- **Preprocessing:** converts `Attendance_Percentage` from strings like `"70%"` to numbers. Data loading is cached with `@st.cache_data`.
- **Global sidebar filters:** multi-select filters for Department, City, Education Level and Performance Category that apply to every page
- **🏠 Home:** KPI cards (total employees, average salary, attendance and experience) and a dataset snapshot
- **📁 Dataset:** preview, shape, column data types and summary statistics
- **🧹 Data Cleaning:** missing-value report, duplicate detection with one-click removal, and **IQR outlier detection** (limits, outlier count and box plot) for age, experience and performance score
- **📈 Visualizations (Plotly):** histograms, box plots, scatter plots, a performance-by-experience line chart, pie charts, average salary and attendance by department and by city, attendance vs performance, salary spread by education, a bubble chart (age vs salary sized by experience), an **OLS regression trendline** (experience vs salary), a correlation heatmap, performance-category counts, and the top 10 earners and performers
- **💡 Insights:** highest, lowest and average salary, best-performing department, highest-paying department, and a department-wise summary table
- **⬇️ Download:** exports the filtered data as CSV

## Tech Stack

- **Language:** Python
- **Data:** Pandas, NumPy
- **Visualization:** Plotly Express
- **Statistics:** statsmodels (OLS trendline)
- **Dashboard:** Streamlit

## Project Structure

```
Employee-Performance-Analysis/
├── app.py                        # Streamlit app
├── employee_dataset_powerbi.csv  # Dataset (791 employees)
├── requirements.txt
└── README.md
```

## How to Run Locally

```bash
git clone https://github.com/Sameer-achara/Employee-Performance-Analysis.git
cd Employee-Performance-Analysis
pip install -r requirements.txt
streamlit run app.py
```

The dataset is loaded automatically from the repository root.

## Author

**Sameer Achara**
GitHub: https://github.com/Sameer-achara | LinkedIn: https://www.linkedin.com/in/sameer-achara-9a894b3ba
