# Medical Insurance Cost Analysis (Pure Python)

## 📌 Project Overview
This project is a comprehensive, row-by-row exploratory data analysis (EDA) of a medical insurance dataset containing 1,338 records. The primary objective was to master foundational programming concepts by engineering an analytical engine **entirely from scratch** using base Python (**lists, strings, and dictionaries**) and conditional logic, rather than relying on high-level library abstractions. 

By systematically isolating and testing individual variables, this analysis uncovers the primary demographic and behavioral drivers behind healthcare pricing models.

---

## 🛠️ Core Concepts Mastered
* **Dynamic Data Routing:** Implemented index-based tracker loops (`range(len(df))`) to parse multidimensional data column-by-column without breaking structural integrity.
* **Complex Data Formatting:** Engineered string-slicing logic to dynamically generate two-letter regional shortcodes (e.g., `southwest` $\rightarrow$ `sw`).
* **Nested Dictionary Bucketing:** Constructed custom dictionary-of-lists matrices to separate continuous numerical data into discrete analytical categories.
* **Advanced Interaction Analysis:** Utilized string concatenation to evaluate "Double-Whammy" multi-variable compounding effects.

---

## 🔍 Key Analytical Insights

### 1. The "Double-Whammy" Interaction (Smoker Status + BMI)
While smoking and high BMI individually increase costs, evaluating them in tandem revealed a massive compounding multiplier effect:
* **Baseline (Non-Smoker + Not Obese):** **$7,977.03**
* **Obese Only (Non-Smoker):** **$8,842.69** *(Slight increase)*
* **Smoker Only (Not Obese):** **$21,363.22** *(Significant penalty)*
* **The Double-Whammy (Smoker + Obese):** **$41,557.99**

**Conclusion:** Insurance pricing models do not scale linearly. Having both risk factors causes charges to skyrocket by **over 5x** the baseline cost, proving a severe compounding financial penalty for high-risk profiles.

### 2. The Aging Timeline
By grouping individuals into progressive decade-based age brackets, a clear, predictable trend line emerged:
* **Ages 10–20:** $8,713.48
* **Ages 21–30:** $9,806.03
* **Ages 31–40:** $11,639.31
* **Ages 41–50:** $14,782.04
* **Ages 51–60:** $17,062.29
* **Ages 61–70:** $21,063.16

**Conclusion:** Medical charges scale linearly with age, predictably compounding by roughly **$1,000 to $3,000 per decade** of life.

### 3. Dependencies of Other Factors
* **Gender:** Showed a nominal gap, with males averaging **$13,956.75** and females averaging **$12,569.58**.
* **Children:** Yielded an uneven, non-linear distribution (costs peaked at 2–3 children but fell dramatically at 5), indicating that dependents are not a primary linear cost driver in this dataset.

---

harges[row_children].append(current_charge)
