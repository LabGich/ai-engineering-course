
# Module 01: AI Fundamentals

## 1. Learning Objectives

By the end of this module, you should be able to:

1. Explain what Artificial Intelligence is.
2. Differentiate AI, Machine Learning, Deep Learning, and Generative AI.
3. Understand traditional programming versus machine learning.
4. Understand the basic categories of machine learning.
5. Differentiate predictive AI from generative AI.
6. Understand training and inference.
7. Identify where AI fits into a conventional software application.

---

## 2. What Is Artificial Intelligence?

Artificial Intelligence (AI) is the field of computer science concerned with developing systems capable of performing tasks that traditionally require human-like intelligence.

Examples include:

- Understanding human language.
- Recognising objects in images.
- Making predictions.
- Identifying patterns in data.
- Generating text, images, audio, and code.
- Supporting decision-making.

For a software developer, AI introduces capabilities that allow applications to handle tasks that are difficult to describe using conventional programming rules.

Examples of AI applications:
```text
Application             AI Capability

Chatbots                Language understanding and generation
Fraud detection         Pattern recognition
Image recognition       Computer vision
Sales forecasting       Prediction
Document assistants     Information extraction and generation
Recommendation systems  Personalised predictions or ranking
```

---

## 3. AI, Machine Learning, Deep Learning, and Generative AI

These terms are related but not interchangeable.

### 3.1 Artificial Intelligence

AI is the broad field.

It includes systems that perform intelligent tasks through programmed rules, learned patterns, or generative models.

### 3.2 Machine Learning

Machine Learning (ML) is a subset of AI.

Instead of explicitly programming every decision, we develop algorithms that learn patterns from data.

Example: A company wants to predict which customers are likely to cancel their subscriptions.

Rather than manually writing a rule for every possible customer behaviour, we train a model using historical customer information and outcomes.

The model learns patterns associated with customer churn.

### 3.3 Deep Learning

Deep Learning is a subset of machine learning that uses multi-layered neural networks.

It is particularly useful for:

- Image recognition.
- Speech recognition.
- Natural language processing.
- Complex pattern recognition.

Modern large language models are primarily built using deep learning.

### 3.4 Generative AI

Generative AI refers to systems that generate new content.

Examples include:

- Text generation.
- Code generation.
- Image generation.
- Audio generation.
- Video generation.

ChatGPT is an example of a generative AI application.

Generative AI and deep learning are related but describe different things: generative AI describes the capability to generate content, while deep learning describes a family of learning techniques often used to implement that capability.

### Conceptual Relationship

```mermaid
flowchart TD
    A["Artificial Intelligence"]

    A --> B["Rule-based AI"]
    A --> C["Machine Learning"]

    C --> D["Traditional ML Algorithms"]
    C --> E["Deep Learning"]

    E --> F["Neural Networks"]
    F --> G["Many Modern Generative AI Models"]

    A --> H["Generative AI Applications"]

    G --> H
```

Note: This is a conceptual relationship diagram, not a strict taxonomy. Generative AI is a capability category, and not all generative systems use the same architecture.

### Quick Comparison
```text
Technology          Main Idea

Traditional AI      Systems designed to perform intelligent tasks
Machine Learning    Learning patterns from data
Deep Learning       Learning complex patterns using multi-layer neural networks 
Generative AI       Generating new content
```

---

## 4. Traditional Programming versus Machine Learning

This is one of the most important distinctions for a software developer.

### 4.1 Traditional Programming

Consider a conventional application that calculates an order total.

```python
def calculate_total(price: float, quantity: int) -> float:
    return price * quantity
```

You provide:

- Input: Price and quantity.
- Rules: Multiply price by quantity.
- Output: Total amount.

You explicitly define the logic.

This is deterministic programming: given the same inputs and conditions, the same output is produced.

### 4.2 Machine Learning

Now consider developing an application that identifies potentially fraudulent transactions.

You have historical transaction information:
```text
Amount      Location    Time    Fraud 

500         Nairobi     10:00   No
250,000     London      02:00   Yes
1,000       Nairobi     14:00   No
180,000     Unknown     03:00   Yes
```

Instead of manually writing rules for every possible fraudulent transaction, we train a model using historical examples.

The model learns relationships between transaction characteristics and known outcomes.

When a new transaction arrives, the model estimates the likelihood of fraud.

### Comparison Diagram

```mermaid
flowchart TD
    subgraph Traditional_Programming["Traditional Programming"]
        A["Input Data"] --> B["Explicit Rules"]
        B --> C["Program"]
        C --> D["Output"]
    end

    subgraph Machine_Learning["Machine Learning"]
        E["Historical Data"] --> F["Learning Algorithm"]
        F --> G["Trained Model"]
        H["New Input"] --> G
        G --> I["Prediction"]
    end
```

Machine learning does not eliminate programming.

You still write the software that:

- Collects data.
- Prepares datasets.
- Trains or invokes models.
- Validates predictions.
- Handles business operations.
- Stores results.

The key difference is where the decision-making patterns come from.

---

## 5. The Three Basic Types of Machine Learning

### 5.1 Supervised Learning

The model learns from labelled data.

A labelled dataset contains inputs together with known answers or outcomes.

Example: Customer churn prediction.
```text
Customer Monthly-Spending Cancelled 

A        5,000            No
B        500              Yes
C        8,000            No
```

The model learns from these examples and attempts to predict outcomes for new customers.

Common applications:

- Fraud detection.
- Customer churn prediction.
- Sales forecasting.
- Spam detection.

Two common tasks:

**Classification:** Predict a category, such as fraud or not fraud.

**Regression:** Predict a numerical value, such as next month's revenue.

### 5.2 Unsupervised Learning

The model works with data that has no predefined labels.

