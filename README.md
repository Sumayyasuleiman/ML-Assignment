# European Housing Cost Overburden Prediction Using Machine Learning

## Project Overview

This project applies supervised machine learning classification techniques to the European Housing Cost Overburden dataset. The objective is to predict whether housing-cost overburden is classified as **High** or **Low** based on demographic and socioeconomic characteristics.

Five machine learning models were implemented, trained and evaluated using Python and Scikit-learn.

## Problem Statement

Housing affordability is an important social and economic issue across Europe. This project explores how machine learning can classify housing-cost overburden levels using available demographic and socioeconomic information.

The target variable was created from `overburden_rate_pct` using the following project-specific threshold:

- **High:** 10% or above
- **Low:** Below 10%

This threshold is an assumption for this assignment, not an official universal definition.

## Dataset

The project uses the European Housing Cost Overburden dataset.

Main features used:

- Country
- Poverty status
- Age group
- Sex
- Year

Target variable: Housing-cost overburden level (High/Low).

## Machine Learning Models

Five classification algorithms were implemented:

1. Decision Tree Classifier
2. Random Forest Classifier
3. Logistic Regression
4. K-Nearest Neighbours (KNN)
5. Support Vector Machine (SVM)

## Methodology

The project follows these main steps:

1. Import the required Python libraries.
2. Load and inspect the dataset.
3. Prepare the target variable.
4. Select relevant input features.
5. Preprocess categorical variables using One-Hot Encoding.
6. Split the data into training and testing sets.
7. Train the five classification models.
8. Generate predictions.
9. Evaluate the models using accuracy, precision, recall and F1-score.
10. Compare model performance and draw conclusions.

An 80/20 train-test split was used, with a random state of 42.

## Results

The following accuracy scores were obtained:

| Model | Accuracy |
|---|---:|
| Decision Tree | 85.09% |
| Random Forest | 84.69% |
| Logistic Regression | 89.43% |
| KNN | 89.22% |
| SVM | 51.42% |

Logistic Regression achieved the highest accuracy (89.43%), followed closely by KNN (89.22%).

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Kaggle Notebooks
- GitHub

## Repository Contents

- `European_Housing_ML.ipynb` — Completed notebook containing the five machine learning models, evaluation and comparison.
- `README.md` — Project documentation.
- `LICENSE` — MIT License.
- `european_housing_cost_overburden.csv` — Dataset, subject to its redistribution licence.

## How to Run

1. Download or clone this repository.
2. Open the notebook using Kaggle or Jupyter Notebook.
3. Ensure the dataset is available at the path specified in the notebook.
4. Run the notebook cells in order.

## Conclusion

The results show that Logistic Regression performed best among the five tested models based on accuracy, achieving 89.43%. KNN also performed strongly, while the SVM model achieved substantially lower accuracy.

The comparison demonstrates that different classification algorithms can perform differently on the same dataset. Further work could explore hyperparameter tuning, class balancing and more robust validation strategies.

## Author

Sumayya Suleiman.

## License

This project is licensed under the MIT License. See the `LICENSE` file for details.
