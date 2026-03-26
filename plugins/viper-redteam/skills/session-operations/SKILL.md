---
name: session-operations
description: This skill should be used when the user asks to inspect an existing Viper session, run a meterpreter or shell command in that session, verify session state, or collect evidence and loot tied to that session.
---

# Session Operations

## Goal

Operate safely within already established sessions and keep results traceable.

## Use This Skill When

- The user asks to inspect a specific session and confirm its current state.
- The user asks to run a meterpreter command in an existing session.
- The user asks to run a shell command through an existing session.
- The user asks to review loot or evidence produced by a session.

## Preferred Tool Order

1. `list_session`
2. `get_session_info`
3. `session_meterpreter_command_run` or `session_shell_command_run`
4. `read_loot_file` when execution produced or referenced stored artifacts

## Working Pattern

1. Confirm the session identifier and type.
2. Restate the intended action in operational terms.
3. Execute the minimum command needed.
4. Capture the result, error, or loot reference.
5. Summarize impact and useful follow-up actions.

## Constraints

- Prefer session inspection before action.
- Keep command scope tight and explicit.
- If multiple sessions exist, clarify which one should be used instead of guessing.
- Treat loot paths as evidence references and report them verbatim.