# 📊 Power BI Assignment 3 - Data Transformation & Data Modeling
### *Topic: E-Commerce Sales Analysis*

![Power BI](https://img.shields.io/badge/Power%20BI-Desktop-yellow)
![Status](https://img.shields.io/badge/Status-Completed-green)
![Tool](https://img.shields.io/badge/Tool-Power%20Query-blue)

---
## 📂 File in this Repository

1. [Power BI Assignment 3 - Data Transformation & Data modeling File .pbix](Superstore_Sales_Dashboard.pbix)
2. [Document Explanation - Power_BI_Assignment_Documentation.docx](Power_BI_Assignment_Documentation.docx)

## 📌 Overview

> This assignment explores **E-Commerce sales data analysis** using *Power BI*.

The work was carried out in **three stages**:
1.  **Importing Data**
2.  **Data Transformation** in Power Query Editor
3.  **Data Modeling** in Model View

---

## 📂 Dataset Files

| File | Description | Rows Used |
| :--- | :--- | :---: |
| `List of Orders.csv` | Order ID, Order Date, Customer Name, State, City | **500** |
| `Order Details.csv` | Order ID, Category, Sub-Category, Amount, Profit, Quantity | All |
| `Sales target.csv` | Month of Order Date, Category, Target | All |

---

## 🛠️ Tools Used

- [x] **Power BI Desktop**
- [x] **Power Query Editor**
- [x] **Power Query** *(for transformation)*

---

## 🔄 Data Transformation Steps

### 1. Import Data
- Get Data > Text/CSV used to import `List of Orders.csv`
- Transform Data clicked to open **Power Query Editor**
- `Order Details.csv` and `Sales target.csv` imported via `Home > New Source`

### 2. List of Orders - Keep Top 500 Rows
- **Path:** `Home > Keep Rows > Keep Top Rows > 500`
- **Reason:** To work with a sample and to make the file *faster*.

### 3. Order Date - Change Type Using Locale
- **Path:** `Right Click > Change Type > Using Locale`
- **Data Type:** `Date`
- **Locale:** `English (India)`
- **Reason:** Source was in **DD/MM/YYYY** format. Normal Date type would have read it as US **MM/DD/YYYY** and swapped day/month.

### 4. Amount & Target - Fixed Decimal Number
| Column | Changed To |
| :--- | :---: |
| `Order Details[Amount]` | **Fixed Decimal Number** |
| `Sales target[Target]` | **Fixed Decimal Number** |

> **Reason:** Money values need exact **2 decimals**, avoids rounding errors.

### 5. CustomerName - Proper Case
- **Path:** `Transform > Format > Capitalize Each Word`
- **Example:** `aARON sMITH` -> **Aaron Smith**

### 6. Location - Merge State and City
- Selected **City + State** `(Ctrl)` > Right Click > **Merge Columns**
- **Separator:** `Comma (,)`
- **New Column Name:** `Location`
- **Format:** `City, State`
- **Example:** **Chennai, Tamil Nadu**

### 7. Profit Margin - Custom Column
- **Path:** `Add Column > Custom Column` in Order Details
- **Formula:** `Profit Margin = [Profit] / [Amount] `
- **Data type was then changed to Percentage**


### 8. Profit Status - Conditional Column
- **Path:** `Add Column > Conditional Column` in Order Details

| Condition | Label |
| :--- | :---: |
| If `Profit < 0` | **"Loss"** |
| Else If `Profit = 0` | **"Break-Even"** |
| Else If `Profit > 0` | **"Profit"** |

---

## 🔗 Merging Data (Joins)

- **Path:** `Home > Merge Queries > Merge Queries as New`
- **Top Table:** `List of Orders`
- **Bottom Table:** `Order Details`
- **Join On:** `Order ID`
- **Join Kind:** **Left Outer**
- **New Table Name:** `Orders Data`
- **Expanded:** `Category`, `Sub-Category`, `Amount`, `Profit`, `Quantity`, `Profit Margin`, `Profit Status`

---

## 🧹 Missing & Duplicate Data

### **Missing Values:**
- Checked via `View > Column Quality`
- **Result:** Valid **100%**, Empty **0%**, Error **0%** - *No missing values found.*

### **Duplicates:**
- **All columns were selected using Ctrl**
- **Path:** `Home > Remove Rows > Remove Duplicates`
---

## ↕️ Sorting & Filtering - In Orders Data

- **Sorting:** `Order Date` -> **Sort Descending** *(Latest orders first)*
- **Filtering:** `State` filtered to **Tamil Nadu** only *(for regional analysis)*

---

## 📊 Grouping & Aggregating

### Order Details (Duplicated Table)

| # | Group By | Operation | New Column |
| :---: | :--- | :--- | :--- |
| 1 | Order ID | Count Rows | `Count of Orders` |
| 2 | Category | Average of Profit | `Average Profit` |
| 3 | Sub-Category | Sum of Amount | `Total Amount` |

### Sales Target (Duplicated Table)

- **Group By:** `Month of Order Date`
- **Operation:** Sum of Target
- **New Column:** `Total Target Amount`
- **Result:** **12 rows**, one per month.

---

## 🧩 Data Modeling - Relationships

| From Table | To Table | Column | Cardinality | Cross-Filter | Active |
| :--- | :--- | :---: | :---: | :---: | :---: |
| List of Orders | Order Details | Order ID | One to Many `(1:*)` | Single | ✅ Yes |
| Order Details | Sales Target | Category | Many to Many `(*:*)` | Both | ✅ Yes |

> **⚠️ Note:** Order Details ↔ Sales Target had to be **Many to Many** because both tables had duplicate Category values. One to Many gave error: *"Column contains duplicate value 'Clothing'"*. Cardinality was changed to **Many to Many** and **Make this relationship active** was ticked.
- **Manage Relationships was clicked and the relationship was ensured to be active.** 

---

## 📈 Final Output

After cleaning, merging, grouping and modeling, the model was ready for dashboards like:

- [x] **Total Sales by Category**
- [x] **Profit by Location**
- [x] **Monthly Target vs Actual Sales**
- [x] **Loss Orders by Sub-Category**

---

## 🎓 Learning Outcome

> **Learned:** `Power Query` cleaning, `Keep Rows`, `Data Type Using Locale`, `Proper Case`, `Merge Columns`, `Custom Column`, `Conditional Column`, `Merge Queries`, `Remove Duplicates`, `Sorting`, `Filtering`, `Group By`, and `Data Modeling` - **One to Many** and **Many to Many Active Relationship**.

---

## 👤 Author

***Revathy M***

---
