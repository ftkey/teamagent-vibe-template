# Vibe Coding Studio

> Open-source multi-agent organization template — 7 AI agents for creative coding, rapid prototyping, and design-driven development.

**[Try it online →](https://teamagent.top)**　　[中文文档](./README_ZH.md)

## What is Vibe Coding Studio?

Vibe Coding Studio is a ready-to-use multi-agent team template. It spawns **7 AI agents** organized into 2 workflow packs:

### Creative Studio Pack ✨

| Agent | Role | Key Skills |
|---|---|---|
| Visual Designer | Create visual systems, brand identities, marketing materials | Visual Design, Typography, Brand Identity |
| Content Creator | Multimedia content, social media, brand storytelling | Content Creation, Storytelling, Social Media |
| Brand Manager | Brand strategy, consistency, campaigns | Brand Strategy, Positioning, Campaign Management |

**Workflow**: Brand Manager → Visual Designer → Content Creator

### Product Delivery Pack 🚀

| Agent | Role | Key Skills |
|---|---|---|
| Product Manager | Requirements, PRDs, release coordination | Product Strategy, Roadmap Planning |
| Product Designer | Wireframes, user flows, prototypes | UX Design, Wireframing, Prototyping |
| Developer | Feature implementation, tests, deployment | Fullstack Development, API Design, Architecture |
| Quality Engineer | Test automation, CI pipeline, quality metrics | Test Automation, CI/CD, Performance Testing |

**Workflow**: PM → Designer → Developer → QA (loop on bugs)

## Download

Pre-generated configuration files for 3 platforms:

| Platform | ZIP | Description |
|---|---|---|
| [OpenClaw](./openclaw/) | [vibe-coding-studio-openclaw.zip](./vibe-coding-studio-openclaw.zip) | `.openclaw/workspace/` — AGENTS.md, SOUL.md, IDENTITY.md, USER.md, TOOLS.md |
| [Claude Code](./claude/) | [vibe-coding-studio-claude.zip](./vibe-coding-studio-claude.zip) | `.claude/agents/` + `CLAUDE.md` — subagent definitions + project rules |
| [Hermes](./hermes/) | [vibe-coding-studio-hermes.zip](./vibe-coding-studio-hermes.zip) | `.hermes/skills/` — SKILL.md per agent (agentskills.io spec) |

Each ZIP contains 13 files: 2 × AGENTS.md, 2 × MEMORY.md, 7 × SOUL.md, 1 × org overview, 1 × INSTALL.md.

## Quick Start

### Option 1: Download and extract

```bash
# Pick your platform
unzip vibe-coding-studio-openclaw.zip -d ./my-project   # OpenClaw
unzip vibe-coding-studio-claude.zip -d ./my-project      # Claude Code
unzip vibe-coding-studio-hermes.zip -d ./my-project      # Hermes
```

### Option 2: Use on TeamAgent (Free)

1. Visit [teamagent.top](https://teamagent.top)
2. Sign up for a free account
3. Select **Vibe Coding Studio** template
4. Click "Use Template" — your AI team is ready

### Option 3: Use the YAML source

Edit `orgs/vibe-coding.yaml` and `packs/*.yaml` to customize agents, then use with [TeamAgent](https://github.com/ftkey/teamagent) to regenerate platform files.

## File Structure

```
teamagent-vibe-template/
├── orgs/
│   └── vibe-coding.yaml              # Organization preset (references packs)
├── packs/
│   ├── creative-studio.yaml          # Creative Studio pack (3 agents)
│   └── product-delivery.yaml         # Product Delivery pack (4 agents)
├── openclaw/                         # Pre-generated OpenClaw files
│   ├── AGENTS.md
│   ├── Creative_Studio/
│   │   ├── AGENTS.md
│   │   ├── MEMORY.md
│   │   ├── Visual_Designer/SOUL.md
│   │   ├── Content_Creator/SOUL.md
│   │   └── Brand_Manager/SOUL.md
│   ├── Product_Delivery/
│   │   ├── AGENTS.md
│   │   ├── MEMORY.md
│   │   ├── Product_Manager/SOUL.md
│   │   ├── Product_Designer/SOUL.md
│   │   ├── Developer/SOUL.md
│   │   └── Quality_Engineer/SOUL.md
│   └── INSTALL.md
├── claude/                           # Pre-generated Claude Code files
├── hermes/                           # Pre-generated Hermes files
├── vibe-coding-studio-openclaw.zip
├── vibe-coding-studio-claude.zip
└── vibe-coding-studio-hermes.zip
```

## YAML Schema

### Organization Preset

```yaml
id: string              # Unique identifier (e.g., org-vibe-coding)
name: string            # Display name
description: string     # Short description
icon: string            # Emoji icon
tags: string[]          # Searchable tags
packIds: string[]       # Referenced pack IDs
category: string        # Category for grouping
```

### Pack Preset

```yaml
id: string              # Unique identifier (e.g., creative-studio)
name: string            # Display name
description: string     # Short description
icon: string            # Emoji icon
tags: string[]          # Searchable tags
agents:
  - code: string        # O*NET occupation code
    roleOverride: string  # Custom role name
    roleSummary: string   # Role description
    skills: string[]      # Required skills
    constraints: string[] # Behavior boundaries
    tasks: string[]       # Key responsibilities
workflow:
  - from: string        # Source agent role
    to: string           # Target agent role
    when: string         # Trigger condition
    description: string  # Handoff description
```

## Customization

1. Edit pack YAMLs in `packs/` to add/remove agents or change skills
2. Add new packs and reference them in `orgs/vibe-coding.yaml`
3. Use with [TeamAgent](https://github.com/ftkey/teamagent) to regenerate platform files

## License

MIT — free to use, modify, and distribute.
