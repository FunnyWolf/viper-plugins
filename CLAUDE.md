# CLAUDE.md

## 仓库目的

这是一个 Claude Code marketplace/plugin 仓库，当前重点是 `plugins/viper-redteam`。

主要目标：围绕已注册的 Viper MCP 工具，整理它们的使用方式，并将其组织成适合 redteam 评估的 skill、agent 和工作流。

## 工作原则

- 优先整理工作流，不只罗列工具
- 只基于当前实际可见的 MCP 工具编写说明
- 输出保持简洁，偏操作指引
- 默认场景是已授权的内部评估与 threat simulation

## 目录说明

### 根目录

- `CLAUDE.md`：仓库级说明，供后续会话快速理解仓库用途
- `.claude-plugin/marketplace.json`：marketplace 清单，定义插件来源与展示信息

### `plugins/viper-redteam/`

- `README.md`：插件说明
- `.mcp.json`：MCP 服务连接配置
- `.claude-plugin/plugin.json`：插件元数据
- `skills/`：按场景组织的技能说明
  - `internal-recon`：主机、会话、路由、转发等侦察视图
  - `session-operations`：已有 session 的检查与命令执行
  - `threat-simulation`：MSF 模块搜索、检查、payload 校验与执行规划
  - `reporting`：结果整理、证据归纳、状态汇报
- `agents/`：多步任务 agent
  - `redteam-operator`：面向环境侦察、session 使用、证据收集
  - `threat-simulation-planner`：面向 MSF 路径检查与执行规划