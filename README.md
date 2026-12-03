# Student Marks Prediction Using Machine Learning

## Project Overview

This project uses Machine Learning to predict student marks based on the number of hours they study.

Linear Regression is used to understand the relationship between study hours and student marks.

The model is trained using a sample dataset and predicts marks for new study-hour inputs.

## Project Objectives

- Understand the relationship between study hours and marks.
- Perform data collection and data exploration.
- Clean and transform the dataset.
- Train a Linear Regression model.
- Predict student marks.
- Evaluate model performance.
- Visualize actual data and the prediction line.

## Technologies Used

- Python
- Pandas
- Matplotlib
- Scikit-learn
- Linear Regression
- Jupiter Notebook

## Project Structure

```text
student-marks-prediction/
│
├── student_marks_prediction.py
├── README.md
├── requirements.txt
└── .gitignore
```

## Dataset Description

The project uses a sample dataset containing two columns:

| Column | Description |
|---|---|
| Study_Hours | Number of hours a student studies |
| Marks | Marks obtained by the student |

Example:

| Study Hours | Marks |
|---:|---:|
| 1 | 20 |
| 2 | 25 |
| 3 | 35 |
| 4 | 40 |
| 5 | 50 |
| 6 | 60 |
| 7 | 65 |
| 8 | 75 |
| 9 | 85 |
| 10 | 95 |

## Machine Learning Workflow

1. Data Collection
2. Data Exploration
3. Data Cleaning
4. Data Transformation
5. Train-Test Split
6. Linear Regression Model Training
7. Prediction
8. Model Evaluation
9. User Input Prediction
10. Data Visualization

## Model Evaluation

The model is evaluated using:

- Mean Squared Error (MSE)
- R² Score

## How to Run the Project

### 1. Clone the repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Open the project folder

```bash
cd student-marks-prediction
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the Python program

```bash
python student_marks_prediction.py
```

### 5. Enter study hours

When prompted, enter the number of hours you want to study.

The program will predict the student's marks.

## Output

The program displays:

- Original dataset
- Dataset information
- Statistical summary
- Actual marks
- Predicted marks
- MSE
- R² Score
- Predicted marks for user input
- Student marks prediction graph

## Future Improvements

- Use a real-world student performance dataset.
- Add more features such as attendance and previous exam marks.
- Compare Linear Regression with other Machine Learning algorithms.
- Build a web application using Flask or FastAPI.

## Author

Divya Devarashetti

Student Marks Prediction using Python and Machine Learning.
