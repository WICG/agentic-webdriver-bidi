# Actuation UI

> [!NOTE]
> This document is a part of the [Agentic extensions for WebDriver BiDi](../README.md#introduction) proposal. The proposal is in incubation. All names and data shapes can change.

User agents are encouraged to show dedicated UI while an agent actuates a navigable in a [restricted session](restricted-sessions.md) ([#6](https://github.com/WICG/agentic-webdriver-bidi/issues/6)). For example, the user agent can:

- Show that the agent controls the navigable.
- Show other UI that helps the user follow the agent, for example click visualization.
- Show a control that lets the user revoke access to the navigable ([U2](use-cases.md#u2-the-user-interrupts-the-agent-and-changes-the-page), [U3](use-cases.md#u3-the-user-revokes-access-during-the-task); see [#35](https://github.com/WICG/agentic-webdriver-bidi/issues/35) for pause/resume).
- Show a stop control that lets the user terminate the agent session immediately ([U6](use-cases.md#u6-the-user-terminates-the-agent-session-with-one-action)).

## ACL as the signal

The [ACL](acl.md) is the signal for this UI. The user agent controls the UI. The UI follows the [acquired access](acl.md#allowed-and-acquired-access) of each navigable, which is the highest level of the active grants for the navigable. A navigable is an actuated navigable while its acquired access is `act` or `mutate`. This is the case while an active grant for the navigable has level `act` or `mutate`. Thus:

- The actuation starts when the user agent adds an active grant with level `act` or `mutate` for the navigable. This occurs when `session.requestAccess` succeeds. It also occurs when the user agent resumes such a grant.
- The actuation ends when no active grant for the navigable has level `act` or `mutate`. This occurs when the agent releases the access with `session.revokeAccess`, or when the user or the user agent lowers the allowed access or suspends the grants. It also occurs when the navigable closes (see [#37](https://github.com/WICG/agentic-webdriver-bidi/issues/37)) or the session ends.
- Allowed access does not cause actuation UI. A tab that the user shares at level `act` shows no actuation UI until the agent acquires `act` or `mutate` for it.

The user agent can show the `mutate` level in a different way from the `act` level. For example, it can show that the agent runs script in the navigable.

The actuation continues across navigations in the navigable, and across `read` commands. To run an `act` or `mutate` command in that navigable, the user agent's origin rules must also allow the command on the target document origin. The agent can request access to more than one navigable at the same time. Each of these navigables is an actuated navigable.

A grant with `context: null` has no level, so it never makes a navigable an actuated navigable. Thus the user agent always knows which navigables the agent can actuate.

## Actuation commands

The actuation commands are the commands at the `act` and `mutate` [access levels](acl.md#access-levels):

| Level | Actuation commands |
| :--- | :--- |
| `act` | `browsingContext.close`, `browsingContext.handleUserPrompt`, `browsingContext.navigate`, `browsingContext.reload`, `browsingContext.traverseHistory`, `input.performActions`, `input.releaseActions` |
| `mutate` | `script.callFunction`, `script.evaluate` |

`script.callFunction` and `script.evaluate` are at the `mutate` level because script can click elements and change the page in ways that a user cannot. See [#33](https://github.com/WICG/agentic-webdriver-bidi/issues/33) for read-only script evaluation. A read-only script mode would be at the `read` level.

An agent that only observes a navigable does not cause actuation UI. The user agent may show separate observation UI while the acquired access of a navigable is `read`. For example, a grant with level `read` does not make its navigable an actuated navigable (see [U5](use-cases.md#u5-the-agent-reads-one-tab-and-acts-in-a-different-tab)).

## User controls and retraction

When the user lowers or removes the allowed access of a navigable, the user agent removes the grants above the new level and sends [`session.changed`](restricted-sessions.md#sessionchanged). When the user pauses the agent, the user agent suspends the grants for the navigable and removes the actuation UI (see [#35](https://github.com/WICG/agentic-webdriver-bidi/issues/35) for pause/resume). When the user activates the stop control, the user agent terminates the session immediately and revokes all access, including inflight requests whenever possible.

The agent must revoke its grants with level `act` or `mutate` for a navigable when it completes the actuation. Otherwise the user agent continues to show the actuation UI. The protocol cannot enforce this. The agent can keep a `read` grant to continue to read the navigable. A revocation does not change the allowed access, so the agent can acquire `act` again without a prompt. The user agent can revoke access at any time, for example after a period of inactivity (see [#34](https://github.com/WICG/agentic-webdriver-bidi/issues/34)), and send `session.changed`.

## Detailed design discussion

### The ACL is the signal for actuation UI

The user agent must know when to show actuation UI. If the user agent finds this out from the commands that it receives, the UI is not reliable. For example, it can show the UI after an `input.performActions` command and remove it after a timeout. Then the UI shows after the first action, not before it. The UI can also flicker between two actions of one task.

Navigable-scoped grants with levels do not have these problems. The agent acquires `act` for a navigable before the first action, and revokes the grant when the task is complete. The actuation continues across more than one `session.requestAccess` call, and across `read` commands. Thus the user agent can show the UI before the first action and keep it until no active grant for the navigable has level `act` or `mutate`.

This design does not add commands for the actuation UI to the protocol. The ACL already contains the necessary information.

The cost is that the agent must revoke its `act` and `mutate` grants after use. Otherwise the user agent shows the UI longer than necessary. The protocol cannot enforce this, but the user agent can revoke access at any time.

### Allowed access shows no UI

The user can share a tab before the agent uses it, and the user agent can allow access by default. If allowed access caused actuation UI, the UI would show on each shared tab, also on the tabs that the agent does not use. The UI would also stay after the agent completes its actions. Acquired access shows the UI only on the tabs that the agent uses now.

A revocation does not change the allowed access. Thus the agent can release access after each task and acquire it again without a prompt.
