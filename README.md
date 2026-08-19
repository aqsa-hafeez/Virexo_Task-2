# 📈 Virexo – Lead Conversion Prediction

A machine learning project that predicts which incoming leads are more likely to convert into paying customers, based on lead behavior and engagement signals.

> Built as part of **Virexo Innovations — AI & Machine Learning, Task 02 (Week 2)**

---

## 📌 Objective

Extend Week 1 machine learning skills by building a small predictive model that helps a digital business understand which incoming leads are more likely to convert.

---

## 🧰 Tech Stack

| Tool | Purpose |
|---|---|
| Python | Core language |
| Pandas / NumPy | Data handling & preprocessing |
| Scikit-learn | Model training & evaluation |
| Matplotlib / Seaborn | Data visualization |
| Jupyter / Google Colab | Development environment |

---

## 📂 Repository Structure

```
├── Virexo_Lead_Conversion_Prediction.ipynb   # Main notebook (full pipeline)
├── lead_conversion_dataset.csv               # Generated dataset
└── README.md                                 # Project documentation
```

---

## 📊 Dataset

**Source:** Synthetic/dummy dataset created specifically for this task — no public dataset was used.

250 synthetic leads with the following features:

| Column | Description |
|---|---|
| `age_group` | Lead's age bracket (18-25, 26-35, 36-45, 46-60) |
| `service_interest` | Service the lead inquired about |
| `previous_interaction` | Whether the lead interacted with the business before (Yes/No) |
| `response_time_hours` | Hours taken to respond to first contact |
| `engagement_level` | Website/email engagement score (1–10) |
| `converted` | Target — `1 = Converted`, `0 = Not Converted` |

The target was generated from a weighted combination of the features (engagement level, response time, previous interaction, age group) plus random noise, to mimic real-world lead behavior rather than a clean linear rule.

---

## ⚙️ How It Works

1. **Data Generation** — Synthetic lead dataset created with realistic distributions.
2. **Data Cleaning & Preprocessing** — Checked for missing values, encoded categorical features (age group, service interest, previous interaction).
3. **Exploratory Data Analysis** — Three visualizations exploring conversion rate by previous interaction, engagement vs. response time, and conversion rate by service interest.
4. **Feature & Target Selection** — Selected relevant features and defined the `converted` target variable.
5. **Train/Test Split** — 80% training, 20% testing, stratified to preserve class balance.
6. **Feature Scaling** — Applied `StandardScaler` for the Logistic Regression model.
7. **Model Training** — Trained a **Logistic Regression** classifier.
8. **Evaluation** — Assessed using accuracy, precision, recall, F1-score, and a confusion matrix.
9. **Example Prediction** — Ran the model on one custom example lead with a plain-English business interpretation.

---

## 📈 Results

Model performance is reported using:
- ✅ Accuracy
- ✅ Precision
- ✅ Recall
- ✅ F1-score
- ✅ Confusion Matrix

(Exact values are shown when the notebook is run — see notebook output.)

**Example business interpretation:** A lead with prior interaction, a fast response time, and high engagement is predicted as *likely to convert*, suggesting sales teams should prioritize outreach to leads with similar profiles.

---

## 🚀 How to Run

### Option 1: Google Colab (recommended)
1. Open [Google Colab](https://colab.research.google.com/).
2. Upload `Virexo_Lead_Conversion_Prediction.ipynb`.
3. Click **Runtime → Run all**.

### Option 2: Local Jupyter Notebook
```bash
git clone https://github.com/<your-username>/virexo-lead-conversion-prediction.git
cd virexo-lead-conversion-prediction
pip install pandas numpy scikit-learn matplotlib seaborn jupyter
jupyter notebook Virexo_Lead_Conversion_Prediction.ipynb
```

---

## ⚠️ Limitations & Assumptions

- Uses a small, **synthetically generated** dataset — not real business data.
- Sample size (250 leads) is enough to demonstrate the pipeline but too small for robust real-world generalization.
- Simplified feature set — real lead-scoring systems typically include more signals (lead source, marketing channel, company size, budget, etc.).
- **This model is for educational/demonstration purposes only and is not production-ready.** It has not been validated on real-world data and would require significantly more data, testing, and business validation before deployment.

---
