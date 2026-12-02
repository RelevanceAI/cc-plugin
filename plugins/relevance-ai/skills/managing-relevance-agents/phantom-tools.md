---
title: Phantom Tools
description: Reference for the 14 system-injected tools (thinking, memory, escalation, remote MCP, knowledge, etc.) that are enabled via agent settings and must never be written into the `actions` array. Load when these tools appear in errors or when enabling agent capabilities.
---

# Phantom Tools

Phantom tools are **system-injected tools generated at runtime** from agent settings. They are never stored in the agent's `actions` array — the Relevance AI backend creates them dynamically when the agent runs, based on configuration flags.

## Why This Matters

If phantom tools accidentally end up in `actions`, they bring fields (`studio_id`, `transformations`, `action_config`) that are not allowed on action configs. This causes runtime validation errors:

```
Studio transformation message_agent input validation error:
must NOT have additional properties {"additionalProperty":"studio_id"}
/agent_override/actions/0
```

This typically breaks workforce cloning, marketplace cloning, and any operation that validates agent action configs.

## How Phantom Tools Work

Phantom tools are **derived from agent settings**, not stored as actions:

```
Agent Settings (persisted in DB)         Phantom Tools (generated at runtime)
────────────────────────────────         ────────────────────────────────────
thinking_tool.enabled: true          →   thinking_tool
memory.enabled: true                 →   add_agent_memory, delete_agent_memory
tags: ["support", "vip"]             →   tag_agent_conversation
custom_metadata: { options... }      →   add_conversation_metadata,
                                         read_conversation_metadata
is_scheduled_triggers_enabled: true  →   create_scheduled_trigger,
                                         delete_scheduled_trigger
escalations: { email/slack config },
  or a notification rule on escalated →  escalate_to_manager
remote_mcp_configs: { key: {...} }   →   mcp_remote_tool_call,
                                         mcp_remote_resource_read
```

`relevance_get_agent_tools` lists the phantom tools the agent has now, by `studio_id` (e.g. `escalate_to_manager`) with their `action_id`. A phantom tool whose setting is off is absent there and at run time alike: turn the setting on before referencing the tool in a prompt. They should **never** be written back to the agent's `actions` array via `relevance_update_agent` or `relevance_attach_tools_to_agent`.

## Complete Reference: All 14 Phantom Tools

### Thinking Tool

| Field             | Value                                                                                   |
| ----------------- | --------------------------------------------------------------------------------------- |
| **ID**            | `thinking_tool`                                                                         |
| **Enabled by**    | `thinking_tool.enabled: true`                                                           |
| **Purpose**       | Internal scratchpad — agent uses this to reason through complex decisions before acting |
| **How to enable** | Set `thinking_tool: { enabled: true }` on the agent config                              |

Enable via `relevance_update_agent` with `patch: { thinking_tool: { enabled: true } }`, then publish.

### Agent Memory Tools

| Field             | Value                                                 |
| ----------------- | ----------------------------------------------------- |
| **IDs**           | `add_agent_memory`, `delete_agent_memory`             |
| **Enabled by**    | `memory.enabled: true`                                |
| **Purpose**       | Persist and recall information across conversations   |
| **How to enable** | Set `memory: { enabled: true, memory_level: "user" }` |

The `delete_agent_memory` tool is only injected when `memory.enable_delete_tool: true`.

Enable via `relevance_update_agent` with `patch: { memory: { enabled: true, memory_level: "user" | "project", enable_delete_tool: true, add_memory_prompt: "..." } }`. See [memory.md](memory.md) for full memory documentation.

### Conversation Tagging Tool

| Field             | Value                                                             |
| ----------------- | ----------------------------------------------------------------- |
| **ID**            | `tag_agent_conversation`                                          |
| **Enabled by**    | `tags` array with at least one tag                                |
| **Purpose**       | Tag conversations with predefined labels for organization/routing |
| **How to enable** | Set `tags: ["support", "billing", "sales"]` on the agent config   |

`tags` is blocked from modification via the tools — set it via the Relevance AI dashboard. See the **Blocked Fields** section below for why.

### Conversation Metadata Tools

| Field             | Value                                                                                    |
| ----------------- | ---------------------------------------------------------------------------------------- |
| **IDs**           | `add_conversation_metadata`, `read_conversation_metadata`                                |
| **Enabled by**    | `custom_metadata.options`, the agent's metadata fields                                   |
| **Purpose**       | Store and retrieve structured metadata on conversations (e.g., sentiment, customer tier) |
| **How to enable** | Add fields with the metadata fields tool: see [metadata-fields.md](metadata-fields.md)   |

### Scheduled Trigger Tools

| Field             | Value                                                              |
| ----------------- | ------------------------------------------------------------------ |
| **IDs**           | `create_scheduled_trigger`, `delete_scheduled_trigger`             |
| **Enabled by**    | `is_scheduled_triggers_enabled: true`                              |
| **Purpose**       | Allow the agent to schedule future actions (reminders, follow-ups) |
| **How to enable** | Set `is_scheduled_triggers_enabled: true`                          |

Enable via `relevance_update_agent` with `patch: { is_scheduled_triggers_enabled: true }`.

