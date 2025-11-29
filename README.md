# 🌍 Global COVID-19 Analysis Dashboard

## 📖 Overview

This project is a comprehensive **End-to-End Analytics Project** built using **Microsoft Power BI** to analyze the global COVID-19 pandemic. The objective was to transform complex raw data into a clear, interactive visual narrative that reveals infection trends, mortality rates, and the effectiveness of global responses (testing & vaccination) from **2020 to 2023**.

---

## 🎥 Project Demo

> Click the link below to watch a walkthrough of the dashboard:
> ![demo](covid.gif)

---

## 📂 Data Source

The dataset used in this project is sourced from **Our World in Data (OWID)**.

- **Dataset Link:** [Our World in Data (COVID-19 API)](https://docs.owid.io/projects/etl/api/covid/)

---

## 🛠️ Tools & Technologies

- **Microsoft Power BI:** Main tool for data visualization and dashboard construction.
- **Power Query (M Language):** For data cleaning, transformation, and ETL processes.
- **DAX (Data Analysis Expressions):** For building complex measures and time intelligence calculations.
- **Data Source:** Our World in Data (OWID) dataset.

---

## ⚙️ Workflow & Methodology

### 1️⃣ Data Transformation & ETL (Power Query)

The raw dataset required significant cleaning and was processed as follows:

- **Geographical Scoping:** Filtered out aggregate rows (e.g., "World", "Africa", "High Income") to prevent **double counting** and ensure accurate global totals.
- **Null Value Handling:**
  - Replaced `null` with `0` in cumulative and count columns (e.g., Cases, Deaths) to enable accurate aggregation.
  - Retained `null` values in rate/index columns (e.g., GDP, Median Age) to preserve accurate **average** calculations.
- **Data Logic Correction:** Implemented **Conditional Columns** to handle "Negative Values" in daily cases/deaths caused by administrative corrections in source data.
- **Time Frame Selection:** Restricted the analysis range from **01/01/2020 to 31/12/2023** to ensure data quality and relevance.

### 2️⃣ Data Modeling & DAX

Avoided implicit measures in favor of a dedicated measure table (`_Key Measures`) with advanced logic:

- **Time Intelligence:** Utilized `DATESINPERIOD` to calculate the **7-Day Rolling Average**, smoothing out daily data noise and visualizing accurate trend waves.
- **Iterators (SUMX):** Implemented `SUMX` combined with `MAX` to correctly calculate global cumulative totals (e.g., Total Tests) from country-level aggregates.
- **KPI Development:** Constructed key performance indicators including:
  - `Fatality Rate` (Severity indicator).
  - `Infection Rate` (Spread indicator).
  - `Fully Vaccinated %` (Immunity progress).

### 3️⃣ Visualization & Storytelling

Designed a professional **Dark Mode** dashboard with a strategic layout:

- **Executive Overview:** Features a dual-axis chart visualizing the **"Decoupling"** phenomenon (where cases surged while deaths remained low post-2022).
- **Interactivity:** Integrated dynamic **Slicers** for filtering by Country and Date range.
- **Hierarchy Adjustment:** Corrected X-axis visuals from `Date Hierarchy` to `Continuous Date` to reveal granular daily trends and waves.

---

## 💡 Key Insights

1. **The Decoupling Phenomenon:** The analysis visually confirms that in 2022 (Omicron wave), infection rates reached record highs while mortality rates remained comparatively low, highlighting the impact of global vaccination efforts.
2. **Geographical Distribution:** Identified the Top 5 most affected nations in terms of cases vs. deaths, revealing disparities in mortality rates.
3. **Data Integrity:** Validated official figures (e.g., **~773M cases**) as the confirmed baseline, while highlighting testing gaps via `Positivity Rate` analysis.

---

## 🚀 Skills Demonstrated

- **Advanced ETL:** Handling dirty data, negative values, and logical errors in Power Query.
- **DAX Mastery:** Writing complex measures involving Context Transition and Rolling Windows.
- **Data Storytelling:** Translating raw numbers into visual narratives that explain Cause & Effect.
- **UI/UX Design:** Creating intuitive, accessible, and aesthetically pleasing dark-themed reports.
- **Quality Assurance:** Rigorous cross-referencing of data against global standards to ensure accuracy.

---

## 👤 Author

**[Abdo mash]** - Data Analyst passionate about turning data into actionable insights.
