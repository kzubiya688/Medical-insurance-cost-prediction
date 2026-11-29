
# 🏥 Medical Insurance Cost Prediction

A Machine Learning project that predicts the annual medical insurance charges of an individual based on personal and health-related factors such as age, BMI, smoking status, gender, number of children, and region.

The project uses **Multiple Linear Regression** to estimate insurance costs and is deployed using **Streamlit**.

## 📌 Project Overview

Medical insurance costs vary depending on several factors, including age, body mass index (BMI), lifestyle, and geographic location.

The objective of this project is to build a machine learning model that analyzes these factors and predicts the estimated yearly medical insurance charges.

This project demonstrates the complete machine learning workflow, from data preprocessing and model training to evaluation and deployment.

## 📊 Dataset

The dataset contains information about individuals and their medical insurance charges.

- Total records: 1,338
- Total columns: 7
- Missing values: None
- Duplicate records removed: 1
- Final records: 1,337

### Features

| Feature | Description |
|---|---|
| Age | Age of the individual |
| Sex | Gender of the individual |
| BMI | Body Mass Index |
| Children | Number of dependent children |
| Smoker | Smoking status |
| Region | Residential region |
| Charges | Annual medical insurance cost (target variable) |

## ⚙️ Data Preprocessing

The following preprocessing steps were performed:

- Removed duplicate records.
- Encoded `sex` and `smoker` columns into numerical values (0 and 1).
- Applied One-Hot Encoding to the `region` column.
- Separated input features and target variable.
- Split the dataset into training and testing sets.

### Train-Test Split

- Training data: 80%
- Testing data: 20%
- Random state: 42

## 🤖 Machine Learning Model

**Algorithm:** Multiple Linear Regression

The model was trained using the Scikit-learn library to learn the relationship between personal attributes and medical insurance charges.

## 📈 Model Evaluation

The model was evaluated on the test dataset using the following metrics:

| Metric | Value |
|---|---:|
| MAE | 4,177.05 |
| MSE | 35,478,020.68 |
| RMSE | 5,956.34 |
| R² Score | 0.8069 |

### Model Performance

The model achieved an **R² score of 80.69%**, indicating that it explains approximately 80.69% of the variation in insurance charges in the test dataset.

The Mean Absolute Error (MAE) of 4,177.05 indicates that the model's predictions differ from actual insurance charges by an average of approximately 4,177.05 charge units.

## 🔍 Key Findings

- **Smoking:** The strongest cost-related factor in the dataset, with a correlation of approximately 0.79 with insurance charges.
- **Age:** Insurance charges generally increase with age, with a correlation of approximately 0.30.
- **BMI:** BMI has a moderate positive relationship with insurance charges, with a correlation of approximately 0.20.
- **Gender:** Shows relatively little impact on insurance charges compared with smoking and age.
- **Number of Children:** Has a relatively small impact on predicted insurance charges.

## 🖥️ Streamlit Web Application

The project includes an interactive Streamlit application that allows users to:

- Enter personal information.
- Select smoking status and region.
- Input age, BMI, and number of children.
- Generate an estimated annual medical insurance charge.

### Live Demo

[Click here to try the live application](https://medical-insurance-cost-prediction-9rv3kbdkqsalrndzxn2bup.streamlit.app/)

### Application Screenshots

Add your Streamlit application screenshots below:

![Medical Insurance Cost Prediction App](https://medical-insurance-cost-prediction-9rv3kbdkqsalrndzxn2bup.streamlit.app/)

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Streamlit
- Joblib

## 📂 Project Structure

```text
Medical-Insurance-Cost-Prediction/
│
├── app.py
├── model.pkl
├── requirements.txt
├── README.md
│
├── screenshots/
│   └── app.png
│
└── insurance.csv
```

## 🚀 How to Run the Project Locally

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Navigate to the Project Directory

```bash
cd Medical-Insurance-Cost-Prediction
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the Streamlit Application

```bash
streamlit run app.py
```

The application will open in your browser.

## ⚠️ Limitations

- Multiple Linear Regression assumes a linear relationship between features and insurance charges.
- The model may not capture complex interactions, such as the combined effect of smoking and high BMI.
- The dataset is relatively small and comes from a single public source.
- Predictions may be less reliable for extreme or unusual input values.
- The model provides educational estimates and should not be considered an actual insurance quote.

## 🔮 Future Improvements

- Experiment with Random Forest and Gradient Boosting models.
- Improve prediction accuracy through feature engineering.
- Add feature interaction terms.
- Compare multiple regression algorithms.
- Improve the user interface and visualization.
- Use larger and more diverse datasets.

## 👩‍💻 Author

**Zubiya**

Machine Learning | Python | Data Science

## 📌 Disclaimer

This project is developed for educational and machine learning practice purposes only. The predictions are estimates and do not represent actual medical insurance premiums or financial advice.

