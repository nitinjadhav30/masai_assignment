Task 1

Label Column:
repeat_purchase_flag
Justification: This column is the target because it shows whether the customer made a repeat purchase within 30 days, which we want to predict.

Data Leakage Column:
discount_used_on_repeat_order
Justification: This column contains future information about the repeat purchase, which is not available at prediction time and causes data leakage.

Task 2

Step 1: Train-Test Split
The data should be split into training and testing sets to properly evaluate the model on unseen data and avoid overfitting.

Step 2: Exploratory Data Analysis (EDA) and Preprocessing
EDA helps understand the data, and preprocessing (handling missing values, scaling, feature selection) prepares the data for better model performance.
