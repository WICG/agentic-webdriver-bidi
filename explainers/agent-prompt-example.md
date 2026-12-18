# Agent prompt and tool-mapping example

> [!NOTE]
> This document is a part of the [Agentic extensions for WebDriver BiDi](../README.md#introduction) proposal. The proposal is in incubation. All names and data shapes can change.

This document shows how an agent harness uses a [restricted session](restricted-sessions.md) with an LLM tool-calling loop. It covers tool-to-level mapping, tool schemas, a system prompt, and a full task walkthrough. See [Access control lists](acl.md) for the access levels and the `session.requestAccess` and `session.revokeAccess` protocol details, [Commands and events](commands-and-events.md) for supported operations, and [Actuation UI](actuation-ui.md) for how acquired access controls browser UI.

## Design learnings

Building a browser agent on restricted WebDriver BiDi sessions shows five practical patterns:

1. **Map tool names to access levels in the harness.** Do not ask the model to construct raw `session.requestAccess` payloads. Pair each high-level tool with its required [access level](acl.md#access-levels) in code. Expose a `requestAccess` tool that accepts `toolNames` and `reason`, then translate `toolNames` into the highest required level. Each level includes the lower levels, so one grant covers all planned tools in a navigable. This removes protocol trivia from the prompt and prevents invalid levels.
2. **Plan tool calls before requesting access.** A restricted session starts with no access grants. Instruct the model to plan which tools the task needs first, then call `requestAccess` once for those minimum `toolNames` with a short user-facing `reason`. One upfront request lets the browser show a single clear approval prompt instead of prompting on every action.
3. **Add grants incrementally when plans change.** Access grants are independent and additive. If the task later needs a tool at a higher level, the model calls `requestAccess` again for the additional `toolNames`. New grants add to active grants without overwriting earlier grants. Because `session.requestAccess` is all-or-nothing, validating `toolNames` in the harness avoids rejecting valid requests due to typos.
4. **Revoke grants in the harness when the user task finishes.** Do not expose a `revokeAccess` tool to the model. Per-step revocation is too granular, forces the model to track grant ids, and can cause actuation UI to flicker between actions. Instead, the harness tracks each grant id returned by `session.requestAccess`. When the user task finishes, the harness sends one `session.revokeAccess` call with all tracked grant ids. This drops access promptly and lets the user agent clear actuation UI cleanly. The revocation does not change the allowed access, so a later task can acquire the same level again without a prompt.
5. **Stop on access denials or user revocations.** Instruct the model to check the returned `grants` array before calling tools. If `requestAccess` fails or a later tool fails with an access error (for example, after a [`session.changed`](restricted-sessions.md#sessionchanged) revocation or suspension), the model informs the user instead of retrying in a loop.

## Associating tools with access levels

Define each agent tool together with the [access level](acl.md#access-levels) it needs in a restricted session:

| Agent tool | BiDi command | Required level | Scope |
| :--- | :--- | :--- | :--- |
| `locate_elements` | `browsingContext.locateNodes` | `read` | Active `navigableId` |
| `navigate` | `browsingContext.navigate` | `act` | Active `navigableId` |
| `click` | `input.performActions` | `act` | Active `navigableId` |
| `type` | `input.performActions` | `act` | Active `navigableId` |
| `screenshot` | `browsingContext.captureScreenshot` | `read` | Active `navigableId` |
| `evaluate_script` | `script.evaluate` | `mutate` | Active `navigableId` |
| `call_page_function` | `script.callFunction` | `mutate` | Active `navigableId` |

When the model calls `requestAccess`, the harness validates `toolNames`, selects the highest required level, and sends `session.requestAccess`:

```js
// Ascending order, so the array index compares levels.
const LEVELS = ['read', 'act', 'mutate'];

// The harness owns this map, so the model never sees protocol names.
const TOOL_LEVELS = new Map([
  ['locate_elements', 'read'],
  ['navigate', 'act'],
  ['click', 'act'],
  ['type', 'act'],
  ['screenshot', 'read'],
  ['evaluate_script', 'mutate'],
  ['call_page_function', 'mutate'],
]);

function resolveToolLevel(toolNames) {
  // Below 'read', so an empty plan is caught after the loop.
  let highest = -1;

  for (const name of toolNames) {
    const level = TOOL_LEVELS.get(name);
    // A typo would fail the whole all-or-nothing request.
    if (!level) {
      throw new Error(`Unknown tool name: ${name}`);
    }
    // Levels include lower ones, so the highest level covers every tool.
    highest = Math.max(highest, LEVELS.indexOf(level));
  }

  // An empty plan needs no access, so send no request.
  if (highest < 0) {
    throw new Error('toolNames must not be empty');
  }

  return LEVELS[highest];
}
```

## Tool declarations for the model

Expose `requestAccess` with an explicit `enum` of valid tool names so the model cannot invent command names:

```json
{
  "name": "requestAccess",
  "description": "Request access grants for planned tool calls in the restricted WebDriver BiDi session. Translates toolNames into the required access level and sends session.requestAccess.",
  "parameters": {
    "type": "OBJECT",
    "properties": {
      "toolNames": {
        "type": "ARRAY",
        "items": {
          "type": "STRING",
          "enum": [
            "locate_elements",
            "navigate",
            "click",
            "type",
            "screenshot",
            "evaluate_script",
            "call_page_function"
          ]
        },
        "description": "Non-empty list of planned tool names to request access for."
      },
      "reason": {
        "type": "STRING",
        "description": "Short user-facing reason explaining why the task needs these tools."
      }
    },
    "required": ["toolNames"]
  }
}
```

Do not expose `revokeAccess` as a model tool. The harness records the grant ids returned by `session.requestAccess` and revokes them together when the user task finishes.

## Example system prompt

This prompt excerpt teaches the model the plan-request-act lifecycle:

```text
Restricted session access grants workflow:
- Each task opens a restricted WebDriver BiDi session with no initial access grants.
- First, plan which browser tool calls the task will make.
- Before calling any browser tool, call requestAccess with only the minimum planned toolNames and a short, clear user-facing reason. The harness translates toolNames into the required WebDriver BiDi access level.
- Inspect the returned grants array before proceeding. Only call tools covered by an active returned grant.
- Access grants are independent and additive: if the task later needs additional tools, call requestAccess again with those toolNames to add new grants without overwriting earlier grants. Each request is all-or-nothing, so any invalid tool name or scope rejects the whole request.
- The harness revokes all task grants automatically when the user task finishes.
- If requestAccess fails or a tool fails later with an access error (for example, after user revocation), inform the user instead of retrying in a loop.
```

## End-to-end example

The user asks: *"Take a screenshot of this page and click the 'More information' link."*

### 1. Harness opens a restricted session

The harness starts a restricted session on navigable `A1B2C3` with no initial grants:

```json
{
  "id": 1,
  "method": "session.new",
  "params": {
    "capabilities": {
      "alwaysMatch": {
        "sessionType": "restricted"
      }
    }
  }
}
```

### 2. Model plans tools and calls `requestAccess`

The model plans to call `screenshot`, `locate_elements`, and `click`, then requests access upfront:

```json
{
  "name": "requestAccess",
  "args": {
    "toolNames": ["screenshot", "locate_elements", "click"],
    "reason": "Capture a screenshot and click the 'More information' link."
  }
}
```

### 3. Harness translates `toolNames` to `session.requestAccess`

The harness resolves `toolNames` to the highest required level, `act` for `click`, and sends `session.requestAccess` scoped to `A1B2C3`:

```json
{
  "id": 2,
  "method": "session.requestAccess",
  "params": {
    "grants": [
      {
        "context": "A1B2C3",
        "level": "act"
      }
    ],
    "reason": "Capture a screenshot and click the 'More information' link."
  }
}
```

The user agent approves the request and returns the created grant:

```json
{
  "id": 2,
  "type": "success",
  "result": {
    "grants": [
      {
        "grant": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
        "reason": "Capture a screenshot and click the 'More information' link.",
        "context": "A1B2C3",
        "level": "act",
        "active": true
      }
    ]
  }
}
```

If the approval raised the allowed access of `A1B2C3`, the user agent also sends `session.changed` after the result. The harness records the returned grant id (`7c9e6679-7425-40de-944b-e07fc1f90ae7`) and returns `{ "ok": true, "toolNames": [...], "grants": [...] }` to the model.

### 4. Model executes the planned tools

The model checks that the grant is active and calls `screenshot`, `locate_elements`, and `click` in turn. The `act` grant also allows the `read` tools. The grant stays active until the user task finishes.

### 5. Harness revokes access when the user task finishes

After the click succeeds, the model sends its final answer to the user. The harness detects that the user task is complete and sends `session.revokeAccess` with all grant ids tracked during the task:

```json
{
  "id": 6,
  "method": "session.revokeAccess",
  "params": {
    "grants": ["7c9e6679-7425-40de-944b-e07fc1f90ae7"]
  }
}
```

The harness runs `session.revokeAccess` (and `session.end` for single-task sessions) in a `finally` block. This ensures grants are revoked even if the task exits early or hits a turn limit.

## Trade-offs and alternatives

- **Upfront planning vs. per-tool automatic requests.** A harness could intercept each tool call and send `session.requestAccess` automatically just before running the BiDi command. That removes `requestAccess` from the model's tool list, but it forces the user agent to prompt piecemeal without a task-level `reason` and hides the full planned scope from the user. Upfront planning lets the user review the full scope in one prompt while keeping grants minimal.
- **Harness-managed task revocation vs. granular model-driven revocation.** Revoking permissions per action or asking the model to call `revokeAccess` is too granular. It adds extra model turns, forces the model to track grant ids, and can cause actuation UI to flicker. Revoking all tracked grants in the harness when the user task finishes keeps permissions scoped to the task, clears actuation UI immediately in long-lived multi-turn sessions, and does not rely on the model to clean up. Closing the session with `session.end` also drops all session grants and serves as a safety net for single-task sessions.
