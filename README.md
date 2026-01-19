# Claude Code Starter Template

A starter template with pre-configured instructions for [Claude Code](https://docs.anthropic.com/en/docs/claude-code), Anthropic's CLI tool for AI-assisted development.

## What's Included

- **CLAUDE.md** - A configuration file that guides Claude Code's behavior in your projects

## Usage

1. Copy `CLAUDE.md` into the root of any new project
2. Customize the instructions for your specific project needs
3. Start using Claude Code - it will automatically follow the guidelines

## Customization

The included `CLAUDE.md` covers:

- **User Context** - Defines your experience level and decision-making preferences
- **Testing & Docker** - Guidelines for containerized testing
- **Output Verbosity** - Keeps command output clean and readable
- **Git Workflow** - Branch and commit best practices
- **Security** - Protecting sensitive data
- **Error Recovery** - How to handle things when they break
- **Code Standards** - Keeping code simple and readable
- **New Projects** - Setup essentials
- **Decision Making** - When Claude should ask vs. act autonomously

Feel free to modify any section to match your preferences and workflow.

## Getting Started

```bash
# Clone this repo
git clone <your-repo-url> claude-starter

# Copy CLAUDE.md to a new project
cp claude-starter/CLAUDE.md /path/to/your/project/
```

## License

MIT
