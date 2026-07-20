
# Regulatory Risk Intelligence Dashboard
> An automated data pipeline and visual intelligence tool that transforms unstructured RBI enforcement press releases into actionable risk insights & interactive risk dashboard.
>
> ![Dashboard Preview](visuals/dashboard.png)

## Table of Contents
1. [Project Overview](#1-project-overview)
2. [Objectives](#2-objectives)
3. [Project Scope & Tools](#3-project-scope--tools)
4. [Data Workflow](#4-data-workflow)
5. [Key Insights](#5-key-insights)
6. [Deliverables](#6-deliverables)
7. [Author](#7-author)

---

## 1. Project Overview

**Context:** Financial institutions in India must monitor Reserve Bank of India (RBI) enforcement actions closely to manage compliance risks and avoid massive penalties.

**Problem Statement:** The RBI publishes its penalty actions as unstructured text inside PDF press releases. Because this data is locked in static text blocks, compliance teams cannot easily track historical trends, calculate industry averages, or spot frequent offenders.

**Approach:** I built an automated end-to-end pipeline using Python (`pdfplumber` & `re`) to extract unstructured PDF text into a structured dataset, cleaned and converted the currency types using Power Query, and built an intuitive, brand-aligned dashboard in Power BI.

**Outcome:** A fully interactive dashboard that transforms raw text releases into structured analytical KPIs, tracking over 115 fined entities and ₹2.10 Crore in total penalties.

---

## 2. Objectives

- **Primary Objective:** Build a repeatable, automated pipeline to parse unstructured compliance data into a structured format.
- **Secondary Objective 1:** Standardize mixed text/currency formats (e.g., matching "lakh" vs. raw numbers) into a single calculable numeric metric.
- **Secondary Objective 2:** Design a professional dashboard that visually highlights enforcement trends over time and identifies top penalized organizations.

---

## 3. Project Scope & Tools

### Scope
- **In Scope:** RBI enforcement action press releases up to mid-2026. Analysis covers entity names, penalty amounts, and monthly enforcement tempos.
- **Out of Scope:** The specific clause-by-clause regulatory section violations (e.g., Banking Regulation Act sections) were excluded to focus purely on high-level financial risk metrics.

### Tools & Technologies
- **Data Ingestion & Processing:** Python (Google Colab, Pandas, Regex, Pdfplumber)
- **Data Transformation:** Power Query (Power BI)
- **Data Visualization:** Power BI Desktop (Using official RBI-inspired Navy Blue `#205DB1` and Gold `#923F17` color aesthetics)

---

## 4. Data Workflow

1. **Source:** Unstructured PDF press releases fetched from the official database.
2. **Ingestion:** Parsed locally in Google Colab using `pdfplumber` to extract strings.
3. **Cleaning:** Fixed regular expression spillovers (e.g., removing trailing text like *"The Reserve Bank of India (RBI) has"*).
4. **Transformation:** Wrote a Power Query custom column conditional block to handle text variations and convert Lakh/Crore scales into pure, calculated integers.
5. **Visualization:** Built interactive line charts, Top-N horizontal bar charts, and KPI cards.

---

## 5. Key Insights

- **Insight 1: Enforcement Tempos Spike Seasonally:** The line chart reveals massive visual surges in regulatory penalties during mid-year months (specifically June and July), signaling periods of aggressive regulatory audits.
- **Insight 2: Co-operative Sector Dominance:** While public commercial banks dominate news headlines, the horizontal bar chart shows that Urban Co-operative Banks represent the highest frequency of total enforcement counts.
- **Insight 3: Post-Sale Risk Visibility:** Aggregating data into clean metric totals instantly allows risk officers to see that total penalties scale to over ₹2.10 Crore across 115 distinct banks.

---

## 6. Deliverables

| Deliverable | Description | Location |
|-------------|-------------|----------|
| Python Scraper Script | Google Colab code running regular expressions for extraction. | `/notebooks/` |
| Processed Dataset | Cleaned CSV containing structured columns. | `/data/` |
| Power BI File | The complete `.pbix` dashboard dashboard file. | `/reports/` |
| Visual Portfolio Shot | Full-resolution screenshot of the final dashboard tool. | `/visuals/` |

---

## 7. Author

**Priyanshu Sharma**  
*Data Analyst*

- https://www.linkedin.com/in/its-priyanshu-sharma
- https://github.com/itsPRIYANSHUUU
- https://www.priyanshuuu.in/

  
