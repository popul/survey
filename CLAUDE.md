# CLAUDE.md - AI Assistant Guide for Survey Project

This document provides guidance for AI assistants working on the Survey codebase.

## Project Overview

**Repository:** `popul/survey`
**Purpose:** Survey application (newly initialized project)
**Status:** Initial setup phase

## Repository Structure

```
survey/
├── CLAUDE.md          # AI assistant guidance (this file)
└── (project files to be added)
```

## Development Workflow

### Branch Naming Convention

- Feature branches: `feature/<description>`
- Bug fixes: `fix/<description>`
- Claude AI branches: `claude/<task-description>-<session-id>`

### Git Practices

1. **Commits:** Write clear, descriptive commit messages
   - Use imperative mood: "Add feature" not "Added feature"
   - Keep subject line under 72 characters
   - Reference issues when applicable

2. **Pushing Changes:**
   ```bash
   git push -u origin <branch-name>
   ```

3. **Pull Requests:**
   - Provide clear descriptions of changes
   - Link to related issues
   - Ensure all tests pass before merging

## Code Conventions

### General Principles

- **Simplicity:** Prefer simple, readable solutions over clever ones
- **DRY:** Don't Repeat Yourself, but don't over-abstract prematurely
- **Security:** Never commit secrets, credentials, or sensitive data
- **Documentation:** Comment complex logic; let clear code speak for itself

### File Organization

- Keep related files together
- Use descriptive file and folder names
- Separate concerns (e.g., UI, business logic, data access)

## Testing

- Write tests for new functionality
- Ensure existing tests pass before committing
- Aim for meaningful test coverage, not just high percentages

## Common Tasks

### Setting Up the Project

```bash
# Clone the repository
git clone <repository-url>
cd survey

# Install dependencies (once added)
# npm install / pip install -r requirements.txt / etc.
```

### Running the Application

```bash
# Commands will be documented as the project develops
```

### Running Tests

```bash
# Test commands will be documented as the project develops
```

## AI Assistant Guidelines

### When Working on This Codebase

1. **Read before writing:** Always read existing code before making modifications
2. **Preserve patterns:** Follow established conventions in the codebase
3. **Minimal changes:** Make only the changes necessary to complete the task
4. **No over-engineering:** Avoid adding features or abstractions not requested
5. **Security first:** Never introduce vulnerabilities (OWASP Top 10)

### Task Approach

1. Understand the request fully before starting
2. Plan the implementation using todo lists for complex tasks
3. Make incremental changes, testing as you go
4. Commit logically grouped changes with clear messages
5. Verify the task is complete before finishing

### What to Avoid

- Guessing at implementations without reading existing code
- Adding unnecessary dependencies
- Creating duplicate functionality
- Modifying files unrelated to the task
- Committing commented-out code or debug statements

## Project-Specific Notes

*This section will be updated as the project develops with specific patterns, conventions, and important implementation details.*

---

**Last Updated:** 2026-02-03
**Maintained By:** Development Team
