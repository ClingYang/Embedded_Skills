---
name: keil-build
description: Keil MDK 项目编译自动化。项目启动时检测并持久化 Keil UV4 路径；代码修改后通过 PostToolUse hook 自动编译，并在回复前确认编译结果。
---

## 启动协议（必须执行）

每次本 Skill 被加载（即每次开始处理本项目任务时），**必须**执行：

1. **检查 Keil 配置**：尝试读取 `.claude/keil_config.json`
   - 如果文件存在且 `uv4_path` 有效：读取并使用，无需询问
   - 如果文件不存在或 `uv4_path` 无效：**必须询问用户** Keil UV4 的安装路径

2. **保存配置**：将用户提供的有效路径写入 `.claude/keil_config.json`

## 自动编译机制

本项目已配置 `PostToolUse` hook：
- 每次 **Edit** 或 **Write** 工具调用完成后，hook 自动触发 `.claude/auto_build.bat`
- bat 脚本读取 `.claude/keil_config.json` 中的路径并执行增量编译
- **30 秒节流**：连续多个 Edit/Write 不会导致重复编译

### 编译结果确认（必须执行）

由于 hook 在后台编译，**每次使用 Edit/Write 修改代码后，必须在向用户发送回复之前**：

1. **读取 `build_log.txt`** 确认编译结果
2. **解析编译输出**：
   - `0 Error(s), 0 Warning(s)` → 编译通过，正常继续
   - `N Error(s)` → **立即停止**，向用户报告错误信息，等待修复指示
   - `0 Error(s), N Warning(s)` → 编译通过，但向用户列出所有 Warning

> **例外**：如果用户在当前消息中明确说"不用编译"、"先不编译"、"跳过编译"，则跳过。

## 手动编译命令

当用户要求重新编译、下载或 hook 未触发时，使用以下命令：

```bash
# 读取 Keil 配置并执行增量编译
UV4=$(powershell -Command "(Get-Content .claude\keil_config.json | ConvertFrom-Json).uv4_path")
PRJ=$(powershell -Command "(Get-Content .claude\keil_config.json | ConvertFrom-Json).project_file")
cmd //c "$UV4 -b $PRJ -j0 -o build_log.txt"

# 重新编译（Rebuild）
cmd //c "$UV4 -r $PRJ -j0 -o rebuild_log.txt"

# 下载程序到设备（需连接烧录器）
cmd //c "$UV4 -f $PRJ -j0 -o flash_log.txt"
```

> ⚠️ 下载命令需要硬件连接。如果返回 `RDDI-DAP Error` 或类似错误，提示用户检查烧录器连接。

## 配置格式

`.claude/keil_config.json`：

```json
{
  "uv4_path": "D:\\Keil_v5\\UV4\\UV4.exe",
  "project_file": "MDK-ARM\\Project.uvprojx",
  "target_name": "Project"
}
```
