# Multiclass Sparse Logistic Regression Explained

## Overview

This cell compares two approaches for classifying documents from the 20 Newsgroups dataset into one of 20 categories:

1. **One-versus-Rest logistic regression**, which trains one binary classifier for each class.
2. **Multinomial logistic regression**, which models all classes together.

The example uses sparse text features and an L1-regularized SAGA model. It compares test accuracy, model sparsity, and training time after a small number of optimization iterations.

## Importing Timing and Warning Utilities

```python
import timeit
import warnings
```

`timeit` is used to measure execution time. Its `default_timer()` function provides a high-resolution timer suitable for benchmarking short operations.

`warnings` provides control over Python warnings. This example uses it to suppress expected convergence warnings because the models are deliberately limited to a very small number of training iterations.

## Importing Plotting and Numerical Libraries

```python
import matplotlib.pyplot as plt
import numpy as np
```

`matplotlib.pyplot` provides functions for constructing and displaying the final chart. The common alias `plt` makes calls shorter.

`numpy` provides numerical arrays and operations. It is used to count classes, compare predictions with labels, calculate accuracy, and measure coefficient density.

## Loading Scikit-Learn Components

```python
from sklearn.datasets import fetch_20newsgroups_vectorized
from sklearn.exceptions import ConvergenceWarning
from sklearn.linear_model import LogisticRegression
from sklearn.model_selection import train_test_split
from sklearn.multiclass import OneVsRestClassifier
```

`fetch_20newsgroups_vectorized` loads a pre-vectorized version of the 20 Newsgroups text dataset. Each document is represented by a large, sparse numerical feature vector.

`ConvergenceWarning` is emitted when an iterative estimator stops before meeting its convergence criterion.

`LogisticRegression` is the classifier used in both experiments.

`train_test_split` divides the observations into training and testing sets.

`OneVsRestClassifier` wraps a binary classifier and trains one classifier for every class, allowing binary logistic regression to be used for multiclass prediction.

## Suppressing Expected Convergence Warnings

```python
warnings.filterwarnings("ignore", category=ConvergenceWarning, module="sklearn")
```

This filters out `ConvergenceWarning` messages originating from Scikit-Learn.

The warning is expected because some models are trained for only one, two, three, or five iterations. They may not have enough time to converge. In production code, convergence warnings should normally be investigated rather than suppressed.

## Starting the Total Runtime Timer

```python
t0 = timeit.default_timer()
```

This stores the time at which the overall example began. It is later used to report the complete execution time.

## Selecting the Optimization Algorithm

```python
# We use SAGA solver
solver = "saga"
```

SAGA is an optimization algorithm designed to scale to large datasets. It is suitable for sparse inputs and supports L1 and elastic-net regularization.

The variable is reused for every `LogisticRegression` instance.

## Limiting the Number of Samples

```python
# Turn down for faster run time
n_samples = 5_000
```

Only 5,000 documents are used so that the example runs quickly.

The underscore in `5_000` is a Python digit separator. It does not affect the value, which is `5000`.

## Loading the Dataset

```python
X, y = fetch_20newsgroups_vectorized(subset="all", return_X_y=True)
```

`subset="all"` loads the entire available dataset rather than only the predefined training or testing partition.

`return_X_y=True` instructs the function to return:

- `X`: A sparse document-feature matrix.
- `y`: The class label associated with each document.

The feature matrix has many columns because its vocabulary contains many distinct terms. It is sparse because most terms do not occur in most documents.

## Selecting a Subset of Rows

```python
X = X[:n_samples]
y = y[:n_samples]
```

These statements retain the first 5,000 feature rows and their matching labels.

The labels and features are sliced together so that each row of `X` remains paired with the correct value in `y`.

## Creating Training and Testing Sets

```python
X_train, X_test, y_train, y_test = train_test_split(
    X, y, random_state=42, stratify=y, test_size=0.1
)
```

`train_test_split` produces four values:

- `X_train`: Training document features.
- `X_test`: Testing document features.
- `y_train`: Labels used during training.
- `y_test`: Labels used only for evaluation.

The `test_size=0.1` argument places 10% of the selected observations, or 500 documents, in the test set. The remaining 4,500 documents form the training set.

