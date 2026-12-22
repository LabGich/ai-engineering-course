
# AI Engineering Course

A practical, software-engineering-focused learning journey covering Artificial Intelligence, Machine Learning, Large Language Models, RAG, AI Agents, and Production AI Engineering.

## About This Repository

This repository documents the s=teaching structure I have developed for my students and peers in their journey into AI engineering as software developers.

The objective is to develop the practical knowledge and engineering skills required to design, build, integrate, deploy, and maintain AI-powered applications.

The learning approach builds on existing software engineering experience in:

- Full-stack application development.
- Backend development and REST APIs.
- Database design and management.
- Data pipelines and integrations.
- React and TypeScript.
- Python and FastAPI.
- PostgreSQL.
- React Native.

This is an application-engineering-focused curriculum, not a research-focused machine learning programme.

## Learning Objectives

By completing this curriculum, you should aim to:

1. Understand the fundamentals of AI and Machine Learning.
2. Understand how modern Large Language Models work.
3. Build applications using AI model APIs.
4. Implement embeddings, vector search, and RAG systems.
5. Develop AI agents that interact with application tools.
6. Integrate AI into existing backend and frontend architectures.
7. Build AI-powered data analysis and business intelligence systems.
8. Test, secure, deploy, and maintain production AI applications.

## Technology Stack

Not limited to:

```text
Area              Technologies

Programming       Python, TypeScript 
Backend           FastAPI 
Database          PostgreSQL, pgvector 
Web frontend      React, TypeScript 
Mobile            React Native, TypeScript 
Machine Learning  scikit-learn, selected Python ML libraries 
AI integration    LLM APIs, embeddings, structured outputs 
AI architecture   RAG, tool calling, agent workflows 
Infrastructure    Docker, Git, GitHub
```

Tools and frameworks will be introduced as they become relevant.

## Curriculum

```text
Module  Topic                                           Status 

01      AI Fundamentals                                 Complete
02      Machine Learning: How Machines Learn            Complete
03      Neural Networks and Deep Learning               Complete
04      Transformers and Attention Mechanisms           Complete
05      Large Language Models (LLMs)                    Complete
06      LLM Inference, Tokens and Context Windows       Complete
07      Working with AI Model APIs                      Complete
08      Prompt Engineering and Structured Outputs       Planned
09      Embeddings and Vector Databases                 Planned
10      Retrieval-Augmented Generation (RAG)            Planned
11      AI Agents and Tool Calling                      Planned
12      AI Application Architecture                     Planned
13      AI and Data Engineering                         Planned
14      Fine-tuning and Model Customisation             Planned
15      AI Testing, Evaluation, Security and Deployment Planned
16      Production AI Engineering                       Planned
```

See [Learning Roadmap](docs/learning/roadmap.md).

## Lesson Lifecycle

```mermaid
flowchart TD
    A["Select Module from Roadmap"]
    B["Prepare Complete Learning Material"]
    C["Study Notes and Explanations"]
    D["Review Diagrams and Examples"]
    E["Complete Practical Exercises"]
    F["Complete Assessment"]
    G{"Module Understood?"}
    H["Review Weak Areas"]
    I["Finalise Module Documentation"]
    J["Update Progress Tracker"]
    K["Commit and Push to GitHub"]
    L["Proceed to Next Module"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    G -- "No" --> H
    H --> C
    G -- "Yes" --> I
    I --> J
    J --> K
    K --> L
```

## Repository Structure

```text
docs/
  architecture/
  learning/
  templates/

modules/
  01-ai-fundamentals/
  02-machine-learning/
  ...
```

## How Each Module Works

Each module contains:

- README.md - Module overview and objectives.
- lesson.md - Complete notes and explanations.
- exercises.md - Practical exercises and scenarios.
- assessment.md - Knowledge assessment and answers.
- references.md - Additional learning resources.

Modules are studied as complete learning units.

See [Learning Approach](docs/learning/learning-approach.md).

## Practical Learning Projects

The curriculum will be reinforced through two practical projects:

### 1. Little Learners - AI Tutor

An AI-powered educational application exploring LLM integration, conversational AI, context management, tool calling, and safe AI interactions.

For the initail traditional app:
See github.com/LabGich/little-learners

### 2. AI-powered Business Intelligence Platform

An application exploring data processing, predictive analytics, embeddings, RAG, natural-language-to-SQL, and intelligent business reporting.

## Progress Tracking

Completed modules are documented in:

[Learning Progress](docs/learning/progress.md)

## Learning Philosophy

Understand the underlying technology before depending on abstractions.

Prioritise practical implementation, maintainable architecture, security, reliability, and real-world engineering decisions.

---

**Repository:** AI Engineering Course  
**Focus:** Practical AI Software Engineering
