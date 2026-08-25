# Heart Disease Data Analysis ❤️

Exploratory Data Analysis (EDA) of a heart disease dataset. This project
performs statistical and visual analysis of patient characteristics to uncover
patterns and correlations related to heart health.

## 📊 About the Data

- **Dataset:** `heart.csv` (303 rows × 14 columns)
- **Fields:** age, sex, chest pain type, resting blood pressure, cholesterol,
  fasting blood sugar, ECG results, max heart rate, exercise-induced angina,
  ST depression, ST slope, major vessels, thallium test, and target.

| Column      | Description |
|-------------|-------------|
| `age`       | Patient age (years) |
| `sex`       | Gender (0: male, 1: female) |
| `cp`        | Chest pain type (0–3) |
| `trestbps`  | Resting blood pressure (mmHg) |
| `chol`      | Serum cholesterol (mg/dl) |
| `fbs`       | Fasting blood sugar (>120 mg/dl) |
| `restecg`   | Resting ECG results |
| `thalach`   | Max heart rate in stress test |
| `exang`     | Exercise-induced angina |
| `oldpeak`   | ST depression induced by exercise |
| `slope`     | ST segment slope |
| `ca`        | Number of major vessels (0–4) |
| `thal`      | Thallium stress test result |
| `target`    | Heart disease status (0: no, 1: yes) |

See `Explain_Heart_Data.pdf` for a full description of each field.

## 🧰 Tech Stack

- Python 3
- pandas, numpy
- matplotlib, seaborn

## 🔍 What This Project Does

- Data loading and exploration (no missing values; one duplicate row found).
- Visual distribution analysis of each variable (histograms, bar charts,
  pie charts).
- Correlation analysis between variables (e.g., age vs. blood pressure,
  cholesterol vs. age, ST depression vs. resting blood pressure).

## 💡 Key Findings

- **Gender & age:** 68% of the sample are female, 32% male; most patients are
  aged 50–65.
- **Blood pressure:** no clear direct relationship with age; most patients have
  high blood pressure.
- **Cholesterol:** most patients have high cholesterol, which tends to rise with
  age (though not an absolute rule).
- **Cardiac tests:**
  - Many patients show abnormal ECG results.
  - 33% experienced exercise-induced angina.
  - 58% have no blocked major vessels.
  - 55% show a "reversible defect" in the thallium test (possible ischemia).
