
# Module 03: Practical Exercises

## Exercise 1: Neural Network Anatomy

Consider this network:

```text
Input: 3 Features
       |
       v
Hidden Layer 1: 8 Neurons
       |
       v
ReLU
       |
       v
Hidden Layer 2: 4 Neurons
       |
       v
ReLU
       |
       v
Output: 2 Classes
```

Tasks:

1. Identify the input, hidden and output layers.
2. How many neurons are in the first hidden layer?
3. What is the purpose of weights?
4. What is the purpose of bias?
5. Why are activation functions required?

## Exercise 2: Training Process

A developer trains a neural network for customer classification.

The process:

1. The model receives input features.
2. It generates predictions.
3. A loss function calculates errors.
4. Backpropagation calculates gradients.
5. An optimiser updates model parameters.

Tasks:

- Explain forward propagation.
- Explain backpropagation.
- Explain the loss function.
- Explain the optimiser.
- Explain what happens if the learning rate is too high.

## Exercise 3: Architecture Selection

Select an appropriate architecture for:

1. Image classification.
2. Text generation.
3. Structured customer classification.
4. Sequential sensor readings.

Explain each decision.

## Exercise 4: Practical Implementation

Run examples/train.py.

Tasks:

1. Install the dependencies.
2. Execute the script.
3. Examine training loss.
4. Examine validation accuracy.
5. Examine final test accuracy.
6. Inspect the neural network architecture.
7. Confirm that model weights and the scaler are saved.
8. Explain what happens when new input is passed to the trained model.

Experiment with:

- Changing hidden neurons from 16 to 32.
- Changing the learning rate from 0.001 to 0.01.
- Changing epochs from 100 to 50.

Record the impact of each change.

## Exercise Completion

Document:

- Your implementation approach.
- Important decisions.
- Problems encountered.
- Observations.
- Lessons learned.
