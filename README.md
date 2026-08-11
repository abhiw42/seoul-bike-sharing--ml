Seoul Bike Sharing Demand Prediction 🚲

A machine learning project for predicting bike-sharing demand using weather conditions, temporal information, seasonal patterns, and other operational features from the Seoul Bike Sharing Demand dataset.

The project follows an end-to-end machine learning workflow including data extraction, data auditing, cleaning, exploratory data analysis, feature engineering, feature selection, model training, and performance evaluation.

⸻

📌 Project Overview

Bike-sharing systems need accurate demand forecasts to efficiently manage bike availability and meet customer demand.

This project aims to predict the number of rented bikes based on factors such as:

* Hour of the day
* Temperature
* Humidity
* Wind speed
* Visibility
* Dew point temperature
* Solar radiation
* Rainfall
* Snowfall
* Season
* Holiday
* Weekday/weekend
* Date-related features

The problem is formulated as a supervised regression problem, where the target variable is:

Rented Bike Count

⸻

🎯 Objectives

The main objectives of this project are:

1. Extract and understand the Seoul Bike Sharing dataset.
2. Perform a comprehensive data audit.
3. Clean and validate the dataset.
4. Perform exploratory data analysis (EDA).
5. Identify important patterns and relationships.
6. Engineer meaningful features.
7. Apply feature encoding and scaling.
8. Select the most important predictive features.
9. Train multiple regression models.
10. Compare models using RMSE, MAE, and R².
11. Identify the best-performing model for bike demand prediction.

⸻

📊 Dataset

The project uses the Seoul Bike Sharing Demand Dataset, which contains hourly bike rental information along with weather and seasonal conditions.

Dataset Characteristics

Property	Value
Original Rows	8,760
Original Columns	14
Target Variable	Rented Bike Count
Problem Type	Regression
Data Frequency	Hourly
Location	Seoul, South Korea

The dataset contains both numerical and categorical variables describing bike rentals and environmental conditions.

⸻

🗂️ Features

Important variables used in the analysis include:

Feature	Description
Rented Bike Count	Number of bikes rented
Hour	Hour of the day
Temperature	Temperature in °C
Humidity	Relative humidity
Wind Speed	Wind speed
Visibility	Visibility level
Dew Point Temperature	Dew point temperature
Solar Radiation	Solar radiation level
Rainfall	Rainfall amount
Snowfall	Snowfall amount
Seasons	Season of the year
Holiday	Holiday indicator
Functioning Day	Whether the bike-sharing system was functioning

Additional temporal and derived features were created during feature engineering.

⸻

🔄 Project Workflow

Dataset
   │
   ▼
Data Extraction
   │
   ▼
Schema / Data Dictionary
   │
   ▼
Data Audit
   │
   ▼
Data Cleaning
   │
   ▼
Exploratory Data Analysis
   │
   ▼
Feature Engineering
   │
   ├── Temporal Features
   ├── Categorical Encoding
   ├── Data Augmentation
   └── Feature Scaling
   │
   ▼
Feature Importance
   │
   ▼
Feature Selection
   │
   ▼
Train/Test Split
   │
   ▼
Regression Models
   │
   ├── Linear Regression
   ├── Random Forest
   ├── LASSO
   ├── Ridge
   ├── Gradient Boosting
   └── XGBoost
   │
   ▼
Model Evaluation
   │
   ▼
Model Comparison

⸻

🔍 Data Extraction

The dataset was acquired from the UCI Machine Learning Repository.

The notebook uses automated downloading and stores the dataset for reproducibility.

Because the dataset contains Korean characters, the appropriate cp949 encoding was used while loading the data.

A separate data dictionary/schema was also generated to document the dataset structure.

⸻

🧹 Data Audit & Cleaning

A comprehensive audit was performed to understand the quality and structure of the dataset.

Data Audit Findings

* 8,760 rows and 14 columns in the original dataset.
* No missing values were detected.
* No duplicate records were found.
* Data types were checked and validated.
* Negative temperature and dew-point values were retained because they represent valid physical conditions.
* Non-functioning days were removed as part of logical data cleaning.

