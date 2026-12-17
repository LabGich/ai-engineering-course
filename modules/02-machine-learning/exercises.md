
# Module 02: Practical Exercises

## Exercise 1: Dataset Analysis

Consider a customer dataset:
```text
Column              Description

customer_id         Unique identifier
age                 Customer age
monthly_spending    Monthly expenditure
login_count         Monthly logins
support_tickets     Number of support tickets
churned             Whether the customer cancelled
```

Tasks:

1. Identify the features.
2. Identify the target.
3. Decide whether customer_id should be a feature.
4. Identify two potential data quality problems.
5. Suggest two additional engineered features.

## Exercise 2: Model Selection

A business wants to predict next month's sales.

Tasks:

1. Is this classification or regression?
2. Which algorithms might be suitable?
3. Which evaluation metrics would you consider?
4. Why might RMSE be useful?
5. What historical data could improve the model?

## Exercise 3: Overfitting Investigation

A model produces these results:
```text
Metric              Score 

Training accuracy   98%
Validation accuracy 72%
Test accuracy       70%
```
Tasks:

1. Identify the likely problem.
2. Explain possible causes.
3. Suggest three improvements.
4. Explain how additional representative training data might help.

## Exercise 4: Practical Implementation

Create and run machine_learning_basics.py from the lesson.

Tasks:

1. Create a Python virtual environment.
2. Install scikit-learn.
3. Run the implementation.
4. Examine the baseline accuracy.
5. Examine the cross-validation scores.
6. Examine the confusion matrix.
7. Explain the precision and recall results.
8. Experiment with a different test_size.

Document your observations.

## Exercise Completion

Record:

- Your implementation approach.
- Important decisions.
- Problems encountered.
- Observations from model evaluation.
- Lessons learned.
