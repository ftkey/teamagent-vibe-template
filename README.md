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

## Platform Files

Pre-generated configuration files for 3 platforms:

| Platform | Directory | Description |
|---|---|---|
| OpenClaw | [openclaw/](./openclaw/) | `.openclaw/workspace/` — AGENTS.md, SOUL.md, IDENTITY.md, USER.md, TOOLS.md |
| Claude Code | [claude/](./claude/) | `.claude/agents/` + `CLAUDE.md` — subagent definitions + project rules |
| Hermes | [hermes/](./hermes/) | `.hermes/skills/` — SKILL.md per agent (agentskills.io spec) |

Each platform contains 13 files: 2 × AGENTS.md, 2 × MEMORY.md, 7 × SOUL.md, 1 × org overview, 1 × INSTALL.md.

## Quick Start

### Option 1: Copy to your project

```bash
# Pick your platform and copy files to your project
cp -r openclaw/ ./my-project/    # OpenClaw
cp -r claude/ ./my-project/      # Claude Code
cp -r hermes/ ./my-project/      # Hermes
```

### Option 2: Use on TeamAgent (Free)

1. Visit [teamagent.top](https://teamagent.top)
2. Sign up for a free account
3. Select **Vibe Coding Studio** template
4. Click "Use Template" — your AI team is ready

## File Structure

```
teamagent-vibe-template/
├── openclaw/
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
├── claude/
│   └── (same structure)
└── hermes/
    └── (same structure)
```

## License

MIT — free to use, modify, and distribute.
