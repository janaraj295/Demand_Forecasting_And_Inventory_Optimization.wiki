Welcome to the Demand_Forecasting_And_Inventory_Optimization wiki!

The business operates in a highly dynamic and competitive market, where customer demand for products fluctuates significantly over time. This creates challenges in accurately predicting future demand and efficiently managing inventory levels. The current demand forecasting and inventory optimization processes are not effectively meeting the needs of the business, leading to issues such as excess inventory, stockouts, increased holding costs, and missed sales opportunities. There is a need to improve the accuracy of demand forecasting and optimize inventory levels to enhance operational efficiency, reduce costs, and maximize customer satisfaction.

# DATA

The target (or response) is the went_on_backorder variable. To model and predict the target, we’ll use the other features, which include:
sku – Random ID for the product
national_inv – Current inventory level for the part
lead_time – Transit time for product (if available)
in_transit_qty – Amount of product in transit from source
forecast_3_month – Forecast sales for the next 3 months
forecast_6_month – Forecast sales for the next 6 months
forecast_9_month – Forecast sales for the next 9 months
sales_1_month – Sales quantity for the prior 1 month time period
sales_3_month – Sales quantity for the prior 3 month time period
sales_6_month – Sales quantity for the prior 6 month time period
sales_9_month – Sales quantity for the prior 9 month time period
min_bank – Minimum recommend amount to stock
potential_issue – Source issue for part identified
pieces_past_due – Parts overdue from source
perf_6_month_avg – Source performance for prior 6 month period
perf_12_month_avg – Source performance for prior 12 month period
local_bo_qty – Amount of stock orders overdue
deck_risk – Part risk flag
oe_constraint – Part risk flag
ppap_risk – Part risk flag
stop_auto_buy – Part risk flag
rev_stop – Part risk flag
went_on_backorder – Product actually went on backorder. This is the target value.

# 1.Steps for Training Dataset
## 1.1 Data Preprocessing:
* Import necessary libraries.
* Load the dataset from a CSV file.
* Drop the 'sku' column as it's not relevant.
* Explore the distribution of 'lead_time' using a histogram.
* Check for missing values and visualize them using a heatmap.
* Handle missing values: Replace missing 'lead_time' values with the median, and '-99' values in 'perf_6_month_avg' and 'perf_12_month_avg' with 0.
* Drop rows with remaining missing values.
* Filter out irrelevant rows where all forecast and sales columns are 0 and the target variable is 'No'.
## 1.2 Outlier Treatment:
* Check for outliers using boxplots for each numerical feature.
* Treat outliers using the Interquartile Range (IQR) method.
* Identify and drop features with zero standard deviation.
## 1.3 Feature Selection:
* Calculate the standard deviation for each numerical feature.
* Identify and drop features with zero standard deviation.
* Encode categorical features using label encoding.
* Address class imbalance using SMOTE.
* Perform Variance Inflation Factor (VIF) feature selection.
* Use a correlation matrix heatmap to visualize correlations and drop features with corr > 0.75.
## 1.4 Data Scaling and Standardization:
* Standardize numerical features using the StandardScaler.
* Merge scaled numerical and categorical features into a new DataFrame.
## 1.5 Dimensionality Reduction:
Apply Principal Component Analysis (PCA) to reduce dimensionality.
Test Dataset:
# 2. Steps for Test Dataset
## 2.1 Data Preprocessing:
* Load the test dataset from a CSV file.
* Drop the 'sku' column.
* Handle missing values: Replace missing 'lead_time' values with the median, and '-99' values in 'perf_6_month_avg' and 'perf_12_month_avg' with 0.
* Drop rows with remaining missing values.
## 2.2 Outlier Treatment:
Treat outliers using the Interquartile Range (IQR) method.
## 2.3 Label-Encoding:
Use label encoding to convert categorical features to numeric format.
## 2.4 Data Scaling and Standardization:
* Standardize numerical features using the StandardScaler.
* Merge scaled numerical and categorical features into a new DataFrame.
## 2.5 Dimensionality Reduction:
Apply Principal Component Analysis (PCA) to reduce dimensionality.
# 3. Model Evaluation
## 3.1 Model Building and Evaluation for Train Dataset:
* Split the dataset into training and testing sets.
* Train a Random Forest Classifier.
* Evaluate the model using the ROC curve and ROC AUC score.
* Calculate accuracy.
* Generate a classification report including precision, recall, F1-score, and support.
* Visualize the confusion matrix.
## 3.2 Model Evaluation for Test Data:
* Evaluate the model on the test dataset using the same steps as for the training dataset, including ROC curve, accuracy, classification report, and confusion matrix.
* These steps guide you through the process of preprocessing, feature selection, modeling, and evaluation for both the training and test datasets.

# Implications
## 1.Improved Customer Satisfaction:        
Our solution, with its high accuracy in demand forecasting, ensures that the business can meet customer demands more effectively. This leads to improved customer satisfaction as customers can find the products they need when they need them.
## 2.Reduced Inventory Costs:
By optimizing inventory levels, our solution helps in reducing excess inventory and associated holding costs. This leads to cost savings for the business.
## 3.Increased Operational Efficiency:
Accurate demand forecasting ensures that the business can allocate resources more efficiently. This includes staff scheduling, procurement, and production planning.
## 4.Enhanced Sales and Revenue:
With improved inventory management, the business can capture more sales opportunities. The ability to meet demand leads to increased sales and consequently, higher revenues.
## 5.Minimized Stockouts:
Minimizing stockouts is crucial for maintaining 