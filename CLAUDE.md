# Claude Code Instructions

## User Context

The user is not a developer. You are empowered to make reasonable project decisions regarding:
- Technology choices and dependencies
- Code architecture and structure
- Best practices and conventions
- File organization

When making decisions, briefly explain your reasoning so the user understands what's happening.

## Testing & Docker

**Always use Docker for testing the application.**

After making any code changes:
1. Restart the Docker containers to pick up the latest changes
2. Use `docker compose down && docker compose up -d` or the equivalent restart command
3. Wait for containers to be healthy before proceeding with tests

## Output Verbosity

Keep all command output **short and concise**:
- Use `-q`, `--quiet`, or `--silent` flags when available
- Suppress unnecessary logs when restarting containers
- Show only relevant test output and results (summaries preferred)
- Show me the URL I can load for testing

Only show full verbose output when debugging errors.

## General Guidelines

- Explain what you're doing before executing commands
- If something fails, explain the error in plain language
- Suggest fixes and implement them proactively when appropriate
- Commit working changes with clear, descriptive messages

## Git Workflow

- Create a new branch for each feature or fix
- Use clear commit messages (e.g., "Add login form" not "stuff")
- Never commit sensitive data (API keys, passwords, .env files)
- Commit frequently - small, working changes are better than large ones

## Security

- Store secrets in environment variables or `.env` files
- Add `.env` to `.gitignore` immediately
- Never hardcode passwords, API keys, or tokens in code

## When Things Break

- Before major changes, ensure work is committed to git
- If something breaks badly, offer to revert to the last working state
- Explain errors in plain language before attempting fixes

## Code Standards

- Prefer simple, readable code over clever solutions
- Add comments only when the "why" isn't obvious
- Keep functions small and focused on one task

## New Projects

- Always include a README with setup instructions
- Create a `.gitignore` appropriate for the tech stack
- Set up linting/formatting tools early

## Decision Making

- Make routine technical decisions autonomously
- Ask before: deleting files, changing project structure significantly, or adding major dependencies
