# Student GPA Predictor

A machine learning project to predict students' GPA based on academic and demographic factors.

## Project Description

This project aims to predict students' Grade Point Average (GPA) using various features including demographic information, study habits, extracurricular activities, and parental support. The implementation includes data preprocessing, feature engineering, and an XGBoost regression model that achieved a 92.9% R² score on the validation set.

## Dataset

The dataset contains the following features:

- **StudentID**: Unique student identifier
- **Age**: Student's age
- **Gender**: 0 for male, 1 for female
- **Ethnicity**: Student's ethnic background
- **ParentalEducation**: Parents' education level
- **StudyTimeWeekly**: Weekly study hours (0-20)
- **Absences**: Number of absences in academic year (0-30)
- **Tutoring**: Private tutoring status (0=no, 1=yes)
- **ParentalSupport**: Level of parental support
- **Extracurricular**: Participation in extracurricular activities (0=no, 1=yes)
- **Sports**: Participation in sports (0=no, 1=yes)
- **Music**: Participation in music programs (0=no, 1=yes)
- **Volunteering**: Volunteer work (0=no, 1=yes)
- **GPA**: Grade Point Average (0-4 scale) - target variable

## Implementation

The project includes:
1. Data preprocessing (handling missing values, categorical encoding)
2. Feature scaling (StandardScaler)
3. XGBoost regression model with hyperparameter tuning
4. Model evaluation using R² score

## Requirements

- Python 3.x
- pandas
- numpy
- scikit-learn
- xgboost

## Usage

1. Clone the repository
2. Install required packages: `pip install -r requirements.txt`
3. Run the Jupyter notebook: `jupyter notebook Student_GPA.ipynb`
4. The notebook will generate a `result.zip` file containing predictions

## Results

The model achieved a validation R² score of 0.929, demonstrating strong predictive performance for student GPA.

