# Titanic Survival Prediction

A logistic regression model that predicts whether a Titanic passenger survived, based on their class, sex, age, and fare.

## Dataset

Used the Titanic `train.csv` from Kaggle's "Titanic - Machine Learning from Disaster" competition. It contains passenger details such as class, sex, age, fare, and survival status.

## Process

### Cleaning
- Dropped `Cabin` (~77% missing — too many missing values for this basic model).
- Dropped `Ticket` and `Name` because they were unstructured and were not used as features in this project.
- Dropped `PassengerId` because it is an identifier rather than a useful predictive feature.
- Filled missing `Age` values with the **median**, since the median is less affected by extreme values.
- Filled missing `Embarked` values with the **mode** (most frequent port).
- Encoded `Sex` as 0 (male) / 1 (female).
- Checked `Age` and `Fare` for extreme/invalid values. No clearly invalid values were found, so no outlier removal was applied.

### Exploration & Visualization
- Compared survival rate by `Sex` using a bar chart.
- Compared survival rate by `Pclass` using a bar chart.
- Compared `Age` distributions between survivors and non-survivors using a boxplot.

### Modeling
Features used:
- `Pclass`
- `Sex`
- `Age`
- `Fare`

The data was split into 80% training and 20% testing data.

A `LogisticRegression` model from scikit-learn was trained on the training data.

### Evaluation

- Accuracy: **80.4%**
- Confusion matrix
- Precision
- Recall
- F1-score

## Findings

- Women had a much higher survival rate than men.
- 1st-class passengers had a higher survival rate than 2nd- and 3rd-class passengers.
- Survivors had a somewhat lower age distribution than non-survivors.

## Result

**Accuracy: 80.4%** on the held-out test set.