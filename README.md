# Student Academic Performance & Attendance Analysis (Excel)

## 📌 Project Overview
Cleaned, sorted, and analyzed a dataset of 1,000+ student records across branches (CSE, AIDS, AIML, IT, ECE, Computer) and academic years (FY, SY, TY, BTech) to evaluate pass rates, attendance probabilities, and retention trends.

## 🖼️ Dashboard Preview
![Dashboard](your-screenshot-filename.png)

## 🛠️ Key Excel Techniques Used
* **Data Cleaning:** Removed duplicate `Student_ID` entries, standardized inconsistent text casing (e.g., `cse` vs. `CSE`, `pune` vs. `PUNE`), and handled missing `Marks` and contact details.
* **Formulas & Logic:** 
  * Categorized `PASS/FAIL` status and `Active / Graduated / Dropped Out` states.
  * Computed branch-wise pass percentages using `COUNTIFS` (e.g., `COUNTIFS(Branch, "AIDS", Status, "PASS") / COUNTIF(Branch, "AIDS")`).
* **Pivot Tables & Charts:** Aggregated student distribution across academic years (`FY`, `SY`, `TY`, `BTech`) and branches to build an interactive KPI dashboard.

## 📊 Key Insights
* **Branch-wise Performance:** Highlighted pass ratios and predicted increments across CSE (0.75), AIML (0.72), IT (0.70), and AIDS (0.69).
* **Retention & Attendance:** Linked student marks to attendance probability scores to identify dropout risks.
