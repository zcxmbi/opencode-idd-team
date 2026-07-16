# Agent 系统规范

> 设计哲学：**"文件系统即 Agent"** —— 目录结构和文件名就是定义。
>
> 灵感来源：[Eve](https://eve.dev)（Vercel 开源的 Agent 框架，Apache 2.0 协议）。
> 严格遵循 OpenCode 平台规范（https://opencode.ai/docs/agents/）实现。

---

## 一、设计原则

### 1. 位置即定义

文件的存放位置决定了它的含义，不需要额外的注册配置：

| 路径 | 含义 |
|------|------|
| `.opencode/agents/<role>.md` | Agent 定义（OpenCode 加载） |
| `.opencode/skills/<name>/SKILL.md` | 可复用技能（OpenCode 加载） |
| `.opencode/memory/MEMORY.md` | 项目永久记忆 |
| `.opencode/memory/logs/` | 工作日志 |
| `.opencode/plans/` | 进行中的方案 |

### 2. 单一职责

每个文件只做一件事。Agent 的定义和能力分离：

- `agents/<role>.md` — **who**（角色、权限、配置）
- `skills/<topic>/SKILL.md` — **what**（知识、流程、规则）

### 3. 免注册

增加能力 = 增加一个文件。OpenCode 自动发现 agents 和 skills。

---

## 二、目录结构

```
.opencode/
├── AGENTS_CONFIG.md          # 团队工作流（流水线编排）
├── SYSTEM.md                 # Agent 体系总纲
├── agents/                   # Agent 定义（OpenCode 自动发现 *.md）
│   ├── _spec.md              # ← 本规范文档
│   ├── team-lead.md          # 主控 Agent
│   ├── planner.md            # 策划 Agent
│   ├── architect.md          # 架构师 Agent
│   ├── programmer.md         # 程序员 Agent
│   ├── qa-tester.md          # QA 测试 Agent
│   ├── docs-updater.md       # 文档管理 Agent
│   └── git-admin.md          # Git 管理 Agent
├── skills/                   # 技能（OpenCode 自动发现 SKILL.md）
│   ├── delegate-grill-with-docs/   # 需求调研技能
│   │   └── SKILL.md
│   ├── full-debug-test/           # 全量调试测试
│   │   └── SKILL.md
│   ├── godot-qa-virtual-screen/   # Godot 虚拟屏 QA
│   │   └── SKILL.md
│   └── pixel-art-prompts/         # 像素美术提示词工程
│       └── SKILL.md
├── memory/                   # 项目记忆
│   ├── MEMORY.md
│   └── logs/
└── plans/                    # 方案文档
```

---

## 三、Agent 文件规范

### 3.1 格式

每个 Agent 使用 **YAML frontmatter + Markdown body**。

### 3.2 YAML frontmatter 字段

| 字段 | 必填 | 说明 | 取值示例 |
|------|:----:|------|---------|
| `mode` | ✅ | 运行模式 | `"subagent"`（团队内子角色） |
| `model` | ✅ | 使用的模型 | `"deepseek/deepseek-v4-pro"` |
| `temperature` | 推荐 | 温度（0.0~1.0） | `0.1`（策划/架构）或 `0.3`（编程） |
| `description` | ✅ | 一句话描述，给主 Agent 调度时看 | `"将需求转化为策划案"` |
| `permission` | ✅ | 工具权限 | `edit: allow` / `bash: allow` / `task: deny` |
| `color` | 可选 | TUI 中显示颜色 | `"accent"` |

### 3.3 Markdown body 结构

```markdown
# AgentName

## 职责
（一句话定位）

## 输入
（接收什么信息）

## 工作流程
（具体步骤）

## 输出
（交付什么）

## 边界
（不能做什么）
```

### 3.4 命名规范

- 文件名 = Agent 名 = `kebab-case`（全小写连字符）
- `team-lead.md` → `@team-lead`
- `qa-tester.md` → `@qa-tester`

### 3.5 文件长度

- 单个 Agent 文件不超过 200 行
- 超出部分拆成 skill：`.opencode/skills/<agent>-<topic>/SKILL.md`

---

## 四、Skill 文件规范

### 4.1 格式

遵循 OpenCode SKILL.md 标准（https://opencode.ai/docs/skills/）。

### 4.2 YAML frontmatter 字段

| 字段 | 必填 | 说明 |
|------|:----:|------|
| `name` | ✅ | 技能名，必须匹配目录名 |
| `description` | ✅ | 描述（1~1024 字符），给 Agent 判断何时加载 |
| `license` | 可选 | `MIT` / `Apache-2.0` |
| `compatibility` | 可选 | 适用的平台 |
| `metadata` | 可选 | 键值对，按需扩展 |

### 4.3 命名规范

- 目录名 = skill 名 = `kebab-case`（全小写连字符）
- 正则：`^[a-z0-9]+(-[a-z0-9]+)*$`
- 同类技能用前缀分组，如 `godot-input-injection`、`godot-project-organization`

### 4.4 内容结构

```markdown
---
name: skill-name
description: 一句话描述
license: MIT
compatibility: opencode
---

## 目标
（解决什么问题）

## 使用时机
（何时加载此技能）

## 操作步骤
（具体执行流程）

## 注意事项
（踩坑记录）
```

---

## 五、Agent 间关系

```
# 工作流流水线（AGENTS_CONFIG.md 定义）
用户需求
  → @planner（需求→策划案）
    → 用户审核策划案
  → @architect（策划案→程序方案）
    → 用户审核方案
  → @programmer（方案→代码+预设存档）
    → main 启动 Godot + @qa-tester（虚拟屏验收）
    → 用户审核代码与 QA 结果
  → @docs-updater（代码变更→文档同步）
    → @git-admin（提交+推送）
```

Agent 间通信：
- 主 Agent（team-lead）通过 `task` 工具调用子 Agent
- 子 Agent 不得调用其他子 Agent（`task: deny`）
- 全部通过会话上下文传递，不用文件通信

---

## 六、自我维护

### 6.1 更新规范

当 Agent 系统需要变更时：

1. 读取 `_spec.md` 理解现有规范
2. 确定变更类型：
   - **新增 Agent** → 在 `agents/` 下创建 `*.md`，更新 `AGENTS_CONFIG.md`
   - **新增 Skill** → 在 `skills/` 下创建 `<name>/SKILL.md`
   - **更新规范** → 修改 `_spec.md`，确保新旧兼容
3. 不丢失现有能力：保留所有 frontmatter 配置和 body 内容

### 6.2 边界

- agents：只放 Agent 定义，不放项目代码
- skills：只放可复用的流程指南，不放项目配置
- memory：存放项目专属的架构决策和进度
- plans：存放临时方案，验收后清理

---

## 七、术语

| 术语 | 含义 |
|------|------|
| Agent | OpenCode 中的角色定义（`agents/*.md`） |
| Skill | OpenCode 中的可加载技能（`skills/*/SKILL.md`） |
| tool | OpenCode 平台提供的工具（read/write/bash 等） |
| 文件系统即路由 | 文件的位置决定其身份和注册方式 |
