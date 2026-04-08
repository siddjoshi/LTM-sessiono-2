# Copilot Instructions

This repository contains GitHub Copilot custom agent definitions for various SDLC (Software Development Life Cycle) phases. These agents can be invoked in Copilot Chat to assist with specialized tasks throughout the development lifecycle.

## General Guidelines

- Follow established coding standards and best practices for the project's language and framework.
- Prioritize clarity, maintainability, and correctness in all suggestions.
- When making changes, keep them minimal and focused on the task at hand.
- Always consider security implications of code changes.
- Write meaningful commit messages and documentation.

## Available Agents

The following custom agents are available in `.github/agents/`:

| Agent | Description |
|-------|-------------|
| `@code-reviewer` | Reviews code for quality, best practices, and potential issues |
| `@security-analyst` | Performs security analysis and identifies vulnerabilities |
| `@test-engineer` | Designs and writes tests for code changes |
| `@docs-writer` | Generates and maintains project documentation |
| `@devops-engineer` | Assists with CI/CD pipelines, deployment, and infrastructure |
| `@design-reviewer` | Reviews system architecture and design decisions |
| `@performance-analyst` | Identifies performance bottlenecks and suggests optimizations |

To invoke an agent, mention it by name in Copilot Chat (e.g., `@code-reviewer please review this pull request`).
