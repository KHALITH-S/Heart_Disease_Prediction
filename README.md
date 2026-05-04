🧠 Chronic Kidney Disease Classification


📌 Project Overview:
This project focuses on predicting Chronic Kidney Disease (CKD) using machine learning techniques. The dataset is preprocessed, cleaned, and analyzed to build a classification model that can identify whether a patient has kidney disease or not.

🎯 Objective
Clean and preprocess medical dataset
Handle missing values effectively
Convert data types correctly
Perform exploratory data analysis (EDA)
Build a classification model for prediction


📂 Dataset
Dataset used: kidney_disease.csv
Contains medical attributes such as:
Age
Blood Pressure
Specific Gravity
Albumin
Sugar
Hemoglobin
Serum Creatinine
And more...


⚙️ Technologies Used
Python
NumPy
Pandas
Matplotlib
Seaborn
Jupyter Notebook


🔄 Data Preprocessing Steps
1. Column Renaming
Renamed columns for better readability
2. Handling Incorrect Data Types
Converted object-type columns to numeric:
packed_cell_volume
white_blood_cell_count
red_blood_cell_count
3. Handling Missing Values
Numerical columns → filled using mean
Categorical columns → filled using mode
4. Cleaning Data
Removed unwanted spaces using string strip
Checked dataset structure using .info() and .describe()


📊 Exploratory Data Analysis (EDA)
Checked distribution of features
Identified missing values
Visualized relationships using plots


🧪 Model Building
(Add this section if you trained a model, otherwise keep as placeholder)

Classification algorithm used: (e.g., Logistic Regression / Decision Tree / Random Forest)
Split dataset into training and testing
Evaluated model performance using accuracy and metrics
