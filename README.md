## Libraries Used

- **numpy:** For numerical operations and handling arrays.  
- **pandas:** For data manipulation and analysis, including loading and cleaning the dataset.  
- **matplotlib & seaborn:** For data visualization, including plotting distributions, boxplots, and heatmaps to detect outliers and patterns.  
- **scikit-learn:** For preprocessing tasks such as encoding categorical variables and scaling numerical features.

## Steps

1. **Data Import & Initial Exploration:**  
   Loaded the Titanic dataset and explored its structure, checked data types, and identified missing values using `isnull().sum()`.

2. **Handling Missing Values:**  
   Filled missing `Age` values with the median to avoid skew from outliers. Filled missing `Embarked` values with the most frequent category (mode). Dropped the `Cabin` column due to excessive missing data.

3. **Encoding Categorical Variables:**  
   Converted categorical columns `Sex` and `Embarked` into numerical format using label encoding and one-hot encoding respectively, to make data suitable for machine learning models.

4. **Normalization / Standardization:**  
   Scaled numerical features like `Age` and `Fare` using standard scaling to bring all features to the same scale, improving model performance.

5. **Outlier Visualization and Removal:**  
   Used boxplots to identify and remove outliers in numerical columns, which helped reduce noise and potential bias in the dataset.

6. **Final Dataset:**  
   The cleaned and preprocessed dataset, ready for further analysis or predictive modeling, free of missing values, properly encoded, normalized, and cleaned from outliers.
