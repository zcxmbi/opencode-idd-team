# Full Debug Test（全量调试）

## 用途

用户操作游戏，AI 在后台持续监测 Godot debug 输出，收集所有报错和操作日志，直到用户关闭调试窗口后一次性汇报。用于复现和定位运行时崩溃/逻辑错误。

## 触发条件

用户说"全量调试"、"开启全量debug"、"来一次全量测试"等。

## 工作流

```
用户说"全量调试"
  → main 启动 Godot 项目（godot_run_project）
  → main 创建一个 monitoring subagent，后台持续轮询
  → 用户操作游戏，subagent 静默收集所有输出
  → 用户关闭 Godot 窗口
  → subagent 检测到进程结束，汇报全部收集内容
  → main 分析报错，修复代码，通知用户重试
```

## 详细步骤

### Step 1: 启动 Godot

```python
godot_run_project(projectPath)
```

等待 3-5 秒后调用 `godot_get_debug_output()` 确认启动成功。预期看到：

```
[SignalBus] 信号总线已加载
[EmotionData] 已加载 N 个情绪
[EventData] 已加载 N 个事件
[GameWorld] 游戏世界已加载！
```

### Step 2: 启动后台监测

创建一个 `general` 类型的 subagent，指示它：

1. 立即调用 `godot_get_debug_output()` 获取初始状态
2. **每 5 秒**轮询一次
3. 收集**所有**输出行（print/log）+ **所有**错误/警告
4. 不输出任何内容（静默监测）
5. 持续轮询直到进程结束（`godot_get_debug_output` 返回 "No active Godot process"）
6. 进程结束时，**一次性汇报**全部收集内容

发给 subagent 的 prompt 模板：

> MONITORING - Collect ALL debug output
>
> 1. Call `godot_get_debug_output` NOW, then poll every 5 seconds.
> 2. Collect ALL lines: ALL print output + ALL errors + ALL warnings.
> 3. Keep polling until process stops.
> 4. When process stops, report EVERYTHING you collected in full.
> 5. Say NOTHING during monitoring.

### Step 3: 静默等待

main agent **不做任何事**，等待 subagent 返回。subagent 不输出任何中间结果。

### Step 4: 分析报告

subagent 返回后，检查报告中是否有：

- **`SCRIPT ERROR`** — GDScript 运行时错误，带文件名和行号
- **`Debugger Break, Reason:`** — 引擎级中断，通常是类型错误或 None 调用
- **`Invalid call. Nonexistent function`** — 调用了不存在的方法（通常是 API 变更）
- **`Invalid assignment of property`** — 设置了不存在的属性

### Step 5: 修复与重试

根据 Step 4 发现的报错，定位文件和行号修复。修复后：

1. 停止之前的 Godot 进程（`godot_stop_project`）
2. 重新启动（`godot_run_project`）
3. 回到 Step 2，开始新一轮监测

### Step 6: 完成

当用户确认"没有 bug 类型的问题"或类似表述时，全量调试结束。

## 边界

- ❌ 不主动修复未报错的代码
- ❌ 不重构、不优化，只修崩溃和报错
- ❌ 不在监测期间输出内容（静默）
- ✅ 进程结束后一次性汇报全部收集内容
- ✅ 修复后必须重启项目重新监测验证

## 完成条件

用户确认"没有 bug 类型的问题"或"没报错了"。
