# Working with Data

Data is the fuel that powers machine learning. The quality of your data directly determines the quality of your models. This guide covers essential data handling skills that every ML practitioner needs.

## Data Types and Structures

Understanding your data types is the first step in any ML project.

### Numerical Data

**Continuous**: Values that can take any number within a range (temperature, price, age). These can be used directly in most ML algorithms.

**Discrete**: Countable values (number of items, rating from 1-5). May need special handling depending on the algorithm.

### Categorical Data

**Nominal**: Categories without inherent order (color, country, product type). Must be encoded for ML algorithms.

**Ordinal**: Categories with a meaningful order (education level, satisfaction rating). The order matters but distances between categories may not be equal.

### Text Data

Unstructured text requires special preprocessing: tokenization, normalization, and conversion to numerical representations (embeddings).

### Time Series Data

Data points indexed by time. Requires careful handling to avoid data leakage and to capture temporal patterns.

## Data Cleaning

Real-world data is messy. Cleaning is often 80% of the work in ML projects.

### Handling Missing Values

**Detection**: First, understand the pattern of missingness. Is it random, or does missingness correlate with certain features?

```python
import pandas as pd

# Check missing values
df.isnull().sum()

# Visualize missing patterns
import missingno as msno
msno.matrix(df)
```

**Strategies**:

- **Deletion**: Remove rows or columns with missing values. Only appropriate when missingness is random and data is plentiful.
- **Imputation**: Fill missing values with mean, median, mode, or predicted values. Choose based on data distribution and missingness pattern.
- **Indicator Variables**: Create a binary feature indicating whether the value was missing. Useful when missingness itself is informative.

```python
# Mean imputation with missing indicator
df['feature_imputed'] = df['feature'].fillna(df['feature'].mean())
df['feature_was_missing'] = df['feature'].isnull().astype(int)
```

### Handling Outliers

Outliers can significantly impact model training, especially for algorithms sensitive to scale.

**Detection**:
- Statistical methods: Values beyond 3 standard deviations, or outside 1.5 * IQR
- Visual methods: Box plots, scatter plots
- Domain knowledge: Values that don't make sense in context

**Handling**:
- **Remove**: If outliers are errors or irrelevant
- **Cap/Winsorize**: Replace extreme values with threshold values
- **Transform**: Log transformation can reduce the impact of outliers
- **Keep**: If outliers are valid and important (use robust algorithms)

### Data Type Corrections

Ensure columns have appropriate types. Common issues:

- Numbers stored as strings
- Dates stored as strings
- Categories stored as numbers
- Mixed types in a single column

```python
# Convert types
df['date'] = pd.to_datetime(df['date'])
df['category'] = df['category'].astype('category')
df['amount'] = pd.to_numeric(df['amount'], errors='coerce')
```

### Duplicate Handling

Duplicates can bias your model and inflate performance metrics.

```python
# Find duplicates
df.duplicated().sum()

# Remove duplicates
df = df.drop_duplicates()

# Remove duplicates based on specific columns
df = df.drop_duplicates(subset=['user_id', 'timestamp'])
```

## Feature Engineering

Creating informative features from raw data is often what separates good models from great ones.

### Encoding Categorical Variables

**One-Hot Encoding**: Creates binary columns for each category. Use for nominal variables with few categories.

```python
pd.get_dummies(df, columns=['color'])
# color_red, color_blue, color_green columns
```

**Label Encoding**: Assigns integers to categories. Use for ordinal variables or tree-based models.

```python
from sklearn.preprocessing import LabelEncoder
le = LabelEncoder()
df['category_encoded'] = le.fit_transform(df['category'])
```

**Target Encoding**: Replaces categories with the mean of the target variable. Powerful but requires careful handling to avoid leakage.

### Numerical Transformations

**Scaling**: Brings features to similar ranges. Essential for distance-based algorithms and neural networks.

```python
from sklearn.preprocessing import StandardScaler, MinMaxScaler

# Standardization: mean=0, std=1
scaler = StandardScaler()
df_scaled = scaler.fit_transform(df)

# Min-Max: scales to [0, 1]
scaler = MinMaxScaler()
df_scaled = scaler.fit_transform(df)
```

**Log Transformation**: Reduces skewness and the impact of outliers.

```python
df['log_income'] = np.log1p(df['income'])  # log1p handles zeros
```

**Binning**: Converts continuous variables to categorical. Useful when the relationship with target is non-linear.

```python
df['age_group'] = pd.cut(df['age'], bins=[0, 18, 35, 50, 65, 100], 
                         labels=['child', 'young_adult', 'adult', 'middle_age', 'senior'])
```

### Creating New Features

**Interaction Features**: Combinations of existing features that capture relationships.

```python
df['price_per_sqft'] = df['price'] / df['square_feet']
df['income_to_debt_ratio'] = df['income'] / (df['debt'] + 1)
```

