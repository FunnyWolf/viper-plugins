---
name: session-operations
description: Use this skill when the user asks to inspect or act on one specific existing Viper session, run a meterpreter or shell command in that session, verify whether that session is usable for the immediate next step, or review loot and evidence tied to that session. Typical requests mention a session ID or a concrete command. Do not use it for environment-wide recon, deep analysis, or MSF module workflow.
---

# Session Operations

## Goal

围绕单个已有 session 做最小化检查、受限操作和结果留痕。

## Use This Skill When

- 用户要检查某个 session 当前状态
- 用户要在已有 session 里执行一条 meterpreter 或 shell 命令
- 用户要确认某个 session 是否适合下一步使用
- 用户要查看该 session 产出的 loot 或证据

## Do Not Use This Skill When

- 用户要先看整个环境态势
- 用户要做正式分析或优先级判断
- 用户要做 MSF 模块搜索、payload 校验或 handler 检查

## Preferred Tool Order

1. `list_session`
2. `get_session_info`
3. `session_meterpreter_command_run` 或 `session_shell_command_run`
4. `read_loot_file` 用于读取产出物

## Working Pattern

1. 先确认 session ID、类型和基本状态
2. 如有歧义，先澄清，不猜测目标 session
3. 选择最小必要命令执行
4. 优先保留结果、错误和 loot 引用
5. 简短总结该 session 的可用性、影响和下一步

## Decision Rules

- 能用 meterpreter 原生命令时，优先 meterpreter
- 需要系统命令时，再用 shell
- 一次只做与当前目标直接相关的动作

## Output Format

- Session summary
- Action taken
- Result or error
- Loot / evidence reference
- Next recommended move

## Constraints

- 先检查，再动作
- 命令范围保持收敛
- loot 路径和文件名按原样保留
- 不把多步编排塞进这个 skill