# opencode-idd-team

> 一条命令拉起 IDD 工作流：策划 → 架构 → 编程 → 文档 → 提交

## 使用方法

### 快速安装（新项目用）

```powershell
git clone --depth 1 https://github.com/你的账号/opencode-idd-team.git .opencode
```

### 或手动选装（已有 `.opencode` 的项目）

```powershell
git clone --depth 1 https://github.com/你的账号/opencode-idd-team.git tmp; `
Copy-Item "tmp/agents/*" ".opencode/agents/" -Recurse; `
Copy-Item "tmp/skills/*" ".opencode/skills/" -Recurse; `
Remove-Item tmp -Recurse -Force
```

### 安装后配置

1. 编辑 `.opencode/memory/MEMORY.md`，填入项目真实信息
2. 在 `opencode.json` 中设置：

```json
{
  "$schema": "https://opencode.ai/config.json",
  "default_agent": "team-lead",
  "instructions": [".opencode/memory/MEMORY.md"],
  "skills": {
    "paths": [".opencode/skills"]
  }
}
```

3. 重启 OpenCode

## Agent 团队

| Agent | 模型 | 温度 | 职责 |
|-------|:----:|:----:|------|
| Team Lead | flash | 0.2 | 协调调度，需求路由 |
| @planner | **pro** | **0.7** | 需求→策划案 |
| @architect | **pro** | **0.2** | 策划案→程序方案 |
| @programmer | flash | 0.2 | 方案→代码 |
| @docs-updater | flash | 0.3 | 代码变更→文档同步 |
| @git-admin | flash | 0.1 | Git 操作 |

## 工作流

```
用户提需求
  → @planner     → 用户审核策划案
    → @architect → 用户审核方案
      → @programmer → 用户审核代码
        → @docs-updater → main 更新工作日志
          → @git-admin
```

## 内置技能

- `$delegate-grill-with-docs` — 委托子 Agent 进行文档深度讨论
