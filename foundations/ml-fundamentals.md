# Machine Learning Fundamentals

Machine learning enables computers to learn patterns from data without being explicitly programmed. This guide covers the core concepts, algorithms, and evaluation techniques you need to understand before diving into deep learning and LLMs.

## Types of Machine Learning

### Supervised Learning

The model learns from labeled examples to make predictions on new data.

**Classification**: Predicting a category (spam/not spam, disease diagnosis, image recognition)

**Regression**: Predicting a continuous value (house prices, temperature, stock prices)

```python
# Classification example
from sklearn.linear_model import LogisticRegression
model = LogisticRegression()
model.fit(X_train, y_train)  # y_train contains class labels
predictions = model.predict(X_test)

# Regression example
from sklearn.linear_model import LinearRegression
model = LinearRegression()
model.fit(X_train, y_train)  # y_train contains continuous values
predictions = model.predict(X_test)
```

### Unsupervised Learning

The model finds patterns in data without labels.

**Clustering**: Grouping similar items (customer segmentation, document grouping)

**Dimensionality Reduction**: Reducing the number of features while preserving information (PCA, t-SNE)

**Anomaly Detection**: Identifying unusual patterns (fraud detection, system monitoring)

```python
# Clustering example
from sklearn.cluster import KMeans
kmeans = KMeans(n_clusters=3)
clusters = kmeans.fit_predict(X)  # No labels needed
```

### Reinforcement Learning

The model learns by interacting with an environment and receiving rewards or penalties. Used in game playing, robotics, and recommendation systems.

## Core Concepts

### The Learning Process

1. **Define the problem**: What are you trying to predict? What data do you have?
2. **Prepare the data**: Clean, transform, and split the data
3. **Choose a model**: Select an algorithm appropriate for your problem
4. **Train the model**: Fit the model to training data
5. **Evaluate**: Measure performance on held-out data
6. **Iterate**: Improve based on results

### Bias-Variance Tradeoff

**Bias**: Error from overly simplistic assumptions. High bias models underfit the data.

**Variance**: Error from sensitivity to small fluctuations in training data. High variance models overfit.

The goal is to find the sweet spot: complex enough to capture patterns, simple enough to generalize.

```
Total Error = Bias² + Variance + Irreducible Error
```

**Underfitting** (High Bias):
- Model is too simple
- Poor performance on both training and test data
- Solution: Use more complex model, add features

**Overfitting** (High Variance):
- Model memorizes training data including noise
- Great training performance, poor test performance
- Solution: Regularization, more data, simpler model

### Regularization

Techniques to prevent overfitting by penalizing model complexity.

**L1 Regularization (Lasso)**: Adds absolute value of weights to loss. Can drive weights to exactly zero, performing feature selection.

**L2 Regularization (Ridge)**: Adds squared weights to loss. Shrinks weights but doesn't eliminate them.

```python
from sklearn.linear_model import Ridge, Lasso

# L2 regularization
ridge = Ridge(alpha=1.0)
ridge.fit(X_train, y_train)

# L1 regularization
lasso = Lasso(alpha=0.1)
lasso.fit(X_train, y_train)
```

**Dropout** (for neural networks): Randomly sets neurons to zero during training, preventing co-adaptation.

**Early Stopping**: Stop training when validation performance stops improving.

## Common Algorithms

### Linear Models

**Linear Regression**: Predicts a continuous target as a weighted sum of features.

```python
# prediction = w1*x1 + w2*x2 + ... + bias
```

Simple, interpretable, fast. Works well when relationships are approximately linear.

**Logistic Regression**: Despite the name, used for classification. Applies sigmoid function to linear combination to get probabilities.

```python
from sklearn.linear_model import LogisticRegression
model = LogisticRegression()
model.fit(X_train, y_train)
probabilities = model.predict_proba(X_test)
```

### Tree-Based Models

**Decision Trees**: Make predictions by learning a series of if-then rules from data.

