<!--
Sync Impact Report:
Version change: 1.1.0 -> 1.1.1
List of modified principles:
  - Object Oriented Programming Principles (clarified from OOP)
Added sections: None
Removed sections: None
Templates requiring updates:
  - .specify/templates/plan-template.md: ⚠ pending
  - .specify/templates/spec-template.md: ⚠ pending
  - .specify/templates/tasks-template.md: ⚠ pending
  - .specify/commands/*.toml: ⚠ pending
  - README.md: ⚠ pending
Follow-up TODOs: None
-->
# Calculator Project Constitution

## Core Principles

### Test-Driven Development (TDD)
All new features and bug fixes must be developed using a Test-Driven Development (TDD) approach. Tests must be written before implementation, approved by the team, and must fail before code is written to make them pass. The Red-Green-Refactor cycle is strictly enforced.

### Strong Typing and Modern Python
All Python code must use Python 3.12 or newer. Type hints must be used comprehensively across the codebase to improve readability, maintainability, and catch errors early. The UV package manager is the standard for dependency management.

### Code Readability and Maintainability
Code must be clean, well-structured, and easy to understand. Emphasis is placed on clarity over cleverness, ensuring that future developers can quickly grasp the intent and logic of the code. Adherence to established style guides is mandatory, including:
- All functions must include type hints on parameters and return types (e.g., `def add(a: float, b: float) -> float:`).
- All functions must include docstrings explaining their purpose (e.g., `"""Add two numbers and return the sum."""`).
- Follow PEP 8 naming conventions, specifically `lowercase_with_underscores` for functions.
- Lines must be kept under 100 characters for improved readability.
- Avoid "magic numbers"; use clearly named constants instead (e.g., `if x > MAX_POWER_EXPONENT:` instead of `if x > 10:`).

### Architectural Decision Records (ADRs)
Significant architectural decisions, including technology choices, design patterns, and major changes to system structure, must be documented using Architectural Decision Records (ADRs). ADRs provide context, rationale, and consequences for key decisions.

### Object Oriented Programming Principles
Development must adhere to essential Object Oriented Programming principles, including SOLID (Single Responsibility, Open/Closed, Liskov Substitution, Interface Segregation, Dependency Inversion), DRY (Don't Repeat Yourself), and KISS (Keep It Simple, Stupid) to promote robust, scalable, and maintainable code.

### Version Control with Git
All project files, including source code, documentation, and configuration, must be managed under Git version control. Regular commits with clear, concise messages are required. The main branch must always be in a deployable state.

## Technical Stack

The project utilizes the following technical stack:
- **Language:** Python 3.12+
- **Package Manager:** UV
- **Testing Framework:** pytest
- **Version Control:** Git (all project files)

## Quality Requirements

The following quality gates and requirements must be met:
- **Test Coverage:** All tests must pass, and code coverage must be at least 80%.
- **Data Structures:** dataclasses must be used for defining data structures to ensure clarity and type safety.

## Governance

This Constitution serves as the foundational document for project development.
- **Amendment Procedure:** Amendments to this Constitution require a consensus among core contributors and must be documented with an updated version number and amendment date.
- **Versioning Policy:** The Constitution version follows Semantic Versioning (MAJOR.MINOR.PATCH).
    - MAJOR: Backward incompatible governance/principle removals or redefinitions.
    - MINOR: New principle/section added or materially expanded guidance.
    - PATCH: Clarifications, wording, typo fixes, non-semantic refinements.
- **Compliance Review:** All code reviews and project milestones must include a check for compliance with the principles and requirements outlined in this Constitution.

**Version**: 1.1.1 | **Ratified**: 2025-11-11 | **Last Amended**: 2025-11-11