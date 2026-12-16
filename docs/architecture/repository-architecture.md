
# Repository Architecture

## 1. Purpose

This document describes the organisation and responsibilities of the AI Engineering Course repository.

The repository is structured to keep learning content, curriculum management, architecture documentation, and reusable templates separate.

## 2. Architectural Organisation

### Root Directory

Contains repository-wide documentation and configuration.

- README.md: Repository introduction and navigation.
- CONTRIBUTING.md: Learning content publishing standards.
- .gitignore: Excluded files.

### docs/architecture

Contains documentation about repository organisation and publishing workflows.

### docs/learning

Contains the curriculum, learning methodology, and completion records.

### docs/templates

Contains reusable module templates.

### modules

Contains the actual learning material.

Each module is self-contained.

## 3. Module Responsibilities

File              Responsibility

README.md         Overview and navigation 
lesson.md         Teaching notes and explanations 
exercises.md      Practical exercises 
assessment.md     Assessment questions and answers 
references.md     Further reading 

## 4. Diagram Strategy

Diagrams will primarily use Mermaid.

Advantages:

- Editable source.
- Version control.
- Easy updates.
- GitHub Markdown rendering.
- No dependency on external diagramming software.

## 5. Future Expansion

The following directories may be introduced when needed:

```text
examples/
    python/
    api-integration/

notebooks/
    machine-learning/
    data-analysis/

projects/
    little-learners-ai/
    business-intelligence/

assets/
    diagrams/
    images/
```

These are intentionally not included in the initial structure. They should be added when there is actual content to organise.
