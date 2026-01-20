# Aadhaar Pulse: Migration Intelligence & Integrity Shield 🛡️🇮🇳

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![Library](https://img.shields.io/badge/Library-Pandas%20%7C%20Prophet%20%7C%20GeoPandas-orange)
![Status](https://img.shields.io/badge/Hackathon-UIDAI%202026-green)
![License](https://img.shields.io/badge/License-MIT-lightgrey)

> **Unlocking Societal Trends & Securing the System via Data Fusion & Predictive AI.**

---

## 📖 Overview
**Aadhaar Pulse** is a dual-engine analytics framework developed for the **UIDAI Hackathon 2026**. By fusing Demographic, Biometric, and Enrolment datasets, this project addresses two critical challenges:
1.  **Societal Trends:** Identifying real-time workforce migration patterns to aid urban planning.
2.  **System Integrity:** Detecting and predicting fraudulent enrolment anomalies using Statistical Process Control (SPC) and Machine Learning.

---

## 🚩 Problem Statements addressed

### 1. The Societal Gap (Migration)
Internal migration in India is fluid and hard to track. Census data is decadal, leaving administrators blind to real-time population shifts.
*   **Solution:** We derived a **"Migration Score"** proxy by correlating adult address updates against child enrolments.

### 2. The Integrity Gap (Fraud)
The enrolment ecosystem is vulnerable to operator-driven anomalies (e.g., batch update fraud).
*   **Solution:** We built an **"Integrity Shield"** using Rolling Z-Scores and Time-Series Forecasting to auto-flag high-risk events.

---

## ⚙️ Methodology & Architecture

### 1. Data Fusion Strategy (The Master Dataset)
We unified three disparate logs into a **Single Source of Truth** (~2.9 Million Rows):
*   **Demographic Data:** Proxy for address changes.
*   **Enrolment Data:** Proxy for new residents/births.
*   **Biometric Data:** Proxy for update activity.
*   **Technique:** Multi-key `Outer Join` on `[Date, District, Pincode]` to ensure zero data loss.

### 2. Algorithms Used

#### A. Migration Engine
$$Migration Score = \frac{\text{Adult Demographic Updates (18+)}}{\text{Child Enrolments (0-5)} + 1}$$
*   **Logic:** High adult movement + Low family formation = **Inward Workforce Migration**.

#### B. Integrity Shield (Anomaly Detection)
*   **Technique:** Rolling Statistical Process Control.
*   **Threshold:** `Z-Score > 2` AND `Daily Volume > 50`.
*   **Logic:** Flags days where biometric update volume deviates significantly from the district's 7-day moving average.

#### C. Predictive Intelligence
*   **Model:** **Facebook Prophet**.
*   **Goal:** Forecast future enrolment demand and detect deviations from the saturation trend.

---

## 📊 Key Insights & Visuals

### 1. Societal Trends: Identifying Economic Engines
The model correctly identified **Pune** and **Thane** as the highest migration hubs, validating the logic against real-world industrial data.

![Migration Map](images/migration_map.png)
*(Spatial Distribution of Migration Scores)*

### 2. System Integrity: The "Smoking Gun"
The system detected **3,268 potential fraud events**.
*   **Case Study:** **Warangal** recorded a massive spike of **5,997 updates** on July 1st, 2025 (Z-Score: 2.03), indicating a likely batch-update fraud.
*   **Case Study:** **Nashik** recorded **7,125 updates** on Oct 30, 2025.

![Anomaly Plot](images/anomaly_plot.png)
*(Automated Anomaly Detection showing Red Flagged Spikes)*

### 3. Future Forecasting
Prophet predicts a downward trend in Adult Enrolments, indicating system saturation. Any future spikes against this trend are high-probability anomalies.

![Prophet Forecast](images/prophet_forecast.png)

---

## 🛠️ Tech Stack
*   **Core:** Python 3.10
*   **Data Manipulation:** Pandas, NumPy
*   **Visualization:** Seaborn, Matplotlib
*   **Geospatial:** GeoPandas (Census Shapefiles)
*   **Machine Learning:** Facebook Prophet (Time-series forecasting)

---

## 🚀 How to Run the Project

1.  **Clone the Repository**
    ```bash
    git clone https://github.com/your-username/aadhaar-pulse.git
    cd aadhaar-pulse
    ```

2.  **Install Dependencies**
    ```bash
    pip install pandas numpy matplotlib seaborn geopandas prophet
    ```

3.  **Data Setup**
    *   Place the UIDAI `.csv` files in the `data/raw/` folder.
    *   Ensure the 2011 Census Shapefiles are in `data/geo/`.

4.  **Run the Analysis**
    *   Open the Jupyter Notebook:
    ```bash
    jupyter notebook notebooks/Aadhaar_Pulse_Analysis.ipynb
    ```

---

## 📂 Repository Structure
