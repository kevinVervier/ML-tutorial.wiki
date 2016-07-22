#Introduction 
This project contains teaching elements for introduction to machine learning (ML). It aims at providing piece of codes that could be used for training predictive models using [R software](http://cran.r-project.org/).

All dependencies and additional packages will be listed in each different section.

#Topics
## Supervised and Unsupervised learning
### Supervised learning
Examples: 
* Customize an email spam detection system.
* Identify the numbers in a handwritten zip code.
* Estimate gene expression level based on multiple SNPs alleles ([geno2expr](https://github.com/kevinVervier/geno2expr-ML) approach)
* Classify an individual into one of several diagnosis classes, based on multiple phenotypic measurements.

Idea: 
* Outcome/response/target measurement `Y`
 * In a regression problem, `Y` is a quantitative variable (e.g., price, gene expression).
 * In a classification problem, `Y` takes values in a finite set (spam/ham, digit 0-9, cancer class).
* Input/predictor/feature/covariate measurement vector `X`
Based on training data which are pairs `(xi,yi)`, we are interested in i) accurately predicting unseen test cases, ii) understanding which inputs affect the output, iii) assessing the quality of our predictions.

NB: it is important to understand the simpler approaches first and accurately assess performances of different methods in order to select the best model.

### Unsupervised learning
* Here, no outcome variable, just the set of predictors measured on a set of samples.
* Objective could be to find groups of samples that behave similarly, find features that behave similarly,...
* Difficult to know how well your are doing
* Clustering

## Statistical learning - Machine learning
* Machine learning arose as a subfield of Artificial Intelligence and has a greater emphasis on large scale applications and prediction accuracy.
* Statistical Learning arose as a subfield of Statistics and emphasizes models and their interpretability, and precision and uncertainty.
* More and more accepted that those terms refer to the same thing.
* Trade-offs:
 * Prediction accuracy versus interpretability: linear models are easy to interpret, but usually are not the best performers
 * Good fit versus overfitting: overfitting the training data decreases the generalization of the model
 * Parsimony versus black-box: number of predictors in the model

## Linear Regression
* Simple approach for supervised learning that assumes a linear dependence between `Y` and `X`, meaning that there exists constant weights `w_i` for each predictor, such as `Y = w_0 + w_1*X_1 + ... + noise`.
* Although it may seem overly simplistic, linear regression is extremely useful both conceptually and practically.
* Parameters estimation by least squares reduction: minimizing residuals between ground truth and fitted values.
* To test if there is a relationship between one predictor and the outcome, we compute a t-statistic and apply a threshold on the p-value.
* In its simplest version, linear regression does not test correlation between predictors, which could induce confusion when interpreting coefficients.
* In case of correlation between predictors, it is usually a good idea to consider _interactions_ between features as additional features.

## Classification
* Here, the response `Y` is qualitative and belongs to a finite set of labels.
* Different algorithms with their own decision rule:
 * k-nearest neighbours: returns label based on neighbors labels
 * decision tree: hierarchical organization of decision rules
 * random forest: returns label provided by a majority vote of decision trees
 * support vector machine: maximize margin between different classes 
* Most of the time, we are more interested into predicting the probability of a class, rather than just a class label.
* For this reason, linear regression is not a suitable option (negative probability) --> Logistic regression
* If your data contains more than two classes, there is multiple ways to extend binary classification to multiclass classification (One-versus-All, One-versus-One, ...)

## Model Selection and Regularization
### Train/Validation/Test and Cross-validation
* It is important to not use the training error as a performance measure (overfitting)
* The test error is the average error obtained on a new observations set, not used in the training step.
* Hold-out a subset of the training observations from the fitting process and estimate test error on it.
* Here is how to use Train/Validation/Test rule of thumb:
 * Consider 60% of your data for fitting model
 * 20% of the remaining data are used as validation set, especially if there is parameter optimization needed
 * the last 20% of the data are the test/hold-out data, only used when the final model is fitted and estimates test error
 * Main drawback: usually highly depends of the considered random split (need several repeats)
* Alternative: `K`-fold cross-validation (e.g. `K` = 5 or 10)
 * randomly divide the data into `K` equal-sized parts.
 * loop for `k` in 1 to `K`: leave out part `k` and fit the model to the other `K-1` combined parts
 * obtain predictions on the `k`-th part
 * get test error estimation by combining all predictions

### Feature selection
* Backward/Forward selection: iteratively select the best feature subset, implying that some features are not relevant
* Embedded/Shrinkage approaches: feature selection during the training step, by regularizing/constraining coefficient estimates towards zero.
 * Ridge regression (L2): keep all coefficients in the same range, but no selection
 * Lasso (L1): force some of the coefficients to be equal to 0 --> sparse model
 * Elastic-Net (L1 + L2): combination of ridge and Lasso, leading to sparse model and better handling correlated predictors

## Preparing the data
### Descriptive statistics
* Is there any missing data ? There is a whole research field dedicated to how to deal with missing data.
* Describe variables variation and univariate analysis to get a sense of what could be the important predictors.
* Check for predictor with a too small variance, that might not be helpful.
* Missing data raises its own question: do you want to skip any example with 1 missing data ? Does missing data contain useful information (pattern) ?
* It is generally a good idea to check for outliers in the data (due to typo, technical noise,...) --> Principal Component Analysis (PCA)

### From qualitative features to dummy variables
* If some predictors are qualitative (finite number of possible values), it is usually better to create dummy variables to represent the different possible values.
 * From one predictor with `L` possible levels to `L`(-1) binary predictors.

### Scaling the data
* Different predictors may have been measured in different units
* Most of learning approaches are sensible to effect size
* For those two main reasons, we usually apply a scale function on the data set
 * Common way: each predictor is rescaled to have a average value = 0 (centered) and a standard deviation equal to 1 (scaled) --> `scale` function in R

#Ressources

[Hastie and Tibshirani Online course](http://www.r-bloggers.com/in-depth-introduction-to-machine-learning-in-15-hours-of-expert-videos/)

[Introduction to ML with knn applied on iris data](http://www.datacamp.com/community/tutorials/machine-learning-in-r)