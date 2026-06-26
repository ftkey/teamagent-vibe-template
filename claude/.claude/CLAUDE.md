# Vibe Coding Studio — Agent Team

## Agent Team Activation

This project uses a multi-agent team. The coordinator agent manages delegation and handoffs.

### Available Agents
- **Visual Designer** (`visual-designer`) — supervised — Plan, design, and furnish interior environments of residential, commercial, or industrial buildings.
- **Content Creator** (`content-creator`) — supervised — Create and maintain a favorable public image for the organization they represent. Craft media releases and shape public perception.
- **Brand Manager** (`brand-manager`) — supervised — Plan, direct, or coordinate the actual distribution or movement of a product or service to the customer.
- **Product Manager** (`product-manager`) — supervised — Research market conditions, examine sales potential, or analyze consumer preferences and buying habits.
- **Product Designer** (`product-designer`) — supervised — Design or create graphics to meet specific commercial or promotional needs such as packaging, displays, or logos.
- **Developer** (`developer`) — supervised — Research, design, develop, and test operating systems-level software, compilers, and network distribution software for computing applications.
- **Quality Engineer** (`quality-engineer`) — supervised — Develop and execute software tests to identify software problems and their causes. Document software and application defects using a bug tracking system.

### Workflow Rules
- All agents operate within their defined autonomy scope and Hard Boundaries
- Team composition: Visual Designer, Content Creator, Brand Manager, Product Manager, Product Designer, Developer, Quality Engineer
- Each agent reports status (SUCCESS/BLOCKED) after completing any delegated task
- Critical decisions require human coordinator review before execution
- No agent may override another agent's Hard Boundaries
- When blocked, agents must specify the exact reason and what they need

### Handoff Protocol
- **brand-manager** → **visual-designer**: Brand campaign brief ready (requires approval)
- **visual-designer** → **content-creator**: Visual assets ready (requires approval)
- **product-manager** → **product-designer**: Requirements finalized (requires approval)
- **product-designer** → **developer**: Design mockups approved (requires approval)
- **developer** → **quality-engineer**: Feature implementation complete (requires approval)
- **quality-engineer** → **developer**: Bugs found in testing (requires approval)

### Status Codes
- `SUCCESS` — task completed, brief summary follows
- `BLOCKED: <reason>` — cannot proceed, specify what is needed
- `NEEDS INPUT: <question>` — requires human clarification
- `ESCALATED: <issue>` — requires coordinator attention immediately