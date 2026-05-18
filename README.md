# Claude Workspace

A Plative workspace for developing generic, reusable applications and Claude AI integrations.

## Overview

This workspace serves as a central hub for:

- **Generic & Cross-Client Tools** — Applications and utilities not specific to any single client
- **Claude AI Development** — Building integrations with Claude API and exploring AI features
- **Shared Plative Resources** — Reusable code and tools shared across clients and the Plative team

## Getting Started

### Prerequisites

- Node.js 18+ (for JavaScript/TypeScript projects)
- Python 3.9+ (for Python projects)
- Git
- Claude Code (claude.ai/code) for AI-assisted development

### Installation

```bash
# Clone the repository
git clone https://github.com/Jahmaal-Plative/claude-workspace.git
cd claude-workspace

# Install dependencies (varies by project)
npm install        # For Node.js projects
pip install -r requirements.txt  # For Python projects
```

## Project Structure

```
.claude/                 ← Claude Code configuration
src/                     ← Source code (organized by project)
tests/                   ← Test suites
docs/                    ← Project documentation
README.md               ← This file
CLAUDE.md               ← Guidance for Claude Code instances
```

Projects within this workspace are organized by their purpose:

- **Generic utilities** — Placed in root or a `lib/` directory
- **Client-specific work** — Clearly isolated with descriptive naming
- **Experiments** — Prototypes and explorations in dedicated branches

## Development

### Common Commands

Commands vary by project. When a project is active, check its local configuration for:

```bash
npm run dev      # Start development server
npm test         # Run tests
npm run build    # Build for production
npm run lint     # Check code style
```

### Before Committing

- ✅ Run tests and verify they pass
- ✅ Run linting and type checking
- ✅ Write clear commit messages
- ✅ Ensure no client-specific data is committed

### Branch Strategy

- `main` — Stable, production-ready code
- `feature/*` — New features
- `fix/*` — Bug fixes
- `experiment/*` — Prototypes and explorations

## Claude Integration

This workspace is designed to work seamlessly with Claude Code. Key features:

- **CLAUDE.md** — Provides context and guidance to Claude instances
- **Prompt Caching** — Recommended for Claude API integrations to reduce latency and cost
- **Type Safety** — Use TypeScript, Python type hints, or similar for code reliability
- **Configuration** — Local settings in `.claude/settings.local.json`

## Contributing

When adding new projects or tools:

1. **Documentation** — Include a README specific to your project
2. **No Hardcoded Secrets** — Use environment variables for sensitive data
3. **Reusability** — Structure code for easy extraction and sharing
4. **Testing** — Include tests for any new functionality
5. **Type Checking** — Use appropriate type systems for your language

## Sharing Across Clients

Projects in this workspace may be reused across multiple clients. When creating reusable work:

- ✅ Write generic, configuration-driven code
- ✅ Avoid client-specific logic or data
- ✅ Document setup and usage clearly
- ✅ Include examples in the README
- ✅ Consider licensing and version management

## Questions or Issues?

For Claude Code guidance, see the local `CLAUDE.md` file.

For global Claude configuration, see `~/.claude/CLAUDE.md`.

---

**Workspace Owner:** Jahmaal Garnette (@jgarnette)  
**Last Updated:** 2026-05-18
