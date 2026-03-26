---
name: reporting
description: This skill should be used when the user asks for a concise operational summary, handoff note, evidence snapshot, status update, or next-step recommendation based on Viper MCP tool output.
---

# Reporting

## Goal

Turn raw Viper MCP outputs into short operational reporting that preserves identifiers, evidence, and next actions.

## Use This Skill When

- The user asks for a quick status update after a sequence of tool calls.
- The user asks to organize evidence, loot references, or confirmed findings.
- The user asks for a concise handoff summary of the current assessment.
- The user asks for next-step recommendations based on confirmed state.

## Reporting Structure

1. Objective
2. Confirmed environment state
3. Actions executed
4. Evidence or loot references
5. Risks, blockers, or missing context
6. Next recommended step

## Data Handling Rules

- Preserve exact host, route, handler, session, module, and loot identifiers.
- Separate confirmed facts from recommendations.
- If evidence is incomplete, say what is missing instead of smoothing over the gap.
- Keep the report compact unless the user asks for a full narrative.