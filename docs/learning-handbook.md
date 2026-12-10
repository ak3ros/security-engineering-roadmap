# Incremental learning handbooks

Every active project maintains a dedicated study handbook in `docs/learning/`, with a README index and chapters linked to the development milestones.

## Responsibilities

- The learner designs, implements, tests and understands the project code.
- The tutor explains prerequisites and maintains the study notes, including answers to relevant questions and lessons from code reviews.
- Notes are added progressively, not written in advance as a complete solution. Standalone examples demonstrate concepts without solving pending milestones.

## Chapter conventions

Write the learning notes in Italian, with consistent English file names and technical terms. Keep project source, code comments and commit messages in English. Separate the handbook from specifications, test plans and production-facing documentation.

Each chapter should include, where relevant:

1. Learning objectives and prerequisite concepts.
2. Theory and mental models, with diagrams where useful.
3. Independent examples with expected results.
4. Annotated commands: purpose, parameters, verification and cleanup or rollback if applicable.
5. Common misconceptions and errors, security implications and portability considerations.
6. Exercises and authoritative references (standards, manuals, RFCs).

When a question arises during a milestone, extend the relevant chapter or add a new one and update the index. Use documentation-only commits where practical. Do not mark a milestone complete merely because its notes exist. Do not publish private material, credentials or employer-specific information.

The handbooks should remain useful for later review and independent practice. Future projects adopt the same structure when started.
