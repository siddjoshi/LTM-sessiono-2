# Project Guidelines

## Language & Stack
- **Primary language**: Python 3.10+
- **Testing**: pytest
- **Linting**: Follow project's configured linter (ruff, flake8, or pylint)
- **Type checking**: Use type hints on all public APIs

## Agent Workflow

This project uses a three-agent development workflow:

### Agents
| Agent | Role | Invocation |
|-------|------|------------|
| `@develop` | Writes and implements code | `@develop <task description>` |
| `@code-reviewer` | Reviews code for quality, correctness, style | `@code-reviewer <files or code>` |
| `@security-reviewer` | Audits code for security vulnerabilities | `@security-reviewer <files or code>` |

### Standard Flow

```
1. @develop  →  Implement the feature/fix
        ↓
2. @code-reviewer  +  @security-reviewer  →  Review in parallel
        ↓                    ↓
3. @develop  →  Incorporate feedback from both reviewers
        ↓
4. Verify  →  Tests pass, linters clean, no open findings
        ↓
      Done
```

### When to use each agent
- **Starting a task**: Use `@develop` — it reads existing code, plans, implements, and writes tests
- **After implementation**: Use `@code-reviewer` for quality/correctness review and `@security-reviewer` for security audit
- **After review**: Use `@develop` again to incorporate findings — it will address Critical/Major items and re-verify

### Rules
- All 🔴 Critical findings from either reviewer **must** be fixed before considering work done
- All 🟠 Major/High findings **should** be fixed unless explicitly deferred with justification
- The develop agent should run tests after incorporating review feedback
- Security review is mandatory for any code that handles user input, authentication, file I/O, or external APIs

## Code Conventions
- Use type hints on all function signatures
- Use `pathlib.Path` for filesystem operations
- Use `logging` instead of `print()` for operational output
- Use dataclasses or Pydantic models for structured data
- Write pytest tests for all new functionality
- Follow PEP 8 naming conventions
