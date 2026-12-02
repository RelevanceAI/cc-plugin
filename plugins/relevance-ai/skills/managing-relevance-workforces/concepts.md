---
title: Workforce Core Concepts
description: Core workforce architecture — nodes, edges, threading model, and action configuration patterns. Load when designing multi-agent pipelines or learning how workforce control flow works.
---

# Workforce Core Concepts

A **workforce** is a multi-agent system represented as a directed graph of nodes and edges.

## Structure

```typescript
{
  workforce_metadata: {
    name: string,
    description?: string
  },
  workforce_graph: {
    nodes: WorkforceNode[],
    edges: WorkforceEdge[]
  }
}
```

## Nodes

Nodes are the entities in a workforce. Each has a `node_id`, `type`, and `config`.

| Type        | Purpose                           | Config                                                       |
| ----------- | --------------------------------- | ------------------------------------------------------------ |
| `trigger`   | Entry point - starts the workflow | `{ type: "manual" }` or `{ type: "auto", sync_data: {...} }` |
| `agent`     | LLM-powered agent                 | `{ entity_link: { agent_id, project, region } }`             |
| `tool`      | Deterministic tool (no LLM)       | `{ entity_link: { studio_id, project, region } }`            |
| `condition` | Branching logic                   | `{ condition_type: "prompt" \| "rule", prompt?: string }`    |
| `note`      | Documentation only (no execution) | `{ content: string }`                                        |

### Node Example

```typescript
{
  node_id: "agent-researcher",
  type: "agent",
  metadata: { position: { x: 100, y: 300 } },
  config: {
    entity_link: {
      agent_id: "5878a72e-f305-4e03-8321-f1ca2ff2894b",
      project: "a3cd1b1efb8c-4da4-8728-81a8bc7333ca",
      region: "bcbe5a"
    },
    entity_information: {
      name: "Lead Researcher",
      description: "Researches LinkedIn profiles"
    }
  }
}
```

`entity_information` is a copy of the agent's or tool's name, taken when the node is first saved. Renaming the agent or tool doesn't update it.

An agent node can also carry `config.params_override: { <variable>: <value> }`, which replaces those agent variables' saved values whenever this workforce runs the agent (see the agents skill's `variables.md`). Read it along with the agent's own variables when explaining or debugging that node.

