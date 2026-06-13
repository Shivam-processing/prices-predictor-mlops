# End-to-End MLOps Pipeline: House Price Prediction

## 📌 Project Overview
This project is an end-to-end machine learning pipeline that predicts housing prices. Rather than a simple Jupyter Notebook, this project is structured using production-grade **Object-Oriented Programming (OOP)** design patterns (Factory, Strategy, and Template) and integrates **MLOps** practices for orchestration, experiment tracking, and continuous deployment.

## 🛠️ Tech Stack
* **Core ML:** Python, Scikit-Learn, Pandas, NumPy, Seaborn
* **MLOps & Orchestration:** ZenML, MLflow
* **Design Patterns:** Factory (Data Ingestion), Strategy (Feature Engineering/EDA), Template (Missing Value Analysis)

## 🏗️ System Architecture
1. **Data Ingestion:** Automated unzipping and loading of real estate data using Factory patterns.
2. **Exploratory Data Analysis (EDA):** Univariate, bivariate, and multivariate analysis.
3. **Feature Engineering & Processing:** Log transformations, outlier handling (Z-score, IQR), and missing value imputation.
4. **Model Training & Tracking:** Scikit-Learn pipelines tracked automatically via **MLflow** autologging.
5. **Continuous Deployment:** Automated model serving and API endpoint generation using ZenML and MLflow deployment steps.

## 🚀 How to Run Locally
1. Clone the repository: `git clone https://github.com/yourusername/your-repo-name.git`
2. Install dependencies: `pip install -r requirements.txt`
3. Setup ZenML and MLflow:
   ```bash
   zenml init
   zenml integration install mlflow -y
   zenml experiment-tracker register mlflow_tracker --flavor=mlflow
   zenml model-deployer register mlflow_deployer --flavor=mlflow
   zenml stack register local-mlflow-stack -a default -o default -d mlflow_deployer -e mlflow_tracker --set