Pros: Interpretable, handles non-linear relationships, no feature scaling needed
Cons: Prone to overfitting, unstable (small data changes can produce very different trees)

```python
from sklearn.tree import DecisionTreeClassifier
tree = DecisionTreeClassifier(max_depth=5)
tree.fit(X_train, y_train)
```

**Random Forests**: Ensemble of decision trees, each trained on a random subset of data and features. Reduces overfitting through averaging.

```python
from sklearn.ensemble import RandomForestClassifier
rf = RandomForestClassifier(n_estimators=100, max_depth=10)
rf.fit(X_train, y_train)
```

**Gradient Boosting (XGBoost, LightGBM, CatBoost)**: Builds trees sequentially, each correcting errors of previous trees. Often the best performer on tabular data.

```python
from xgboost import XGBClassifier
xgb = XGBClassifier(n_estimators=100, learning_rate=0.1, max_depth=5)
xgb.fit(X_train, y_train)
```

### Support Vector Machines

Finds the hyperplane that best separates classes with maximum margin. Can handle non-linear boundaries using kernel functions.

```python
from sklearn.svm import SVC
svm = SVC(kernel='rbf', C=1.0)
svm.fit(X_train, y_train)
```

### K-Nearest Neighbors

Classifies based on the majority class of k nearest training examples. Simple but can be slow for large datasets.

```python
from sklearn.neighbors import KNeighborsClassifier
knn = KNeighborsClassifier(n_neighbors=5)
knn.fit(X_train, y_train)
```

### Naive Bayes

Applies Bayes' theorem with the assumption that features are independent. Fast and works well for text classification.

```python
from sklearn.naive_bayes import MultinomialNB
nb = MultinomialNB()
nb.fit(X_train, y_train)
```

## Evaluation Metrics

Choosing the right metric is crucial. The best metric depends on your problem and business context.

### Classification Metrics

**Accuracy**: Proportion of correct predictions. Misleading for imbalanced classes.

```python
accuracy = (TP + TN) / (TP + TN + FP + FN)
```

**Precision**: Of all positive predictions, how many were correct? Use when false positives are costly.

```python
precision = TP / (TP + FP)
```

**Recall (Sensitivity)**: Of all actual positives, how many did we catch? Use when false negatives are costly.

```python
recall = TP / (TP + FN)
```

**F1 Score**: Harmonic mean of precision and recall. Balances both concerns.

```python
f1 = 2 * (precision * recall) / (precision + recall)
```

**ROC-AUC**: Area under the ROC curve. Measures ability to distinguish classes across all thresholds. Good for comparing models.

```python
from sklearn.metrics import accuracy_score, precision_score, recall_score, f1_score, roc_auc_score

print(f"Accuracy: {accuracy_score(y_test, predictions):.3f}")
print(f"Precision: {precision_score(y_test, predictions):.3f}")
print(f"Recall: {recall_score(y_test, predictions):.3f}")
print(f"F1: {f1_score(y_test, predictions):.3f}")
print(f"ROC-AUC: {roc_auc_score(y_test, probabilities[:, 1]):.3f}")
```

**Confusion Matrix**: Shows all prediction outcomes in a table.

```python
from sklearn.metrics import confusion_matrix, ConfusionMatrixDisplay

cm = confusion_matrix(y_test, predictions)
ConfusionMatrixDisplay(cm).plot()
```

### Regression Metrics

**Mean Squared Error (MSE)**: Average squared difference between predictions and actuals. Penalizes large errors heavily.

**Root Mean Squared Error (RMSE)**: Square root of MSE. In the same units as the target.

**Mean Absolute Error (MAE)**: Average absolute difference. More robust to outliers than MSE.

**R² (Coefficient of Determination)**: Proportion of variance explained by the model. 1.0 is perfect, 0 means no better than predicting the mean.