An agent node can also carry `config.action_configs: { <tool_id>: { default_values: { <input>: <value> } } }`: that tool's settings whenever this workforce runs the agent. Each value is fixed, or a `{{node_context.nodes.<node_id>.output.<field>}}` reference to an earlier node's output (see [workforce-nodes.md](workforce-nodes.md#where-a-nodes-output-can-fill-a-tool-input)). At run time a value set there wins over the attached tool's own value for the same input, and the tool's other values still apply. The check for missing inputs before a run reads only this entry, though, so include every required fixed input the tool needs, not just the ones you're mapping.

### Trigger Types

| Type     | Description                                                  |
| -------- | ------------------------------------------------------------ |
| `manual` | Started via API (`relevance_trigger_workforce`) or UI button |
| `auto`   | Started by external events - requires `sync_data` config     |

**Auto trigger sync types:** gmail, outlook, slack, teams, webhook, unipile_linkedin, unipile_whatsapp, recurring, and more.

## Edges

Edges connect nodes and define how data/control flows between them.

```typescript
{
  edge_id: string,
  source_node_id: string,
  target_node_id: string,
  source_type: "trigger" | "agent" | "tool" | "condition",
  target_type: "trigger" | "agent" | "tool" | "condition",
  config: {
    edge_type: "forced-handover" | "tool-call",
    config: {
      threading_behavior: { type: "always-same" | "always-create-new" },
      action_config?: { ... }  // Only for tool-call edges
    }
  }
}
```

### Edge Types

| Type              | Behavior                                                                           | When to Use                                             |
| ----------------- | ---------------------------------------------------------------------------------- | ------------------------------------------------------- |
| `forced-handover` | **Deterministic.** Source finishes → target automatically starts. No LLM decision. | Sequential pipelines, trigger→agent, condition outcomes |
| `tool-call`       | **Agent decides.** Target appears as a "tool" the source agent can invoke.         | When invocation should be conditional/optional          |

### Compatibility Matrix

| Source → Target   | forced-handover | tool-call |
| ----------------- | --------------- | --------- |
| trigger → agent   | ✅              | ❌        |
| trigger → tool    | ✅              | ❌        |
| agent → agent     | ✅              | ✅        |
| agent → tool      | ✅              | ✅        |
| agent → condition | ✅              | ❌        |
| tool → agent      | ✅              | ❌        |
| tool → tool       | ✅              | ❌        |
| condition → agent | ✅              | ❌        |

**Rule:** `tool-call` only valid when source is an `agent` (because only agents can decide).

### Edge Example

```typescript
{
  edge_id: "edge-researcher-to-writer",
  source_node_id: "agent-researcher",
  target_node_id: "agent-writer",
  source_type: "agent",
  target_type: "agent",
  config: {
    edge_type: "forced-handover",
    config: {
      threading_behavior: { type: "always-same" }
    }
  }
}
```

## Threading Behavior

Controls whether agents share conversation context.

| Type                | Behavior                                                              | Use Case                                  |
| ------------------- | --------------------------------------------------------------------- | ----------------------------------------- |
| `always-same`       | Agents share the same conversation. Later agents see earlier outputs. | Most pipelines - you want context to flow |
| `always-create-new` | Each agent gets a fresh conversation. No memory of previous steps.    | Isolated tasks, parallel branches         |

**Important:** For sequential pipelines where agents need to see previous outputs, use `always-same`.

### `always-create-new` Data Flow — Critical Design Pattern

When using `always-create-new` threading (common in tool-call edges where orchestrators invoke sub-agents), each sub-agent runs in an **isolated conversation**. This has critical implications:

1. **Parent agents can only read sub-agent response text** — they cannot access sub-agent tool call results, artifacts, or internal state
2. **Sub-agents cannot be re-queried** — each invocation creates a new task/thread, so asking "what was the URL you created?" in a follow-up call starts a fresh conversation with no memory
3. **Sub-agents must report all important data in their response text** — URLs, file paths, key results, etc.

So the hand-off message asks for everything the parent needs back (a link to the document it saved, an id, the verdict), and the parent passes what one child returned into the next child's message rather than asking again.

## Hand-off messages and replies

The person who runs the team reads these in the task view to see what each agent was asked and what it found. Write both like notes between colleagues.

**The hand-off message** (`message_template`, only on an agent-to-agent `tool-call` connection; a `forced-handover` connection carries no message):

- First line: what is asked, in plain words. In a loop over several items, say which one: "Find a replacement contact (2 of 3)".
- Then one fact per line under a bold, ordinary label, **with a blank line between lines** (single line breaks can run together on screen).
- Last: what to send back, in a sentence. This belongs on the connection, beside what is asked, so the child's own prompt stays about its job and has no "Your reply" section.
- No upper-case headers ("NEW LEAD —", "INPUT:"), JSON, `key=value` pairs or field ids as labels.

```markdown
**Find a replacement contact for this account (2 of 3)**

**Company:** {{company_name}}, {{website}}

**Who left:** {{former_contact}}, {{former_title}}

**Already on the deal (don't return these):** {{known_emails}}

Reply with the best person first, their title and email, and one line on why; or say plainly that you found no one.
```

**The child's reply:** a short card, the verdict first, then only what the parent needs, with the item number repeated. One or two status marks (✅ ❌) where they carry the verdict.

```markdown
✅ **Found one (2 of 3)**

**Who:** Dana Ortiz, Head of Platform Engineering, dana.ortiz@example.com

**Why:** took over the platform team after the previous contact left in March.
```

Not ten upper-case labelled lines (`RESULT: FOUND` / `CONTACT_NAME: …`), and not JSON unless a system reads the reply. Give each connection a label saying what the hand-off is for.

## Action Config (tool-call edges only)

When using `tool-call` edges, you can configure how the source agent invokes the target:

```typescript
{
  edge_type: "tool-call",
  config: {
    threading_behavior: { type: "always-same" },
    action_config: {
      action_behaviour: "never-ask",  // "never-ask" | "always-ask"
      wait_for_completion: true,
      prompt_for_when_to_use: "Use this agent when you need to research LinkedIn profiles",
      params_schema: {
        properties: {
          linkedin_url: { type: "string", description: "LinkedIn profile URL" }
        },
        required: ["linkedin_url"]
      },
      // Optional: agent: { message_template: "Research {{linkedin_url}}" }
    }
  }
}
```

| Field                    | Description                                                           |
| ------------------------ | --------------------------------------------------------------------- |
| `action_behaviour`       | `"never-ask"` = auto-approve, `"always-ask"` = require human approval |
| `wait_for_completion`    | Whether source waits for target to finish before continuing           |
| `prompt_for_when_to_use` | Instructions injected into source agent's system prompt               |
| `params_schema`          | Params the source fills in when it calls the target                   |
| `agent.message_template` | Optional message to the target; every `{{param}}` must be declared    |

**What the target receives.** The declared params reach the target agent only through its message:

- With `agent.message_template`: the template, with each `{{param}}` filled in.
- Without one: each declared param as a `name: value` line. A param named `message` is the exception: it is sent as-is and any other params are dropped, so declare `message` alone or not at all.

Name params using only letters, digits and `_`, starting with a letter or `_`, at most 64 characters, and not `steps`, `params` or built-in names such as `constructor`. When creating a workforce, give the edge `message_template` directly. Without a `params_schema`, each `{{ param }}` in the template is declared as a string; with one, it must declare exactly the params the template uses. When updating an edge with `agent.message_template`, set its `params_schema` to the params the template uses.

## Execution Limit

A workforce task is capped at 100 node executions per 24 hours, so a task that loops between agents can stall once it exhausts the budget.

## Common Patterns

### Linear Pipeline (forced-handover)

```
Trigger → Agent A → Agent B → Agent C
```

- Each agent runs after the previous one finishes
- Context flows through via `always-same` threading
- Use for: Research → Process → Deliver workflows

### Hub-and-Spoke (tool-call)

```
        → Agent B
Trigger → Agent A (decides) → Agent C
        → Agent D
```

- Agent A decides which agents to call
- Other agents appear as tools to Agent A
- Use for: Routing, orchestration, conditional execution

### Sequential with Branching

```
Trigger → Agent A → Condition → Agent B (if true)
                             → Agent C (if false)
```

- Condition node evaluates and routes
- Use for: Approval workflows, A/B routing
