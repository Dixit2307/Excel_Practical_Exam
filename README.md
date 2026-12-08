<div align="center">

<!-- DARK EMERALD WAVE BANNER -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:040d12,50:0b3b2c,100:107c41&height=175&section=header&text=EXCEL%20PRACTICAL%20EXAM&fontSize=42&fontColor=73b39c&fontAlignY=38&desc=Enterprise%20Business%20Intelligence%20%E2%80%A2%20Automated%20ETL%20%E2%80%A2%20Dynamic%20KPI%20Modeling&descSize=16&descAlignY=62&descColor=94a3b8&animation=fadeIn" width="100%" />

<!-- MONOSPACE GREEN TYPING ANIMATION -->
<a href="https://github.com/Dixit2307">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=21&duration=3000&pause=1000&color=00E676&center=true&vCenter=true&width=750&lines=Automated+ETL+%E2%86%92+Dynamic+Pivot+%26+KPI+Modeling;9%2C800+Transactions+%E2%86%92+%242.26M+Revenue+Engine;4-Way+Interactive+Slicers+%E2%86%92+Executive+BI+Dashboard" alt="Typing SVG" />
</a>

<br/>

<!-- FLAT DARK & EMERALD STATUS BADGES -->
<p>
  <img src="https://img.shields.io/badge/ARCHITECT-DIXIT%20MARU-0f172a?style=for-the-badge&logo=github&logoColor=10b981&labelColor=334155" alt="Architect" />
  <img src="https://img.shields.io/badge/MICROSOFT%20EXCEL-365%20%2F%202024-107c41?style=for-the-badge&logo=microsoft-excel&logoColor=white&labelColor=334155" alt="Excel" />
  <img src="https://img.shields.io/badge/BI%20ENGINE-PIVOT%20%26%20DYNAMIC%20KPI-059669?style=for-the-badge&labelColor=334155" alt="BI Engine" />
  <br/>
  <img src="https://img.shields.io/badge/BUILD-PRODUCTION%20READY-00e676?style=for-the-badge&labelColor=334155" alt="Build Status" />
</p>

<!-- NEON GRADIENT DIVIDER -->
<img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif" width="100%" />

</div>

## 🧬 Executive Overview

**Excel Practical Exam — Superstore BI Analyzer** (`DixitMaru_ExcelDeshboard.xlsx`) is an enterprise-grade business intelligence and data modeling solution built entirely inside Microsoft Excel. Engineered to transform raw transactional retail logs (`9,800` records spanning `2015–2018`) into actionable executive insights, this workbook implements a structured **ETL (Extract, Transform, Load)** workflow, dynamic formula engineering, decoupled multi-dimensional pivot cubes, and a synchronized 4-slicer visual dashboard.

### 🎯 Core Objectives

* **Zero-Defect Data Hygiene:** Eliminate structural anomalies, duplicate primary keys (`Order ID`), trailing whitespaces, and inconsistent date/currency schemas across `9,800` operational rows.
* **Dynamic Relational & Temporal Modeling:** Replace fragile manual totals with resilient dynamic formulas (`YEAR`, `MONTH`, `SUMIFS`, `AVERAGEIFS`, and fulfillment date-delta logic).
* **Multi-Dimensional Aggregation:** Synthesize granular line-item records into high-level regional, category, customer segment, and year-over-year summaries inside an isolated calculation layer.
* **Interactive Executive Reporting:** Empower stakeholders to slice, filter, and drill down into real-time KPIs (`$2,261,537` Sales, `$282,535` Profit, `3.96` Avg Shipping Days) with zero formula breakage.

<img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif" width="100%" />

## 🏗️ System Architecture

