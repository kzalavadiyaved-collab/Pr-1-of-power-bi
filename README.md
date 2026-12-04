
<div align="center">

# 📊 Superstore Sales & Profit Dashboard

### Power BI · Practical Report 1 (PR 1)

**Red & White Skill Education**

![Power BI](https://img.shields.io/badge/Tool-Power%20BI%20Desktop-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Dataset](https://img.shields.io/badge/Dataset-Superstore%20Sales-CC0000?style=for-the-badge)
![Marks](https://img.shields.io/badge/Total%20Marks-10-4A4A4A?style=for-the-badge)

</div>

---

## 📑 Table of Contents

1. [Project Overview](#-project-overview)
2. [Dataset Information](#-dataset-information)
3. [Dashboard Preview](#-dashboard-preview)
4. [Tasks Completed](#-tasks-completed)
5. [Key Features](#-key-features)
6. [Data Model & Transformations](#-data-model--transformations)
7. [Insights](#-insights)
8. [Repository Structure](#-repository-structure)
9. [How to Open This Project](#-how-to-open-this-project)
10. [Deliverables](#-deliverables)
11. [Author](#-author)

---

## 🎯 Project Overview

| Field | Detail |
|---|---|
| **Institute** | Red & White Skill Education |
| **Subject** | Power BI |
| **Project** | Practical Report 1 (PR 1) |
| **Total Marks** | 10 |
| **Dataset** | Superstore Sales Dataset (Kaggle) |
| **Tool Used** | Power BI Desktop |

This project analyses the **Superstore Sales Dataset** using **Power BI Desktop**. It covers the complete workflow: connecting to the data, cleaning and transforming it in Power Query, building KPI cards and charts, adding slicers and filters, formatting the report, applying a theme, and configuring visual interactions (cross-filtering).

The final result is a clean, interactive, two-page report that lets users explore **Sales, Profit, Quantity and Discount** across **Category, Region and Sub-Category**.

---

## 📂 Dataset Information

| Field | Detail |
|---|---|
| **Dataset Name** | Sample Superstore Sales Dataset |
| **Source** | Kaggle |
| **URL** | https://www.kaggle.com/datasets/vivek468/superstore-dataset-final |
| **Format** | CSV / Excel (.xlsx) |
| **Rows** | ~9,994 |

**Key Columns:** Order Date, Ship Date, Ship Mode, Segment, Country, City, State, Region, Category, Sub-Category, Product Name, Sales, Quantity, Discount, Profit

---

### 🏡 Home Page


<p align="center">
  <img width="1672" height="941" alt="Superstore Sales   Profit Dashboard (1)" src="https://github.com/user-attachments/assets/d7a4d14c-444c-4b43-a353-7c92e4f2cbc6" />


<br><br><br><br>

---

## 🖼️ Dashboard Preview

### 🏠 Page 1 — Sales & Profit Dashboard

> 📌 Replace the link below with your dashboard screenshot link.

<p align="center">
  <img width="1672" height="941" alt="Modern Superstore Dashboard Analytics" src="https://github.com/user-attachments/assets/f1f0b705-0d8d-45ed-9f0b-2ba2981f4358" />

<br><br><br><br>

---

### 📋 Page 2 — Order Details

> 📌 Replace the link below with your order details screenshot link.

<p align="center">
 <img width="1672" height="941" alt="Sales Details Dashboard" src="https://github.com/user-attachments/assets/babf46ba-d833-436a-b842-d9aed9daf66c" />


<br><br><br><br>

---

## video
[![Play Video](https://img.shields.io/badge/▶%20Play-Video-success?style=for-the-badge)](https://drive.google.com/file/d/1PRkXTR6dxFdvHITrtDGq1F4K8r_u-JlA/view?usp=sharing)

---

## ✅ Tasks Completed

### Task 1 — Connect to Data Source

- Opened Power BI Desktop → **Home → Get Data → Excel/CSV**
- Selected the downloaded Superstore dataset file
- Previewed the data in the **Navigator** window
- Clicked **Transform Data** to open Power Query Editor

### Task 2 — Power Query Editor: Explore Interface

- Explored the **Queries Pane** (left), **Data Preview** (center) and **Applied Steps** (right)
- Enabled **Column Quality, Column Distribution, Column Profile** from the View tab
- Observed the **Formula Bar** showing M code for each step

<p align="center">
  <img src="PASTE_POWER_QUERY_SCREENSHOT_LINK_HERE" alt="Power Query Editor" width="90%">
</p>

<br><br><br>

### Task 3 — Table Transformations

| # | Action | What Was Done |
|---|---|---|
| 3.1 | Rename Columns | Renamed columns to readable names (e.g., `Sub-Category` → `Sub Category`) |
| 3.2 | Change Data Types | Order Date → Date, Sales → Decimal, Quantity → Whole Number, Discount → Decimal, Profit → Decimal |
| 3.3 | Remove Nulls | Checked Sales and Profit for nulls and removed rows with nulls (if any) |
| 3.4 | Filter Rows | Kept only **Consumer** and **Corporate** segments (removed Home Office) |
| 3.5 | Split Column | Split `Order ID` by delimiter `-` to extract the order region code |
| 3.6 | Remove Unnecessary Columns | Removed Row ID, Country, Postal Code |
| 3.7 | Close & Apply | Loaded the cleaned data into the model |

<p align="center">
  <img src="PASTE_APPLIED_STEPS_SCREENSHOT_LINK_HERE" alt="Applied Steps" width="90%">
</p>

<br><br><br>

### Task 4 — Explore Fields Pane

- Identified all loaded tables and columns in the **Fields Pane**
- Noted numeric columns (Σ icon) vs text columns (Abc icon)
- Dragged `Sales` onto the canvas and observed the auto-created visual

### Task 5 — Explore Visualizations Pane

- Identified the **Visualizations Pane** above the Fields Pane
- Hovered over icons to learn visual types (Card, Bar Chart, Table, Slicer, Pie Chart, etc.)
- Inserted a blank **Card** visual on an empty canvas area

### Task 6 — Create KPI Cards

| # | KPI Card | Field | Aggregation |
|---|---|---|---|
| 6.1 | Total Sales | Sales | Sum |
| 6.2 | Total Profit | Profit | Sum |
| 6.3 | Total Quantity | Quantity | Sum |
| 6.4 | Average Discount | Discount | Average |

All four KPI cards are positioned in a row at the top of the page (6.5).

<p align="center">
  <img src="PASTE_KPI_CARDS_SCREENSHOT_LINK_HERE" alt="KPI Cards" width="90%">
</p>

<br><br><br>

### Task 7 — Create Bar Charts

- **Clustered Bar Chart:** Sales by Category (Axis: Category · Values: Sales)
- **Clustered Bar Chart:** Profit by Region (Axis: Region · Values: Profit)
- Added **data labels** to both charts
- **Sorted descending** by value

<p align="center">
  <img src="PASTE_BAR_CHARTS_SCREENSHOT_LINK_HERE" alt="Bar Charts" width="90%">
</p>

<br><br><br>

### Task 8 — Format Visuals (Titles, Colours, Data Labels)

| # | Action | Specification Applied |
|---|---|---|
| 8.1 | Meaningful titles | e.g., *Total Sales by Product Category* |
| 8.2 | Brand colours | Red `#CC0000` (primary), Charcoal `#4A4A4A` (secondary) |
| 8.3 | Data labels | Font size 10 pt; display units in K/M |
| 8.4 | KPI card values | Font size 28 pt, bold, Charcoal |
| 8.5 | Subtitle | Added on at least one visual |
| 8.6 | Gridlines | Removed vertical gridlines from bar charts |

### Task 9 — Add Slicers

- **Slicer 1:** Region (Tile / Dropdown style)
- **Slicer 2:** Category (List / Dropdown style)
- Positioned slicers in a horizontal bar below the header area
- Tested: selecting a region filters all visuals accordingly

<p align="center">
  <img src="PASTE_SLICERS_SCREENSHOT_LINK_HERE" alt="Slicers" width="90%">
</p>

<br><br><br>

### Task 10 — Configure Filter Panel

| # | Filter | Scope |
|---|---|---|
| 10.1 | `Ship Mode` = Standard Class and Second Class | Page-level |
| 10.2 | Top 5 Sub-Categories by Sales | Visual-level (on one bar chart) |
| 10.3 | Verified filters work correctly and do not conflict with slicers | — |

<p align="center">
  <img src="PASTE_FILTER_PANEL_SCREENSHOT_LINK_HERE" alt="Filter Panel" width="90%">
</p>

<br><br><br>

### Task 11 — Report Page Formatting

- Page size set to **16:9 (1280 × 720)**
- Canvas background set to light grey `#F5F5F5`
- Enabled **Snap to Grid** and **Gridlines**
- Aligned all visuals with consistent spacing
- Created a **second report page** with a Table visual showing detailed order data

### Task 12 — Apply Theme

- Applied a built-in professional theme via **View → Themes**
- Verified colours and fonts updated across all visuals

### Task 13 — Configure Visual Interactions (Cross-Filtering)

| Source Visual | Target | Interaction |
|---|---|---|
| Sales by Category | Profit by Region | Filter |
| Sales by Category | KPI Cards | Highlight / None |
| *(Source visual 2)* | *(Targets)* | *(Interaction)* |
| *(Source visual 3)* | *(Targets)* | *(Interaction)* |

- Tested by clicking the **Technology** bar and verifying other visuals filter/highlight
- Interactions set for 3+ visual pairs

<p align="center">
  <img src="PASTE_INTERACTIONS_SCREENSHOT_LINK_HERE" alt="Visual Interactions" width="90%">
</p>

<br><br><br>

---

## ✨ Key Features

- 📌 **4 KPI Cards** — Total Sales, Total Profit, Total Quantity, Average Discount
- 📊 **Clustered Bar Charts** — Sales by Category and Profit by Region, sorted descending with data labels
- 🎛️ **Interactive Slicers** — Region and Category
- 🔍 **Multi-level Filters** — Page-level (Ship Mode) and Visual-level (Top 5 Sub-Categories)
- 🎨 **Branded Design** — Red `#CC0000` and Charcoal `#4A4A4A` palette on a light grey `#F5F5F5` canvas
- 🔗 **Cross-Filtering** — Custom visual interactions across charts
- 📄 **Order Details Page** — Table visual with detailed order-level data

---

## 🧹 Data Model & Transformations

```
Raw Dataset (~9,994 rows)
        │
        ▼
Rename Columns → Fix Data Types → Remove Nulls
        │
        ▼
Filter Segments (Consumer & Corporate) → Split Order ID
        │
        ▼
Remove Row ID, Country, Postal Code
        │
        ▼
Close & Apply → Clean Data Model → Report
```

---

## 💡 Insights

> Fill these in after checking your own dashboard numbers.

- **Top Category by Sales:** ____________________
- **Most Profitable Region:** ____________________
- **Least Profitable Region:** ____________________
- **Top Sub-Category by Sales:** ____________________
- **Average Discount:** ____________________
- **Overall Observation:** ______________________________________________

<br><br>

---

## 📁 Repository Structure

```
📦 PR1_YourName_GRID
 ┣ 📄 README.md
 ┣ 📊 PR1_YourName_GRID.pbix
 ┣ 📂 dataset
 ┃ ┗ 📄 Sample - Superstore.xlsx
 ┣ 📂 screenshots
 ┃ ┣ 🖼️ dashboard.png
 ┃ ┗ 🖼️ order_details.png
 ┗ 🎥 PR1_YourName_GRID.mp4
```

---

## ▶️ How to Open This Project

1. Download or clone this repository
   ```bash
   git clone https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
   ```
2. Install **Power BI Desktop** (free) from Microsoft
3. Open the `.pbix` file
4. If prompted, update the dataset path via **Home → Transform Data → Data Source Settings**
5. Click **Refresh** to load the data

---

## 📦 Deliverables

| Deliverable | Link |
|---|---|
| 📊 Power BI File (.pbix) | `PR1_YourName_GRID.pbix` |
| 🎥 Video Walkthrough (5–10 min) | [Watch Here](PASTE_VIDEO_LINK_HERE) |
| 💻 GitHub Repository | [View Repo](PASTE_GITHUB_REPO_LINK_HERE) |

---

## 👤 Author

| | |
|---|---|
| **Name** | Your Name |
| **Institute** | Red & White Skill Education |
| **Subject** | Power BI |
| **GitHub** | [@your-username](https://github.com/your-username) |
| **LinkedIn** | [Your Name](PASTE_LINKEDIN_LINK_HERE) |

---

<div align="center">

⭐ *Practical Report 1 · Power BI · Red & White Skill Education* ⭐

</div>
