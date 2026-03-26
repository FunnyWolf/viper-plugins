# viper-redteam

`viper-redteam` is a Claude Code plugin for internal red team assessment and threat simulation against a remote Viper MCP server.

## What This Plugin Adds

- a remote SSE MCP connection template for Viper
- four workflow skills aligned to the current public tool surface
- two agents for multi-step operational work

## Connection Model

This plugin connects Claude Code to a remote Viper MCP server over SSE.

- It does not package or launch Viper locally.
- It expects `VIPER_MCP_SSE_URL` to be set before Claude Code starts.
- The endpoint can use HTTP or HTTPS.

Example:

```text
http://your_server_ip:8000/<uuid>/sse
```

## Included Skills

- `internal-recon`
- `session-operations`
- `threat-simulation`
- `reporting`

## Included Agents

- `redteam-operator`
- `threat-simulation-planner`

## Plugin Files

- `.claude-plugin/plugin.json`
- `.mcp.json`
- `skills/`
- `agents/`

## Repository Guidance

For the full repository-level installation flow, architecture boundary, marketplace structure, and troubleshooting guidance, use the root `README.md`.