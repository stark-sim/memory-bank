# memory-bank

[![skills.sh](https://img.shields.io/badge/skills.sh-available-blue)](https://skills.sh)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

Cross-agent Memory Bank setup and management for **any** AI coding agent. Claude Code, Cursor, Windsurf, Cline, GitHub Copilot, Roo Code, Aider, Antigravity, OpenAI Codex, **Kimi Code CLI** — all supported.

## Why Memory Bank?

AI coding agents lose context between sessions. Memory Bank solves this by maintaining a structured `memory-bank/` directory in your project root. Every agent reads these files at session start, ensuring continuity across sessions — and across different agents working on the same project.

## Features

- **Universal Agent Support** — Works with any AI agent: Claude Code, Cursor, Windsurf, Cline, GitHub Copilot, Roo Code, Aider, Antigravity, OpenAI Codex, and Kimi Code CLI
- **Four Intents** — `SETUP`, `UPDATE`, `STATUS`, `READ` — detected from natural language in any language
- **Two Profiles** — Basic (7 core files) or Extended (+10 specialized files) depending on project size
- **Automatic Protocol Injection** — Injects Memory Bank read/update rules into your agent's native rules file
- **Smart Template Filling** — Scans your project to pre-fill memory bank templates
- **Multi-Language Support** — Setups can be conducted in any language
- **Immutable Rules** — `RULES.md` is locked after creation

## Installation

### Via skills.sh

```bash
npx skills add <your-username>/memory-bank
```

### Manual Installation

```bash
git clone https://github.com/<your-username>/memory-bank.git
cp -r memory-bank/SKILL.md memory-bank/reference.md memory-bank/templates ~/.claude/skills/memory-bank
# Or copy to your agent's skills directory
```

## Usage

Once installed, mention "memory bank" in any intent and the skill will activate:

| Intent | Example Prompts |
|--------|----------------|
| **SETUP** | "memory bank setup", "install memory bank", "init memory bank", "memory bank kur" |
| **UPDATE** | "memory bank update", "refresh memory bank", "sync memory bank", "memory bank güncelle" |
| **STATUS** | "memory bank status", "check memory bank", "memory bank durumu" |
| **READ** | "memory bank read", "show memory bank", "memory bank oku" |

### Setup Flow

The skill guides you through:

1. **Language & Profile** — Choose Basic or Extended profile
2. **Agent Selection** — Pick which AI agent(s) you use (any agent supported)
3. **Protocol Injection** — Automatically inject Memory Bank rules into your agent's rules file
4. **Directory Creation** — Create and pre-fill `memory-bank/` with project data
5. **Validation** — Confirm everything is wired correctly

### Supported Agents & Rules Files

| Agent | Rules File Location |
|-------|---------------------|
| Claude Code | `CLAUDE.md` or `.claude/rules/*.md` |
| Cursor | `.cursor/rules/*.mdc` |
| Windsurf | `.windsurf/rules/*.md` |
| Cline | `.clinerules/` or `.clinerules` |
| GitHub Copilot | `.github/copilot-instructions.md` |
| Roo Code | `.roo/rules/*.md` |
| Aider | `CONVENTIONS.md` |
| Antigravity | `.gemini/GEMINI.md` |
| OpenAI Codex | `AGENTS.md` |
| **Kimi Code CLI** | `CLAUDE.md` or `.claude/rules/*.md` |
| Any other agent | Falls back to `AGENTS.md` |

### Core Memory Bank Files

| File | Purpose |
|------|---------|
| `RULES.md` | Universal rules (immutable after creation) |
| `projectbrief.md` | Project scope, vision, requirements |
| `productContext.md` | Product context, user flows, UX decisions |
| `systemPatterns.md` | Architecture, design patterns, decisions |
| `techContext.md` | Tech stack, dependencies, dev environment |
| `activeContext.md` | Active work, recent changes, current decisions |
| `progress.md` | Completed work, in-progress items, known issues |

## Directory Structure

```
memory-bank/
├── SKILL.md              # Core skill instructions (read by agent)
├── reference.md          # Full agent mapping, triggers, and rules reference
├── templates/            # Template files for memory-bank/
│   ├── RULES.md
│   ├── projectbrief.md
│   ├── productContext.md
│   ├── systemPatterns.md
│   ├── techContext.md
│   ├── activeContext.md
│   ├── progress.md
│   ├── rules-protocol.md
│   ├── businessLogic.md
│   ├── dataModel.md
│   ├── dependencies.md
│   ├── events.md
│   ├── externalIntegrations.md
│   ├── featureToggles.md
│   ├── observability.md
│   ├── security.md
│   ├── technicalDebt.md
│   └── contextCoverage.md
├── README.md
└── LICENSE
```

## Acknowledgments

Inspired by the [Cline Memory Bank](https://github.com/nickbaumann98/cline_docs) concept. This skill extends it into a **cross-agent, installable format** — so teams using different AI agents can share the same Memory Bank system.

## License

MIT License — see [LICENSE](LICENSE) for details.