**Aggregation Features**: Summary statistics grouped by categories.

```python
# Average purchase amount per customer
customer_avg = df.groupby('customer_id')['amount'].mean()
df['customer_avg_purchase'] = df['customer_id'].map(customer_avg)
```

**Time-Based Features**: Extract components from datetime.

```python
df['day_of_week'] = df['date'].dt.dayofweek
df['month'] = df['date'].dt.month
df['is_weekend'] = df['day_of_week'].isin([5, 6]).astype(int)
```

## Train/Validation/Test Splits

Proper data splitting is crucial for reliable model evaluation.

### Why Split Data?

- **Training Set**: Used to train the model (learn parameters)
- **Validation Set**: Used to tune hyperparameters and make modeling decisions
- **Test Set**: Used only once at the end to estimate real-world performance

### Basic Split

```python
from sklearn.model_selection import train_test_split

# First split: separate test set
X_temp, X_test, y_temp, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42
)

# Second split: separate validation from training
X_train, X_val, y_train, y_val = train_test_split(
    X_temp, y_temp, test_size=0.25, random_state=42  # 0.25 of 0.8 = 0.2
)
# Result: 60% train, 20% validation, 20% test
```

### Stratified Split

For classification, ensure each split has similar class proportions.

```python
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, stratify=y, random_state=42
)
```

### Time-Based Split

For time series, always split chronologically to avoid leakage.

```python
# Sort by time
df = df.sort_values('date')

# Split by date
train = df[df['date'] < '2024-01-01']
val = df[(df['date'] >= '2024-01-01') & (df['date'] < '2024-06-01')]
test = df[df['date'] >= '2024-06-01']
```

### Cross-Validation

For more robust evaluation, especially with limited data.

```python
from sklearn.model_selection import cross_val_score, KFold

kfold = KFold(n_splits=5, shuffle=True, random_state=42)
scores = cross_val_score(model, X, y, cv=kfold, scoring='accuracy')
print(f"Mean accuracy: {scores.mean():.3f} (+/- {scores.std():.3f})")
```

## Data Leakage

Data leakage occurs when information from outside the training dataset is used to create the model, leading to overly optimistic performance estimates that don't generalize.

### Common Sources of Leakage

**Target Leakage**: Features that contain information about the target that wouldn't be available at prediction time.

```python
# BAD: Using future information
df['will_churn_next_month']  # This IS the target, not a feature

# BAD: Using information derived from the target
df['avg_purchase_after_signup']  # Includes future purchases
```

**Train-Test Contamination**: Information from the test set influencing training.

```python
# BAD: Fitting scaler on all data
scaler.fit(X)  # Includes test data statistics
X_train_scaled = scaler.transform(X_train)

# GOOD: Fit only on training data
scaler.fit(X_train)
X_train_scaled = scaler.transform(X_train)
X_test_scaled = scaler.transform(X_test)
```

**Temporal Leakage**: Using future information to predict the past.

```python
# BAD: Random split for time series
# Test set might contain earlier dates than training set

# GOOD: Chronological split
train = data[data['date'] < cutoff_date]
test = data[data['date'] >= cutoff_date]
```

### Detecting Leakage

Signs that you might have leakage:
- Unrealistically high performance (99%+ accuracy on a hard problem)
- Large gap between cross-validation and holdout performance
- Model relies heavily on a single feature
- Performance drops dramatically in production

### Prevention Strategies

1. **Understand your features**: Know what each feature represents and when it becomes available
2. **Simulate production**: Only use information that would be available at prediction time
3. **Pipeline everything**: Use sklearn pipelines to ensure preprocessing is fit only on training data
4. **Time-aware validation**: For temporal data, always validate on future data

```python
from sklearn.pipeline import Pipeline

# Preprocessing is automatically fit only on training folds
pipeline = Pipeline([
    ('scaler', StandardScaler()),
    ('model', LogisticRegression())
])

cross_val_score(pipeline, X, y, cv=5)
```

## Try This

1. **Data Cleaning Exercise**: Download a messy dataset (Kaggle has many). Identify and handle missing values, outliers, and duplicates. Document your decisions.

2. **Feature Engineering Challenge**: Take a dataset with datetime and categorical columns. Create at least 10 new features and evaluate which ones improve model performance.

3. **Leakage Detection**: Given a model with suspiciously high accuracy, investigate the features to identify potential sources of leakage.

4. **Cross-Validation Comparison**: Compare the results of different cross-validation strategies (KFold, StratifiedKFold, TimeSeriesSplit) on the same dataset.

## Further Reading

- "Feature Engineering for Machine Learning" by Alice Zheng and Amanda Casari
- Kaggle's Feature Engineering course (free)
- "Data Cleaning" chapter in "Python for Data Analysis" by Wes McKinney
- Scikit-learn documentation on preprocessing and cross-validation