```mermaid
flowchart LR
    A[("📄 Data Layer<br/>9,800 Raw<br/>Transactions")] --> B["🧹 Sanitization<br/>Engine<br/>TRIM • CLEAN •<br/>Deduplication"]
    B --> C{"⚙️ Logic &<br/>Formula Core<br/>YEAR • MONTH •<br/>Shipping Velocity"}
    C --> D["📊 Pivot_Tables<br/>Intelligence<br/>Cross-Tabulation &<br/>Grouping"]
    C --> E["📈 Statistical<br/>Metrics<br/>Profit Margin •<br/>YoY Growth"]
    D --> F["🖥️ Interactive<br/>BI Dashboard<br/>Slicers • KPI Cards •<br/>6 Dynamic Charts"]
    E --> F

    style A fill:#0f172a,stroke:#475569,stroke-width:2px,color:#e2e8f0
    style B fill:#0b3b2c,stroke:#10b981,stroke-width:2px,color:#ecfdf5
    style C fill:#0d4f3c,stroke:#34d399,stroke-width:2px,color:#ecfdf5
    style D fill:#0f292e,stroke:#0ea5e9,stroke-width:2px,color:#e0f2fe
    style E fill:#0f292e,stroke:#14b8a6,stroke-width:2px,color:#ccfbf1
    style F fill:#059669,stroke:#6ee7b7,stroke-width:2px,color:#ffffff
```

<img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif" width="100%" />

## 🖥️ Workbook Layers & Formula Matrix

| Architectural Layer | Worksheet Scope | Engineering Techniques | Core Excel Functions & Features |
| :--- | :--- | :--- | :--- |
| **01. Ingestion & Audit** | `Data` | Schema validation, null detection, and primary key verification across `9,800` records | `COUNTA()`, `COUNTBLANK()`, `ISNUMBER()` |
| **02. Data Sanitization & Feature Engineering** | `Data` *(Calculated Columns)* | String normalization, fulfillment turnaround (`Ship Date - Order Date`), and temporal extraction | `TRIM()`, `CLEAN()`, `YEAR()`, `TEXT()` |
| **03. Multi-Dimensional Pivot Engine** | `Pivot_Tables` | Decoupled cross-tabulations for Category, Region, Sub-Category, Segment, and YoY Trends | `PivotTables`, `Calculated Fields`, `Grouping` |
| **04. Executive BI Presentation** | `Dashboard` | Dynamic KPI scorecards, 6 synchronized visual charts, and 4-way cross-filtering slicers | `Slicers`, `Report Connections`, `GETPIVOTDATA()` |

<img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif" width="100%" />

## 📊 Executive KPIs & Strategic Insights

| Key Performance Indicator | Metric Value | Business Context & Analytical Takeaway |
| :--- | :--- | :--- |
| **Total Gross Revenue** | **`$2,261,537`** | Cumulative sales across `9,800` retail orders (`2015–2018`), peaking in `2018` (`$722,052`). |
| **Total Net Profit** | **`$282,535`** | `12.49%` overall net margin across all three product divisions. |
| **Top Revenue & Profit Category** | **`Technology`** | Drives **`36.6%`** of total revenue (`$827,456`) and **`50.9%`** of net profit (`$143,727`). |
| **Margin Optimization Alert** | **`Furniture`** | Generates `$728,659` (`32.2%` sales share) but yields only `$17,849` profit (`2.45%` margin) due to heavy discounting on *Tables* & *Bookcases*. |
| **Leading Territory** | **`West Region`** | Ranks #1 with **`$710,220`** (`31.4%` share), outperforming *East* (`$669,519`), *Central* (`$492,647`), and *South* (`$389,151`). |
| **Avg Fulfillment Velocity** | **`3.96 Days`** | Mean turnaround from `Order Date` to `Ship Date` across Standard, Second, First, and Same-Day shipping tiers. |

<img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif" width="100%" />

## 🔬 Analytical Methodology (Interactive Breakdown)

