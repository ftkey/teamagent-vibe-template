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

### [Claude Code](./claude/)

```
.claude/
├── CLAUDE.md                    # 项目规则 + 团队协调
└── agents/
    ├── visual-designer.md       # 子代理定义
    ├── content-creator.md
    ├── brand-manager.md
    ├── product-manager.md
    ├── product-designer.md
    ├── developer.md
    └── quality-engineer.md
```

### [OpenClaw](./openclaw/)

```
.openclaw/workspace/
├── AGENTS.md                    # 团队结构 + sessions_spawn 协调
├── USER.md                      # 用户偏好模板
├── TOOLS.md                     # 工具使用约定
├── visual_designer/
│   ├── SOUL.md                  # 性格 + 规则 + 技能
│   └── IDENTITY.md              # 名称 + emoji + 类型
├── content_creator/
│   ├── SOUL.md
│   └── IDENTITY.md
├── brand_manager/
│   ├── SOUL.md
│   └── IDENTITY.md
├── product_manager/
│   ├── SOUL.md
│   └── IDENTITY.md
├── product_designer/
│   ├── SOUL.md
│   └── IDENTITY.md
├── developer/
│   ├── SOUL.md
│   └── IDENTITY.md
└── quality_engineer/
    ├── SOUL.md
    └── IDENTITY.md
```

### [Hermes](./hermes/)

```
.hermes/skills/
├── research/
│   ├── visual-designer/SKILL.md
│   ├── content-creator/SKILL.md
│   ├── brand-manager/SKILL.md
│   └── team-coordinator/SKILL.md
└── engineering/
    ├── product-manager/SKILL.md
    ├── product-designer/SKILL.md
    ├── developer/SKILL.md
    ├── quality-engineer/SKILL.md
    └── team-coordinator/SKILL.md
```

## 快速开始

```bash
# 复制到项目根目录
cp -r claude/.claude/ ./my-project/.claude/        # Claude Code
cp -r openclaw/.openclaw/ ./my-project/.openclaw/  # OpenClaw
cp -r hermes/.hermes/ ./my-project/.hermes/        # Hermes
```

或在线使用：[teamagent.top](https://teamagent.top) — 免费注册 → 选择 **Vibe Coding Studio** → 「使用模板」

## 许可证

MIT — 自由使用、修改和分发。