Outlier Analysis

Boxplots were created for continuous variables to identify potential outliers.

Rather than automatically removing observations, the project evaluated whether extreme values represented realistic environmental or demand conditions.

Examples include:

* High bike demand → potentially genuine high-demand periods.
* Extreme temperatures → realistic seasonal conditions.
* High rainfall/snowfall → legitimate weather events.
* High wind speed → possible extreme weather conditions.

Therefore, the identified observations were generally not removed simply because they were statistically extreme.

⸻

📈 Exploratory Data Analysis

Extensive EDA was performed to understand bike rental behavior.

The analysis included:

* Summary statistics
* Data types and dataset structure
* Unique value analysis
* Distribution analysis
* Histograms
* Boxplots
* Seasonal analysis
* Monthly analysis
* Quarterly analysis
* Hourly demand analysis
* Weekday/weekend analysis
* Weather relationship analysis

Key Insights

Some important patterns identified were:

* Bike rentals show strong variation throughout the day.
* Demand peaks during evening hours, particularly around 6 PM.
* Seasonal patterns significantly influence bike demand.
* Summer months generally show higher rental activity.
* Weekday and weekend demand patterns differ.
* Weather variables such as temperature, humidity, rainfall, and solar radiation influence rental demand.
* Bike demand is not purely linear and contains significant nonlinear relationships.

⸻

⚙️ Feature Engineering

Several feature engineering techniques were applied to improve model performance.

1. Temporal Feature Extraction

The Date column was converted into a datetime format and temporal information was extracted.

Features included:

* Day
* Month
* Year
* Weekday indicator

A derived feature called:

isWeekday

was also created to distinguish weekdays from weekends.

⸻

2. Categorical Encoding

Categorical variables were converted into machine-readable representations.

Examples include:

* One-Hot Encoding for Seasons
* Encoding for Holiday
* Encoding for Functioning Day

⸻

3. Data Augmentation

Gaussian noise injection was used to synthetically expand the training data.

The dataset was expanded from approximately:

8,465 → 10,158 rows

This was used to provide additional training samples while maintaining the overall characteristics of the original data.

⸻

4. Feature Scaling

Z-score standardization was applied to numerical features.

The standardization follows:

z = (x - μ) / σ

where:

* x = original value
* μ = mean
* σ = standard deviation

Scaling ensures numerical features are placed on a comparable scale, which is particularly useful for linear and regularized regression models.

⸻

🌲 Feature Importance & Selection

A Random Forest Regressor was used to evaluate feature importance.

Feature importance analysis helped identify the variables that contributed most to predicting bike rental demand.

The analysis showed that features such as:

* Hour
* Temperature
* Weekday indicator
* Season

provided meaningful predictive information.

The most influential features were then selected to create a more focused model input.

⸻

🤖 Machine Learning Models

Six regression algorithms were trained and evaluated.

1. Multiple Linear Regression

Used as the baseline model.

Linear regression provides an interpretable baseline but assumes a relatively linear relationship between predictors and the target.

⸻

2. Random Forest Regressor

Random Forest was used because it can:

* Capture nonlinear relationships
* Model feature interactions
* Handle complex tabular data
* Capture demand patterns across different hours and seasons
* Provide feature importance scores

⸻

3. LASSO Regression

LASSO regression was included as a regularized linear model.

It applies L1 regularization and can shrink less important coefficients toward zero.

⸻

4. Ridge Regression

Ridge regression was used as another regularized linear model.

It applies L2 regularization to reduce the effect of multicollinearity and prevent overly large coefficients.

⸻

5. Gradient Boosting Regressor

Gradient Boosting was used to model nonlinear relationships by sequentially improving weak learners.

⸻

6. XGBoost

XGBoost was included as a powerful gradient-boosting approach for structured/tabular data.

The model was configured with parameters including:

n_estimators = 300
learning_rate = 0.05
max_depth = 6
subsample = 0.8
colsample_bytree = 0.8
random_state = 42

⸻

📊 Model Performance

The models were evaluated using:

