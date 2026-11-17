# European Housing Cost Overburden Prediction Using Decision Tree

## Project Overview

This project applies a Machine Learning Decision Tree Classification algorithm to the European Housing Cost Overburden dataset.

The goal is to predict whether a housing-cost overburden observation is classified as **High** or **Low** based on country, poverty status, age group, sex, and year.

## Problem Statement

The objective is to develop a Decision Tree Classifier that predicts whether the housing-cost overburden rate is **High** or **Low**.

For this assignment:

```text
overburden_rate_pct >= 10  -> High
overburden_rate_pct < 10   -> Low
```

The threshold of 10% is a project-specific choice used to convert the numerical target into two classification categories.

## Dataset

The project uses the **European Housing Cost Overburden** dataset.

The provided dataset contains 45,789 observations and 16 original columns.

Important columns include:

| Column | Description |
|---|---|
| `country` | Country |
| `poverty_status` | Poverty status |
| `age_group` | Age group |
| `sex` | Sex |
| `year` | Year of observation |
| `overburden_rate_pct` | Housing-cost overburden rate |
| `flag` | Data quality/status flag |

## Machine Learning Approach

**Algorithm:** Decision Tree Classifier

### Input Features

- `country`
- `poverty_status`
- `age_group`
- `sex`
- `year`

### Target Variable

`overburden_level`

## Machine Learning Workflow

```text
Dataset
   ↓
Data Loading
   ↓
Data Inspection
   ↓
Create Target Variable
   ↓
Select Features
   ↓
Encode Categorical Variables
   ↓
Train/Test Split
   ↓
Decision Tree Training
   ↓
Prediction
   ↓
Model Evaluation
   ↓
Feature Importance
   ↓
Decision Tree Visualization
   ↓
Prediction on New Data
```

## Technologies Used

- Python
- Pandas
- Matplotlib
- Scikit-learn
- Jupyter Notebook / Google Colab / VS Code

## Installation

```bash
pip install pandas matplotlib scikit-learn
```

## Project Structure

```text
european-housing-cost-decision-tree/
│
├── data/
│   └── european_housing_cost_overburden.csv
│
├── decision_tree.py
├── README.md
├── LICENSE
└── .gitignore
```

## How to Run

1. Clone or download the repository.
2. Install Python and the required libraries.
3. Place the dataset in the `data/` folder.
4. Run:

```bash
python decision_tree.py
```

The program loads the data, creates the target variable, preprocesses categorical variables, trains the Decision Tree, evaluates the model, displays feature importance, visualizes the tree, and makes a prediction for new data.

## Model Evaluation

The model is evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- Classification report

The project also generates a feature-importance graph and a Decision Tree visualization.

## Decision Tree

The model uses:

```python
DecisionTreeClassifier(
    max_depth=5,
    random_state=42
)
```

The maximum depth is limited to keep the tree easier to interpret and reduce the risk of overfitting.

## Feature Importance

Feature importance is calculated to identify which encoded variables contributed most to the Decision Tree's predictions.

## Example Prediction

The project includes an example prediction using:

```text
Country: Germany
Poverty Status: Above 60%
Age Group: Total
Sex: Females
Year: 2024
```

The model predicts whether the observation is classified as **High** or **Low** and also provides prediction probabilities.

## Important Note

This is an educational machine learning project.

The 10% High/Low threshold is chosen specifically for this assignment and should not be interpreted as an official definition of housing-cost overburden.

Possible future improvements include:

- Cross-validation
- Hyperparameter tuning
- Comparing multiple ML algorithms
- Handling class imbalance
- Using a time-aware train/test strategy
- Comparing classification with regression using the original `overburden_rate_pct`

## Learning Objectives

This project demonstrates how to:

1. Load a CSV dataset using Pandas.
2. Inspect and understand a dataset.
3. Create a target variable.
4. Select machine learning features.
5. Encode categorical variables.
6. Split data into training and testing sets.
7. Train a Decision Tree Classifier.
8. Make predictions.
9. Evaluate a classification model.
10. Analyze feature importance.
11. Visualize a Decision Tree.
12. Make predictions on new observations.

## Author

**Your Name**

GitHub: `https://github.com/YOUR-USERNAME`

## License

This project is licensed under the MIT License. See the `LICENSE` file for more information.