`random_state=42` makes the split reproducible. Reusing the same seed produces the same partitions.

`stratify=y` keeps the class proportions approximately the same in both the training and test sets. This is useful for preventing minority classes from being poorly represented in either partition.

## Inspecting the Training Matrix

```python
train_samples, n_features = X_train.shape
```

For a matrix, `.shape` returns `(number_of_rows, number_of_columns)`.

- `train_samples` is the number of training documents.
- `n_features` is the vocabulary-feature count.

In the captured output, the values were 4,500 training documents and 130,107 features.

## Counting the Classes

```python
n_classes = np.unique(y).shape[0]
```

`np.unique(y)` returns the distinct labels in `y`. The first dimension of the resulting array is therefore the number of classes.

The result is 20 because the dataset contains 20 newsgroups.

## Printing Dataset Information

```python
print(
    f"Dataset 20newsgroup, train_samples={train_samples}, "
    f"n_features={n_features}, n_classes={n_classes}"
)
```

The formatted string reports the dataset dimensions. The captured output was:

```text
Dataset 20newsgroup, train_samples=4500, n_features=130107, n_classes=20
```

## Defining the Experiments

```python
models = {
    "ovr": {"name": "One versus Rest", "iters": [1, 2, 3]},
    "multinomial": {"name": "Multinomial", "iters": [1, 2, 5]},
}
```

This dictionary defines the two model strategies.

The `"ovr"` configuration uses one-versus-rest classification and runs with maximum iteration limits of 1, 2, and 3.

The `"multinomial"` configuration uses the multinomial logistic-regression estimator with iteration limits of 1, 2, and 5.

The `"name"` fields are descriptive labels for console output and the plot.

Each value in `"iters"` creates a fresh classifier. For example, the three-iteration run does not continue the two-iteration model; it trains a new model from the beginning with `max_iter=3`.

## Iterating Over Model Types

```python
for model in models:
```

This loops over the dictionary keys `"ovr"` and `"multinomial"`, causing the entire training, evaluation, and reporting process to run once for each strategy.

## Initializing Plot Data

```python
# Add initial chance-level values for plotting purpose
accuracies = [1 / n_classes]
times = [0]
densities = [1]
```

The lists begin with baseline values for plotting.

- `1 / n_classes` is the expected accuracy of making uniform random guesses among 20 classes, or 5%.
- `0` represents zero training time.
- `1` is an initial density placeholder.

The measured densities are later percentages. The density results are stored but are not included in the final plot.

## Retrieving the Current Configuration

```python
model_params = models[model]
```

This assigns the nested configuration dictionary for the active strategy to `model_params`. It provides convenient access to the strategy's name and iteration values.

## Testing Multiple Iteration Limits

```python
# Small number of epochs for fast runtime
for this_max_iter in model_params["iters"]:
```

The inner loop trains a model for each configured value of `max_iter`.

For SAGA, these iteration values effectively limit the number of passes or epochs over the training data. These intentionally small values provide fast execution, but they prevent the models from converging fully.

## Reporting the Active Experiment

```python
print(
    f"model={model_params['name']}, solver={solver} "
    f"Number of epochs: {this_max_iter}"
)
```

This prints the strategy, solver, and current iteration limit before training.

## Constructing Logistic Regression

```python
clf = LogisticRegression(
    l1_ratio=1,
    solver=solver,
    max_iter=this_max_iter,
    random_state=42,
)
```

### `l1_ratio`

`l1_ratio` controls the mixture of L1 and L2 penalties when `penalty="elasticnet"`:

- `l1_ratio=0`: Pure L2 regularization.
- `l1_ratio=1`: Pure L1 regularization.
- A value between 0 and 1: A mixture of L1 and L2.

L1 regularization encourages coefficients for unimportant features to become exactly zero. A model with many zero coefficients is sparse, which can be useful when the feature space contains more than 100,000 dimensions.

The cell does not explicitly set `penalty="elasticnet"`. Depending on the installed Scikit-Learn version, the default penalty may be L2, in which case `l1_ratio` has no effect or produces a warning.

To make the intended pure-L1 behavior explicit, use:

```python
LogisticRegression(
    penalty="l1",
    solver=solver,
    max_iter=this_max_iter,
    random_state=42,
)
```

