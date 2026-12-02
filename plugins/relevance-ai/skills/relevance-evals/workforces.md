---
name: relevance-evals/workforces
description: Workforce evals — where each check lives (workforce, one agent node, or the agent itself), node-scoped tool simulation and checks, grading one agent's part of a run, sub-agent calls, a worked example.
---

# Evals on Workforces

## Agents vs Workforces

Evals and dashboards work for both individual agents and workforces (multi-agent systems). The tools are the same — only `resource_type` and a few fields differ:

| Concept           | Agent                                    | Workforce                                                                                                                      |
| ----------------- | ---------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| `resource_type`   | `agent`                                  | `workforce`                                                                                                                    |
| `resource_id`     | The agent ID                             | The workforce ID                                                                                                               |
| Execution unit    | Conversation                             | Workforce task                                                                                                                 |
| What happens      | Creates a conversation from the scenario | Creates a workforce task from the scenario                                                                                     |
| Tool simulation   | Direct tool overrides via `tool_configs` | **Per-node** overrides via `node_configs[node_id]` (scopes each graph node — each sub-agent and tool node too — independently) |
| Tool-usage checks | Scoped to the agent's conversation       | **Scope to a node** with `node_id` to assert that node's (or its sub-agent's) tool/sub-agent calls                             |

> **Workforces are node-scoped, not agent-scoped.** A workforce is a graph of **nodes**; the same agent can appear in more than one node. Both tool simulation and tool-usage checks key off the graph `node_id`, so each occurrence is configured independently — and a node's **sub-agents are callable like tools**, so you can simulate or assert them too. See [Tool simulation per node](#tool-simulation-per-node) and [Node-scoped `tool_usage` checks](#node-scoped-tool_usage-checks) below. Discover a workforce's nodes with `relevance_get_workforce`, and a node's full toolset (its tools **and** sub-agents, with their `action_id`s) with `relevance_get_agent_tools` passing the node's `agent_id` + `workforce_context: { workforce_id, node_id }`.

## Where each check lives

Decide by what the check has to score.

- **An agent's behaviour inside this workforce** (its tone, format, policy or calls to its own tools): a check on the workforce with `node_id` set to the node that runs the agent ([Grading one agent's part of a run](#grading-one-agents-part-of-a-run)). It counts toward the workforce's score and shows under that agent on the workforce dashboard.
- **What a tool node did in this workforce** (the inputs it was given, the output it returned): a check on the workforce with `node_id` set to the tool node. It counts toward the workforce's score and shows on its own row on the workforce dashboard.
- **Anything that takes more than one node to prove** (the final outcome, routing, handoffs): a check on the workforce with no `node_id`.
- **The agent on its own** (its draft, its own test sets, its conversations outside this workforce): a check on the agent (`resource_type: agent`). A workforce eval runs sub-agents at their published version, so the agent's own checks are still how you test its draft.

A check on an agent never counts toward a workforce's score, and a check on a workforce is scored in that workforce only.

If a create with `node_id` is rejected with "node_id is not supported on this check type", agent-scoped checks are not enabled for this project yet. Tell the user once, then put each agent's own-behaviour checks on the agent instead, and don't retry `node_id` for the rest.

Before saving, show the user the split: each check, the resource it goes on, and the node it is scoped to.

## Tool simulation per node

A workforce is a graph of **nodes**, and the same agent can appear in more than one node — so scope simulation **per node** with `node_configs`, keyed by `node_id`. Each entry has the same shape as the agent config ([For Agents](simulation.md#for-agents)). This is what lets a node's **sub-agents** (and a sub-agent's own tools) be simulated independently of any other occurrence of that agent.

```typescript
{
  node_configs: {
    '<node_id>': {
      // Same shape as the agent config (simulation.md). Keys are action_ids of the
      // node's tools OR sub-agents (a sub-agent is callable like a tool).
      tool_configs: { '<tool_or_subagent_action_id>': { /* same as agent shape */ } },
    },
  },
}
```

**Discovering the ids** (do this before writing the config):

1. `relevance_get_workforce` → the graph, with a `node_id` for every node.
2. `relevance_get_agent_tools` with the node's `agent_id` + `workforce_context: { workforce_id, node_id }` → that node's **full** toolset: its directly-attached tools, graph-attached tools, **and** the sub-agents it can call. Each entry has an `action_id` and a `kind` of `"tool"`, `"sub_agent"` or `"mcp_tool"`. Use those `action_id`s as the `tool_configs` keys (and as `tool_id` in [tool-usage checks](#node-scoped-tool_usage-checks)).

> **Why per-node, not per-agent?** If the same agent runs in two nodes, `node_configs` lets each one simulate (or run live) independently. To simulate a **sub-agent's own** downstream tools, configure them under that sub-agent's node — discover them by calling `relevance_get_agent_tools` with that node's id.
>
> `agent_configs[agent_id]` is still accepted as a back-compat fallback (a node's `node_configs` entry overrides it per tool; tools that entry doesn't name keep the agent entry's setting), but prefer `node_configs` for new workforces.

### Tool nodes

A **tool node** that a `forced-handover` edge leads to (from a trigger, agent, tool or condition node) runs as a step of its own, so it is simulated by an entry under **its own** `node_id`. Key its tool by the `action_id` in `tool_node_action_ids` from `relevance_get_workforce` (the same id an agent gives that tool). Only `node_configs` applies to a tool node, since no agent runs it.

- **Simulated** (`simulate_output`) or **fixed** (`output_overrides.output`) output both work, as for an agent's tool. A fixed output applies only with `output_overrides_enabled: true`; without it the tool runs live. Set only one of them: an entry with both fails the run, as it does for an agent's tool. A simulated tool node's output is the JSON the simulator returns, so later nodes read its fields as they would after a real run.
- A simulated tool node needs no connected account, as for an agent's tool ([simulation](simulation.md)). With `input_overrides_enabled: true`, `input_overrides` override the named inputs the tool node would otherwise receive, whether its output is simulated, fixed or live. Once you set `input_overrides_enabled` yourself, a simulated tool node goes without only the inputs whose content type `input_override_settings.content_types_to_make_optional` lists, so list `oauth_account` and `knowledge_set` there to keep that.
- Only the `default` override applies: a tool node keeps no run count, so run-indexed overrides (`"0"`, `"1"`, …) are ignored.

```typescript
{
  node_configs: {
    '<tool_node_id>': {
      tool_configs: {
        '<tool_node_action_id>': { overrides: { default: {
          output_overrides_enabled: true,
          output_overrides: { simulate_output: { is_simulated: true } },
        } } },
      },
    },
  },
}
```

A tool node an agent calls over a `tool-call` edge runs as that agent's tool instead: simulate it under the **calling agent's** node, keyed by the `action_id` `relevance_get_agent_tools` returns for it. Its simulated output keeps the agent's `{ output }` shape rather than the tool's own fields.

## Node-scoped `tool_usage` checks

**Workforce scoping (`node_id`).** On a workforce, set `node_id` (from `relevance_get_workforce`) on every `tool_usage` check. The check counts calls within **that node's own conversation(s)** only — aggregated across the node's runs, deduped per conversation. Without `node_id` it reads the workforce's main thread, which holds no tool calls, and always counts 0. For a sub-agent's own tools you can instead create the check on that agent ([Where each check lives](#where-each-check-lives)). Two common shapes:

- **Orchestrator invoked a sub-agent** → `tool_usage` with `node_id` = the **orchestrator's node**, and `tool_id` = the **sub-agent's `action_id`** (sub-agents are called like tools, so the call lands in the orchestrator's conversation).
- **A sub-agent used one of its own tools** → `tool_usage` with `node_id` = the **sub-agent's node**, and `tool_id` = that tool's `action_id` (both from `relevance_get_agent_tools` with the node's `agent_id` + `workforce_context: { workforce_id, node_id }`).

## Grading one agent's part of a run

An `llm_judge`, `string_contains` or `string_equals` check on a workforce also takes an optional `node_id`. It then grades **that agent node's own transcript** from each run instead of the whole run. Omit `node_id` to grade the whole workforce run. A run where the node never ran skips the check: not counted, not billed, and so it doesn't lower a pre-publish score (a test set where no check was graded at all still blocks as unscored). The run lists it as did not run (`costs_breakdown.evaluators.not_run_rule_ids`, on full detail) rather than as a result. `custom_tool` and `custom_agent` checks can't be scoped to a node.

**Tool nodes.** The same three check types also take a **tool node's** `node_id` (a `tool_usage` check doesn't: it counts an agent's calls). The check then grades what the tool node did in the run: for each time it ran, its inputs, then its output or its error.

- `llm_judge` reads every run of the node and gives one verdict per workforce run. Write the criteria about the tool's inputs and output ("the CRM update sets `stage` to the value the researcher chose"). A failed tool run is graded with its error shown, so say in the criteria whether a failure should fail the check.
- `string_contains` and `string_equals` match the node's **latest output as JSON text** (`{"status":"sent"}`), so match on a field value rather than prose. When the latest run failed they match the error text instead.
- A tool node an agent calls over a `tool-call` edge records only its output or error, not its inputs. To grade what the agent passed it, scope the check to the calling agent's node instead.
- A simulated tool node is graded on its simulated output.

**Recreating an agent's own checks on the workforce.** Do this when the user wants an agent that already has checks scored inside this workforce. Read its checks with `relevance_list_eval_checks` (`resource_type: "agent"`), create each `llm_judge`, string or `tool_usage` check again on the workforce with `relevance_create_eval_check` and `node_id` set to the node that runs that agent, and attach the new ids to the workforce dashboard or test cases the user names. Say which `custom_tool` and `custom_agent` checks you skipped. The copies belong to the workforce: nothing keeps them in step with the agent's checks afterwards, so a later edit goes on whichever copy the user means. The builder's "Copy its checks" action on the workforce Overview does the same thing. Leave the agent's checks in place unless the user asks to remove them, and tell the user what that costs: where the agent's own dashboard also samples its conversations in this workforce, those conversations are graded and billed by both sets of checks.

## Workforce example (node-scoped simulation + sub-agent tool-usage)

For a workforce, first discover node ids and each node's toolset, then scope simulation and checks per node.

```
// 1. Discover nodes (each agent node exposes its node_id and agent_id)
relevance_get_workforce(workforce_id: "<workforce_id>")
→ nodes: [{ node_id: "<summarizer_node>", config: { entity_link: { agent_id: "<summarizer_agent_id>" } }, ... }, ...]

// 2. Discover the summarizer node's tools AND sub-agents (with action_ids)
relevance_get_agent_tools(agent_id: "<summarizer_agent_id>",
  workforce_context: { workforce_id: "<workforce_id>", node_id: "<summarizer_node>" })
→ tools: [
    { action_id: "<send_email_action_id>",  kind: "tool" },
    { action_id: "<web_search_action_id>",  kind: "tool" },
  ]

// 3. Simulate the summarizer node's side-effecting tool (test-set level, per node)
relevance_update_eval_test_set(
  resource_type: "workforce", resource_id: "<workforce_id>", test_set_id: "<test_set_id>",
  tool_simulation_config: {
    node_configs: {
      "<summarizer_node>": {
        tool_configs: { "<send_email_action_id>": { overrides: { default: {
          output_overrides_enabled: true,
          output_overrides: { simulate_output: { is_simulated: true, simulation_prompt: "Return a sent-email confirmation." } }
        } } } }
      }
    }
  }
)

// 4. Node-scoped check: the summarizer node used web_search at least once
relevance_create_eval_check(resource_type: "workforce", resource_id: "<workforce_id>",
  name: "Summarizer searched the web",
  check_config: { type: "tool_usage", tool_id: "<web_search_action_id>", node_id: "<summarizer_node>",
                  position: "anywhere", operator: "at_least", count: 1 })
→ { "check_id": "<check_search>" }
```

Remember the `action_id`-not-`chain_id` rule applies to **sub-agents** too: to assert "the orchestrator invoked the Summarizer sub-agent", use a `tool_usage` check on the orchestrator node with `tool_id` = the Summarizer's `action_id` (a `kind: "sub_agent"` entry from step 2).

## Reading results

For a **workforce**, a node-scoped `tool_usage` check (one created with a `node_id`) is scored only against that node's conversation(s), so its `rule_results` entry is attributable to that node — name the checks accordingly (e.g. "Summarizer searched the web") so the results table makes clear which node each tool/sub-agent assertion covers.
