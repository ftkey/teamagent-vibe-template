# Vibe Coding Studio

> 开源多智能体组织模板 — 7 个 AI Agent，专为创意编程、快速原型验证和设计驱动开发而生。

**[在线体验 →](https://teamagent.top)**　　[English](./README.md)

## 什么是 Vibe Coding Studio？

Vibe Coding Studio 是一个开箱即用的多智能体团队模板，包含 **7 个 AI Agent**，分为 2 个工作流 Pack：

### Creative Studio Pack ✨

| Agent | 职责 | 核心技能 |
|---|---|---|
| Visual Designer | 创建视觉系统、品牌标识、营销物料 | 视觉设计、字体排版、品牌识别 |
| Content Creator | 多媒体内容、社交媒体、品牌故事 | 内容创作、故事叙事、社媒运营 |
| Brand Manager | 品牌战略、一致性管理、品牌活动 | 品牌策略、市场定位、活动管理 |

**工作流**：Brand Manager → Visual Designer → Content Creator

### Product Delivery Pack 🚀

| Agent | 职责 | 核心技能 |
|---|---|---|
| Product Manager | 需求收集、PRD 撰写、发布协调 | 产品策略、路线图规划 |
| Product Designer | 线框图、用户流程、原型设计 | UX 设计、原型制作 |
| Developer | 功能开发、测试、部署 | 全栈开发、API 设计、系统架构 |
| Quality Engineer | 测试自动化、CI 流水线、质量指标 | 测试自动化、CI/CD、性能测试 |

**工作流**：PM → Designer → Developer → QA（发现 Bug 时回退 Developer）

## 下载

三个平台的预生成配置文件：

| 平台 | ZIP | 说明 |
|---|---|---|
| [OpenClaw](./openclaw/) | [vibe-coding-studio-openclaw.zip](./vibe-coding-studio-openclaw.zip) | `.openclaw/workspace/` — AGENTS.md, SOUL.md, IDENTITY.md, USER.md, TOOLS.md |
| [Claude Code](./claude/) | [vibe-coding-studio-claude.zip](./vibe-coding-studio-claude.zip) | `.claude/agents/` + `CLAUDE.md` — 子代理定义 + 项目规则 |
| [Hermes](./hermes/) | [vibe-coding-studio-hermes.zip](./vibe-coding-studio-hermes.zip) | `.hermes/skills/` — 每个 Agent 一个 SKILL.md（agentskills.io 规范） |

每个 ZIP 包含 13 个文件：2 × AGENTS.md, 2 × MEMORY.md, 7 × SOUL.md, 1 × 组织概览, 1 × INSTALL.md。

## 快速开始

### 方式一：下载解压

```bash
# 选择你的平台
unzip vibe-coding-studio-openclaw.zip -d ./my-project   # OpenClaw
unzip vibe-coding-studio-claude.zip -d ./my-project      # Claude Code
unzip vibe-coding-studio-hermes.zip -d ./my-project      # Hermes
```

### 方式二：在 TeamAgent 上使用（免费）

1. 访问 [teamagent.top](https://teamagent.top)
2. 注册免费账号
3. 选择 **Vibe Coding Studio** 模板
4. 点击「使用模板」— AI 团队即刻就绪

### 方式三：自定义 YAML 源文件

编辑 `orgs/vibe-coding.yaml` 和 `packs/*.yaml` 自定义 Agent，然后用 [TeamAgent](https://github.com/ftkey/teamagent) 重新生成平台文件。

## 文件结构

```
teamagent-vibe-template/
├── orgs/
│   └── vibe-coding.yaml              # 组织预设（引用 Pack）
├── packs/
│   ├── creative-studio.yaml          # Creative Studio Pack（3 个 Agent）
│   └── product-delivery.yaml         # Product Delivery Pack（4 个 Agent）
├── openclaw/                         # 预生成 OpenClaw 文件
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
├── claude/                           # 预生成 Claude Code 文件
├── hermes/                           # 预生成 Hermes 文件
├── vibe-coding-studio-openclaw.zip
├── vibe-coding-studio-claude.zip
└── vibe-coding-studio-hermes.zip
```

## YAML 格式说明

### 组织预设

```yaml
id: string              # 唯一标识（如 org-vibe-coding）
name: string            # 显示名称
description: string     # 简短描述
icon: string            # Emoji 图标
tags: string[]          # 搜索标签
packIds: string[]       # 引用的 Pack ID
category: string        # 分类
```

### Pack 预设

```yaml
id: string              # 唯一标识（如 creative-studio）
name: string            # 显示名称
description: string     # 简短描述
icon: string            # Emoji 图标
tags: string[]          # 搜索标签
agents:
  - code: string        # O*NET 职业代码
    roleOverride: string  # 自定义角色名
    roleSummary: string   # 角色描述
    skills: string[]      # 所需技能
    constraints: string[] # 行为约束
    tasks: string[]       # 核心职责
workflow:
  - from: string        # 来源 Agent 角色
    to: string           # 目标 Agent 角色
    when: string         # 触发条件
    description: string  # 交接说明
```

## 自定义

1. 编辑 `packs/` 下的 YAML 文件，增减 Agent 或修改技能
2. 添加新 Pack，在 `orgs/vibe-coding.yaml` 中引用
3. 用 [TeamAgent](https://github.com/ftkey/teamagent) 重新生成平台文件

## 许可证

MIT — 自由使用、修改和分发。
