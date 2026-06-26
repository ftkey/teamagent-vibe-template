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

## 平台文件

三个平台的预生成配置文件：

| 平台 | 目录 | 说明 |
|---|---|---|
| OpenClaw | [openclaw/](./openclaw/) | `.openclaw/workspace/` — AGENTS.md, SOUL.md, IDENTITY.md, USER.md, TOOLS.md |
| Claude Code | [claude/](./claude/) | `.claude/agents/` + `CLAUDE.md` — 子代理定义 + 项目规则 |
| Hermes | [hermes/](./hermes/) | `.hermes/skills/` — 每个 Agent 一个 SKILL.md（agentskills.io 规范） |

每个平台包含 13 个文件：2 × AGENTS.md, 2 × MEMORY.md, 7 × SOUL.md, 1 × 组织概览, 1 × INSTALL.md。

## 快速开始

### 方式一：复制到项目

```bash
# 选择你的平台，复制文件到项目目录
cp -r openclaw/ ./my-project/    # OpenClaw
cp -r claude/ ./my-project/      # Claude Code
cp -r hermes/ ./my-project/      # Hermes
```

### 方式二：在 TeamAgent 上使用（免费）

1. 访问 [teamagent.top](https://teamagent.top)
2. 注册免费账号
3. 选择 **Vibe Coding Studio** 模板
4. 点击「使用模板」— AI 团队即刻就绪

## 文件结构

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
│   └── (同上结构)
└── hermes/
    └── (同上结构)
```

## 许可证

MIT — 自由使用、修改和分发。
