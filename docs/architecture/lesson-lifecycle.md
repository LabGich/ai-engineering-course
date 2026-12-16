
# Lesson Lifecycle

## Overview

Every module follows a consistent learning and publishing process.

## Workflow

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

## Completion Rules

A module is marked Complete when:

- Its learning notes are complete.
- Practical examples and diagrams have been reviewed.
- Exercises and assessments are available.
- The module has been studied and reviewed.

A module remains In Progress until these requirements are satisfied.

## Publishing

Each completed module is committed separately to GitHub to maintain a meaningful project history.
