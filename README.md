# Synthetic Health & Lifestyle Analysis

An exploratory data analysis (EDA) project examining how demographic, physical, and everyday lifestyle habits—such as diet quality, exercise frequency, sleep duration, smoking, alcohol consumption, and stress levels—interact to influence Body Mass Index (BMI) and chronic disease prevalence.

---

## 📌 Problem Definition & Objectives

Healthcare organizations and wellness platforms collect vast amounts of individual health data, yet identifying how daily habits interact to influence chronic diseases requires structured analysis[cite: 1].

**Key Objectives:**
- Analyze demographic patterns across age and gender groups[cite: 1].
- Evaluate physical health metrics such as height, weight, and Body Mass Index (BMI)[cite: 1].
- Examine the impact of lifestyle habits (smoking, alcohol consumption, diet quality, and exercise frequency) on overall health[cite: 1].
- Explore relationships between stress levels, sleep duration, and chronic disease prevalence[cite: 1].
- Compare health and behavioral indicators between individuals with and without chronic conditions[cite: 1].
- Provide data-driven insights to support preventive healthcare and wellness recommendations[cite: 1].

---

## 📊 Dataset Overview

- **Dataset:** Synthetic Health and Lifestyle Dataset (Kaggle)[cite: 1]
- **File Name:** `synthetic_health_lifestyle_dataset.csv`[cite: 1]
- **Raw Dimensions:** 7,500 rows × 13 columns[cite: 1]
- **Cleaned Dimensions:** 7,500 rows × 18 columns (0 missing values, 0 duplicates)[cite: 1]
- **Domain:** Healthcare Analytics / Lifestyle & Preventive Wellness Analysis[cite: 1]

### Feature Categories
| Category | Columns |
| :--- | :--- |
| **Identifier** | `ID` |
| **Demographics** | `Age`, `Gender` |
| **Physical Metrics** | `Height_cm`, `Weight_kg`, `BMI` |
| **Lifestyle Habits** | `Smoker`, `Exercise_Freq`, `Diet_Quality`, `Alcohol_Consumption` |
| **Well-being & Recovery** | `Stress_Level`, `Sleep_Hours` |
| **Health Outcome** | `Chronic_Disease`[cite: 1] |

---

## 🧹 Data Cleaning & Pre-processing

1. **Handling Missing Values:** Replaced 3,771 missing values (`1,879` in `Exercise_Freq` and `1,892` in `Alcohol_Consumption`) with `'None'`[cite: 1].
2. **Duplicate Removal:** Checked for duplicate rows (`0` duplicates found)[cite: 1].
3. **Formatting:** Trimmed extra leading and trailing whitespaces across all categorical text columns[cite: 1].
4. **Feature Engineering (Derived Columns):**
   - `BMI_Category`: `Underweight` (<18.5), `Normal` (18.5–24.9), `Overweight` (25.0–29.9), `Obese` (≥30.0)[cite: 1].
   - `Age_Group`: `18-29 (Young Adult)`, `30-44 (Adult)`, `45-59 (Middle-Aged)`, `60+ (Senior)`[cite: 1].
   - `Sleep_Category`: `Insufficient (<6h)`, `Optimal (6-8h)`, `Excessive (>8h)`[cite: 1].
5. **Binary Encoding:** Converted `Smoker` and `Chronic_Disease` (`Yes`/`No`) into numerical columns (`Smoker_Encoded` and `Chronic_Disease_Encoded` as `1`/`0`) for statistical analysis[cite: 1].

---

## 📈 Exploratory Data Analysis (EDA)

The notebook conducts visualizations across three stages using **Matplotlib**, **Seaborn**, and **Plotly**:
- **Univariate Analysis:** Distributions of Age (18–69 yrs, mean 43.7 yrs), BMI (mean 26.0 kg/m²), Gender (~33% each across Male, Female, Other), BMI & Sleep Categories, Stress Levels (mean 5.59), and Chronic Disease prevalence[cite: 1].
- **Bivariate Analysis:** Chronic disease rates across Age Groups, BMI Categories, and behavioral factors (smoking, exercise, diet quality, alcohol consumption)[cite: 1].
- **Multivariate Analysis:** Combined interactions across multiple health and lifestyle attributes[cite: 1].