<details open>
  <summary><b>⚡ Phase 01 — ETL & Data Hygiene Pipeline</b></summary>
  <br/>
  <p>Before any aggregation occurs, raw records pass through strict normalization rules to prevent <code>#N/A</code> and <code>#VALUE!</code> propagation:</p>
  <ul>
    <li><b>Whitespace & Artifact Stripping:</b> Removed non-printable ASCII characters and leading/trailing spaces (<code>TRIM(CLEAN())</code>).</li>
    <li><b>Standardized Schema Formatting:</b> Enforced uniform date structures (<code>YYYY-MM-DD</code>) and standardized currency precision (<code>$#,##0.00</code>).</li>
    <li><b>Deduplication & Key Audit:</b> Verified unique transaction rows across <code>9,800</code> order records to guarantee accurate revenue and margin metrics.</li>
  </ul>
</details>

<details>
  <summary><b>⚙️ Phase 02 — Dynamic Formula & Pivot Engine</b></summary>
  <br/>
  <p>All analytical aggregations are isolated inside the dedicated <code>Pivot_Tables</code> worksheet to keep presentation decoupled from raw storage:</p>
  <ul>
    <li><b>Temporal Feature Extraction:</b> Derived <code>Order Year</code> and <code>Shipping Days</code> directly in the data model for trend and logistics tracking.</li>
    <li><b>Multi-Dimensional Cubes:</b> Built independent Pivot Tables analyzing <b>Sales by Category</b>, <b>Regional Performance</b>, <b>Top 10 Sub-Categories</b>, <b>Segment Share</b>, and <b>Ship Mode Velocity</b>.</li>
    <li><b>Dynamic KPI Linkage:</b> Connected executive scorecard tiles directly to summary pivot cells using dynamic cell references.</li>
  </ul>
</details>

<details>
  <summary><b>📊 Phase 03 — Executive UI & Visual Telemetry</b></summary>
  <br/>
  <p>The <code>Dashboard</code> sheet delivers an interactive, single-screen executive control center:</p>
  <ul>
    <li><b>4-Way Cross-Filtering Slicers:</b> Synchronized slicers for <code>Category</code>, <code>Region</code>, <code>Segment</code>, and <code>Year</code> linked across every chart and KPI card via <i>Report Connections</i>.</li>
    <li><b>6 High-Impact Visuals:</b> Combines KPI summary cards, yearly sales trend lines, regional bar comparisons, category donut charts, and top sub-category rankings.</li>
    <li><b>Clean Canvas Presentation:</b> Gridlines, formula bars, and unnecessary borders are hidden for a sleek, boardroom-ready interface.</li>
  </ul>
</details>

<img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif" width="100%" />

## 📈 Technical Proficiency & Competency Radar

```text
Data Cleaning & ETL Structuring       ████████████████████  100%
Dynamic Lookup & Date/Array Formulas  ████████████████████  100%
Multi-Dimensional Pivot Modeling      ███████████████████░   95%
Executive Dashboard & Slicer UI       ███████████████████░   95%
Profitability & Variance Analysis     ██████████████████░░   90%
```

<img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif" width="100%" />

## 🚀 Deployment & Usage Guide

### 01 — Prerequisites
* **Microsoft Excel 2021** or **Microsoft 365** *(Recommended for full dynamic array, slicer cache, and modern chart compatibility)*.

### 02 — Quickstart Execution
```bash
# Clone the repository to your local machine
git clone https://github.com/Dixit2307/Excel-Practical-Exam.git

# Navigate into the project directory
cd Excel-Practical-Exam
```

### 03 — Navigating the Workbook
1. Open **`DixitMaru_ExcelDeshboard.xlsx`** in Microsoft Excel.
2. Click **"Enable Content"** if prompted to activate dynamic Pivot caches.
3. Navigate directly to the **`Dashboard`** tab.
4. Click any button inside the **4 Interactive Slicers** (`Category`, `Region`, `Segment`, `Year`) to dynamically filter all KPI cards and charts *(Hold `Ctrl` to multi-select)*.

<br/>

<div align="center">

<!-- DARK EMERALD FOOTER WAVE -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:107c41,50:0b3b2c,100:040d12&height=120&section=footer&text=Crafted%20by%20Dixit%20Maru%20%E2%80%A2%20Data%20Analytics%20Portfolio&fontSize=16&fontColor=73b39c&fontAlignY=70&animation=fadeIn" width="100%" />

</div>
</div>
