# CLAUDE.md

This file provides guidance for AI assistants working in this repository.

## Repository Overview

- **Repository**: `schulpa505/claude_test`
- **Status**: New project (initial setup)
- **Primary branch**: `main`

## Project Structure

This repository is in its initial state. As the project grows, update this section to reflect the directory layout:

```
claude_test/
├── CLAUDE.md          # AI assistant guidance (this file)
└── (project files)    # To be added
```

## Development Workflow

### Getting Started

1. Clone the repository
2. Check out your feature branch
3. Install dependencies (update this section once a package manager is chosen)

### Branch Conventions

- Feature branches use the `claude/` prefix for AI-assisted development
- Use descriptive branch names that reference the task or issue

### Commit Guidelines

- Write clear, concise commit messages describing *why* a change was made
- Keep commits focused on a single logical change
- Do not commit secrets, credentials, or environment-specific configuration

### Code Style

(Update this section once linters and formatters are configured.)

## Common Commands

(Update this section as the project build system is established.)

```bash
# Example placeholders - replace with actual commands
# npm install        # Install dependencies
# npm test           # Run tests
# npm run lint       # Run linter
# npm run build      # Build the project
```

## Testing

(Update this section once a test framework is adopted.)

- Describe how to run unit tests
- Describe how to run integration tests
- Note any test coverage requirements

## Key Conventions for AI Assistants

1. **Read before editing** - Always read a file before proposing changes to it.
2. **Minimal changes** - Only make changes directly relevant to the task. Avoid unrelated refactors.
3. **No over-engineering** - Keep solutions simple. Don't add abstractions, error handling, or features beyond what is needed.
4. **Security first** - Never introduce command injection, XSS, SQL injection, or other vulnerabilities. Never commit secrets.
5. **Update this file** - When adding new tooling, dependencies, or conventions, update CLAUDE.md to reflect the current state.
6. **Run checks before committing** - Always run tests and linters (once configured) before finalizing changes.

## Architecture Notes

(Update this section as architectural decisions are made. Document patterns, data flow, and key design choices here.)
