# Vibe Coding Studio

> [TeamAgent](https://github.com/ftkey/teamagent) 开源多智能体组织模板 — AI 驱动的团队生成平台。

**[在线体验 →](https://teamagent.top)**　　[English](./README.md)

## 什么是 Vibe Coding Studio？

Vibe Coding Studio 是一个开箱即用的多智能体团队模板，专为创意编程、快速原型验证和设计驱动开发而设计。它包含 **7 个 AI Agent**，分为 2 个工作流 Pack：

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

## 快速开始

### 方式一：在 TeamAgent 上使用（免费）

1. 访问 [teamagent.top](https://teamagent.top)
2. 注册免费账号
3. 选择 **Vibe Coding Studio** 模板
4. 点击「使用模板」— AI 团队即刻就绪

### 方式二：自部署 TeamAgent 使用

1. 将本仓库的模板文件复制到 TeamAgent 预设目录：
   ```bash
   # 复制组织预设
   cp orgs/vibe-coding.yaml /path/to/teamagent/api/modules/tpl/data/presets/orgs/

   # 复制 Pack 预设
   cp packs/*.yaml /path/to/teamagent/api/modules/tpl/data/presets/packs/
   ```
2. 重启 TeamAgent 服务
3. 模板将出现在模板浏览器中

### 方式三：直接使用 YAML

每个 Pack YAML 定义了：
- **O*NET 职业代码** — 基于真实职业标准的角色定义
- **Skills（技能）** 和 **Constraints（约束）** — 行为边界
- **Tasks（任务）** — 职责定义
- **Workflow（工作流）** — Agent 间交接规则

你可以将这些定义适配到任何多智能体框架中。

## 文件结构

```
teamagent-vibe-template/
├── orgs/
│   └── vibe-coding.yaml      # 组织预设（引用 Pack）
├── packs/
│   ├── creative-studio.yaml  # Creative Studio Pack（3 个 Agent）
│   └── product-delivery.yaml # Product Delivery Pack（4 个 Agent）
├── README.md                 # 英文文档
├── README_ZH.md              # 中文文档
└── LICENSE                   # MIT 许可证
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

### 修改 Agent

编辑任意 Pack YAML 即可：
- 增减 Agent
- 修改技能和约束
- 调整工作流交接规则

### 创建新 Pack

1. 在 `packs/` 下创建新的 YAML 文件
2. 定义你的 Agent 和工作流
3. 在 `orgs/vibe-coding.yaml` 的 `packIds` 中引用

### 独立使用

Agent 定义遵循通用格式，兼容：
- TeamAgent 的 MCP（Model Context Protocol）集成
- 自定义多智能体编排框架
- 单次 LLM 调用的 Prompt 工程

## 许可证

MIT — 自由使用、修改和分发。

## 链接

- **TeamAgent 平台**：[teamagent.top](https://teamagent.top)
- **TeamAgent 源码**：[github.com/ftkey/teamagent](https://github.com/ftkey/teamagent)
- **反馈问题**：[GitHub Issues](https://github.com/ftkey/teamagent-vibe-template/issues)