RMSE

Root Mean Squared Error measures the average magnitude of prediction errors while giving greater weight to larger errors.

RMSE = √(Mean Squared Error)

Lower RMSE is better.

MAE

Mean Absolute Error represents the average absolute difference between actual and predicted values.

MAE = Mean(|Actual - Predicted|)

Lower MAE is better.

R² Score

R² measures how much of the variation in the target variable is explained by the model.

Higher R² is better.

⸻

🏆 Model Comparison

Model	RMSE	MAE	R²
Linear Regression	434.47	328.69	0.5326
Random Forest	171.05	92.02	0.9276
LASSO Regression	434.47	328.69	0.5326
Ridge Regression	434.47	328.68	0.5326
Gradient Boosting	234.04	150.22	0.8644
XGBoost	162.73	90.46	0.9344

🥇 Best Model: XGBoost

Based on the test-set results, XGBoost achieved the best overall performance:

* RMSE: 162.73
* MAE: 90.46
* R²: 0.9344

This indicates that the XGBoost model explains approximately 93.44% of the variance in bike rental demand on the evaluation set.

Random Forest also performed very strongly with an R² of approximately 0.928, while Gradient Boosting achieved approximately 0.864.

The linear and regularized linear models performed considerably worse, indicating that the relationship between the input variables and bike demand is substantially nonlinear.

⸻

📉 Actual vs Predicted Analysis

Actual-vs-predicted plots were generated for the different regression models.

These visualizations were used to determine how closely the predicted bike demand follows the actual rental counts.

The nonlinear ensemble models generally produced predictions much closer to the observed values than the linear models.

⸻

🛠️ Technologies Used

Programming Language

* Python

Libraries

* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* XGBoost
* OpenPyXL

Environment

* Google Colab / Jupyter Notebook

⸻

📁 Project Structure

Seoul-Bike-Sharing-Demand-Prediction/
│
├── seoul.ipynb
├── data_dictionary.xlsx
├── README.md
└── dataset/
    └── SeoulBikeData.csv

The dataset may need to be downloaded separately depending on how the repository is configured.

⸻

🚀 How to Run

1. Clone the repository

git clone https://github.com/your-username/seoul-bike-sharing-demand-prediction.git

2. Navigate to the project

cd seoul-bike-sharing-demand-prediction

3. Install dependencies

pip install pandas numpy matplotlib seaborn scikit-learn xgboost openpyxl

4. Open the notebook

jupyter notebook seoul.ipynb

Alternatively, the notebook can be opened directly using Google Colab.

5. Run the cells

Execute the notebook cells sequentially to reproduce:

* Data extraction
* Data audit
* Data cleaning
* EDA
* Feature engineering
* Feature selection
* Model training
* Model evaluation
* Model comparison

⸻

📌 Key Takeaways

The project demonstrates an end-to-end machine learning workflow for a real-world demand forecasting problem.

Major findings:

* Bike demand is strongly influenced by time of day and weather conditions.
* Demand patterns are nonlinear.
* Feature engineering improved the representation of temporal and categorical information.
* Tree-based ensemble models significantly outperformed linear models.
* XGBoost achieved the best performance, with an R² of 0.9344.
* Random Forest also achieved excellent performance with an R² of 0.9276.
* Linear, Ridge, and LASSO models achieved approximately 0.53 R², showing the limitations of simple linear relationships for this problem.

⸻

🔮 Future Improvements

Potential improvements for future versions include:

* Hyperparameter tuning using GridSearchCV or RandomizedSearchCV.
* Time-series-aware train/test validation.
* Cross-validation using time-based splits.
* Additional lag and rolling-window features.
* More advanced time-series models.
* Model explainability using SHAP.
* Deployment as a REST API.
* Building an interactive bike-demand prediction dashboard using Streamlit or Power BI.
* Real-time demand prediction using live weather and bike availability data.

⸻

👨‍💻 Author

Abhinav

MSc Data Science & Artificial Intelligence
BITS Pilani Digital

⸻

📄 License

This project is intended for educational and academic purposes.
