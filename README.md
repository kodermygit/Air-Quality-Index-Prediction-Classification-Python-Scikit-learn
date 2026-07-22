\# 🌍 Air Quality Index (AQI) Prediction \& Classification using Machine Learning



\## 📌 Project Overview



This project focuses on analyzing air pollution data and building Machine Learning models to:



\* Predict the \*\*Air Quality Index (AQI)\*\* using \*\*Linear Regression\*\*.

\* Classify AQI into predefined air quality categories using \*\*Support Vector Machine (SVM)\*\*.



The project demonstrates a complete Machine Learning workflow, including data preprocessing, feature engineering, model training, evaluation, and visualization.



\---



\## 🎯 Objectives



\* Predict AQI as a continuous numerical value.

\* Classify AQI into different air quality categories.

\* Analyze relationships between air pollutants and AQI.

\* Evaluate regression and classification model performance using standard metrics.



\---



\## 📂 Dataset



\*\*Dataset:\*\* Air Quality Data in India (Kaggle)



The dataset contains daily air quality measurements collected from multiple Indian cities.



\### Features Used



\* PM2.5

\* PM10

\* NO

\* NO₂

\* NOx

\* NH₃

\* CO

\* SO₂

\* O₃



\### Target Variables



\*\*Regression\*\*



\* AQI



\*\*Classification\*\*



\* AQI\_Bucket



Categories include:



\* Good

\* Satisfactory

\* Moderate

\* Poor

\* Very Poor

\* Severe



\---



\## 🛠️ Technologies Used



\* Python

\* Jupyter Notebook

\* Pandas

\* NumPy

\* Matplotlib

\* Seaborn

\* Scikit-learn



\---



\## 📊 Machine Learning Workflow



\### 1. Data Collection



\* Loaded the Air Quality dataset using Pandas.



\### 2. Data Preprocessing



\* Removed rows with missing AQI values.

\* Selected important pollutant features.

\* Filled missing feature values using the median.



\### 3. Exploratory Data Analysis (EDA)



\* Correlation Heatmap

\* Data Inspection

\* Missing Value Analysis



\### 4. Regression Model



\*\*Algorithm Used\*\*



\* Linear Regression



\*\*Evaluation Metrics\*\*



\* Mean Absolute Error (MAE)

\* Root Mean Squared Error (RMSE)

\* R² Score



\---



\### 5. Classification Model



\*\*Algorithm Used\*\*



\* Support Vector Machine (SVM)



\*\*Preprocessing\*\*



\* Label Encoding

\* Standard Scaling



\*\*Evaluation Metrics\*\*



\* Accuracy

\* Precision

\* Recall

\* F1-Score

\* Confusion Matrix



\---



\## 📈 Model Performance



\### Linear Regression



| Metric   | Value |

| -------- | ----: |

| MAE      | 31.18 |

| RMSE     | 59.44 |

| R² Score | 0.807 |



\---



\### SVM Classification



| Metric   |  Value |

| -------- | -----: |

| Accuracy | 77.00% |



\---



\## 📉 Visualizations



The project includes:



\* Correlation Heatmap

\* Confusion Matrix

\* Actual vs Predicted Comparison

\* Classification Report



\---



\## 📁 Project Structure



```text

AQI\\\\\\\_Project/

│

├── city\\\\\\\_day.csv

├── AQI\\\\\\\_Prediction.ipynb

├── README.md

└── requirements.txt

```



\---



\## 🚀 How to Run



\### Clone the Repository



```bash

git clone https://github.com/kodermygit/Air-Quality-Index-Prediction-Classification-Python-Scikit-learn.git

```



\### Navigate to the Project



```bash

cd <repository-name>

```



\### Install Dependencies



```bash

pip install -r requirements.txt

```



\### Launch Jupyter Notebook



```bash

jupyter notebook

```



Open:



```

AQI\\\\\\\_Prediction.ipynb

```



Run all cells sequentially.



\---



\## 📚 Key Learning Outcomes



\* Data preprocessing and missing value handling

\* Exploratory Data Analysis (EDA)

\* Feature selection

\* Regression using Linear Regression

\* Classification using Support Vector Machine (SVM)

\* Model evaluation using MAE, RMSE, R², Accuracy, Precision, Recall, and F1-Score

\* Data visualization using Matplotlib and Seaborn



\---



\## Future Improvements



\* Hyperparameter tuning using GridSearchCV

\* Cross-validation for robust model evaluation

\* Compare additional algorithms such as Random Forest, XGBoost, and LightGBM

\* Deploy the trained model as a web application using Flask or Streamlit

\* Integrate real-time AQI data from public APIs



\---



\## Author



\*\*Ranjan Kumar\*\*



\* B.Tech in Computer Science

\* Machine Learning \& Data Analytics Enthusiast

\* Java | Python | SQL | Spring Boot | Docker | Machine Learning

