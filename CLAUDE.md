# CLAUDE.md — Ultra-Miami-final

## Project Overview

**Ultra-Miami-final** is a new repository under active development. This file provides guidance for AI assistants (Claude Code, Copilot, etc.) working within this codebase.

> **Status:** This repository is in its initial setup phase. Update this file as the project evolves — add framework details, architectural decisions, and testing strategies as they are established.

## Repository Structure

```
Ultra-Miami-final/
├── CLAUDE.md          # This file — AI assistant guidance
└── (project files)    # To be added as development begins
```

As the project grows, document the directory layout here. Example:

```
├── src/               # Application source code
├── tests/             # Test suites
├── docs/              # Documentation
├── scripts/           # Build and utility scripts
└── config/            # Configuration files
```

## Development Workflow

### Branch Strategy

- **Main branch:** `main` (default)
- **Feature branches:** Use descriptive names (e.g., `feature/add-auth`, `fix/navbar-bug`)
- **Claude branches:** Prefixed with `claude/` for AI-assisted development sessions

### Commit Conventions

- Write clear, concise commit messages describing **why** the change was made
- Use imperative mood (e.g., "Add user login flow" not "Added user login flow")
- Keep commits focused — one logical change per commit

### Pull Requests

- Provide a summary of changes and a test plan
- Reference related issues when applicable

## Key Conventions

### Code Style

- Follow the language/framework conventions once established
- Prefer readability over cleverness
- Keep functions small and focused on a single responsibility

### File Organization

- Group related files together by feature or module
- Avoid deeply nested directory structures
- Name files descriptively — avoid abbreviations

### Testing

- Write tests for new features and bug fixes
- Run the full test suite before pushing changes
- Document test commands here once the test framework is chosen

## Commands Reference

> **Note:** Fill in these commands as the project tooling is set up.

| Task             | Command           |
|------------------|-------------------|
| Install deps     | `TBD`             |
| Run dev server   | `TBD`             |
| Run tests        | `TBD`             |
| Lint             | `TBD`             |
| Build            | `TBD`             |

## AI Assistant Guidelines

When working in this repository:

1. **Read before writing** — Always read existing files before modifying them
2. **Minimal changes** — Only change what is necessary to accomplish the task
3. **No over-engineering** — Avoid adding features, abstractions, or error handling beyond what is requested
4. **Security first** — Never commit secrets, credentials, or `.env` files
5. **Test your work** — Run available linters and tests before committing
6. **Ask when unclear** — If requirements are ambiguous, ask for clarification rather than guessing
7. **Update this file** — When adding new tooling, frameworks, or conventions, update CLAUDE.md to reflect them