It attempts to identify patterns, structures, or groupings.

Example: Customer segmentation.

A business has 10,000 customer records but no predefined customer groups.

An algorithm may discover groups such as:

- Frequent high-value customers.
- Occasional customers.
- Customers with declining activity.

Common applications include clustering, customer segmentation, and exploratory anomaly analysis.

### 5.3 Reinforcement Learning

A model or agent learns by interacting with an environment and receiving rewards or penalties.

For example, an AI system learning to play a game receives positive feedback for good actions and negative feedback for poor actions.

It gradually improves its decisions.

This is useful in:

- Robotics.
- Simulations.
- Game-playing.
- Certain advanced AI training approaches.

### Quick Comparison
```text
Type            Learns-From             Example

Supervised      Labelled data           Fraud prediction
Unsupervised    Unlabelled data         Customer grouping
Reinforcement   Rewards and penalties   Learning to play a game
```

---

## 6. Predictive AI versus Generative AI

### 6.1 Predictive AI

Predictive AI uses data and learned patterns to estimate an outcome.

Examples:

- Predicting future revenue.
- Identifying customers likely to leave.
- Estimating product demand.
- Detecting suspicious activities.

The output is usually a prediction, probability, score, or classification.

### 6.2 Generative AI

Generative AI creates new content based on instructions and context.

Examples:

- Generating an explanation of declining revenue.
- Summarising business reports.
- Answering customer questions.
- Generating educational content.

### Comparison
```text
Predictive-AI                                   Generative-AI

Estimates an outcome                            Generates content
Often produces scores or predictions            Often produces text, images, audio, or code
Examples: forecasting and classification        Examples: chatbots and report generation
```

### Combined Applications

An AI-powered business intelligence application could use a forecasting model to estimate next month's revenue and an LLM to explain the forecast in natural language.

This is an important engineering pattern: multiple AI capabilities can work together with conventional software.

---

## 7. Four Fundamental Concepts Behind AI Systems

### 7.1 Data

Information used to train a model or supplied to it as input.

### 7.2 Model

A computational system that has learned patterns and can produce predictions or generated outputs.

### 7.3 Training

The process of learning patterns from data.

For example, a company might train a customer churn prediction model using historical customer records.

### 7.4 Inference

Using an already-trained model to produce an output.

For example, when a new customer registers, the backend sends their relevant information to a trained churn model, which produces a risk prediction.

### Training versus Inference

```mermaid
flowchart TD
    A["Historical Training Data"] --> B["Training Process"]
    B --> C["Trained Model"]

    D["New Input Data"] --> E["Inference"]
    C --> E
    E --> F["Prediction or Generated Output"]
```

Remember:

**Training creates or adapts a model. Inference uses a model.**

As an application developer integrating existing LLMs, you will generally spend much more time working with inference than training foundation models from scratch.

---

## 8. What This Means for Software Development

You do not need to build an AI model every time you introduce AI into an application.

There are different levels of AI development.
```text
Level   What-You-Do                         Example

AI      Integration                         Consume existing model APIs | Add an AI tutor
AI      Application Engineering             Build workflows around models | Develop a RAG assistant
ML      Engineering                         Train, evaluate, and deploy ML models | Build a fraud prediction service
AI      Research and Model Development      Develop or significantly adapt model architectures | Develop a new language model
```

Our main focus is AI application engineering, supported by enough ML knowledge to understand and implement predictive systems.

### Example Application Architecture

Consider an application built using React, FastAPI, and PostgreSQL.

```mermaid
flowchart TD
    A["React / React Native Frontend"]
    B["FastAPI Backend"]
    C["Business Logic and Validation"]
    D["AI Services Layer"]
    E["LLM or ML Model"]
    F["PostgreSQL Database"]
    G["Response Processing"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> G
    G --> B
    B <--> F
    B --> A
```

The AI services layer is another responsibility within your application architecture.

It does not replace the backend, frontend, or database.

The conventional application remains responsible for:

- Authentication.
- Authorisation.
- Database transactions.
- Input validation.
- Business rules.
- Data persistence.
- Error handling.
- Logging.

The AI component introduces capabilities such as interpretation, prediction, and content generation.

**Engineering principle: Let AI interpret and generate. Let conventional software enforce the rules.**

---

## 9. When Should You Use AI?

Not every problem requires AI.
```text
Requirement                             Recommended-Approach

Calculate invoice totals                Conventional programming
Validate user permissions               Conventional programming
Process database transactions           Conventional programming
Classify customer feedback              ML or an LLM
Summarise a PDF report                  Generative AI
Search documents by meaning             Embeddings and vector search
Predict next month's sales              ML or statistical forecasting
Generate natural-language explanations  Generative AI
```

Use conventional programming for deterministic rules.

Use AI where interpretation, pattern recognition, prediction, or content generation is needed.

This keeps applications maintainable, reliable, and cost-effective.

---

## 10. Key Takeaways

1. AI is the broad field; ML is one approach within AI.
2. Deep learning uses multi-layer neural networks.
3. Generative AI creates new content.
4. Traditional programming explicitly defines business rules.
5. Machine learning learns patterns from data.
6. Supervised learning uses labelled data.
7. Unsupervised learning discovers patterns in unlabelled data.
8. Reinforcement learning uses rewards and penalties.
9. Training is different from inference.
10. AI should complement conventional software engineering, not replace it.

## 11. Module Completion Criteria

You should be able to explain:

- The differences between AI, ML, Deep Learning, and Generative AI.
- Traditional programming versus machine learning.
- The three main learning categories.
- Predictive AI versus Generative AI.
- Training versus inference.
- How an AI component fits into a conventional application.
- When AI is appropriate and when conventional programming is preferable.
