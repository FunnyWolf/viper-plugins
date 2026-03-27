---
name: msf-workflow
description: Use this skill when the user asks to find a Metasploit module, inspect module details, validate module or payload fit, check handlers, or decide whether an MSF module path is ready to execute in the current Viper environment. Typical requests mention a module, service, exploit path, payload fit, handler readiness, or execution readiness. Do not use it for general recon, session triage, or formal reporting.
---

# MSF Workflow

## Goal

把 MSF 相关 MCP 工具组织成稳定、可复用的模块评估与执行前工作流。

## Use This Skill When

- 用户要找适合目标的 MSF 模块
- 用户要检查模块参数、target 或 notes
- 用户要确认兼容 payload
- 用户要检查当前 handler / listener 是否就绪
- 用户要得到清晰的执行前路径，而不是直接运行模块

## Do Not Use This Skill When

- 用户只是想看当前 host / session / route 情况
- 用户只是想检查某个已有 session
- 用户要正式评估报告或长文本总结

## Required Workflow

1. `msf_module_search`
2. `msf_module_info`
3. 根据已有上下文确认必要参数
4. `msf_module_target_compatible_payloads`（当 payload 选择相关时）
5. `list_handler`（当回连或监听相关时）
6. `msf_module_execute` 仅在前置条件明确且用户意图明确时使用

## Working Pattern

1. 先确认目标和模块方向
2. 检查模块详情，不跳过参数核验
3. 需要时核对 target 与兼容 payload
4. 需要回连时检查现有 handler
5. 输出 readiness：ready / missing prerequisites / unsuitable path
6. 只有在用户明确要执行时才进入执行阶段

## Output Format

- Objective
- Candidate module
- Required options
- Payload compatibility
- Handler status
- Readiness
- Next step

## Constraints

- 不编造模块参数
- 不跳过模块检查直接执行
- 保持 planning、validation、execution 三阶段分离
- payload 只能来自兼容性检查结果