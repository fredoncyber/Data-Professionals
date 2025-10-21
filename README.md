# 📊 Google Sheet Formulas for Data Org

A comprehensive, categorized reference of **Google Sheets formulas** for **data organization, analysis, and automation**.  
This project groups every official Sheets function by its real-world task — making it easier for data analysts, GRC professionals, and learners to clean, sort, and automate their data workflows.

> 🧭 *Built for learners, analysts, and professionals who use Google Sheets as a powerful data tool.*

---

## 🧩 Table of Contents

| Category | Description | Link |
|-----------|--------------|------|
| 🧮 **1. Array & Range Functions** | Reshape, filter, and organize data dynamically. | [View File →](1_Array_and_Range_Functions.md) |
| 🔍 **2. Lookup & Reference Functions** | Search, locate, and retrieve related data efficiently. | [View File →](2_Lookup_and_Reference_Functions.md) |
| 🔤 **3. Text & String Functions** | Clean, merge, split, and reformat text data. | [View File →](3_Text_and_String_Functions.md) |
| ⚙️ **4. Logical & Conditional Functions** | Apply rules, conditions, and branching logic to your data. | [View File →](4_Logical_and_Conditional_Functions.md) |
| ➗ **5. Math & Statistical Functions** | Perform calculations, summarize, and measure your data. | [View File →](5_Math_and_Statistical_Functions.md) |
| 📅 **6. Date & Time Functions** | Work with dates, times, and durations easily. | [View File →](6_Date_and_Time_Functions.md) |
| 💰 **7. Financial Functions** | Handle payments, interest, and financial projections. | [View File →](7_Financial_Functions.md) |
| 🗃️ **8. Database & Query Functions** | Query, import, and summarize data like SQL. | [View File →](8_Database_and_Query_Functions.md) |
| 🧱 **9. Error & Information Functions** | Detect, prevent, and describe formula or data errors. | [View File →](9_Error_and_Info_Functions.md) |
| 🧰 **10. Miscellaneous Functions** | Translate, visualize, and extend Sheets capabilities. | [View File →](10_Miscellaneous_Functions.md) |

---

## 🎯 Purpose

This repository helps you:

- 📘 **Learn** each Google Sheets formula by function and task.  
- 🧹 **Clean** messy or imported data using text and logic functions.  
- 📈 **Analyze** trends using math, date, and statistical tools.  
- 🗂️ **Organize** data dynamically using array and lookup functions.  
- 🧠 **Automate** repetitive data transformation with `ARRAYFORMULA`, `QUERY`, and `IF` logic.  

---

## 🧠 Example Workflow

Here’s how these categories can work together in real-world data org tasks:

| Task | Example Formulas | Description |
|------|------------------|--------------|
| **Clean Imported Data** | `=TRIM(CLEAN(PROPER(A2)))` | Normalize names and remove unwanted characters. |
| **Tag Data by Criteria** | `=IFS(B2>1000,"High",B2>500,"Medium",TRUE,"Low")` | Automatically classify records by thresholds. |
| **Summarize Sales by Region** | `=QUERY(Sales!A:E,"SELECT C, SUM(E) GROUP BY C")` | Generate live summaries with `QUERY`. |
| **Create Dynamic Dashboard** | `=ARRAYFORMULA(FILTER(Data!A:D, Data!C:C="Active"))` | Build interactive, auto-updating dashboards. |
| **Handle Missing Values** | `=IFERROR(VLOOKUP(A2,Products!A:B,2,FALSE),"Not Found")` | Prevent broken lookups in reports. |

---

## 🧰 Suggested Repo Structure


Each file includes:
- 📘 Descriptions of key functions  
- 🧠 Real-world examples  
- ⚡ Common use cases  
- 🔗 Official reference links  

---

## 🧩 How to Use This Project

1. Browse any file by task or formula type.  
2. Copy the examples directly into Google Sheets.  
3. Customize them with your own dataset.  
4. Combine functions for automation — for example:  
   ```excel
   =ARRAYFORMULA(IFERROR(VLOOKUP(A2:A, Data!A:B, 2, FALSE), "Missing"))

---

