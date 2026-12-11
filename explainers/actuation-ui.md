# Actuation UI

> [!NOTE]
> This document is a part of the [Agentic extensions for WebDriver BiDi](../README.md#introduction) proposal. The proposal is in incubation. All names and data shapes can change.

User agents are encouraged to show dedicated UI while an agent actuates a navigable in a [restricted session](restricted-sessions.md) ([#6](https://github.com/WICG/agentic-webdriver-bidi/issues/6)). For example, the user agent can:

- Show that the agent controls the navigable.
- Show other UI that helps the user follow the agent, for example click visualization.
- Show a control that lets the user revoke access to the navigable ([U2](use-cases.md#u2-the-user-interrupts-the-agent-and-changes-the-page), [U3](use-cases.md#u3-the-user-revokes-access-during-the-task); see [#35](https://github.com/WICG/agentic-webdriver-bidi/issues/35) for pause/resume).
- Show a stop control that lets the user terminate the agent session immediately ([U6](use-cases.md#u6-the-user-terminates-the-agent-session-with-one-action)).

## ACL as the signal

The [ACL](acl.md) is the signal for this UI. The user agent controls the UI. A navigable is an actuated navigable while an active grant for it contains at least one actuation command. The grant can be a navigable grant or a user-context grant. The `source` of the grant can be the agent, the user, or the user agent. Thus:

- The actuation starts when the user agent adds an active grant that contains an actuation command for the navigable. This occurs when `session.requestAccess` succeeds, or when the user or the user agent adds such a grant.
- The actuation ends when no active grant for the navigable contains an actuation command. This occurs when the agent retracts the access with `session.revokeAccess`, or when the user or the user agent revokes or suspends it. It also occurs when the navigable closes (see [#37](https://github.com/WICG/agentic-webdriver-bidi/issues/37)) or the session ends.
- The actuation continues after the agent revokes its grants if an active grant with source `"user"` or `"userAgent"` contains an actuation command for the navigable. The user agent can then continue to show the actuation UI.

The actuation continues across navigations in the navigable, and across commands that are not actuation commands. To run an actuation command in that navigable, the user agent's origin rules must also allow the command on the target document origin. The agent can request access to more than one navigable at the same time. Each of these navigables is an actuated navigable.

A user-context grant with an actuation command makes each tab of the user context an actuated navigable. This includes the tabs that the user opens in that user context ([U10.1](use-cases.md#u101-the-agent-opens-new-tabs-without-asking-for-access-to-each-one)).

Actuation commands always target a navigable, so they are not valid in a global grant. A navigable is an actuated navigable only while an active grant for it contains at least one actuation command. Thus the user agent always knows which navigables the agent can actuate.

## Actuation commands

The actuation commands include:

- `browsingContext.handleUserPrompt`
- `browsingContext.navigate`
- `browsingContext.reload`
- `browsingContext.traverseHistory`
- `input.performActions`
- `input.releaseActions`
- `script.callFunction`
- `script.evaluate`

`script.callFunction` and `script.evaluate` are actuation commands because script can click elements and change the page. See [#33](https://github.com/WICG/agentic-webdriver-bidi/issues/33) for read-only script evaluation.

An agent that only observes a navigable does not cause actuation UI. The user agent may show separate observation UI. For example, a grant with only `browsingContext.captureScreenshot` does not make its navigable an actuated navigable (see [U5](use-cases.md#u5-the-agent-reads-one-tab-and-acts-in-a-different-tab)).

## User controls and retraction

When the user revokes access to a navigable, the user agent updates the ACL and sends [`session.changed`](restricted-sessions.md#sessionchanged) (see [#35](https://github.com/WICG/agentic-webdriver-bidi/issues/35) for pause/resume). When the user activates the stop control, the user agent terminates the session immediately and revokes all access, including inflight requests whenever possible.

The agent must revoke the grants that contain actuation commands for a navigable when it completes the actuation. Otherwise the user agent continues to show the actuation UI. The protocol cannot enforce this. The agent cannot revoke grants with source `"user"` or `"userAgent"`. If such a grant contains an actuation command, the user agent decides how long it shows the actuation UI. The user agent can revoke access at any time, for example after a period of inactivity (see [#34](https://github.com/WICG/agentic-webdriver-bidi/issues/34)), and send `session.changed`.

## Detailed design discussion

### The ACL is the signal for actuation UI

The user agent must know when to show actuation UI. If the user agent finds this out from the commands that it receives, the UI is not reliable. For example, it can show the UI after an `input.performActions` command and remove it after a timeout. Then the UI shows after the first action, not before it. The UI can also flicker between two actions of one task.

Navigable-scoped grants do not have these problems. The agent requests actuation commands for a navigable before the first action, and revokes the grant when the task is complete. The actuation continues across more than one `session.requestAccess` call, and across commands that are not actuation commands. Thus the user agent can show the UI before the first action and keep it until no active grant contains an actuation command for the navigable.

This design does not add commands for the actuation UI to the protocol. The ACL already contains the necessary information.

The actuation UI depends on the user agent. The user agent shows the UI while an active grant from any source contains an actuation command for the navigable. Thus the user agent can show the UI when only grants with source `"user"` or `"userAgent"` allow actuation.

The cost is that the agent must revoke its actuation grants after use. Otherwise the user agent shows the UI longer than necessary. The protocol cannot enforce this, but the user agent can revoke access at any time.
