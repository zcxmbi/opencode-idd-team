# 已安装 opencode-idd-team Agent 团队

当前项目使用 7 人 Agent 团队工作流，配置位于 `.opencode/` 目录。

## 团队结构

- **Team Lead**（默认 Agent）— 协调调度
- **@planner** — 需求→策划案
- **@architect** — 策划案→程序方案
- **@programmer** — 方案→代码
- **@qa-tester** — Godot 虚拟屏验收
- **@docs-updater** — 文档同步
- **@git-admin** — Git 操作

## 工作流

用户提需求 → @planner → 审核 → @architect → 审核 → @programmer → QA 验收 → 审核 → @docs-updater → @git-admin

详见 `.opencode/docs/AGENTS_CONFIG.md` 和 `.opencode/SYSTEM.md`。
