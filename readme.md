# LTM-sessiono-2

This repository includes GitHub Copilot custom agents for various SDLC (Software Development Life Cycle) phases. These agents provide specialized assistance throughout the development lifecycle.

## Available Copilot Agents

| Agent | File | Description |
|-------|------|-------------|
| `@code-reviewer` | [code-reviewer.md](.github/agents/code-reviewer.md) | Reviews code for quality, best practices, and potential issues |
| `@security-analyst` | [security-analyst.md](.github/agents/security-analyst.md) | Performs security analysis and identifies vulnerabilities |
| `@test-engineer` | [test-engineer.md](.github/agents/test-engineer.md) | Designs and writes tests for code changes |
| `@docs-writer` | [docs-writer.md](.github/agents/docs-writer.md) | Generates and maintains project documentation |
| `@devops-engineer` | [devops-engineer.md](.github/agents/devops-engineer.md) | Assists with CI/CD pipelines, deployment, and infrastructure |
| `@design-reviewer` | [design-reviewer.md](.github/agents/design-reviewer.md) | Reviews system architecture and design decisions |
| `@performance-analyst` | [performance-analyst.md](.github/agents/performance-analyst.md) | Identifies performance bottlenecks and suggests optimizations |

## Usage

To use an agent, mention it by name in GitHub Copilot Chat. For example:

- `@code-reviewer please review this pull request`
- `@security-analyst check this code for vulnerabilities`
- `@test-engineer write tests for the new feature`
- `@docs-writer update the API documentation`
- `@devops-engineer help me set up a CI/CD pipeline`
- `@design-reviewer evaluate this architecture`
- `@performance-analyst find bottlenecks in this code`

## Project Configuration

General Copilot instructions for this project are in [`.github/copilot-instructions.md`](.github/copilot-instructions.md).