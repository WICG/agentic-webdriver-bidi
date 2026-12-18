# Commands and events in a restricted session

> [!NOTE]
> This document is a part of the [Agentic extensions for WebDriver BiDi](../README.md#introduction) proposal. The proposal is in incubation. All names and data shapes can change.

A restricted session supports only the commands and events in this document (see [#27](https://github.com/WICG/agentic-webdriver-bidi/issues/27) on the allowed set and discovery). The user agent rejects all other commands. Each navigable command and event below has an [access level](acl.md#access-levels): `read`, `act`, or `mutate`. A grant for a navigable allows the commands and events at its level and at the lower levels. `browsingContext.create` and `browsingContext.getTree` without `root` have no level. They need a grant with `context: null`. Session commands and events are always available and not controlled by the ACL.

Most of these commands and events are existing WebDriver BiDi commands and events. This proposal adds `session.requestAccess`, `session.revokeAccess`, and `session.changed`. It also extends some existing commands, as the tables show.

Session commands and events:

| Name | Type | Status | Description |
| :--- | :--- | :--- | :--- |
| [`session.new`](restricted-sessions.md#sessionnew) | Command | Existing, extended | Starts a restricted session if the capabilities contain `sessionType: "restricted"`. |
| `session.status` | Command | Existing | Returns whether the user agent is ready to create a new session. |
| `session.end` | Command | Existing | Ends the current session. |
| `session.subscribe` | Command | Existing | Subscribes to any events. The user agent emits only events allowed by the ACL. |
| `session.unsubscribe` | Command | Existing | Unsubscribes from events. |
| [`session.requestAccess`](acl.md#sessionrequestaccess) | Command | New | Requests access. The parameters are `grants`, a list of items with `context` and `level` (or `commands` for an item without a navigable), and an optional `reason`. The result contains the new access grants as full grant objects. If the request is denied, the command returns an error. |
| [`session.revokeAccess`](acl.md#sessionrevokeaccess) | Command | New | Releases access. The parameter is `grants`, a list of grant ids. The allowed access does not change. |
| [`session.changed`](restricted-sessions.md#sessionchanged) | Event | New | Tells the agent that its allowed access or its grants changed. The fields are `allowed`, `grants`, and an optional `reason` explaining the change (for example, the user took over control, the page navigated to a disallowed origin, or the user shared another navigable). No subscription is necessary. |

Commands and events that observe navigables:

| Name | Type | Level | Status | Description |
| :--- | :--- | :--- | :--- | :--- |
| `browsingContext.getTree` | Command | `read` with `root` | Existing | Without `root`, the command needs a grant with `context: null` and returns the [tab overview](acl.md#the-tab-overview): the shared navigables, if the user agent's origin rules allow them. With `root`, it needs a grant for the navigable and returns the tree of that navigable. Omits disallowed navigables and origins. |
| `browsingContext.captureScreenshot` | Command | `read` | Existing | Returns a screenshot of a navigable. The user agent redacts cross-origin content that its origin rules disallow. |
| `browsingContext.locateNodes` | Command | `read` | Existing, extended | Finds DOM elements by locator. The extension adds a locator for an `x`, `y` position and return sharedIds. |
| `log.entryAdded` | Event | `read` | Existing | Contains a console message or uncaught JavaScript error from a navigable, if allowed by the user agent. |
| `browsingContext.userPromptOpened` | Event | `read` | Existing | Tells the agent that a navigable opened a JavaScript dialog. |
| `browsingContext.navigationCommitted` | Event | `read` | Existing | Tells the agent that a navigable navigated. The event contains the new URL. |
| `browsingContext.fragmentNavigated` | Event | `read` | Existing | Tells the agent that a navigable navigated to a fragment URL. |
| `browsingContext.historyUpdated` | Event | `read` | Existing | Tells the agent that a navigable updated its history entry (for example via `history.pushState`). |
| `browsingContext.userPromptClosed` | Event | `read` | Existing | Tells the agent that a JavaScript dialog in a navigable closed. |
| `browsingContext.contextCreated` | Event | `read` | Existing | Tells the agent that a navigable was created. |
| `browsingContext.contextDestroyed` | Event | `read` | Existing | Tells the agent that a navigable was destroyed. |

Commands that change navigables:

| Name | Type | Level | Status | Description |
| :--- | :--- | :--- | :--- | :--- |
| `browsingContext.create` | Command | None | Existing | Creates a navigable. The command needs a grant with `context: null`. This command is not an actuation command, because the agent cannot actuate the new navigable without explicit access. |
| `browsingContext.close` | Command | `act` | Existing | Closes a navigable. |
| `browsingContext.navigate` | Command | `act` | Existing | Navigates a navigable. |
| `browsingContext.reload` | Command | `act` | Existing | Reloads a navigable. |
| `browsingContext.traverseHistory` | Command | `act` | Existing | Moves a navigable backward or forward in its session history. |
| `browsingContext.handleUserPrompt` | Command | `act` | Existing | Accepts or dismisses a JavaScript dialog in a navigable. |
| `input.performActions` | Command | `act` | Existing, extension planned | Sends trusted keyboard, pointer, and wheel actions to a navigable. |
| `input.releaseActions` | Command | `act` | Existing | Releases all keys and pointer buttons that are in the pressed state in a navigable. |
| `script.callFunction` | Command | `mutate` | Existing, restricted | Calls a function in a navigable (for example with `sharedId` node references from `browsingContext.locateNodes`). `target` must specify a browsing context and a non-empty `sandbox`. Awaits promises when `awaitPromise` is `true` and returns a serialized result (`script.RemoteValue`). |
| `script.evaluate` | Command | `mutate` | Existing, restricted | Evaluates script in a navigable. `target` must specify a browsing context and a non-empty `sandbox`. Awaits promises when `awaitPromise` is `true` and returns a serialized result (`script.RemoteValue`). |

`input.performActions` does not tell the agent the result of an action ([#5](https://github.com/WICG/agentic-webdriver-bidi/issues/5)). The agent needs this feedback:

- The position of a click and the element that the click hit.
- The distance of a scroll and the position of the viewport on the page after the scroll.
- The text that an input field received.

We must extend `input.performActions` to return this feedback in the command result or as an event, or add new commands that return this data.