```python
from sklearn.metrics import mean_squared_error, mean_absolute_error, r2_score

mse = mean_squared_error(y_test, predictions)
rmse = np.sqrt(mse)
mae = mean_absolute_error(y_test, predictions)
r2 = r2_score(y_test, predictions)
```

### Choosing Metrics

Consider the business impact:
- **Medical diagnosis**: High recall (don't miss sick patients), accept lower precision
- **Spam filter**: Balance precision and recall (don't miss important emails, don't flood with spam)
- **Fraud detection**: High precision (don't block legitimate transactions), but also need reasonable recall

## Hyperparameter Tuning

Hyperparameters are settings that control the learning process (unlike model parameters which are learned from data).

### Grid Search

Exhaustively tries all combinations of specified hyperparameter values.

```python
from sklearn.model_selection import GridSearchCV

param_grid = {
    'n_estimators': [50, 100, 200],
    'max_depth': [5, 10, 15],
    'min_samples_split': [2, 5, 10]
}

grid_search = GridSearchCV(
    RandomForestClassifier(),
    param_grid,
    cv=5,
    scoring='f1'
)
grid_search.fit(X_train, y_train)

print(f"Best parameters: {grid_search.best_params_}")
print(f"Best score: {grid_search.best_score_:.3f}")
```

### Random Search

Samples random combinations. Often more efficient than grid search for large parameter spaces.

```python
from sklearn.model_selection import RandomizedSearchCV
from scipy.stats import randint, uniform

param_distributions = {
    'n_estimators': randint(50, 500),
    'max_depth': randint(3, 20),
    'min_samples_split': randint(2, 20)
}

random_search = RandomizedSearchCV(
    RandomForestClassifier(),
    param_distributions,
    n_iter=50,
    cv=5,
    scoring='f1'
)
random_search.fit(X_train, y_train)
```

### Best Practices

1. **Start simple**: Begin with default hyperparameters, establish a baseline
2. **Understand the hyperparameters**: Know what each one does before tuning
3. **Use cross-validation**: Don't tune on a single train/validation split
4. **Don't over-tune**: Excessive tuning can lead to overfitting the validation set

## Model Selection

### When to Use What

**Linear Models**: When interpretability is important, relationships are approximately linear, or as a baseline.

**Tree-Based Models**: For tabular data, when you need feature importance, when relationships are non-linear.

**Gradient Boosting**: When you need the best performance on tabular data and have time to tune.

**Neural Networks**: For unstructured data (images, text, audio), very large datasets, or complex patterns.

### Ensemble Methods

Combining multiple models often improves performance.

**Bagging**: Train multiple models on different data subsets, average predictions (Random Forest)

**Boosting**: Train models sequentially, each focusing on previous errors (XGBoost)

**Stacking**: Use predictions from multiple models as features for a meta-model

```python
from sklearn.ensemble import VotingClassifier

ensemble = VotingClassifier(
    estimators=[
        ('rf', RandomForestClassifier()),
        ('xgb', XGBClassifier()),
        ('lr', LogisticRegression())
    ],
    voting='soft'  # Average probabilities
)
ensemble.fit(X_train, y_train)
```

## Try This

1. **Algorithm Comparison**: Take a classification dataset and compare at least 5 different algorithms. Use cross-validation and multiple metrics.

2. **Overfitting Experiment**: Train a decision tree with no depth limit. Observe training vs test performance. Then add regularization (max_depth, min_samples_leaf) and see how it changes.

3. **Hyperparameter Tuning**: Take a gradient boosting model and use RandomizedSearchCV to find good hyperparameters. Compare to default parameters.

4. **Metric Selection**: For an imbalanced classification problem, compare how different metrics (accuracy, F1, ROC-AUC) rank the same set of models.

## Further Reading

- "An Introduction to Statistical Learning" by James, Witten, Hastie, and Tibshirani (free PDF)
- "Hands-On Machine Learning with Scikit-Learn, Keras, and TensorFlow" by Aurélien Géron
- Scikit-learn documentation and tutorials
- Kaggle Learn courses on Machine Learning
