<div align="center">

# 🔧 Predictive Maintenance System

> **End-to-end Machine Failure Prediction and Anomaly Detection using Machine Learning with an Interactive Streamlit Dashboard.**

<!-- Replace with your banner -->
![Project Banner](figures/ui_screenshots/banner.png)

![Python](https://img.shields.io/badge/Python-3.12-blue?logo=python)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-ML-orange?logo=scikitlearn)
![Streamlit](https://img.shields.io/badge/Streamlit-Dashboard-red?logo=streamlit)
![License](https://img.shields.io/badge/License-MIT-green)
![PRs Welcome](https://img.shields.io/badge/PRs-Welcome-brightgreen)
![Build](https://img.shields.io/badge/Build-Passing-success)

</div>

---

# 📖 Overview

Modern manufacturing industries generate thousands of machine sensor readings every day. Detecting failures only after they occur results in costly downtime, maintenance expenses, and production losses.

This project presents an **end-to-end Predictive Maintenance System** that combines supervised and unsupervised machine learning techniques to identify potential machine failures before they happen.

The application includes a complete data science workflow—from exploratory data analysis and feature engineering to model training and deployment through an interactive **Streamlit dashboard**.

---

# ✨ Key Features

- **🔍 Machine Failure Prediction** — Predicts the probability of machine failure using a Random Forest classification pipeline.
- **⚠️ Anomaly Detection** — Detects abnormal machine behavior using Isolation Forest before failures occur.
- **🧠 Feature Engineering Pipeline** — Automatically creates intelligent features to improve prediction performance.
- **📊 Interactive Dashboard** — Upload datasets, visualize sensor behavior, generate predictions, and download results.
- **📈 Industrial Data Visualization** — Explore distributions, correlations, trends, and sensor relationships.
- **📥 Export Predictions** — Download prediction results as CSV for further analysis or reporting.

---

# 🛠️ Tech Stack

| Category | Technology | Purpose |
|-----------|------------|----------|
| Programming Language | Python 3.12 | Core development |
| Machine Learning | Scikit-Learn | Classification & Anomaly Detection |
| Data Processing | Pandas | Data manipulation |
| Numerical Computing | NumPy | Mathematical operations |
| Visualization | Matplotlib | Charts and plots |
| Dashboard | Streamlit | Interactive web application |
| Model Serialization | Joblib | Save & load trained models |
| Notebook | Jupyter Notebook | EDA and model development |
| Version Control | Git & GitHub | Source code management |

---

# 📂 Project Structure

```text
Predictive_Maintenance_Project/
│
├── app.py
│
├── notebooks/
│   └── Predictive_Maintenance.ipynb
│
├── models/
│   ├── Final_Failure_model.pkl
│   ├── Isolation_Forest_Model.pkl
│   └── iso_features.json
│
├── data/
│   ├── raw/
│   │   └── sensor.csv
│   └── processed/
│       └── processed_data.csv
│
├── figures/
│   ├── boxplots/
│   ├── histograms/
│   ├── ui_screenshots/
│   │   ├── dashboard.png
│   │   ├── prediction_page.png
│   │   ├── visualization_page1.png
│   │   ├── visualization_page2.png
│   │   └── about_page.png
│   ├── correlation_heatmap.png
│   ├── machine_failure.png
│   ├── pairplot.png
│   └── scatterplot.png
│
├── requirements.txt
└── README.md
```

---

# 📸 Dashboard Preview

## Dashboard Overview

![Dashboard](figures/ui_screenshots/dashboard.png)

Displays:

- Dataset preview
- Data summary
- Column information
- Missing values

---

## Prediction Dashboard

![Prediction](figures/ui_screenshots/prediction_page.png)

Displays:

- Failure probability
- Failure prediction
- Anomaly score
- KPI metrics
- Prediction trend
- Downloadable prediction results

---

## Visualization Dashboard

### Sensor Distribution

![Visualization 1](figures/ui_screenshots/visualization_page1.png)

### Sensor Relationship

![Visualization 2](figures/ui_screenshots/visualization_page2.png)

Provides interactive visual analysis of:

- Temperature distribution
- RPM vs Torque relationship
- Sensor behavior
- Data exploration

---

## About Project

![About](figures/ui_screenshots/about_page.png)

Summarizes:

- Project objective
- Machine learning approach
- Feature engineering
- Dashboard functionality

---

# ⚙️ Machine Learning Workflow

```text
Raw Sensor Data
        │
        ▼
Data Cleaning
        │
        ▼
Feature Engineering
        │
        ▼
Random Forest Pipeline
        │
        ▼
Failure Probability Prediction
        │
        ▼
Isolation Forest
        │
        ▼
Anomaly Detection
        │
        ▼
Interactive Streamlit Dashboard
```

---

# 🚀 Getting Started

## Prerequisites

Ensure the following tools are installed:

- Python **3.12+**
- Git
- pip
- Jupyter Notebook (optional)
- Streamlit

---

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/yourusername/Predictive_Maintenance_Project.git

cd Predictive_Maintenance_Project
```

---

### 2. Create a virtual environment

```bash
python -m venv venv
```

Activate it:

**Windows**

```bash
venv\Scripts\activate
```

**Linux / macOS**

```bash
source venv/bin/activate
```

---

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

---

### 4. Configure Environment Variables (Optional)

If needed, create a `.env` file in the project root:

```env
MODEL_PATH=models/Final_Failure_model.pkl
ISO_MODEL_PATH=models/Isolation_Forest_Model.pkl
```

(Currently, this project does not require environment variables.)

---

### 5. Launch the application

```bash
streamlit run app.py
```

---

# 💡 Usage

### Workflow

1. Launch the Streamlit application.
2. Upload the processed sensor CSV dataset.
3. Navigate between dashboard pages.
4. Generate machine failure predictions.
5. Analyze anomalies and sensor trends.
6. Download prediction results.

---

## Example Command

```bash
streamlit run app.py
```

---

# 📊 Models Used

## Random Forest Classifier

Purpose:

- Predict machine failure probability

Outputs:

- Failure Probability
- Failure Prediction

---

## Isolation Forest

Purpose:

- Detect abnormal sensor behavior

Outputs:

- Anomaly Score
- Anomaly Flag

---

# 📈 Feature Engineering

Additional features created include:

- Temperature Difference
- Torque Speed
- Torque per RPM
- Absolute Z-score Features
- Tool Wear Category
- Temperature × Tool Wear Interaction

These engineered features improve the predictive capability of the machine learning model.

---

# 🗺️ Roadmap

## Completed

- [x] Exploratory Data Analysis
- [x] Machine Learning Pipeline
- [x] Interactive Streamlit Dashboard

## Planned Improvements

- [ ] Support prediction directly from raw sensor data
- [ ] Deploy application to Streamlit Cloud or AWS
- [ ] Add real-time IoT sensor streaming support

---

# 📋 Future Improvements

- Deep Learning (LSTM)
- Explainable AI (SHAP)
- Docker support
- CI/CD pipeline
- REST API with FastAPI
- Cloud deployment
- Live sensor monitoring

---

# 🤝 Contributing

Contributions are welcome.

If you'd like to contribute:

1. Fork the repository.
2. Create a feature branch.
3. Commit your changes.
4. Submit a Pull Request.

Please follow clean coding practices and include documentation for any significant changes.

---

# 📄 License

This project is licensed under the **MIT License**.

See the `LICENSE` file for more information.

---

# 👨‍💻 Author

**Muhammed Hijas**

Mechatronics Engineering Graduate  
Aspiring Data Scientist | Industrial AI | Machine Learning | Data Analytics

- LinkedIn: https://www.linkedin.com/in/muhammedhijas2004
- GitHub: https://github.com/yourusername

---

<div align="center">

⭐ If you found this project useful, consider giving it a star!

</div>
