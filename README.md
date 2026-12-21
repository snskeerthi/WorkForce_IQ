# WorkforceIQ – Employee Attrition Analysis & Workforce Intelligence

## Project Overview

WorkforceIQ is a data analytics and machine learning project designed to analyze employee attrition and understand the factors associated with employees leaving an organization.

The project uses the IBM HR Analytics Employee Attrition dataset to explore workforce patterns, identify potential attrition factors, build a machine learning prediction model, and present meaningful insights through an interactive Power BI dashboard.

## Objectives

- Analyze employee attrition patterns.
- Identify departments with higher employee turnover.
- Study the relationship between overtime, salary, job satisfaction, age, and attrition.
- Build a machine learning model to predict employee attrition.
- Develop an interactive dashboard for workforce analysis.
- Provide data-driven insights that can support employee retention strategies.

## Technologies Used

- **Python** – Data analysis and machine learning.
- **Pandas & NumPy** – Data cleaning and manipulation.
- **Matplotlib & Seaborn** – Exploratory data analysis and visualization.
- **Scikit-learn** – Machine learning model development.
- **Google Colab** – Python development environment.
- **Microsoft Excel / Power Query** – Data cleaning and preprocessing.
- **Power BI** – Interactive dashboard development.

## Dataset

**IBM HR Analytics Employee Attrition Dataset**

Source: [Kaggle – IBM HR Analytics Employee Attrition](https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset)

- Total employee records: 1,470
- Original features: 35
- Cleaned features: 34
- Target variable: Attrition (Yes/No)

The dataset contains information about employee demographics, job roles, departments, salaries, job satisfaction, work experience, overtime, and other workplace factors.

## Project Workflow

1. **Data Collection:** Downloaded the IBM HR Analytics dataset from Kaggle.
2. **Data Cleaning:** Removed unnecessary columns, checked missing values and duplicates, and prepared the dataset.
3. **Feature Engineering:** Created additional features such as AgeGroup and ExperienceGroup.
4. **Exploratory Data Analysis:** Analyzed attrition based on department, overtime, monthly income, job satisfaction, work-life balance, and age groups.
5. **Machine Learning:** Trained and evaluated machine learning models to predict employee attrition.
6. **Dashboard Development:** Created an interactive Power BI dashboard to display workforce insights.

## Machine Learning Models

The following models were developed and evaluated:

- Random Forest Classifier
- Balanced Logistic Regression with StandardScaler

### Model Performance

**Selected Model: Balanced Logistic Regression**

- Accuracy: 77.89%
- Precision (Attrition = Yes): 0.39
- Recall (Attrition = Yes): 0.66
- F1-score (Attrition = Yes): 0.49

The balanced Logistic Regression model was selected because it achieved better recall for employees who left compared with the Random Forest model.

## Key Findings

- The Sales department had the highest attrition rate among the departments.
- Employees working overtime showed a higher attrition rate.
- Employees who left had a lower average monthly income than employees who stayed.
- Employees with lower job satisfaction generally showed higher attrition rates.
- Younger employee groups showed relatively higher attrition rates.

These findings represent associations in the dataset and do not establish that any individual factor causes employees to leave.

## Power BI Dashboard

The interactive dashboard presents:

- Total Employees
- Employees Left
- Employees Stayed
- Overall Attrition Rate
- Department-wise Attrition
- Age Group Analysis
- Overtime Analysis
- Job Role Analysis
- Attrition Distribution
- Interactive filters for workforce exploration

## Project Outcome

WorkforceIQ demonstrates how data analytics and machine learning can be combined to understand employee attrition, identify workforce patterns, and support data-driven HR decision-making.

## Future Enhancements

- Improve prediction performance through further model tuning.
- Explore additional machine learning algorithms.
- Add more interactive dashboard features.
- Develop a web-based interface for employee attrition prediction.

## Disclaimer

This project is developed for educational purposes using a sample HR analytics dataset. Model predictions are experimental and should not be used as the sole basis for employment-related decisions.
