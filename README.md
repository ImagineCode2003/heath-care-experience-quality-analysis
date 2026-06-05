# Patient Comfort and Healthcare Experience Analysis

## 📌 Project Overview
Patient comfort profoundly influences the overall quality of healthcare experiences. This data-driven research project analyzes how various physical, logistical, and interpersonal comfort factors impact absolute patient satisfaction. 

By evaluating a dataset of **452 patient response records**, this repository conducts exploratory data analysis (EDA), structural data cleaning, inferential statistical testing, and predictive machine learning models to identify exactly which core elements dictate a patient's overall assessment of a hospital visit.

---

## 🔬 Research Framework

### Research Statement
> "Patient comfort factors fundamentally determine the overall evaluation and quality of the healthcare experience."

### 🎯 Objective
To evaluate and measure how distinct comfort attributes (such as waiting times, hospital room environments, doctor communication protocols, and physical facility infrastructure) scale and affect baseline healthcare delivery satisfaction.

---

## 📊 Variable Breakdown

The analysis maps out structural interactions between a singular target outcome and an array of clinical operational infrastructure vectors:

| Variable Type | Variable Name in Dataset | Real-world Metric Represented |
| :--- | :--- | :--- |
| **Dependent Variable (Target)** | `satisfaction in RM` | **Overall healthcare experience quality rating** |
| **Independent Variables (Predictors)** | `Time waiting` / `Time of appointment` | Waiting and scheduling delays |
| | `Hygiene and cleaning` | Sanitary standards & maintenance |
| | `Communication with dr` / `Quality/experience dr.` | Doctor-patient dynamic & behavior |
| | `Exact diagnosis` | Clinical accuracy & diagnostic speed |
| | `hospital rooms quality` / `waiting rooms` | Physical environment comfort |
| | `lab services` / `avaliablity of drugs` | Secondary operational support features |
| | `parking, playing rooms, caffes` | Tertiary facility structures |
| | `Modern equipment` / `friendly health care workers` | Facility tier & personnel soft-skills |

---

## 🛠️ Tech Stack & Dependencies

The project is developed in **Python** using an isolated interactive environment. The core package setup includes:

*   **Data Wrangling:** `pandas`, `numpy`
*   **Visualizations:** `matplotlib`, `seaborn` (Styled via `whitegrid`)
*   **Statistical Analysis:** `scipy.stats` (`spearmanr` rank correlations, `kruskal`-Wallis H-test)
*   **Machine Learning Modeling:** `scikit-learn` (`LogisticRegression`, `RandomForestClassifier`)

---

## 📈 Analytical Pipeline & Workflow

The core codebase is separated into a sequential 6-stage data processing pipeline:
