# Emotion-Factory Agent 体系总纲

> 本文档描述整个 AI Agent 系统的能力构成：团队、工具、技能、工作流、通信规范与边界红线。
> 供主 Agent（Team Lead）和所有子 Agent 在需要时查阅。

---

## 1. 团队结构

7 个 Agent 协同工作，按流水线顺序排列：

```
Team Lead（main / mode: primary）
  ├─ @planner（策划）        — 需求→策划案
  ├─ @architect（架构师）    — 策划案→程序方案（含 QA 验收步骤）
  ├─ @programmer（程序员）   — 方案→代码 + 预设存档
  ├─ @qa-tester（QA 测试）   — Godot 虚拟屏验收（截图+模拟操作）
  ├─ @docs-updater（文档）   — 代码变更→文档同步
  └─ @git-admin（Git管理）   — 所有 Git 操作
```

| Agent | 模式 | 文件 | edit | bash | task | 职责一句话 |
|-------|:----:|------|:----:|:----:|:----:|-----------|
| **Team Lead** | primary | `agents/team-lead.md` | ✅ | ✅ | ✅ | 协调所有子 Agent，维护记忆文件 |
| **@planner** | subagent | `agents/planner.md` | ❌ | ❌ | ❌ | 需求转策划案 |
| **@architect** | subagent | `agents/architect.md` | ❌ | ❌ | ❌ | 策划案转程序方案+验收步骤 |
| **@programmer** | subagent | `agents/programmer.md` | ✅ | ✅ | ❌ | 方案转代码+预设存档 |
| **@qa-tester** | subagent | `agents/qa-tester.md` | ✅ | ✅ | ❌ | 虚拟屏验收测试 |
| **@docs-updater** | subagent | `agents/docs-updater.md` | ✅ | ✅ | ❌ | 代码变更同步文档 |
| **@git-admin** | subagent | `agents/git-admin.md` | ✅ | ✅ | ❌ | Git 提交推送 |

---

## 2. 工具清单

所有 Agent 共享的工具集，按用途分组：

### 2.1 文件操作

| 工具 | 用途 | 使用场景 |
|------|------|---------|
| `read` | 读取文件/目录内容 | 查看代码、文档、配置 |
| `write` | 写入文件（覆写） | 创建新文件、重写整个文件 |
| `edit` | 精确字符串替换 | 局部修改已有文件 |
| `glob` | 按通配符搜索文件 | 查找文件名 |
| `grep` | 按正则搜索文件内容 | 搜索代码引用、模式 |

### 2.2 命令执行

| 工具 | 用途 | 使用场景 |
|------|------|---------|
| `bash` | 执行 PowerShell 命令 | Git 操作、运行脚本、Python 测试 |
| `task` | 启动子 Agent | 委托复杂任务给子 Agent |

### 2.3 信息获取

| 工具 | 用途 | 使用场景 |
|------|------|---------|
| `webfetch` | 获取 URL 内容 | 查阅在线文档 |
| `todowrite` | 维护当前会话任务列表 | 复杂任务的分步跟踪 |

### 2.4 Godot 引擎操作

| 工具 | 用途 |
|------|------|
| `godot_run_project` | 启动 Godot 运行项目 |
| `godot_stop_project` | 停止 Godot 运行 |
| `godot_get_debug_output` | 获取 Godot 输出日志 |
| `godot_get_godot_version` | 获取 Godot 版本 |
| `godot_get_project_info` | 获取项目元信息 |
| `godot_launch_editor` | 启动 Godot 编辑器 |
| `godot_create_scene` | 创建 .tscn 场景文件 |
| `godot_add_node` | 向场景添加节点 |
| `godot_save_scene` | 保存场景修改 |
| `godot_load_sprite` | 为 Sprite2D 加载贴图 |
| `godot_export_mesh_library` | 导出 MeshLibrary |
| `godot_get_uid` | 获取文件 UID |
| `godot_update_project_uids` | 更新项目 UID 引用 |
| `godot_list_projects` | 列出 Godot 项目 |

