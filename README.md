**Objective:**

In this project, I worked with an **energy consumption** and generation dataset from **Kaggle** to explore the effectiveness of different hyperparameter optimization techniques on an **LSTM model for time series prediction**. I compared the performance of these techniques in terms of model accuracy, efficiency, and tuning time.

**Dataset:**
Download the dataset from **Kaggle**: [Energy Consumption Generation Prices and Weather](https://www.kaggle.com/datasets/nicholasjhana/energy-consumption-generation-prices-and-weather?select=energy_dataset.csv)

-	**Outcome**: The target for prediction is the "generation fossil gas" column.
-	**Features**: Used the following features:
-	Day of the week
-	Day of the month
-	Day of the year
-	Weekday/Weekend
-	Hour of the day
-	Weather information

**Task:**

Using a **48-hour** window of data, I predicted the **next 24 hours** using an **LSTM model** and applied different **hyperparameter optimization techniques**.

**Steps:**

1.	**Preprocessing**:
 -	Select features from the dataset and prepare the target outcome.
 -	Apply a suitable preprocessing method (just one method) to aid model convergence.
2.	**Model Development**:
 -	Define a base **LSTM model** structure for predicting the **24-hour time window**.
3.	**Hyperparameter Optimization Techniques**:
 -	Use the following hyperparameter optimization techniques:
 -	Random Sampling
 -	TPE (Tree-structured Parzen Estimator)
 -	GP (Gaussian Process)
 -	Optimize key hyperparameters, such as:
 -	Number of LSTM units
 -	Dropout rate
 -	Learning rate
 -	Batch size
4.	**Performance Evaluation**:
 -	Evaluate the models based on the following metrics:
 -	Mean Squared Error **(MSE)**
 -	Mean Absolute Error **(MAE)**
 -	Mean Absolute Percentage Error **(MAPE)**
 -	Symmetric Mean Absolute Percentage Error **(SMAPE)**
 -	**R²** (Coefficient of Determination)
 -	Measure the **time taken** for each optimization method to complete.
5.	**Comparison**:
 -	Summarize the results in a table format, comparing the performance metrics and optimization time for each technique.