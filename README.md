````markdown
# Modeling the Relationship Between Workload and Mental Health in University Students

A Data Mining and Information Retrieval (DMIR) mini project developed for the CSE303 course.  
This project analyzes how academic workload and performance influence the mental health of university students using statistical analysis, visualization, and machine learning models.

---

## Project Overview

University students often face academic pressure, workload stress, anxiety, and mental health challenges.  
This project explores the relationship between:

- CGPA
- Semester Credit Load
- Stress Level
- Anxiety Score
- Depression Score
- Financial Stress

Using data analysis and regression modeling, the project identifies meaningful patterns between academic performance and mental well-being.

---

## Objectives

- Perform data cleaning and preprocessing
- Analyze relationships between academic and psychological factors
- Visualize patterns using charts and heatmaps
- Build regression and classification models
- Evaluate how workload impacts student mental health

---

## Features

### Data Preprocessing
- Missing value handling
- Categorical encoding
- Dataset cleaning using Pandas

### Data Visualization
- Histograms
- Pie charts
- Scatter plots
- Correlation heatmaps

### Statistical Analysis
- Correlation matrix generation
- Descriptive statistics

### Machine Learning Models

#### Regression Models
- Linear Regression
- Random Forest Regression
- SVR (RBF)

#### Classification Models
- Logistic Regression
- Random Forest Classifier
- Logistic Regression SVC (RBF)

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

---

## Dataset Information

The dataset contains student-related academic and mental health indicators including:

- CGPA
- Semester Credit Load
- Stress Level
- Anxiety Score
- Depression Score
- Financial Stress
- Sleep Quality
- Physical Activity
- Counseling Service Usage
- Substance Use
- Residence Type

---

## Data Encoding

Categorical features were converted into numerical values.

Examples:

| Feature | Encoding |
|---|---|
| Sleep Quality | Poor=1, Average=2, Good=3 |
| Physical Activity | Low=1, Moderate=2, High=3 |
| Substance Use | Never=0, Occasionally=1, Frequently=2 |
| Gender | Male=0, Female=1 |

---

## Important Findings

### CGPA vs Anxiety Score
- R² = 0.5137
- Higher CGPA is associated with lower anxiety.

### CGPA vs Stress Level
- R² = 0.6392
- Lower CGPA strongly correlates with higher stress.

### Stress Level vs Anxiety Score
- R² = 0.7581
- Strong positive relationship between stress and anxiety.

### Stress Level vs Depression Score
- R² = 0.0016
- Very weak linear relationship.

---

## Project Structure

```bash
Project/
│
├── dataset/
│   └── student_mental_health.csv
│
├── notebooks/
│   └── analysis.ipynb
│
├── src/
│   ├── preprocessing.py
│   ├── visualization.py
│   ├── regression_models.py
│   └── classification_models.py
│
├── screenshots/
│
├── requirements.txt
├── README.md
└── app.py
````

---

## Installation

Clone the repository:

```bash
git clone https://github.com/Mr-ARIFx/Modeling-the-Relationship-Between-Workload-and-Mental-Health-in-University-Students.git
```

Move into the project folder:

```bash
cd Modeling-the-Relationship-Between-Workload-and-Mental-Health-in-University-Students
```

Install dependencies:

```bash
pip install -r requirements.txt
```

---

## Running the Project

Run the application:

```bash
python app.py
```

Or open the Jupyter Notebook:

```bash
jupyter notebook
```

---

## Visualizations Included

* Correlation Heatmap
* Histogram Distribution
* Scatter Plot Analysis
* Pie Chart Distribution
* Regression Visualization

---

## Sample Regression Equation

Linear Regression Formula:

```math
Y = β₀ + β₁X
```

Where:

* `Y` = Dependent variable
* `X` = Independent variable
* `β₀` = Intercept
* `β₁` = Slope

Example:

```math
Stress\_Level = 9.6636 + (-2.4806) \times CGPA
```

---

## Software Implementation

The software allows users to:

* Upload CSV datasets
* Preview data
* Perform statistical analysis
* Train machine learning models
* Generate visualizations automatically

---

## Conclusion

This project demonstrates how data-driven approaches can help understand student mental health patterns.
The findings show strong connections between academic performance, stress, and anxiety, highlighting the importance of mental wellness support in educational institutions.

---

## Repository Link

[GitHub Repository](https://github.com/Mr-ARIFx/Modeling-the-Relationship-Between-Workload-and-Mental-Health-in-University-Students?utm_source=chatgpt.com)

```