Or explicitly retain the argument by using elastic-net:

```python
LogisticRegression(
    penalty="elasticnet",
    l1_ratio=1,
    solver=solver,
    max_iter=this_max_iter,
    random_state=42,
)
```

### `solver`

`solver=solver` passes the previously defined `"saga"` value to the estimator.

SAGA supports sparse datasets and the L1 and elastic-net regularization modes needed here.

### `max_iter`

`max_iter` limits the optimizer to the value from the inner loop. Small values make the example faster but cause early stopping before the model reaches convergence.

### `random_state`

`random_state=42` controls random behavior in the optimizer. It improves reproducibility between runs.

Other logistic-regression arguments remain at their Scikit-Learn defaults.

## Creating the One-versus-Rest Wrapper

```python
if model == "ovr":
    clf = OneVsRestClassifier(clf)
```

For the one-versus-rest experiment, the logistic-regression model is wrapped in `OneVsRestClassifier`.

Because there are 20 classes, the wrapper trains 20 binary classifiers:

- Class 0 versus all other classes.
- Class 1 versus all other classes.
- And so on through class 19.

For prediction, the binary classifier with the strongest score determines the selected class.

The multinomial configuration is not wrapped, so it uses the multiclass behavior of `LogisticRegression` directly.

## Measuring Training Time

```python
t1 = timeit.default_timer()
clf.fit(X_train, y_train)
train_time = timeit.default_timer() - t1
```

`t1` records the time immediately before fitting.

`fit` uses the training features and labels to estimate the model coefficients.

Subtracting `t1` from the current timer gives the fitting duration. This timing includes only the selected model's `fit` call, not prediction, dataset loading, or plotting.

## Predicting Test Labels

```python
y_pred = clf.predict(X_test)
```

The fitted classifier assigns a class label to every test document.

Because the test set contains 500 documents, `y_pred` contains 500 predicted labels.

## Calculating Accuracy

```python
accuracy = np.sum(y_pred == y_test) / y_test.shape[0]
```

`y_pred == y_test` creates a Boolean array. Each `True` means that a prediction matches its expected label.

`np.sum` counts the matches because `True` behaves as `1` and `False` behaves as `0`.

Dividing by `y_test.shape[0]`, the number of test documents, produces classification accuracy as a value between 0 and 1.

## Extracting Coefficient Matrices

```python
if model == "ovr":
    coef = np.concatenate([est.coef_ for est in clf.estimators_])
else:
    coef = clf.coef_
```

For one-versus-rest classification, `clf.estimators_` contains one fitted binary estimator per class.

Each estimator has a coefficient matrix containing one row. The list comprehension collects these matrices, and `np.concatenate` combines them into a matrix with one row per class.

For the multinomial configuration, `clf.coef_` already contains the class-by-feature coefficient matrix.

For this dataset, the resulting matrix is expected to have 20 rows and 130,107 columns.

## Calculating Per-Class Sparsity

```python
density = np.mean(coef != 0, axis=1) * 100
```

`coef != 0` identifies each coefficient that is exactly nonzero.

`axis=1` averages across the feature dimension. This calculates, separately for every class, the fraction of coefficients that are nonzero.

Multiplying by 100 converts the fraction to a percentage.

A density of 0.5 means that 0.5% of that class's coefficients are nonzero. Lower density represents a sparser model.

L1 regularization encourages zero-valued coefficients. However, the very low iteration counts can also leave some coefficients at zero simply because SAGA has not had enough time to update them.

## Recording Results

```python
accuracies.append(accuracy)
densities.append(density)
times.append(train_time)
```

The current run's accuracy, per-class coefficient density, and fitting time are appended to their respective result lists.

## Storing the Results

```python
models[model]["times"] = times
models[model]["densities"] = densities
models[model]["accuracies"] = accuracies
```

The completed result lists are stored inside the configuration for the active model type. This makes them available to the final plotting loop.

## Reporting Final Accuracy

```python
print(f"Test accuracy for model {model}: {accuracies[-1]:.4f}")
```

`accuracies[-1]` selects the result from the largest configured iteration limit. The `:.4f` format displays four digits after the decimal point.

