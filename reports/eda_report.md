Exploratory Data Analysis (EDA) – Titanic Dataset

1. Project Overview

This project performs Exploratory Data Analysis (EDA) on the Titanic passenger dataset to identify patterns, trends, and factors associated with passenger survival.

2. Objectives

* Understand the dataset using statistical summaries.
* Identify missing values and duplicate records.
* Analyze categorical and numerical features.
* Study relationships between passenger characteristics and survival.
* Visualize important patterns using graphs and charts.

3. Dataset Information

* Dataset: Titanic Dataset
* Total Records: 891 passengers
* Total Original Features: 12
* Source: Kaggle Titanic dataset (DataScienceDojo GitHub repository).

4. Data Quality Analysis

Missing Values

* Age: 177 missing values (19.87%)
* Cabin: 687 missing values (77.10%)
* Embarked: 2 missing values (0.22%)

Duplicate Records

* No duplicate rows were found.

5. Exploratory Data Analysis

Passenger Gender

* Male passengers: 577
* Female passengers: 314

Passenger Class

* First class: 216
* Second class: 184
* Third class: 491

Survival Overview

* Survived: 342 passengers (38.38%)
* Did not survive: 549 passengers (61.62%)

Age and Fare

* Age distribution was analyzed using a histogram.
* Fare distribution was analyzed to understand ticket-price patterns.

Family Size

A new feature called FamilySize was created using SibSp and Parch, plus 1 for the passenger.

6. Survival Analysis

Survival by Gender

* Female survival rate: 74.20%
* Male survival rate: 18.89%

Survival by Passenger Class

* First class: 62.96%
* Second class: 47.28%
* Third class: 24.24%

Survival by Family Size

Passengers travelling in family groups of 2–4 showed higher survival percentages in this dataset. Very large family groups had lower observed survival percentages, but those groups contained relatively few passengers.

7. Correlation Analysis

* Passenger class had a moderate negative correlation with survival (-0.34).
* Fare had a positive correlation with survival (0.26).
* Age had a very weak negative correlation with survival (-0.08).
* Other numerical features showed weak or almost no correlation with survival.

Correlation indicates association, not causation. Gender was analyzed separately because it is a categorical feature.

8. Tools and Technologies

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Jupyter Notebook
* VS Code

9. Conclusion

The analysis shows that gender and passenger class were strongly associated with survival outcomes in the Titanic dataset. Female passengers and first-class passengers had higher observed survival rates. The project helped identify patterns through statistical analysis and data visualization.

10. Limitations

* The analysis is based on the available Titanic dataset.
* Some features contain missing values, especially Cabin and Age.
* Correlation does not establish cause and effect.
* Some family-size groups have small sample sizes, so their survival percentages should be interpreted carefully.