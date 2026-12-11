# Agent prompt and tool-mapping example

> [!NOTE]
> This document is a part of the [Agentic extensions for WebDriver BiDi](../README.md#introduction) proposal. The proposal is in incubation. All names and data shapes can change.

This document shows how an agent harness uses a [restricted session](restricted-sessions.md) with an LLM tool-calling loop. It covers tool-to-permission mapping, tool schemas, a system prompt, and a full task walkthrough. See [Access control lists](acl.md) for the `session.requestAccess` and `session.revokeAccess` protocol details, [Commands and events](commands-and-events.md) for supported operations, and [Actuation UI](actuation-ui.md) for how active grants control browser UI.

## Design learnings

Building a browser agent on restricted WebDriver BiDi sessions shows five practical patterns:

1. **Map tool names to BiDi permissions in the harness.** Do not ask the model to construct raw `session.requestAccess` payloads with BiDi command and event names. Pair each high-level tool with its required BiDi commands and events in code. Expose a `requestAccess` tool that accepts `toolNames` and `reason`, then translate `toolNames` into a deduplicated `session.requestAccess` call. This removes protocol trivia from the prompt and prevents invalid command names.
2. **Plan tool calls before requesting access.** A restricted session starts with no access grants (or only user-agent defaults). Instruct the model to plan which tools the task needs first, then call `requestAccess` once for those minimum `toolNames` with a short user-facing `reason`. One upfront request lets the browser show a single clear approval prompt instead of prompting on every action.
3. **Add grants incrementally when plans change.** Access grants are independent and additive. If the task later needs another tool, the model calls `requestAccess` again for the additional `toolNames`. New grants add to active grants without overwriting earlier grants. Because `session.requestAccess` is all-or-nothing, validating `toolNames` in the harness avoids rejecting valid requests due to typos.
4. **Revoke grants in the harness when the user task finishes.** Do not expose a `revokeAccess` tool to the model. Per-step revocation is too granular, forces the model to track grant ids, and can cause actuation UI to flicker between actions. Instead, the harness tracks each grant id returned by `session.requestAccess`. When the user task finishes, the harness sends one `session.revokeAccess` call with all tracked grant ids. This drops permissions promptly and lets the user agent clear actuation UI cleanly.
5. **Stop on access denials or user revocations.** Instruct the model to check the returned `grants` array before calling tools. If `requestAccess` fails or a later tool fails with an access error (for example, after a [`session.changed`](restricted-sessions.md#sessionchanged) revocation or suspension), the model informs the user instead of retrying in a loop.

## Associating tools with BiDi commands and events

Define each agent tool together with the BiDi `commands` and `events` it needs in a restricted session:

| Agent tool | Required BiDi `commands` | Required BiDi `events` | Scope |
| :--- | :--- | :--- | :--- |
| `locate_elements` | `browsingContext.locateNodes` | `[]` | Active `navigableId` |
| `navigate` | `browsingContext.navigate` | `[]` | Active `navigableId` |
| `click` | `input.performActions` | `[]` | Active `navigableId` |
| `type` | `input.performActions` | `[]` | Active `navigableId` |
| `screenshot` | `browsingContext.captureScreenshot` | `[]` | Active `navigableId` |
| `evaluate_script` | `script.evaluate` | `[]` | Active `navigableId` |
| `call_page_function` | `script.callFunction` | `[]` | Active `navigableId` |

When the model calls `requestAccess`, the harness validates `toolNames`, deduplicates the required commands and events, and sends `session.requestAccess`:

```js
const TOOL_ACCESS_REQUIREMENTS = new Map([
  ['locate_elements', { commands: ['browsingContext.locateNodes'], events: [] }],
  ['navigate', { commands: ['browsingContext.navigate'], events: [] }],
  ['click', { commands: ['input.performActions'], events: [] }],
  ['type', { commands: ['input.performActions'], events: [] }],
  ['screenshot', { commands: ['browsingContext.captureScreenshot'], events: [] }],
  ['evaluate_script', { commands: ['script.evaluate'], events: [] }],
  ['call_page_function', { commands: ['script.callFunction'], events: [] }],
]);

function resolveToolAccess(toolNames) {
  const commands = new Set();
  const events = new Set();

  for (const name of toolNames) {
    const req = TOOL_ACCESS_REQUIREMENTS.get(name);
    if (!req) {
      throw new Error(`Unknown tool name: ${name}`);
    }
    for (const command of req.commands) commands.add(command);
    for (const event of req.events) events.add(event);
  }

  return {
    commands: Array.from(commands),
    events: Array.from(events),
  };
}
```

## Tool declarations for the model

Expose `requestAccess` with an explicit `enum` of valid tool names so the model cannot invent command names:

```json
{
  "name": "requestAccess",
  "description": "Request access grants for planned tool calls in the restricted WebDriver BiDi session. Translates toolNames into required BiDi commands and events and sends session.requestAccess.",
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
- Before calling any browser tool, call requestAccess with only the minimum planned toolNames and a short, clear user-facing reason. The harness translates toolNames into the required WebDriver BiDi commands and events.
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

The harness resolves `toolNames` to deduplicated BiDi commands and sends `session.requestAccess` scoped to `A1B2C3`:

```json
{
  "id": 2,
  "method": "session.requestAccess",
  "params": {
    "grants": [
      {
        "commands": [
          "browsingContext.captureScreenshot",
          "browsingContext.locateNodes",
          "input.performActions"
        ],
        "events": [],
        "context": "A1B2C3"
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
        "source": "agent",
        "reason": "Capture a screenshot and click the 'More information' link.",
        "commands": [
          "browsingContext.captureScreenshot",
          "browsingContext.locateNodes",
          "input.performActions"
        ],
        "events": [],
        "context": "A1B2C3",
        "active": true
      }
    ]
  }
}
```

The harness records the returned grant id (`7c9e6679-7425-40de-944b-e07fc1f90ae7`) and returns `{ "ok": true, "toolNames": [...], "grants": [...] }` to the model.

### 4. Model executes the planned tools

The model checks that the grant is active and calls `screenshot`, `locate_elements`, and `click` in turn. The grant stays active until the user task finishes.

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
