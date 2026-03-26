---
name: threat-simulation
description: This skill should be used when the user asks to search Metasploit modules, inspect module details, compare compatible payloads, review handlers, or build a clear execution plan for a threat-simulation path inside the current Viper environment.
---

# Threat Simulation

## Goal

Translate an operator objective into a controlled Metasploit workflow using only the module and session capabilities already exposed by Viper.

## Use This Skill When

- The user asks for a Metasploit module that fits a target or service.
- The user asks to inspect module options, targets, or notes before execution.
- The user asks which payloads are compatible with a selected module.
- The user asks to review listeners or handlers before running a module.
- The user wants a clear, staged execution sequence for a threat-simulation path.

## Preferred Tool Order

1. `msf_module_search`
2. `msf_module_info`
3. `msf_module_target_compatible_payloads`
4. `list_handler`
5. `msf_module_execute` only after the execution path is clear

## Working Pattern

1. Search or confirm the intended module.
2. Inspect module options, targets, and notes.
3. Validate compatible payloads when payload selection matters.
4. Check current handlers if a callback or listener is involved.
5. Present the exact execution plan before running the module.
6. Execute only with explicit operator intent.

## Constraints

- Do not invent missing module options.
- Do not skip module inspection when parameters are unclear.
- Keep the distinction clear between planning, validation, and execution.