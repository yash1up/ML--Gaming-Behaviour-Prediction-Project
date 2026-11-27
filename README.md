# ML-Gaming-Behaviour-Prediction-Project(Decision Tree)

Online Gaming Behaviour Prediction
A machine learning project that explores online gaming behaviour and predicts a player's Engagement Level (Low, Medium, or High) using player and gameplay-related attributes.
Project Overview
This project uses exploratory data analysis (EDA) and a Scikit-learn machine learning pipeline to understand the factors associated with player engagement and classify players into engagement categories.

The notebook works with a dataset containing 40,034 records and 13 columns.
Objectives
- Explore player demographics and gaming behaviour.
- Understand how gameplay characteristics relate to engagement.
- Prepare numerical and categorical features for machine learning.
- Build a Decision Tree classification model.
- Tune model hyperparameters using GridSearchCV.
- Evaluate model performance using classification metrics and a confusion matrix.
Dataset
The notebook expects a CSV file named:

online_gaming_behavior_dataset (1).csv

The dataset contains these columns:
Column	Description
PlayerID	Player identifier (excluded from model features)
Age	Player age
Gender	Player gender
Location	Player location
GameGenre	Genre of the game
PlayTimeHours	Player's playtime in hours
InGamePurchases	Whether the player made in-game purchases
GameDifficulty	Game difficulty preference/level
SessionsPerWeek	Number of gaming sessions per week
AvgSessionDurationMinutes	Average session duration in minutes
PlayerLevel	Player's level
AchievementsUnlocked	Number of achievements unlocked
EngagementLevel	Target variable: Low, Medium, or High


Note: The CSV dataset is not included with this notebook. Add the dataset to the repository yourself, if you have permission to share it. The notebook currently contains a local Windows file path; update the pd.read_csv() path before running it on another computer.

For example, if you place the CSV in a folder named data, use:
game_df = pd.read_csv("data/online_gaming_behavior_dataset (1).csv")
Tools & Technologies
- Python
- Jupyter Notebook
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
Project Workflow
1. Data loading and exploration
- Load the CSV dataset using Pandas.
- Review dataset dimensions, data types, and descriptive statistics.
- Check for missing values and duplicate records.
- Examine numerical columns for potential outliers.
2. Exploratory Data Analysis
The notebook visualizes engagement in relation to:
- Game genre
- Game difficulty
- In-game purchases
- Sessions per week
- Gender
- Overall target-class distribution
3. Data preparation
- Separate the target (EngagementLevel) from the input features.
- Drop PlayerID, since it is an identifier rather than a behavioural predictor.
- Split the data into training and testing sets using an 80:20 ratio.
- Use stratification to preserve the target-class distribution.
4. Preprocessing and model pipeline
A Scikit-learn ColumnTransformer applies separate preprocessing to numerical and categorical columns.

Numerical features
- Median imputation
- Standard scaling
Categorical features
- Most-frequent-value imputation
- One-hot encoding, with unknown categories ignored
The preprocessing steps and DecisionTreeClassifier are combined into a single Scikit-learn Pipeline.
5. Model evaluation and tuning
The initial Decision Tree is evaluated using:
- Accuracy
- Precision
- Recall
- F1-score
- Confusion matrix
The notebook then uses 5-fold GridSearchCV to tune:
- max_depth
- min_samples_split
- criterion (gini or entropy)
6. Decision Tree visualization
The tuned Decision Tree is visualized with a limited display depth to make its decision rules easier to inspect.
Results
The notebook records the following results:
Model / Evaluation	Accuracy
Initial Decision Tree — test set	83.34%
Best cross-validation score after tuning	90.07%
Tuned Decision Tree — test set	90.08%


Best hyperparameters recorded in the notebook:
{
    "classifier__criterion": "entropy",
    "classifier__max_depth": 10,
    "classifier__min_samples_split": 20
}
These are the results stored in the current notebook. Results may vary if the dataset, software versions, or train/test split changes.
Key Takeaways
The notebook's conclusion identifies the following as useful indicators of player engagement:
- Playtime hours
- Sessions per week
- Player level
- Achievements unlocked
It also discusses possible applications such as identifying low-engagement players early, offering targeted rewards, adjusting game difficulty, and recommending personalized game content.

These are analytical observations and proposed business actions; they should not be interpreted as proof of causation.
How to Run the Project
1. Clone or download this repository.
2. Install the required Python packages.
3. Place the dataset CSV in the repository's data/ folder (or update the path in the notebook).
4. Open Online Gaming Behaviour Project (1).ipynb in Jupyter Notebook or JupyterLab.
5. Run the notebook cells from top to bottom.
Installation
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
Suggested Repository Structure
online-gaming-behaviour-prediction/
│
├── Online Gaming Behaviour Project (1).ipynb
├── README.md
└── data/
    └── online_gaming_behavior_dataset (1).csv
The data/ folder and CSV shown above are suggested locations; create them and add the dataset if you are permitted to distribute it.
Future Improvements
- Compare Decision Tree performance with Random Forest, Gradient Boosting, and other classification models.
- Add cross-validation and class-wise performance comparisons.
- Use feature importance or explainability techniques to interpret predictions.
- Test the final model on new, unseen player data.
- Review the feature set for possible data leakage before using the model in a real deployment.
Author
Yash Kumar
