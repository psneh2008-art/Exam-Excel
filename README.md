# Excel Dashboard Exam Project

## Project Overview
This project is created as part of an Excel practical exam.  
The dataset is taken from **Kaggle (Ambition Box dataset)** and all tasks are performed as per the given exam instructions.

The objective of this project is to demonstrate skills in:
- Data cleaning and preparation
- Data analysis using Pivot Tables
- Advanced Excel formulas
- Data visualization
- Interactive dashboard creation
- Proper documentation

---

## Dataset Information
- **Source:** Kaggle (Ambition Box)
- **File Type:** CSV
- **Original File:** Ambition Box.csv

The original dataset is preserved without modification.

---

## Sheet Structure

### 1. Raw_Data
- Imported CSV file
- Original dataset kept unchanged
- Used only as a reference

### 2. Clean_Data
- Removed unwanted columns
- Removed duplicate records
- Handled missing values
- Formatted data types
- Added calculated columns

### 3. Analysis
- Pivot tables created for data summarization
- Company type-wise average rating
- Company count analysis

### 4. Dashboard
- Charts created from pivot tables
- Conditional formatting applied
- Interactive slicers added
- Dashboard updates dynamically based on filters

### 5. Instructions
- Step-by-step explanation of work done
- Sheet naming conventions
- User guidance

---

## Excel Features & Formulas Used

### Formulas
- **IF**
```excel
=IF(C2>=4,"Excellent",IF(C2>=3,"Good","Average"))
```

- **VLOOKUP**
```excel
=VLOOKUP(A2,Clean_Data!A:C,3,FALSE)
```

- **INDEX + MATCH**
```excel
=INDEX(Clean_Data!C:C,MATCH(A2,Clean_Data!A:A,0))
```

### Tools & Features
- Remove Duplicates
- Conditional Formatting
- Pivot Tables
- Charts
- Slicers
- Dashboard Design

---

## How to Use the Dashboard
1. Open the **Dashboard** sheet
2. Use slicers to filter data by company type or location
3. Charts update automatically based on selection

---

## File Details
- **Final File Name:** Sneha_ExcelDashboard.xlsx
- **Created By:** Sneha
- **Purpose:** Excel Practical Examination

---

## Notes
- Work is saved frequently as instructed
- Tasks are completed in the given order
- All exam requirements are fulfilled

---

✅ **This project fully satisfies the given Excel exam instructions.**
