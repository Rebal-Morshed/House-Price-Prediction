# 🏠 House Price Prediction

## 📌 Project Overview

This project focuses on predicting house sale prices using machine learning techniques and selected features from the Ames Housing dataset.

The project explores data preparation, model training, model comparison, hyperparameter tuning, and model evaluation using Mean Absolute Error (MAE).

The main goal was to build and evaluate a regression model capable of predicting house prices and to understand which features contribute most to the model's predictions.


## 📊 Dataset

The project uses the Ames Housing dataset, which contains information about residential properties and their sale prices.

The dataset includes various features related to house quality, size, year built, garage capacity, basement area, and other property characteristics.

For this project, six features were selected:

- OverallQual
- GrLivArea
- TotalBsmtSF
- YearBuilt
- GarageCars
- FullBath

The target variable is:

- SalePrice


## 🛠️ Technologies & Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook


## 🔍 Project Workflow

1. Load and explore the dataset
2. Select relevant features
3. Split the data into training and testing sets
4. Build a Random Forest baseline model
5. Compare it with a Decision Tree
6. Optimize the Decision Tree
7. Experiment with the number of Random Forest trees
8. Perform hyperparameter tuning using RandomizedSearchCV
9. Evaluate the final model using MAE
10. Analyze feature importance
11. Visualize actual vs predicted prices


## 🤖 Models

Several regression models and configurations were tested and compared using Mean Absolute Error (MAE).

| Model | Test MAE |
|---|---:|
| Decision Tree | $26,179.90 |
| Decision Tree (max_leaf_nodes=10) | $23,281.90 |
| Random Forest (100 trees) | $19,160.79 |
| Random Forest (200 trees) | $19,109.00 |
| Tuned Random Forest | $19,236.50 |

The Random Forest with 200 trees achieved the lowest test MAE among the tested configurations and was selected as the final model.


## ⭐ Feature Importance

The final Random Forest model was also used to analyze the importance of the selected features.

| Feature | Importance |
|---|---:|
| OverallQual | 0.57 |
| GrLivArea | 0.197 |
| TotalBsmtSF | 0.11 |
| YearBuilt | 0.06 |
| GarageCars | 0.03 |
| FullBath | 0.01 |

OverallQual was the most important feature among the selected features, followed by GrLivArea and TotalBsmtSF.


## 💡 Key Findings

- Random Forest performed better than the Decision Tree on the test set.
- Increasing the number of Random Forest trees from 100 to 200 slightly improved the test MAE.
- Optimizing the Decision Tree with max_leaf_nodes=10 improved its performance, but it still performed worse than Random Forest.
- Hyperparameter tuning with RandomizedSearchCV was tested using 5-fold cross-validation.
- OverallQual was the most important feature in the final Random Forest model.
- The final model achieved a test MAE of approximately $19,109.


## 🚀 Future Improvements

Possible future improvements include:

- Using more features from the dataset.
- Performing additional feature engineering.
- Testing additional regression algorithms.
- Applying more extensive hyperparameter tuning.
- Using additional evaluation metrics such as RMSE and R².
