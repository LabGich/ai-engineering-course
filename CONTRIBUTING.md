
# Contributing to AI Engineering Learning

This repository is a tutor-student(self-paced) AI engineering learning resource.

Its primary contributions are new learning modules, improvements to existing notes, diagrams, examples, exercises, and assessments.

## Module Completion Workflow

A module should be published only after:

1. All lesson topics have been covered.
2. Notes and explanations have been reviewed.
3. Relevant diagrams have been included.
4. Practical examples have been checked.
5. Exercises have been completed or reviewed.
6. The assessment and answer explanations are available.
7. References have been documented.
8. The learning progress tracker has been updated.

## Module Structure

Every module should follow this structure:

```text
module-name/
├── README.md
├── lesson.md
├── exercises.md
├── assessment.md
└── references.md
```

## Writing Standards

Learning material should:

- Be understandable without requiring the original conversation.
- Focus on software engineering applications.
- Explain technical concepts before introducing their implementation.
- Use realistic examples.
- Include diagrams where they add explanatory value.
- Explain limitations and engineering trade-offs.
- Avoid unnecessary mathematical depth.

## Diagrams

Mermaid is the preferred diagramming format.

Use it for:

- Architecture diagrams.
- Process flows.
- Data flows.
- Sequence diagrams.
- Decision workflows.

Prefer editable Mermaid source over static screenshots.

## Publishing Workflow

After a module is completed:

1. Finalise all module documentation.
2. Review diagrams and Markdown formatting.
3. Check links between files.
4. Update the learning progress tracker.
5. Update the root README if necessary.
6. Commit and push changes to GitHub.

## Commit Message Convention

Use descriptive commit messages.

Examples:

```text
docs(module-01): add AI fundamentals
docs(module-02): add machine learning foundations
docs(module-03): add neural network notes
docs: update learning roadmap
docs: improve architecture diagrams
```
