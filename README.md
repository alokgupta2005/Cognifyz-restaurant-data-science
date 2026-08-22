# Cognifyz Restaurant Data Science

Data science internship tasks completed for **Cognifyz Technologies**, built around a restaurant dataset covering location, cuisine, cost, and rating information. The project is split into three Jupyter notebooks, each tackling a distinct problem: rating prediction, restaurant recommendation, and exploratory/geographic analysis.

## Project Structure

```
Cognifyz Task/
├── Restaurent Task 1.ipynb   # Restaurant rating prediction
├── Rstaurent Task 2.ipynb    # Restaurant recommendation system
└── Restaurent Task 3.ipynb   # Geographic & exploratory data analysis
```

## Tasks

### Task 1 — Restaurant Rating Prediction
Builds a regression pipeline to predict a restaurant's **Aggregate rating**.
- Cleans missing values (e.g. dropping rows with null `Cuisines`)
- Encodes categorical features with `LabelEncoder`
- Trains and compares **Linear Regression**, **Decision Tree**, and **Random Forest** regressors
- Evaluates models with **MSE** and **R² score**
- Visualizes feature importance to identify the strongest predictors of rating

### Task 2 — Restaurant Recommendation System
A content-based recommender that suggests restaurants based on user preferences.
- Fills missing `Cuisines` values with `"Unknown"`
- Filters restaurants by a chosen **cuisine** and **price range**
- Ranks matching restaurants by `Aggregate rating`
- Visualizes the top recommended restaurants, price range distribution, and rating distribution

### Task 3 — Geographic & Exploratory Data Analysis
Explores spatial and city-level patterns in the dataset.
- Plots restaurant locations on an interactive map (`plotly.express.scatter_mapbox`)
- Analyzes latitude/longitude distributions
- Compares cities and localities by restaurant count, average rating, average cost, votes, and price range
- Examines correlations between city-level metrics with a heatmap
- Compares cost vs. rating, price range vs. rating, and online delivery / table booking availability by city
- Highlights the top and bottom rated cities

## Tech Stack
- **Python**, **pandas**, **NumPy**
- **scikit-learn** (regression models, preprocessing, metrics)
- **Matplotlib**, **Seaborn**, **Plotly Express** (visualization)

## Dataset
Each notebook reads from a local `Dataset .csv` file containing restaurant records with fields such as `Restaurant Name`, `Cuisines`, `City`, `Locality`, `Latitude`/`Longitude`, `Average Cost for two`, `Price range`, `Votes`, `Aggregate rating`, `Has Online delivery`, and `Has Table booking`. Place the dataset file in the same directory as the notebooks before running them.

## Getting Started
1. Clone this repository
2. Install dependencies:
   ```
   pip install pandas numpy matplotlib seaborn plotly scikit-learn
   ```
3. Add `Dataset .csv` to the project folder
4. Open and run any of the notebooks in Jupyter

## Author
Cognifyz Technologies Data Science Internship Submission