### 2.5 技能加载

| 工具 | 用途 |
|------|------|
| `skill` | 加载一个已定义的技能（注入指令和参考文件） |

---

## 3. 技能清单

技能是特定场景下的增强指令集，通过 `skill` 工具加载。

### 3.1 项目级技能（`.opencode/skills/`）

| 技能 | 位置 | 触发条件 | 用途 |
|------|------|---------|------|
| delegate-grill-with-docs | `skills/delegate-grill-with-docs/SKILL.md` | 用户显式调用 `$delegate-grill-with-docs` | 采访式需求调研，子 Agent 代答 |

### 3.2 系统级技能（`~/.claude/skills/`）

| 技能 | 用途 |
|------|------|
| function-finished | 查询项目已完成功能清单 |
| godot-2d-transform | Node2D 空间变换（position/rotation/scale） |
| godot-collapsible-container | 可折叠容器 UI 布局 |
| godot-control-anchors | Control 节点锚点定位系统 |
| godot-control-ui-basics | 常用 UI 控件（Label/Button/TextureRect等） |
| godot-coordinate-conversion | 局部坐标与全局坐标转换 |
| godot-custom-signals | 自定义信号声明与发射 |
| godot-dynamic-sizing | 动态尺寸缩放（sqrt/lerp） |
| godot-exporting | 项目打包导出 |
| godot-gdscript-basics | GDScript 基础语法 |
| godot-grid-snap | 网格吸附系统 |
| godot-grid-visualization | 网格可视化（3种方案） |
| godot-hit-testing | 自定义点击检测（非矩形区域） |
| godot-instancing | 场景实例化 |
| godot-mouse-filter | Control 鼠标穿透控制 |
| godot-nodes-scenes | 节点与场景核心概念 |
| godot-player-input | 玩家输入处理 |
| godot-project-organization | Godot 项目组织规范 |
| godot-reparent | 节点父级迁移 |
| godot-sector-calculation | 扇区等分计算与绘制 |
| godot-signals | 信号系统（编辑器和代码连接） |

---

## 4. 工作流

### 4.1 标准流水线

```
用户提需求
  → @planner（需求→策划案）
    → 用户审核策划案
  → @architect（策划案→程序方案 + 验收步骤）
    → 用户审核方案
  → @programmer（方案→代码 + 预设存档，自查报错）
    → main 运行项目 + @qa-tester 虚拟屏验收
    → 用户审核代码与 QA 结果（说"同意"）
  → QA 失败 → main 按类型路由修复（复用 task_id）
    → 最多 5 次重试 → 全量回归 → 通过
  → @docs-updater（代码变更→文档同步）
    → main 更新工作日志
  → @git-admin（提交+推送）
```

### 4.2 QA 修复循环

| 问题类型 | 路由目标 | task_id |
|---------|---------|---------|
| 代码实现 bug | @programmer | 复用原 task_id |
| 方案设计缺陷 | @architect | 复用原 task_id |
| 策划不合理 | @planner | 复用原 task_id |

- 最大重试：**5 次**，超限阻塞流水线通知用户
- 修复后：**全量回归**（重测全部验收条目）
- 触发：main **自动路由**，不等用户手动触发
- 最终审核权：**用户**

### 4.3 QA 验收系统

- @programmer 完成后 → main 启动 Godot → @qa-tester 虚拟屏验收（截图+模拟操作）
- 验收报告通过对话文本返回 main
- 截图存于 `.opencode/qa-reports/screenshots/`
- 固定分辨率 1280×720，Computer Use 模式
- @architect 交付方案时附带结构化验收步骤（JSON）
- @programmer 每个 Milestone 交付预设存档 `saves/qa_m{N}_start.json`

### 4.4 冒烟测试

用户随时手动触发，可指定验收范围（单 Milestone 或关键路径全链路）。

---

