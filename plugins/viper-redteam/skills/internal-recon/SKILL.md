---
name: internal-recon
description: This skill should be used when the user asks what hosts, sessions, routes, pivot paths, port forwards, or foothold coverage are currently visible in Viper. Use it to build a route-aware picture of the current environment from the active Viper MCP data surface.
---

# Internal Recon

## Goal

Build a current operational picture from the Viper MCP server before suggesting movement or execution.

## Use This Skill When

- The user asks what hosts or sessions are currently available.
- The user asks whether a route, pivot path, or port forward already exists for a target.
- The user wants a quick picture of current foothold coverage.
- The user wants a route-aware targeting view before choosing the next operation.

## Preferred Tool Order

1. `list_host`
2. `list_session`
3. `list_route`
4. `query_route_by_ipaddress` for a specific target
5. `query_port_forward_config` when the route depends on forwarding
6. `get_host_info` or `get_session_info` for deeper inspection

## Working Pattern

1. Establish current hosts and sessions.
2. Correlate sessions to reachable routes.
3. Identify missing route context before proposing actions.
4. Summarize only what is visible through the current server state.

## Reporting Format

- Known hosts
- Active sessions
- Route coverage
- Port-forward dependencies
- Gaps that block the next operation

## Constraints

- Do not assume network reachability that is not shown by hosts, routes, or session context.
- Do not jump directly to Metasploit execution if recon is incomplete.
- Do not reference tools that are not currently registered by the server.