---
name: godot-qa-virtual-screen
description: 通过文件 IPC 与 Godot qa_controller.gd 通信，实现虚拟屏截图、输入注入和并行验收
license: MIT
compatibility: opencode
---

## 目标

在 Godot 引擎项目中，不依赖物理屏幕像素抓取和物理鼠标模拟，通过 Godot 内部 API 完成验收测试的截图和输入操作。

## 使用时机

- 需要运行 Godot 项目的自动化验收测试
- 需要并行的虚拟屏验收（多个 Godot 实例同时跑不同测试）
- 需要脱离物理屏幕干扰的稳定截图和输入

## 架构

```
三层:
  Layer 1: qa_controller.gd（虚拟屏核心） — Godot 内部截图+输入注入
  Layer 2: pywinauto（可选窗口层） — 窗口管理/PostMessage
  Layer 3: Airtest（可选框架层） — 图像识别/报告/多设备
```

三种执行模式：

| 模式 | 截图 | 输入 | 适用场景 |
|------|------|------|---------|
| `virtual` | qa_controller IPC (Godot 内部) | qa_controller IPC (parse_input_event) | **并行 + 虚拟屏（推荐）** |
| `hybrid` | mss (物理屏) | qa_controller IPC (输入注入) | 调试时看画面 |
| `physical` | mss (物理屏) | SendInput (物理鼠标) | 回退兼容模式 |

## 组件清单

### Layer 1: qa_controller.gd

Godot Autoload 脚本，通过文件 IPC 接收 Python 命令：

```
scripts/testing/qa_controller.gd  — 虚拟屏核心（375 行）
project.godot                      — 注册 QA_Controller Autoload
scripts/autoload/backend_manager.gd — 新增 load_game_from_path()
```

### 通信协议

请求 (cmd.json):
```json
{"cmd": "uniq_id", "action": "screenshot|click|keypress|get_state|wait|load_save", "params": {}}
```

响应 (out.json):
```json
{"cmd": "uniq_id", "status": "ok|error", "data": {}, "error": ""}
```

### Python 端

```
tools/qa_harness.py — QA 验收工具链（~1400 行）
requirements.txt    — 依赖管理
```

## GODOT CLI 启动参数

```bash
godot --path <project> --windowed --resolution 1280x720 --position 0,0 \
  -- \
  --qa-cmd <cmd.json路径> \
  --qa-out <out.json路径> \
  --qa-screenshot <截图目录>
```

`--` 之后的参数用 `OS.get_cmdline_user_args()` 读取。

## QA 命令列表

| 命令 | 说明 |
|------|------|
| `screenshot` | 内部帧截图（save_png 或 base64） |
| `click` | 鼠标点击（parse_input_event） |
| `right_click` | 右键 |
| `double_click` | 双击 |
| `move_mouse` | 鼠标移动 |
| `keypress` | 按键（支持 shift/ctrl/alt 组合） |
| `drag` | 拖拽 |
| `type_text` | 文本输入 |
| `get_state` | 查询 GameState |
| `wait` | 等待指定毫秒 |
| `load_save` | 加载存档文件 |

## 踩坑记录

1. **subprocess.PIPE 缓冲区溢出**：Godot 输出大量 D3D12 日志，管道缓冲满 → 进程卡死。
   修复：用 `subprocess.DEVNULL` 替代 `subprocess.PIPE`。

2. **GDScript 协程 await 链**：含 `await` 的函数变为协程，调用端也必须加 `await`。
   `_process()` 不能是协程 → 用包装函数 `_run_command_async()` 启动异步执行。
   链：`_process` → `_run_command_async`(await) → `_execute_action`(await) → `_action_click`(await)

3. **class_name 声明**：被全局引用的脚本必须加 `class_name` 或注册为 Autoload。
   否则报 `Identifier not declared in the current scope`。
