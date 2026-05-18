# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Workspace Overview

This is Jahmaal's primary workspace for Plative AI work. It serves three purposes:

1. **Generic & Cross-Client Work** — Applications, utilities, and tools not specific to any single client
2. **Claude-Specific Development** — Building and experimenting with Claude AI features, integrations, and tools
3. **Shared Plative Resources** — Work that will be reused or shared across clients and the broader Plative team

## Directory Structure

```
.claude/
├── settings.local.json       ← Local Claude Code configuration
├── commands/                 ← Project-level custom skills (if added)
└── docs/                     ← Project-level documentation (if added)

src/                          ← Source code (to be created as projects start)
tests/                        ← Test files (to be created as projects start)
docs/                         ← Project documentation
*.json                        ← Configuration files (package.json, etc., as needed)
```

## Developing in This Workspace

Since projects will vary, follow these principles:

### Before Starting a New Project

1. **Clarify the Scope** — Is this for a specific client or shared across Plative?
2. **Establish Tech Stack** — What languages, frameworks, and tools will this use?
3. **Document the Purpose** — Update this CLAUDE.md with project-specific guidance once work begins
4. **Consider Reusability** — Generic utilities should be structured for easy extraction and sharing

### Code Organization

- **Generic tools/utilities** — Keep at the root or in a `lib/` or `utils/` directory
- **Client-specific work** — Use clear naming or directory structure to isolate from shared code
- **Experiments & Prototypes** — Use `experiments/` or branch-based isolation

### Testing & Quality

- **Run tests before committing** — Verify that any changes don't break existing functionality
- **Type checking** — Use appropriate language-level type checking (TypeScript, mypy, etc.)
- **Linting** — Maintain code style consistency with the project's linter configuration

## Development Commands

Commands will be project-specific. Once a project is active, common patterns include:

```bash
# JavaScript/TypeScript
npm run dev          # Start development server
npm test             # Run tests
npm run lint         # Run linter
npm run build        # Build for production

# Python
python -m pytest     # Run tests
python -m black .    # Format code
mypy .              # Type checking

# Other
make test           # Makefile-based projects
./gradlew test      # Gradle-based projects
```

## Claude-Specific Development

When building Claude integrations or tools:

- **Use Latest Models** — Default to Claude Opus 4.7 for production, Sonnet 4.6 as a baseline
- **Implement Prompt Caching** — For APIs making repeated calls, use prompt caching to improve latency and cost
- **Document API Usage** — Include examples of how to call the Anthropic API with your tool
- **Test Token Usage** — Monitor prompt/completion tokens to optimize prompt design
- **Safety First** — Validate all user inputs and avoid prompt injection vulnerabilities

## Sharing Work Across Clients

When creating reusable work:

1. **No Client Data** — Ensure no client-specific information is hardcoded
2. **Clear Documentation** — Write README.md with setup, usage, and configuration instructions
3. **Configuration-Driven** — Use environment variables or config files instead of hardcoding
4. **Version & License** — Include version information and clarify licensing for Plative use

## Git Workflow

- **Main branch** — Stable, production-ready code
- **Feature branches** — Use descriptive names: `feature/name`, `fix/issue`, `experiment/topic`
- **Commit messages** — Be clear about what changed and why (especially important for reusable work)
- **Before pushing** — Run tests, linting, and type checking locally

## Settings & Configuration

Local Claude Code settings are in `.claude/settings.local.json`. To adjust:

- Model preferences (default: Claude Opus 4.7)
- Permission settings for tools
- Environment-specific configuration

Use the `/update-config` skill to modify settings safely.

## Adding Global Skills

If you develop reusable Claude skills here, consider promoting them to the global `~/.claude/commands/` directory. See the global CLAUDE.md for details on creating and sharing global skills.

## Next Steps When Starting a Project

1. Initialize language-specific files (package.json, pyproject.toml, etc.)
2. Set up build, test, and lint commands
3. Create a project README with setup and usage
4. Update this CLAUDE.md with project-specific guidance
5. Configure `.claude/settings.json` if project-specific permissions are needed

---

**Last Updated:** 2026-05-18
