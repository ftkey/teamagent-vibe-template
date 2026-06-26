# Vibe Coding Studio

> Open-source multi-agent organization template for [TeamAgent](https://github.com/ftkey/teamagent) — AI-powered team generation platform.

**[Try it online →](https://teamagent.top)**　　[中文文档](./README_ZH.md)

## What is Vibe Coding Studio?

Vibe Coding Studio is a ready-to-use multi-agent team template designed for creative coding, rapid prototyping, and design-driven development. It spawns **7 AI agents** organized into 2 workflow packs:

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

## Quick Start

### Option 1: Use on TeamAgent (Free)

1. Visit [teamagent.top](https://teamagent.top)
2. Sign up for a free account
3. Select **Vibe Coding Studio** template
4. Click "Use Template" — your AI team is ready

### Option 2: Use with self-hosted TeamAgent

1. Clone this repo into your TeamAgent presets directory:
   ```bash
   # Copy org preset
   cp orgs/vibe-coding.yaml /path/to/teamagent/api/modules/tpl/data/presets/orgs/

   # Copy pack presets
   cp packs/*.yaml /path/to/teamagent/api/modules/tpl/data/presets/packs/
   ```
2. Restart the TeamAgent server
3. The template will appear in the template browser

### Option 3: Use the YAML directly

Each pack YAML defines agents with:
- **O*NET occupation codes** for role grounding
- **Skills** and **constraints** for behavior boundaries
- **Tasks** for responsibility definition
- **Workflow** for inter-agent handoff rules

You can adapt these definitions to any multi-agent framework.

## File Structure

```
teamagent-vibe-template/
├── orgs/
│   └── vibe-coding.yaml      # Organization preset (references packs)
├── packs/
│   ├── creative-studio.yaml  # Creative Studio pack (3 agents)
│   └── product-delivery.yaml # Product Delivery pack (4 agents)
└── README.md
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

### Modify agents

Edit any pack YAML to:
- Add/remove agents
- Change skills and constraints
- Adjust workflow handoff rules

### Create a new pack

1. Create a new YAML file in `packs/`
2. Define your agents and workflow
3. Reference it from `orgs/vibe-coding.yaml` by adding to `packIds`

### Use standalone

The agent definitions follow a general schema compatible with:
- TeamAgent's MCP (Model Context Protocol) integration
- Custom multi-agent orchestration frameworks
- Prompt engineering for individual LLM calls

## License

MIT — free to use, modify, and distribute.

## Links

- **TeamAgent Platform**: [teamagent.top](https://teamagent.top)
- **TeamAgent Source**: [github.com/ftkey/teamagent](https://github.com/ftkey/teamagent)
- **Report Issues**: [GitHub Issues](https://github.com/ftkey/teamagent-vibe-template/issues)