The captured run reported:

- One-versus-rest accuracy: `0.5960`.
- Multinomial accuracy: `0.6440`.

The multinomial strategy therefore achieved the higher final test accuracy in this particular run.

## Reporting Coefficient Density

```python
print(
    f"non-zero coefficients for model {model}, per class:\n"
    f"{densities[-1]}"
)
```

`densities[-1]` contains 20 values, one for each class, from the model using the largest configured `max_iter`.

The values differ by class because each class places importance on a different collection of vocabulary terms.

## Reporting Model Runtime

```python
print(
    f"Run time ({model_params['iters'][-1]} epochs) "
    f"for model {model}: {times[-1]:2f}"
)
```

This reports the fitting time for the largest iteration value. The `:2f` formatting requests fixed-point output with the default six digits after the decimal point.

The original cell used nested double quotation marks inside an f-string expression. The version above uses inner single quotation marks and is compatible with Python versions before 3.12.

## Creating the Matplotlib Figure

```python
fig = plt.figure()
ax = fig.add_subplot(111)
```

`plt.figure()` creates a blank figure.

`fig.add_subplot(111)` adds one subplot. The three digits mean:

- One row.
- One column.
- Subplot number one.

`ax` is the axes object on which the curves are drawn.

## Plotting Each Model's Accuracy Curve

```python
for model in models:
    name = models[model]["name"]
    times = models[model]["times"]
    accuracies = models[model]["accuracies"]
    ax.plot(times, accuracies, marker="o", label=f"Model: {name}")
    ax.set_xlabel("Train time (s)")
    ax.set_ylabel("Test accuracy")
```

For each model strategy, the x-values are the measured fitting times and the y-values are the corresponding test accuracies.

`marker="o"` places circular markers at every measured point.

`label` supplies the text later shown in the legend.

`set_xlabel` and `set_ylabel` define the axes labels. They are inside the loop, but assigning the same labels more than once has the same visible result as assigning them once.

The points do not represent a single model trained cumulatively. Every point comes from a separately fitted model.

## Adding a Legend

```python
ax.legend()
```

The legend identifies the two plotted lines using the labels provided to `ax.plot`.

## Adding the Figure Title

```python
fig.suptitle("Multinomial vs One-vs-Rest Logistic L1\nDataset 20newsgroups")
```

`fig.suptitle` places a title across the complete figure. The `\n` splits it into two lines.

The title describes the comparison as L1 logistic regression. To make this description reliably true across Scikit-Learn versions, the model should explicitly use `penalty="l1"` or `penalty="elasticnet"` with `l1_ratio=1`.

## Adjusting Figure Layout

```python
fig.tight_layout()
fig.subplots_adjust(top=0.85)
```

`tight_layout()` reduces overlap among the axes, labels, and other figure elements.

`subplots_adjust(top=0.85)` leaves additional space above the axes for the figure title by limiting the plot's top to 85% of the figure height.

## Reporting Total Runtime

```python
run_time = timeit.default_timer() - t0
print(f"Example run in {run_time} s")
```

This subtracts the starting timer value from the current timer value.

The resulting duration includes the complete example: dataset loading, splitting, model fitting, prediction, coefficient inspection, and plotting setup. It therefore differs from the model-specific fit timings.

The captured run took approximately 4.46 seconds.

## Displaying the Plot

```python
plt.show()
```

This displays the completed Matplotlib figure. In a Jupyter notebook, the plot normally appears directly below the cell.

The chart shows:

- Chance-level accuracy at zero training time.
- Accuracy after each configured iteration limit.
- One curve for one-versus-rest classification.
- One curve for multinomial logistic regression.

## Interpretation and Limitations

The captured multinomial model achieved approximately 64.4% test accuracy, compared with 59.6% for the final one-versus-rest model.

However, these numbers come from a deliberately small demonstration and should not be treated as a rigorous benchmark:

- Only 5,000 observations are used.
- The models stop after a few iterations and generally do not converge.
- No hyperparameter search is performed.
- The results use the default regularization strength.
- Runtime varies with hardware, cached data, library versions, and background activity.
- The desired L1 penalty should be specified explicitly to ensure consistent behavior across Scikit-Learn versions.
