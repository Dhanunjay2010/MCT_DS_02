# MCT_DS_02# Titanic Dataset Analysis 🚢

## Overview

This project performs Exploratory Data Analysis (EDA) on the Titanic Dataset, one of the most famous datasets in Data Science. The objective is to analyze passenger survival patterns and visualize key insights using Python.

This project was completed as part of a Data Science Internship Task.

---

## Objectives

- Load and explore the Titanic dataset.
- Clean and preprocess the data.
- Analyze survival patterns.
- Create visualizations using Matplotlib and Seaborn.
- Answer important business questions from the dataset.

---

## Dataset

The dataset contains information about Titanic passengers, including:

- Passenger ID
- Name
- Age
- Gender
- Passenger Class
- Fare
- Embarkation Port
- Survival Status

Dataset Source:
https://www.kaggle.com/competitions/titanic/data

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn

---

## Data Cleaning

The following preprocessing steps were performed:

1. Filled missing values in the `Age` column using the median age.
2. Filled missing values in the `Embarked` column using the most frequent value.
3. Removed the `Cabin` column due to excessive missing values.

---

## Analysis Performed

### 1. Survival Rate by Gender

Analyzed whether males or females had higher survival rates.

### 2. Survival Rate by Passenger Class

Examined the impact of passenger class on survival chances.

### 3. Survival Rate by Age Group

Passengers were categorized into:

- Child
- Teen
- Young Adult
- Adult
- Senior

Survival rates were calculated for each group.

---

## Visualizations

The project includes:

### Survival Rate by Gender
- Bar Chart

### Survival Rate by Passenger Class
- Bar Chart

### Passenger Age Distribution
- Histogram with KDE Curve

### Survival Rate by Age Group
- Bar Chart

---

## Key Findings

- Female passengers had significantly higher survival rates than male passengers.
- First-class passengers had the highest survival probability.
- Survival chances varied across age groups.
- Most passengers were young adults.
- Proper data cleaning improved analysis accuracy.

---

## Project Structure

```text
Titanic-Dataset-Analysis/
│
├── train.csv
├── Titanic_Analysis.ipynb
├── README.md
└── images/
    ├── gender_survival.png
    ├── class_survival.png
    ├── age_distribution.png
    └── age_group_survival.png
```

---

## How to Run

1. Clone the repository

```bash
git clone https://github.com/your-username/Titanic-Dataset-Analysis.git
```

2. Navigate to the project directory

```bash
cd Titanic-Dataset-Analysis
```

3. Install dependencies

```bash
pip install pandas numpy matplotlib seaborn
```

4. Run the notebook or Python script

---

## Results

The analysis demonstrates how demographic factors such as gender, age, and passenger class influenced survival outcomes during the Titanic disaster.

---

## Author

Your Name

Data Science Internship Project
