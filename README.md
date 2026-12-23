
# Data Professional Survey Dashboard – Power BI Project  

![Dashboard Preview](Dashboard.png)

---

## 📌 Project Overview  

This **interactive Power BI dashboard** analyzes **real-world survey data** collected from **630 data professionals** worldwide.  
The dataset was originally gathered by **Alex The Analyst** via a public survey (LinkedIn & Twitter) and is used in his popular YouTube tutorial:  

🎥 **[Full Power BI Guided Project | Microsoft Power BI for Beginners](https://www.youtube.com/watch?v=pixlHHe_lNQ&t=2393s)**  

---

## 📊 Key Insights (from the Dashboard)

| Metric | Value |
|-------|-------|
| **Average Salary** | **$53.95K** |
| **Total Respondents** | **630** |
| **Average Age** | **29.87 years** |
| **Top Job Title by Salary** | **Data Scientist** – $94.38K |
| **Most Popular Programming Language** | **Python** – 420 votes |
| **Hardest to Enter the Field?** | **42.7%** said *"Neither easy nor difficult"* |
| **Salary Satisfaction (0–10)** | **4.27 / 10** |
| **Work/Life Balance (0–10)** | **5.74 / 10** |

---

## 🛠️ Technical Implementation (Step-by-Step)

### 1. **Data Source**
- **File**: `Power BI - Final Project.xlsx`  
- **Source**: [AlexTheAnalyst GitHub](https://github.com/AlexTheAnalyst/Power-BI/blob/main/Power%20BI%20-%20Final%20Project.xlsx)  
- **Rows**: 630 responses  
- **Columns**: 20+ (job title, salary, country, age, satisfaction ratings, etc.)

---

### 2. **Power Query (Data Cleaning & Transformation)**

| Action | Description |
|------|-------------|
| **Removed Columns** | `Browser`, `OS`, `City`, `Country`, `Referrer` – Empty Columns |
| **Grouped "Other" Responses** | Standardized free-text entries in **Job Title**, **Country**, **Industry**, and **Favorite Programming Language** by grouping all non-standard/"Other – please specify" responses into a single **"Other"** category to reduce noise and improve visualization clarity.
| **Parsed Salary Range** | **Advanced transformation** on `Current Yearly Salary (in USD)`:<br>1. **Split** column by delimiter (`" - "` and `"K"`) into `Min Salary` and `Max Salary`<br>2. **Removed** `"K"` and `"+"` using Replace Values<br>3. **Converted** to Decimal Number<br>4. **Added Custom Column**: `Average Salary = ([Min Salary] + [Max Salary]) / 2`<br>5. Used this new column for **accurate average salary calculations** | |
> **Applied Steps** are fully documented in Power Query Editor.

---

### 3. **DAX Measures Created**

```dax
Average Salary = AVERAGE(Data[Current Salary])

Total Respondents = COUNTROWS(Data)

Average Age = AVERAGE(Data[Age])

Salary Satisfaction = AVERAGE(Data[Happiness with Salary])

Work Life Balance = AVERAGE(Data[Happiness with Work/Life Balance])
```

> All measures are **dynamic** and update with slicers.

---

### 4. **Visualizations Built**

| Visual | Type | Purpose | Data Fields |
|-------|------|--------|-------------|
| **Average Salary / Respondents / Age** | **Card** | KPI Summary | DAX Measures |
| **Country Breakdown** | **Treemap** | Geographic distribution | `Country`, Count of Respondents |
| **Difficulty to Break Into Data** | **Donut Chart** | Likert-scale response | `How Difficult...`, % of Total |
| **Salary & Work/Life Satisfaction** | **Gauge** | 0–10 rating visualization | DAX Measures |
| **Gender Filter** | **Slicer (Checkbox)** | Interactive filtering | `Gender` |
| **Programming Language** | **Slicer (Dropdown)** | Filter by favorite language | `Favorite Programming Language` |
| **Average Salary by Job Title** | **Stacked bar chart** | Compare roles | `Job Title`, `Average Salary` |
| **Favorite Programming Language** | **Stacked column Chart** | Vote count per language | `Favorite Programming Language`, Count |
| **Salary Range** | **Slider Slicer** | Filter by salary range | `Current Salary` (20K – 240K) |

---

### 5. **Interactivity & User Experience**

- **Slicers** filter **all visuals** simultaneously  
- **Drill-through** not used (kept simple for beginners)  
- **Tooltips** show exact values on hover  
- **Custom Theme** applied (dark background, golden accents, professional look)

---

## 🎨 Design & Theme

- **Background**: Dark gray (`#1E1E1E`)
- **Accent Color**: Golden (`#F6AD55`)
- **Font**: Segoe UI
- **Layout**: Clean, balanced, elegant
- **Custom Theme**: manually adjusted

---

## 🚀 How to Run the Project

1. **Download** this repository
2. Open `Data_Professional_Survey_Dashboard.pbix` in **Power BI Desktop** (free)
3. Click **Refresh** if prompted
4. Explore with slicers!

> No external data connections – **all data is embedded** in the `.pbix` file.

---

## 🧠 What I Learned

- End-to-end **Power BI workflow**: Import → Clean → Model → Visualize → Publish  
- **Power Query M** for data shaping  
- **DAX** for dynamic calculations  
- **Interactive dashboard design** principles  
- **Real-world messy data handling**  
- **Portfolio-ready presentation**

---

## 📂 Repository Structure

```
PowerBI-Data-Professional-Survey/
│
├── Data_Professional_Survey_Dashboard.pbix     ← Full interactive report
├── Power BI - Final Project.xlsx               ← Raw survey data
├── Dashboard.png                               ← Dashboard preview
└── README.md                                   ← This file
```

---

## 👨‍💻 Author

**Bilal Jabasini**  
Data Analyst  
[GitHub Profile](https://github.com/bilaljab)  | [Email](mailto:bilal.jabasini@gmail.com)



> **This project is part of my Data Analytics Portfolio** 
