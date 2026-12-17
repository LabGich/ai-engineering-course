
# Module 02: Assessment

Answer all questions before checking the answer key.

## Section A: Fundamentals

### Question 1

In supervised learning, what is a feature?

A. The output the model predicts.

B. An input variable used by the model.

C. The training algorithm.

D. A model evaluation metric.

### Question 2

What is the target variable?

A. The input dataset.

B. A model hyperparameter.

C. The outcome the model is expected to predict.

D. A validation metric.

### Question 3

What happens during model training?

A. The model adjusts learned parameters using training data.

B. The model is only evaluated on test data.

C. The model is deployed to FastAPI.

D. The model generates database migrations.

## Section B: Model Evaluation

### Question 4

Which dataset should be reserved for final evaluation?

A. Training dataset.

B. Testing dataset.

C. Entire original dataset used for fitting.

D. A duplicate of the training dataset.

### Question 5

What is cross-validation primarily used for?

A. Replacing data cleaning.

B. Assessing model performance across different data splits.

C. Increasing target labels.

D. Deploying trained models.

### Question 6

A model achieves 99% training accuracy and 65% test accuracy. What does this suggest?

A. Underfitting.

B. Perfect generalisation.

C. Overfitting.

D. Data normalisation.

### Question 7

Which metric is useful when missing fraudulent transactions is especially costly?

A. Recall.

B. Training loss only.

C. Database row count.

D. Accuracy in every situation.

## Section C: Engineering Application

### Question 8

What is data leakage?

A. Deleting a database table.

B. Using information unavailable at prediction time during model development.

C. Splitting a dataset into two parts.

D. Saving a model to disk.

### Question 9

Why use a scikit-learn Pipeline?

A. To replace PostgreSQL.

B. To combine preprocessing and prediction steps and help avoid leakage.

C. To automatically build a frontend.

D. To remove the need for evaluation.

### Question 10

What is inference?

A. Using a trained model to produce predictions.

B. Cleaning all historical data.

C. Selecting a database.

D. Writing training labels.

---

# Answer Key

1.  **B** Features are model inputs.
2.  **C** The target is the desired prediction outcome.
3.  **A** Training adjusts model parameters using data.
4.  **B** Test data is reserved for final evaluation.
5.  **B** Cross-validation examines performance across multiple splits.
6.  **C** The large training/test gap suggests overfitting.
7.  **A** Recall measures the proportion of actual fraud detected.
8.  **B** Leakage introduces information unavailable at prediction time.
9.  **B** Pipelines chain preprocessing and prediction safely.
10. **A** Inference means using an existing model to produce outputs.

## Assessment Review

Review the relevant lesson sections for every incorrect answer.

The objective is understanding and practical application, not simply achieving a perfect score.
