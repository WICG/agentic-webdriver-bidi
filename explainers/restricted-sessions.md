# Restricted sessions

> [!NOTE]
> This document is a part of the [Agentic extensions for WebDriver BiDi](../README.md#introduction) proposal. The proposal is in incubation. All names and data shapes can change.

A restricted session is a WebDriver BiDi session in which the user agent allows only the operations that the user or the user agent granted. This document describes the session model.

Related documents:

- [Use cases](use-cases.md) describes the user tasks that this proposal supports.
- [Security model](security-model.md) describes the security principles and required configuration capabilities.
- [Commands and events](commands-and-events.md) lists the commands and events that a restricted session supports.
- [Access control lists](acl.md) describes the access of a restricted session.
- [Actuation UI](actuation-ui.md) describes the browser UI shown while an agent actuates a navigable.
- [Extension transport](extension-transport.md) describes a transport that supports restricted sessions only.

## Terminology

- **User agent**: the browser.
- **Agent**: the WebDriver BiDi client controlled by an AI system.
- **Restricted session**: a WebDriver BiDi session with `sessionType: "restricted"`. The user agent allows only the operations in the ACL of the session.
- **Access level**: `read`, `act`, or `mutate`. `read` observes a navigable. `act` also changes the navigable the way a user can. `mutate` also changes the navigable in ways a user cannot, for example with script. Each level includes the lower levels. See [Access levels](acl.md#access-levels).
- **Allowed access**: the highest level that the user or the user agent allows for a top-level traversable. A request at or below this level needs no approval. Allowed access does not let the agent send commands. See [Allowed and acquired access](acl.md#allowed-and-acquired-access).
- **Acquired access**: the highest level of the active grants for a top-level traversable. Only acquired access lets the agent send commands and receive events.
- **Shared navigable**: a top-level traversable with allowed access above `none`.
- **Access control list (ACL)**: the list of the access grants of a restricted session. The agent adds the grants. The active grants define the acquired access.
- **Access grant**: one access level that the agent acquired for one navigable, or a list of commands without a navigable target. Each grant has an id. A grant is immutable.
- **Active grant** and **suspended grant**: the user agent can suspend a grant and resume it later. A suspended grant gives no access. A grant that is not suspended is active.
- **Actuation command**: a command at the `act` or `mutate` level, for example a click, a key press, a navigation, or script. See [actuation UI](actuation-ui.md).
- **Actuated navigable**: a navigable with acquired access `act` or `mutate`.

## `session.new`

A client includes `sessionType: "restricted"` in the capabilities of `session.new` to start a restricted session. The result confirms the session type.

`session.new` does not accept an ACL. A restricted session starts with an empty ACL. Navigables can have allowed access when the session starts, for example the tabs that the user shared. The user agent then sends [`session.changed`](#sessionchanged) with their allowed access. The agent sends [`session.requestAccess`](acl.md#sessionrequestaccess) to acquire access before using other commands or receiving other events.

User agents must not rely solely on the client passing `sessionType: "restricted"` in `session.new` to enforce restrictions, because a client could omit it and obtain a standard (unrestricted) session. Agent-facing transports and endpoints should allow only restricted sessions (for example, the [extension transport](extension-transport.md#browserdriverconnect)).

Request:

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

Response:

```json
{
  "id": 1,
  "type": "success",
  "result": {
    "sessionId": "3f1c6a52-9f0e-4a57-8a0b-6d1e2c7b9a10",
    "capabilities": {
      "sessionType": "restricted"
    }
  }
}
```

## `session.changed`

The user agent sends this event when the user or the user agent changes the allowed access or the grants of the session. For example:

- The user stops sharing a navigable or lowers its allowed access ([U3](use-cases.md#u3-the-user-revokes-access-during-the-task)). The user agent removes the grants above the new level.
- The user pauses the agent to take over manually, and the user agent suspends the grants. Later the user resumes the agent, and the user agent resumes the grants ([U2](use-cases.md#u2-the-user-interrupts-the-agent-and-changes-the-page)).
- The user agent suspends the grants of a navigable after it transitions to a disallowed origin ([U9](use-cases.md#u9-the-user-completes-part-of-a-task-manually-instead-of-granting-access); see [Origin changes on a controlled navigable](acl.md#origin-changes-on-a-controlled-navigable)).
- The user shares a specific tab with the agent ([U7](use-cases.md#u7-the-user-adds-a-specific-tab-to-the-agent-session)). The user agent adds the tab to the allowed access.
- A new session starts, and some navigables are already shared.

The user agent also sends this event after an approved [`session.requestAccess`](acl.md#sessionrequestaccess) raises the allowed access. It sends the event after the result of the command, so the event contains the new grants.

The event has three fields:

- `allowed`: the [allowed access](acl.md#allowed-and-acquired-access), which is a list of items with `context` and `level`, one for each shared navigable. A navigable that is not in the list has allowed access `none`.
- `grants`: the updated ACL, which is the full list of [access grant](acl.md#the-access-control-list) objects, active and suspended.
- `reason`: an optional text from the user agent that explains the change (for example, the user took over control, the page navigated to a disallowed origin, or the user shared another navigable).

When access changes, the connection stays open. Commands that the updated ACL no longer allows fail (see [#30](https://github.com/WICG/agentic-webdriver-bidi/issues/30) for error codes).

Terminating the session ([U6](use-cases.md#u6-the-user-terminates-the-agent-session-with-one-action)) is different from revoking access. When the user activates the stop control, the user agent terminates the session immediately and revokes all access, including inflight requests whenever possible. A new session starts with an empty ACL.

The user agent always sends `session.changed` to a restricted session. The agent does not subscribe to it. The ACL does not control this event.

In this example, the user shares navigable `A1B2C3` with the agent at level `act`. The agent has no grant for it yet. It can request `read` or `act` for the navigable without a prompt:

```json
{
  "type": "event",
  "method": "session.changed",
  "params": {
    "reason": "The user shared a tab.",
    "allowed": [
      {
        "context": "A1B2C3",
        "level": "act"
      }
    ],
    "grants": []
  }
}
```

In this example, the user stops sharing navigable `A1B2C3`. The user agent removes the grants for the navigable:

```json
{
  "type": "event",
  "method": "session.changed",
  "params": {
    "reason": "The user stopped sharing the tab.",
    "allowed": [],
    "grants": []
  }
}
```

In this example, the user pauses the agent, and the user agent suspends a grant. The grant id and the allowed access do not change:

```json
{
  "type": "event",
  "method": "session.changed",
  "params": {
    "reason": "The user paused the agent.",
    "allowed": [
      {
        "context": "A1B2C3",
        "level": "read"
      }
    ],
    "grants": [
      {
        "grant": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
        "reason": "Compare the two product pages that the user selected.",
        "context": "A1B2C3",
        "level": "read",
        "active": false
      }
    ]
  }
}
```

## Example: a full session

This sequence shows the expected access control flow for one task.

```mermaid
sequenceDiagram
    participant Agent
    participant UA as User agent
    participant User

    Agent->>UA: session.new (sessionType: restricted)
    UA-->>Agent: restricted session (no grants)
    UA-->>Agent: session.changed (allowed access of shared navigables, optional)
    Agent->>UA: session.requestAccess (read grants, optional reason)
    UA->>User: access prompt (only above allowed access)
    User-->>UA: decision
    UA-->>Agent: new grants
    UA-->>Agent: session.changed (if allowed access rose)
    UA->>User: observation UI (optional)
    Agent->>UA: read commands in the granted navigables
    UA-->>Agent: results
    Agent->>UA: session.requestAccess (act grants, optional reason)
    UA->>User: access prompt (only above allowed access)
    User-->>UA: decision
    UA-->>Agent: new grants, or error with denial reason
    UA-->>Agent: session.changed (if allowed access rose)
    UA->>User: actuation UI with pause and stop controls
    Agent->>UA: act commands in the granted navigables
    UA-->>Agent: results and allowed events
    User->>UA: pause
    UA->>User: remove actuation UI
    UA-->>Agent: session.changed (suspended grants, optional reason)
    User->>UA: resume
    UA->>User: restore actuation UI
    UA-->>Agent: session.changed (active grants, same ids)
    Agent->>UA: session.revokeAccess (act grant ids)
    UA->>User: remove actuation UI
    UA-->>Agent: empty result
```

## How this solution addresses the use cases

| Use case | Mechanism |
| :--- | :--- |
| [U1. Only needed access](use-cases.md#u1-the-agent-uses-only-the-access-that-the-task-needs) | A restricted session starts with an empty ACL. The agent requests the lowest level that the task needs in each navigable via `session.requestAccess` with a `reason`, and retracts it via `session.revokeAccess` after the task. The user agent enforces both the grants and its origin rules. |
| [U2. User interrupts and changes the page](use-cases.md#u2-the-user-interrupts-the-agent-and-changes-the-page) | The user pauses the agent in the tab (or terminates the session per [U6](use-cases.md#u6-the-user-terminates-the-agent-session-with-one-action)); the user agent suspends the grants for the tab, sends `session.changed` with the updated `grants` and an optional `reason`, and blocks commands. When the user resumes the agent, the user agent resumes the grants with the same ids and sends `session.changed`. See [#35](https://github.com/WICG/agentic-webdriver-bidi/issues/35) for pause/resume. |
| [U3. User revokes access during the task](use-cases.md#u3-the-user-revokes-access-during-the-task) | The user stops sharing a tab, lowers its allowed access, or revokes an origin; the user agent removes the affected grants and sends `session.changed` with the updated `allowed` and `grants` and a `reason` while keeping the connection open. |
| [U4. Task needs more access](use-cases.md#u4-the-task-needs-more-access-than-the-agent-has) | For a new tab ([U4.1](use-cases.md#u41-the-task-needs-access-to-a-new-tab-on-an-allowed-site)), the agent gets the new tab's navigable ID (via extension APIs, via the `allowed` field of `session.changed` if the user agent shares the tab, via the [tab overview](acl.md#the-tab-overview) of `browsingContext.getTree`, or via a future event or action feedback in [#5](https://github.com/WICG/agentic-webdriver-bidi/issues/5)). It then requests a level for the new tab via `session.requestAccess` with a `reason`. For a new origin in the same tab ([U4.2](use-cases.md#u42-the-task-needs-access-to-a-new-site-in-the-same-tab)), the user agent checks its origin rules on navigation, prompts if needed, and reports denials via command errors or `session.changed` with a `reason`. |
| [U5. Read one tab, act in another](use-cases.md#u5-the-agent-reads-one-tab-and-acts-in-a-different-tab) | A `read` grant for the read-only tab and an `act` grant for the target tab, subject to the user agent's per-origin rules. The user agent shows actuation UI only for navigables with acquired access `act` or `mutate`. |
| [U6. User terminates the session with one action](use-cases.md#u6-the-user-terminates-the-agent-session-with-one-action) | The stop control terminates the session immediately and revokes all access, including inflight requests whenever possible. A new session starts with an empty ACL. |
| [U7. User adds a specific tab to the session](use-cases.md#u7-the-user-adds-a-specific-tab-to-the-agent-session) | The user shares a tab in the user agent UI. The user agent adds the tab to the allowed access and sends `session.changed` with the updated `allowed`. The agent then acquires access to the tab without a prompt. |
| [U8. User confirms form submission](use-cases.md#u8-the-user-confirms-the-submission-of-a-form-that-the-agent-filled-out) | An `act` grant and user-agent origin rules scope input access to the form's tab and origin. The agent requests user confirmation in its UI before sending the submit input command. |
| [U9. User completes part of a task manually](use-cases.md#u9-the-user-completes-part-of-a-task-manually-instead-of-granting-access) | When the tab redirects to disallowed `pay.example`, the user agent suspends the grants for the tab and sends `session.changed` with the updated `grants` and a `reason`. After manual payment returns to `shop.example`, the user resumes the agent. The user agent resumes the grants with the same ids and sends `session.changed`. See [#35](https://github.com/WICG/agentic-webdriver-bidi/issues/35) for pause/resume. |

## Detailed design discussion

### Access control is part of the protocol

An out-of-band access control mechanism is not interoperable. The agent also cannot react to it. Thus the protocol contains the request (`session.requestAccess`), the result, the retraction (`session.revokeAccess`), and the change notification with the allowed access (`session.changed`). Each user agent selects how to make the decision. For example, it can use a user prompt, an enterprise policy, or its own analysis of the `reason` (if provided).

### Session type in `session.new`, access requests in `session.requestAccess`

`session.new` only selects the restricted mode. All access requests use `session.requestAccess`. This design has these advantages:

- There is one code path for access requests, results, and denials.
- Each access request can include a `reason` and occurs near the time of use.
- Session creation does not wait for a user decision.
- Capability matching in `session.new` does not need rules for a partial grant.

The cost is one more command before the agent can do its first operation.

## Considered alternatives

### Session type with access control outside the protocol

The [original proposal](https://github.com/WICG/proposals/issues/320) also used a session type, `sessionType: "agent"`, and the session started with lifecycle commands only. That proposal did not specify how the agent gets more access. This document adds `session.requestAccess`, `session.revokeAccess`, and `session.changed` for that purpose.

The user agent could manage all access control in its own UI, with no protocol surface. Then the agent cannot request access, give a reason, or learn about a denial. The behavior is also different in each browser.

## Security and privacy considerations

See [Security model](security-model.md) for the full set of principles and required configuration capabilities.

- **Least privilege.** A restricted session starts with an empty ACL. Allowed access alone gives no access. A navigable command or event succeeds only if an active grant with its level or a higher level and the user agent's origin rules both allow it. Standard WebDriver BiDi gives full access to the browser.
- **No bypass via `session.new`.** User agents must not rely solely on the client requesting `sessionType: "restricted"` in `session.new`, because a client could omit it to obtain a standard (unrestricted) session. Agent-facing transports and endpoints should allow only restricted sessions (see [`session.new`](#sessionnew) and the [extension transport](extension-transport.md#browserdriverconnect)).
- **Enforcement in the user agent.** The user agent enforces the ACL and origin rules. The agent and its client library are not trusted to do this.
- **Origin and navigable gating.** The user agent blocks observations, actuations, tab takeovers, and navigations (including redirects) for origins disallowed by its origin rules, including cross-origin iframes. It also blocks access to navigables without an active grant.
- **Shared data boundary across controlled tabs.** All controlled tabs share the agent context window. Therefore, the grants limit the access level of the agent in each tab, rather than isolating data between controlled tabs.
- **User control.** The user can revoke access or terminate the session at any time. The effect is immediate.
- **Visible actuation.** The agent can actuate a navigable only if its acquired access is `act` or `mutate`, and the user agent's origin rules allow the command. Thus the user agent knows all navigables that the agent can actuate, and can show this to the user. Allowed access shows no UI, but it also gives no access. If an agent keeps its access longer than necessary, the user agent shows the actuation UI for longer, not shorter.
- **Limits.** Protocol access control does not prevent all unwanted actions. An agent with `act` access can do a destructive action on an allowed origin.
- **Sub-task isolation.** The user agent cannot distinguish an agent harness from the model, and one session cannot control another session's ACL, so limiting sub-tasks (for example, a planner versus sub-agents) is the client's responsibility.
- **Reason text from the agent.** The `reason` in `session.requestAccess` comes from the agent and is not trusted. The user agent must not show it as a statement of fact. The user agent stores the text with the grant. The text in a grant is also not trusted.
- **Reason text from the user agent.** A denial reason can disclose information about the user or a policy. The user agent selects the content and can omit the reason.
- **Enterprise policy blocklists.** The protocol does not disclose the full blocklist of the user agent. The ACL contains only allowed items, and an error of `session.requestAccess` applies only to items that the agent requested. The [tab overview](acl.md#the-tab-overview) of `browsingContext.getTree` omits the tabs on policy-blocked origins. An agent can still request many navigables with `session.requestAccess` calls and learn from the errors which of them are blocked. The user agent can limit this, for example with generic denial reasons, limits on request size, or rate limits.