### Escalate to Manager Tool

| Field             | Value                                                                                                               |
| ----------------- | ------------------------------------------------------------------------------------------------------------------- |
| **ID**            | `escalate_to_manager`                                                                                               |
| **Enabled by**    | `escalations` config with email addresses or Slack channels, or a notification rule on `escalated`                  |
| **Purpose**       | Escalate conversations to human managers via email or Slack notifications                                           |
| **How to enable** | Add an `escalated` notification rule with `relevance_update_agent` ([notification-rules.md](notification-rules.md)) |

To give an agent this tool, add a notification rule on `status_change` `["escalated"]` with the channel the notices should go to (an email address, Slack or Teams), as in [notification-rules.md](notification-rules.md). The rule is what the app's "Escalate to manager" toggle adds, and it turns the tool on. An agent that has `escalations` set already has the tool: don't add the rule there, because it takes over that agent's notices. `escalations` itself is blocked from modification via the tools (see **Blocked Fields** below).

### Remote MCP Tools

| Field             | Value                                                                               |
| ----------------- | ----------------------------------------------------------------------------------- |
| **IDs**           | `mcp_remote_tool_call`, `mcp_remote_resource_read`                                  |
| **Enabled by**    | `remote_mcp_configs`, one entry per MCP server                                      |
| **Purpose**       | Call tools on remote MCP servers; read resources, only on a server that exposes any |
| **How to enable** | See [mcp-servers.md](mcp-servers.md)                                                |

### Agent Knowledge Tool

| Field             | Value                                                                                  |
| ----------------- | -------------------------------------------------------------------------------------- |
| **ID**            | `agent_knowledge_<knowledge_set>` (one per base)                                       |
| **Enabled by**    | A `knowledge` entry with `usage_type: "tool"`; prompt-mode entries add no tool         |
| **Purpose**       | Answer a question from the base by reading its rows with a long-context model, not RAG |
| **How to enable** | `relevance_update_agent` with `knowledge: [{ knowledge_set, usage_type: "tool" }]`     |

### System-Internal Tools

These are managed by the platform and not typically configured directly:

| ID                             | Purpose                                   |
| ------------------------------ | ----------------------------------------- |
| `preset_agents`                | Tools for preset agent configurations     |
| `workforce_orchestrator_tools` | Workforce coordination and handover tools |

## How to Identify Phantom Tools

When processing agent tool data, use these methods (in order of reliability):

1. **`is_phantom_tool: true` flag** — Set on all phantom tools in the `GetAgentTools` API response. Most reliable.
2. **Known IDs** — Match `chain_id` or `studio_id` against the 14 IDs listed above.
3. **`transformations` field** — Phantom tools have a `transformations` property; regular action configs do not.

## Gotchas and Common Mistakes

### Phantom Tools Are Auto-Stripped on Save

The platform automatically strips phantom tools before saving (whether you go through `relevance_update_agent` or `relevance_attach_tools_to_agent`). When constructing an `actions` array yourself, always source it from `relevance_get_agent` (already clean) — never from `relevance_get_agent_tools` (includes phantom tools).

### Enable Features via Settings, Not Actions

To give an agent capabilities like memory or thinking, set the feature flag with `relevance_update_agent` (e.g. `patch: { thinking_tool: { enabled: true } }`). The platform injects the phantom tool automatically. Don't add phantom tools to the `actions` array — it corrupts the agent and `relevance_update_agent` will reject the array anyway because the array-replacement semantics would also wipe other attached tools.

### Cloned Agents May Be Pre-Tainted

If an agent was published to the marketplace with phantom tools already leaked into its `actions` (from a previous bug), cloning it reproduces the tainted data. Re-saving the agent via `relevance_update_agent` (passing any small change to trigger a save) will automatically clean this up.

### `params_schema` Is Valid — Don't Strip It

A common mistake when cleaning actions is deleting `params_schema`. This field IS valid on action configs and is used for tool input schemas. Don't remove it.

### Blocked Fields

The following agent config fields are **blocked from modification** via `relevance_update_agent` and `relevance_create_agent` because they control phantom tool injection and can cause hard-to-reverse damage if set incorrectly:

- `tags` — controls `tag_agent_conversation` phantom tool. **Not** a general-purpose metadata/labelling field.
- `custom_metadata` — controls `add_conversation_metadata` / `read_conversation_metadata` phantom tools. Change it with the metadata fields tool instead: see [metadata-fields.md](metadata-fields.md).
- `escalations` — controls `escalate_to_manager` phantom tool. To turn escalation on, add an `escalated` notification rule instead (see the Escalate to Manager Tool section).
- `remote_mcp_configs` — controls `mcp_remote_tool_call` phantom tool. Change it with the MCP server tools instead: see [mcp-servers.md](mcp-servers.md).
- `capabilities` — controls the computer sandbox tools.

Leave these fields out of a patch. `relevance_create_agent` drops them. `relevance_update_agent` either drops them and saves the rest, or refuses the whole patch and names them: then nothing was saved, so retry without them. Change them with their dedicated tool where one exists, or in the Relevance app.
