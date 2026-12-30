# Task 2: Data Preparation – Laptop Price Dataset

## Objective

The objective of this task was to prepare the Laptop Price dataset for machine learning by cleaning the data, handling missing values, correcting data types, removing duplicates, investigating outliers, performing Exploratory Data Analysis (EDA), selecting relevant features, splitting the dataset, and encoding categorical variables.

## Dataset

- **Dataset Name:** Laptop Data
- **Source:** Kaggle
- **File Name:** `laptop_data.csv`
- **Target Variable:** Price

The dataset contains information about different laptops, including their company, product type, RAM, CPU, GPU, memory, weight, screen size, operating system, and price.

## Steps Performed

### 1. Loading the Dataset

Loaded the `laptop_data.csv` dataset from Kaggle using Pandas and examined its structure, columns, and initial records.

### 2. Handling Missing Values

- Checked all columns for missing values.
- Removed rows containing missing values in the target variable (`Price`) because missing target values cannot be reliably used for supervised learning.
- The remaining missing values were found in the `Weight` and `Inches` columns.
- Filled these missing values using the median because the median is less sensitive to outliers than the mean.

### 3. Correcting Data Types

Identified columns containing numerical information but stored as strings.

Converted the following columns into appropriate numerical data types:

- `Ram`
- `Weight`
- `Inches`

This ensured that numerical operations and statistical analysis could be performed correctly.

### 4. Removing Duplicate Records

Checked the dataset for duplicate rows and identified 29 complete duplicate records.

Removed these duplicate rows to avoid unnecessary repetition and maintain data quality.

### 5. Checking Categorical Data Consistency

Examined categorical columns such as `Company`, `TypeName`, `Cpu`, `Gpu`, `Memory`, and `OpSys`.

Checked for inconsistencies such as differences in capitalization or category naming. No case-sensitivity mismatches requiring correction were identified.

### 6. Statistical Analysis

Used the Pandas `.describe()` function to understand the statistical properties of numerical columns.

Examined values such as:

- Mean and standard deviation
- Minimum and maximum values
- Quartiles (25%, 50%, and 75%)

During this analysis, identified physically unrealistic values in columns such as `Weight` and `Inches`. Investigated and removed records containing implausible measurements.

Rechecked the statistical summary after cleaning to verify that the numerical values were within more reasonable ranges.

### 7. Outlier Detection and Treatment

Performed outlier analysis using statistical methods and visualizations.

Investigated extreme values to distinguish between genuine observations and suspicious records. Retained plausible observations, such as heavier gaming laptops, and removed only the records considered unrealistic.

### 8. Exploratory Data Analysis (EDA)

Performed univariate and bivariate analysis to understand the dataset and identify relationships between different features.

Visualizations included:

- Histograms
- Bar charts
- Box plots
- Scatter plots
- Correlation heatmap

The analysis helped understand price distributions, laptop categories, company-wise price variations, and relationships between numerical features.

### 9. Feature Selection

Selected five important features for predicting laptop prices:

| Feature | Reason for Selection |
|---|---|
| RAM | RAM showed a strong positive correlation with laptop price and was one of the most relevant numerical features. |
| CPU | The processor plays an important role in laptop performance and influences its price. |
| GPU | Graphics processing capability is an important factor, particularly for gaming and high-performance laptops. |
| Memory | Storage capacity and storage type, such as SSD and HDD, can influence laptop pricing. |
| TypeName | Laptop categories such as Notebook, Netbook, Ultrabook, and Gaming have different price ranges. |

Although the Company feature was also considered because brand value can influence pricing, TypeName was selected because laptop categories provide useful information about the product's purpose and specifications.

### 10. Train-Test Split

Separated the selected input features (`X`) and target variable (`y`).

Split the dataset into:

- **80% Training Data**
- **20% Testing Data**

The training data is used to prepare and train a machine learning model, while the testing data is kept separate to evaluate how well the model performs on unseen observations.

### 11. Encoding Categorical Features

Applied One-Hot Encoding to convert categorical input features into numerical representations that machine learning algorithms can process.

This step was performed after splitting the dataset into training and testing sets.

## Conclusion

In this task, the Laptop Price dataset was cleaned and prepared for machine learning. Missing values, incorrect data types, duplicate records, and unrealistic observations were handled. EDA was performed to understand the data, and five relevant features were selected based on their importance in predicting laptop prices. Finally, the data was divided into training and testing sets and categorical features were encoded.

The prepared dataset can now be used for the next stage of the machine learning workflow.

## Tools and Libraries Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn (if used)
- Scikit-learn
- Google Colab / Jupyter Notebook
- Kaggle Dataset
