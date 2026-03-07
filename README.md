# 🏥 Assignment: Disease Diagnosis & Profiling Dashboard

## 🎯 Objective

Design and develop a **Disease Diagnosis & Profiling Dashboard (Frontend + API Integration Ready)** based on a Random Forest Machine Learning model.

The backend ML script performs:

* Data preprocessing
* Model training (RandomForestClassifier)
* Model evaluation
* Feature importance extraction
* Risk prediction for new patients

Your task is to design a professional dashboard UI that consumes backend APIs and displays model insights clearly.

---

# 📌 Part 1: Dashboard Layout Design (Frontend)

## 🔷 Overall Layout Structure

```
------------------------------------------------------------
| Disease Diagnosis & Profiling Dashboard                  |
------------------------------------------------------------
| Patient Input Panel | Risk Prediction Card               |
------------------------------------------------------------
| Model Performance KPI Cards                              |
------------------------------------------------------------
| Confusion Matrix | Classification Report                 |
------------------------------------------------------------
| Feature Importance | Risk Distribution Chart             |
------------------------------------------------------------
| Patient Risk Profiling (Gauge / Radar / Vitals Cards)    |
------------------------------------------------------------
```

---

# 🧩 Section-Wise Implementation Requirements

## 1️⃣ Dashboard Header

Include:

* Dashboard Title
* Model Name Badge (RandomForestClassifier)
* Dataset Name
* Date/Session Info
* Optional Dark Mode Toggle

---

## 2️⃣ Patient Input & Live Prediction Section

### A. Patient Input Form

Include the following fields:

* Age (Number)
* Gender (Dropdown: Male/Female)
* Blood Pressure
* Glucose
* Cholesterol
* BMI
* Predict Button

### B. Risk Prediction Result Card

Display dynamically:

* HIGH RISK (Red Card)
* LOW RISK (Green Card)
* Optional: Probability Score

---

## 3️⃣ Model Performance KPI Cards

Display the following metrics:

* Accuracy
* Precision
* Recall
* F1 Score
* Total Test Samples

Each metric should be displayed inside Bootstrap cards.

---

## 4️⃣ Confusion Matrix Section

Display a 2x2 confusion matrix as:

* Heatmap OR
* Styled grid OR
* Chart visualization

Label axes properly:

* Actual Positive / Negative
* Predicted Positive / Negative

---

## 5️⃣ Classification Report Section

Display a table containing:

* Class
* Precision
* Recall
* F1-score
* Support

Include:

* Class 0
* Class 1
* Macro Average
* Weighted Average

---

## 6️⃣ Feature Importance Section

Display feature importance values from RandomForest model.

Recommended:

* Horizontal Bar Chart

Features:

* Age
* Gender
* Blood Pressure
* Glucose
* Cholesterol
* BMI

---

## 7️⃣ Risk Distribution Visualization

Display dataset class distribution:

* High Risk count
* Low Risk count
* Percentage values

Recommended charts:

* Donut Chart
* Pie Chart
* Bar Chart

---

## 8️⃣ Patient Risk Profiling Section (Advanced)

Choose one:

* Radar Chart (show patient metrics)
* Gauge Chart (show risk probability)
* Vital Cards (display numeric values visually)

---

# 🎨 Design Requirements

* Use Bootstrap 5 for layout
* Use Chart.js (or similar library) for visualizations
* Separate JS into external file
* Responsive design required
* Proper color coding:

  * High Risk → Red
  * Low Risk → Green
  * Accuracy → Blue
  * Warning metrics → Orange

---

# 📡 Part 2: Backend API Endpoints (To Be Integrated)

Students must design frontend assuming the following APIs exist.

## 🔷 Model Metadata

* GET /api/model/info
* GET /api/model/status

## 🔷 Model Performance

* GET /api/model/metrics
* GET /api/model/confusion-matrix
* GET /api/model/classification-report

## 🔷 Model Interpretability

* GET /api/model/feature-importance

## 🔷 Dataset Profiling

* GET /api/data/class-distribution
* GET /api/data/summary

## 🔷 Prediction

* POST /api/predict
* POST /api/predict-probability (optional)

---

# 🧠 Technical Expectations

Students should demonstrate:

* Proper dashboard sectioning
* Clean UI layout
* Data visualization understanding
* REST API integration readiness
* Separation of concerns (HTML, CSS, JS)
* Explainable AI representation

---

# 🎓 Viva Questions Preparation

Be prepared to explain:

1. Why separate prediction and evaluation endpoints?
2. Why feature importance is important in healthcare ML?
3. Difference between confusion matrix and classification report?
4. Why normalization is required before model training?
5. How frontend communicates with backend APIs?

---

# 📦 Submission Requirements

Submit:

* index.html
* style.css
* dashboard.js
* Screenshots of dashboard
* Short report (2–3 pages) explaining design decisions

---

# 🏁 Evaluation Criteria

| Criteria                  | Marks |
| ------------------------- | ----- |
| UI Design Quality         | 20    |
| Proper Section Layout     | 15    |
| Data Visualization        | 20    |
| API Integration Readiness | 15    |
| Code Structure            | 15    |
| Viva Performance          | 15    |

Total: 100 Marks

---

# 🚀 Bonus (Optional)

* Add export to PDF feature
* Add prediction history table
* Add model retrain button (UI only)
* Add Dark Mode toggle

---

**End of Assignment**