## 5. 记忆系统

### 5.1 文件结构

```
.opencode/memory/
├── MEMORY.md        # 永久记忆（项目架构、规则、约定、完成进度）
└── logs/            # 每日工作日志
    └── YYYY-MM-DD.md
```

### 5.2 读写规则

| 操作 | 负责人 | 时机 |
|------|--------|------|
| 读取 MEMORY.md | Team Lead | 每次会话开始时 |
| 读取当日日志 | Team Lead | 每次会话开始时 |
| 更新 MEMORY.md | Team Lead 唯一直改 | 架构变更、进度更新时 |
| 写工作日志 | Team Lead | @docs-updater 完成后、@git-admin 提交前 |

### 5.3 日志格式

日期 + 完成的功能 + 修改的文件表 + 核心设计要点。

---

## 6. 通信规范

### 6.1 核心原则

**Agent 之间的信息传递必须通过对话完成，严禁用文件作为通信媒介。**

| ❌ 禁止 | ✅ 正确做法 |
|---------|------------|
| 子 Agent 把方案写到 .md 文件传给下一个 | 通过 `task` 工具的对话输出传递，main 转发下一角色 |
| 子 Agent 创建临时文档给 main 看 | 直接在对话中输出内容 |
| 子 Agent 说"详见 XX 文档"却不发内容 | 把完整内容写在对话回复中 |
| 策划案/方案写文件存盘 | 作为对话文本输出，main 口头传递 |
| 非 @docs-updater 在 `docs/` 写任何东西 | @docs-updater 是唯一有权改 `docs/` 的角色 |

### 6.2 传递规则

交给子 Agent 时必须传递**累计完整方案**（原始方案 + 所有后续修改），不只是最后一条增量。

### 6.3 QA 特殊规定

- @qa-tester 的验收结果通过**对话文本**返回 main
- 截图文件存于 `.opencode/qa-reports/screenshots/`（.gitignore 忽略）
- 截图不作为通信媒介，仅作为验收证据附件

---

## 7. 边界红线

### 7.1 通用（所有 Agent）

| 红线 | 说明 |
|------|------|
| ❌ 不得自行跨阶段操作 | 只有 main 说"下一个"才能交给下一角色 |
| ❌ 不得用文件通信 | 所有信息通过对话传递 |
| ❌ 不得 force push / reset --hard | 由 git-admin 统一执行 |
| ❌ 不得跳过用户审核 | 每个阶段结束必须等用户确认 |

### 7.2 按 Agent

| Agent | 特别红线 |
|-------|---------|
| **Team Lead** | ❌ 不写项目代码、不改场景/配置文件、不更新项目文档、不执行 Git。唯一直改：MEMORY.md + 工作日志 |
| **@planner** | ❌ 不考虑程序实现、不分析代码、不设计技术方案。模糊点必须标【需要确认】，绝不私自决定 |
| **@architect** | ❌ 不写代码、不修改文件、不改变策划意图 |
| **@programmer** | ❌ 不找 main 要代码、不修改文档、不自行跨阶段、不修改方案 |
| **@qa-tester** | ❌ 不修改项目源代码、不修改设计文档、不执行 Git、不调用其他子 Agent、不自行决定"通过" |
| **@docs-updater** | ❌ 不创建临时文档、只改已有文档、不从零重写 |
| **@git-admin** | ❌ 不 force push、不 reset --hard、不 --no-verify、不自行发起操作、不修改 git config |

---

## 8. 项目配置文件

| 文件 | 用途 |
|------|------|
| `.opencode/AGENTS_CONFIG.md` | 团队配置总表（工作流铁律、各 Agent 职责、通信规则） |
| `.opencode/SYSTEM.md` | **本文件**，Agent 体系总纲 |
| `.opencode/memory/MEMORY.md` | 项目永久记忆 |
| `opencode.json` | opencode 项目配置（default_agent、instructions） |
| `project.godot` | Godot 项目配置 |
