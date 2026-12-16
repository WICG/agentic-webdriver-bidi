# Access control lists

> [!NOTE]
> This document is a part of the [Agentic extensions for WebDriver BiDi](../README.md#introduction) proposal. The proposal is in incubation. All names and data shapes can change.

An access control list (ACL) defines the access of a [restricted session](restricted-sessions.md). This document describes the ACL format, the algorithm that checks whether the ACL allows a command or event, and the `session.requestAccess` and `session.revokeAccess` commands. See [Actuation UI](actuation-ui.md) for how the ACL controls actuation UI, [Security model](security-model.md) for the security principles, and [Use cases](use-cases.md) for the user tasks behind this design.

The user agent sends the [`session.changed`](restricted-sessions.md#sessionchanged) event when the user or the user agent changes the ACL.

## The access control list

The ACL is the list of the access grants of the session. Each access grant has these fields (see [#26](https://github.com/WICG/agentic-webdriver-bidi/issues/26) for full-access shortcuts):

- `grant`: the id of the grant. The user agent generates an id that is unique in the session.
- `source`: the party that added the grant. The value is `"agent"` for a grant requested via `session.requestAccess`, `"user"` for a grant added by the user, or `"userAgent"` for a grant added by the user agent.
- `reason`: the `reason` text of the `session.requestAccess` call that requested the grant, or `null`. The user agent stores this text. It can use the text to examine if the agent uses the access for the stated purpose.
- `commands`: the names of the commands that the agent can send.
- `events`: the names of the events that the agent can receive.
- `context`: the top-level traversable (navigable) to which the grant applies, or `null`.
- `userContext`: the [user context](https://w3c.github.io/webdriver-bidi/#user-context) to which the grant applies, or `null`. A grant cannot have both a `context` and a `userContext`.
- `active`: `true` if the grant gives access. `false` if the user agent suspended the grant.

The values of `context` and `userContext` select the scope of the grant:

- A global grant has `context: null` and `userContext: null`. It contains only commands and events that do not target any navigable, such as `browsingContext.create`. Commands and events that target a navigable are not valid in this grant. It never allows a command or event in a navigable.
- A navigable grant has a navigable id in `context`. It allows its commands and events in that one navigable. Commands and events that do not target a navigable are not valid in this grant.
- A user-context grant has a user context id in `userContext`. It allows its commands and events in each top-level traversable of that user context ([U10](use-cases.md#u10-the-agent-has-access-to-whole-user-contexts)). This includes tabs that open after the user agent adds the grant, and tabs that the user opens. Commands and events that do not target a navigable are not valid in this grant. The [default user context](https://w3c.github.io/webdriver-bidi/#default-user-context) is not valid in `userContext`.

A grant for a navigable is a navigable grant for that navigable, or a user-context grant for the user context of that navigable.

`browsingContext.getTree` is valid in a global grant and in a grant for a navigable:

- In a global grant, it allows the command without `root`. The result is an overview of the top-level traversables (tabs) that the user or the user agent decides to share.
- In a grant for a navigable, it allows the command with `root` in that navigable. It also adds the child navigables of that navigable to the result of the command without `root`.

The `commands` and `events` lists can contain only the commands and events in [Commands and events in a restricted session](commands-and-events.md#commands-and-events-in-a-restricted-session).

```js
[
  {
    grant: "<grant id>",
    source: "agent" | "user" | "userAgent",
    reason: string | null,
    commands: [...commandName],
    events: [...eventName],
    context: navigableId | null,
    userContext: userContextId | null,
    active: boolean
  }
]
```

A grant is active or suspended. A grant is active if `active` is `true`. A suspended grant has `active: false` and gives no access. The access of the session is the union of all active grants. Two grants can be for the same navigable. A command or event is allowed in that navigable if at least one of the active grants contains it.

The agent adds grants with [`session.requestAccess`](#sessionrequestaccess) and removes its own grants with [`session.revokeAccess`](#sessionrevokeaccess). The user or the user agent can also add a grant or remove a grant. User-agent-default access is also a set of grants.

A grant is immutable. Its id, `source`, `reason`, `commands`, `events`, `context`, and `userContext` do not change after the user agent adds the grant. Only the `active` state changes:

- The user agent can suspend a grant. Examples are a pause by the user ([U2](use-cases.md#u2-the-user-interrupts-the-agent-and-changes-the-page)) and a navigation to a disallowed origin ([U9](use-cases.md#u9-the-user-completes-part-of-a-task-manually-instead-of-granting-access)).
- The user agent can resume a suspended grant. The grant then gives the same access with the same id.
- The agent cannot suspend or resume a grant. The agent can revoke a suspended grant with source `"agent"`.
- A suspension applies to one grant. The other grants stay active.
- A suspension of a user-context grant applies to all tabs of the user context. If the user pauses the agent in one tab of the user context, the user agent suspends each user-context grant for that user context.

The user agent removes a navigable grant when its navigable closes (see [#37](https://github.com/WICG/agentic-webdriver-bidi/issues/37)). The user agent removes a user-context grant when its user context is removed. After each change to the ACL, the user agent sends [`session.changed`](restricted-sessions.md#sessionchanged) with all grants, active and suspended. If a new session has default grants, the user agent sends `session.changed` with these grants.

Access control is a property of the session. Read operations return data only from the navigables for which an active grant in the session allows the operation. They return no data from a navigable without a grant or from a navigable with only suspended grants. The only exception is the [tab overview](#the-tab-overview) of `browsingContext.getTree` without `root`. The suspended grants indicate that the navigable remains part of the session (for example, when paused by the user in [U2](use-cases.md#u2-the-user-interrupts-the-agent-and-changes-the-page)).
Requesting access to a navigable (with a given set of commands) implicitly requests access to the origin that is hosted in that navigable at the time of the request (with the same set of commands). ACL requests do not implicitly request access to any other origins. A request for a user context does not implicitly request access to any origin. The user agent applies its origin rules to each tab of the user context at the time of use. To request the origin of one existing tab, the agent requests a navigable grant for that tab.

The ACL does not list origins. The user agent enforces origin restrictions locally according to the [security model](security-model.md) and suspends or resumes the affected navigable grants when origin eligibility changes (see [#49](https://github.com/WICG/agentic-webdriver-bidi/issues/49) on site-level scoping and opaque origins).

Event subscriptions are independent of the `events` lists of the grants. The agent uses `session.subscribe` and `session.unsubscribe` as usual. The user agent filters out events that the effective ACL or origin rules do not allow before it emits them (see [#29](https://github.com/WICG/agentic-webdriver-bidi/issues/29) for subscriptions). A subscription to an event that no active grant allows is valid. The user agent keeps the subscription and does not emit the event. When a later grant allows the event, the user agent starts to emit it. `session.changed` needs no subscription. The user agent always sends it.

The ACL does not control these commands and events. They are always available in a restricted session:

- `session.status`
- `session.end`
- `session.subscribe`
- `session.unsubscribe`
- `session.requestAccess`
- `session.revokeAccess`
- `session.changed`

### The tab overview

`browsingContext.getTree` without `root` gives the agent an overview of the open tabs. The agent can send it only if an active global grant contains `browsingContext.getTree`.

With this grant, the result contains only the top-level traversables that the user or the user agent decides to share, if the origin rules of the user agent allow them. These can include the top-level traversables without a dedicated context-scoped grant. For a top-level traversable without a grant that contains `browsingContext.getTree`, the result contains no child navigables. This is the same result as `maxDepth: 0`.

The overview discloses data about tabs that the agent cannot access, for example the URL of each tab. Thus the agent must request this grant, and the user or the user agent must approve it. The grant does not allow any other command in these tabs. To read a tab or to act in it, the agent requests a grant for that navigable.

The agent uses the overview to find an existing tab, for example a tab that the user wants to share ([U7](use-cases.md#u7-the-user-adds-a-specific-tab-to-the-agent-session)), or a new tab that a page opened ([U4.1](use-cases.md#u41-the-task-needs-access-to-a-new-tab-on-an-allowed-site)). An agent that only uses the navigables that it creates does not need this grant. `browsingContext.create` returns the id of the new navigable.

## Checking if the ACL allows a command or event

When the agent sends a command or the user agent prepares an event, the user agent checks the session ACL and its origin rules (see [#30](https://github.com/WICG/agentic-webdriver-bidi/issues/30) for error codes, [#8](https://github.com/WICG/agentic-webdriver-bidi/issues/8) for pausing instead of aborting, and [#35](https://github.com/WICG/agentic-webdriver-bidi/issues/35) for pause/resume):

1. **Always-available session operations.** If the operation is `session.status`, `session.end`, `session.subscribe`, `session.unsubscribe`, `session.requestAccess`, `session.revokeAccess`, or `session.changed`, allow it.
2. **`browsingContext.getTree` without `root`.** Allow the command only if an active global grant contains `browsingContext.getTree` in `commands`. Return each top-level traversable `T` that the user or the user agent decides to share in the [tab overview](#the-tab-overview), if the user agent allows its document origin. Return the child navigables of `T` only if an active grant for `T` contains `browsingContext.getTree` in `commands`, and the user agent allows it for the document origin of each child. An event for new tabs or action feedback is a separate topic ([#5](https://github.com/WICG/agentic-webdriver-bidi/issues/5)).
3. **Operations without a navigable target.** If the command or event does not target any navigable (such as `browsingContext.create`), allow it only if an active global grant contains it. These commands have one more condition:
   - `browsingContext.create` with a `userContext` parameter: require an active user-context grant for that user context. Without the parameter, the user agent creates the tab in the default user context.
   - `browser.removeUserContext`: require that this session created the user context with `browser.createUserContext`.
4. **Navigable and origin check.** For a command targeting navigable `N` with document origin `O`, or an event from `(N, O)`:
   - Let `T` be the top-level traversable of `N`.
   - Require an active grant for `T` that contains the name. This is a navigable grant for `T`, or a user-context grant for the user context of `T`.
   - Require the user agent's origin rules to allow the operation on `O` (this also covers cross-origin iframes; see [#36](https://github.com/WICG/agentic-webdriver-bidi/issues/36) and [#50](https://github.com/WICG/agentic-webdriver-bidi/issues/50)). An initial `about:blank` top-level traversable with an opaque origin (such as a tab from `browsingContext.create`) passes this check. Step 5 still checks any navigation target origin.
5. **Navigation target check.** For a navigation or redirect to target origin `T`, require the user agent's origin rules to allow `T` (the user agent may pause and ask the user for confirmation; see [U4.2](use-cases.md#u42-the-task-needs-access-to-a-new-site-in-the-same-tab) and [#8](https://github.com/WICG/agentic-webdriver-bidi/issues/8)). Otherwise block the navigation or redirect before sending the request.
6. **Subresources.** Subresource origins loaded by an allowed top-level document do not need separate origin approval, provided the session cannot run agent-authored script that sends requests to disallowed origins (see [#45](https://github.com/WICG/agentic-webdriver-bidi/issues/45)).

### Origin changes on a controlled navigable

When a controlled navigable `N` attempts or undergoes an origin change:

- **Navigation blocked before sending the request:** `N` stays on its current allowed document and the grants do not change. The user agent fails the command (or sends `session.changed` with a `reason`).
- **Navigable transitions to a disallowed origin** (for example, user navigation, an origin revocation, or manual checkout in [U9](use-cases.md#u9-the-user-completes-part-of-a-task-manually-instead-of-granting-access)): the user agent suspends each navigable grant for `N`. It sends [`session.changed`](restricted-sessions.md#sessionchanged) with the updated `grants` and a `reason`.
- **Navigable transitions to an origin with narrower allowed operations:** the user agent suspends each navigable grant for `N` that contains a disallowed command or event. Grants that contain only allowed commands and events stay active. The agent can request a new grant with the remaining commands and events. The user agent sends `session.changed` with the updated `grants` and a `reason`.
- **Navigable returns to an origin that allows the suspended grants** (for example, the tab returns from the payment site to the shop): the user agent can resume the grants. It can ask the user first. The grant ids do not change. The user agent sends `session.changed` with the updated `grants` and a `reason`.

An origin change in one tab does not change a user-context grant. The grant stays active, and the user agent sends no `session.changed`. The origin rules block the disallowed commands and events for that tab only, and the commands fail with an error. The other tabs of the user context keep their access.

## `session.requestAccess`

The agent sends `session.requestAccess` to request access. One call can request more than one grant. Each requested grant contains one set of commands and events, and applies to one navigable, to one user context, or to no navigable.

Parameters:

- `grants`: a list of requested grants. Each item has these fields:
  - `commands`: the names of the commands that the agent requests.
  - `events`: the names of the events that the agent requests.
  - `context`: an optional top-level traversable.
  - `userContext`: an optional user context. An item cannot have both a `context` and a `userContext`.
  - If `context` and `userContext` are `null` or absent, the item contains only commands and events that do not target any navigable.
- `reason`: an optional text from the agent that explains the full request. The user agent may deny a request without a `reason`.

To process `session.requestAccess`, the user agent:

1. Returns an error if the request is invalid. Examples are an empty `grants` list, an item with empty `commands` and `events` lists, a `context` that is not a top-level traversable, an item with both a `context` and a `userContext`, navigable commands other than `browsingContext.getTree` in an item without a `context` and a `userContext`, and commands without a navigable target in an item with a `context` or a `userContext`.
2. Returns an error if the `userContext` of an item is not a user context that this session created, or that a grant of the session contains. The error is the same for a user context that does not exist. Thus the agent cannot find out which other user contexts exist.
3. Returns an error if its origin rules disallow a requested command or event for the current document origin of the navigable of an item. This step does not apply to an item with a `userContext`. The user agent allows an initial `about:blank` top-level traversable with an opaque origin (such as a tab from `browsingContext.create`) in `context`. The agent can then request commands such as `browsingContext.navigate` before the [navigation target check](#checking-if-the-acl-allows-a-command-or-event) checks the destination origin.
4. Requests user or user-agent approval for any requested access that the active grants do not contain (using `params.reason` if provided). The user agent can show all items in one prompt.
5. Returns an error if the user or the user agent denies any item or any part of an item. The error can contain a reason from the user agent.
6. Adds one new grant with a new grant id to the session ACL for each item, and updates the [actuation UI](actuation-ui.md).
7. Returns `{ grants }` with the new [access grant](#the-access-control-list) objects. Each object has all fields of the grant, including its id. The objects are in the same sequence as the items in `params.grants`.

The user agent grants the full request or returns an error. An error does not change the ACL. To get a partial result, the agent sends separate requests (see [#30](https://github.com/WICG/agentic-webdriver-bidi/issues/30) for error codes).

In this example, the agent requests access to read two navigables:

```json
{
  "id": 2,
  "method": "session.requestAccess",
  "params": {
    "grants": [
      {
        "commands": ["browsingContext.getTree", "browsingContext.captureScreenshot"],
        "events": ["browsingContext.navigationCommitted"],
        "context": "A1B2C3"
      },
      {
        "commands": ["browsingContext.getTree", "browsingContext.captureScreenshot"],
        "events": ["browsingContext.navigationCommitted"],
        "context": "D4E5F6"
      }
    ],
    "reason": "Compare the two product pages that the user selected."
  }
}
```

Response:

```json
{
  "id": 2,
  "type": "success",
  "result": {
    "grants": [
      {
        "grant": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
        "source": "agent",
        "reason": "Compare the two product pages that the user selected.",
        "commands": ["browsingContext.getTree", "browsingContext.captureScreenshot"],
        "events": ["browsingContext.navigationCommitted"],
        "context": "A1B2C3",
        "userContext": null,
        "active": true
      },
      {
        "grant": "0b5f3c1e-2d4a-4e8b-9a6f-3c7d1e5b8a20",
        "source": "agent",
        "reason": "Compare the two product pages that the user selected.",
        "commands": ["browsingContext.getTree", "browsingContext.captureScreenshot"],
        "events": ["browsingContext.navigationCommitted"],
        "context": "D4E5F6",
        "userContext": null,
        "active": true
      }
    ]
  }
}
```

The result contains only the new grants. It does not contain the other grants in the ACL. The agent uses the `grant` field of each object in [`session.revokeAccess`](#sessionrevokeaccess).

In this example, the agent requests access to a command that does not target a navigable:

```json
{
  "id": 3,
  "method": "session.requestAccess",
  "params": {
    "grants": [
      {
        "commands": ["browsingContext.create"],
        "events": [],
        "context": null
      }
    ],
    "reason": "Open a new tab for the search."
  }
}
```

In this example, the agent created a user context with `browser.createUserContext`. It requests access to all tabs of this user context ([U10.1](use-cases.md#u101-the-agent-opens-new-tabs-without-asking-for-access-to-each-one)):

```json
{
  "id": 5,
  "method": "session.requestAccess",
  "params": {
    "grants": [
      {
        "commands": ["browsingContext.getTree", "browsingContext.navigate", "input.performActions"],
        "events": ["browsingContext.contextCreated", "browsingContext.navigationCommitted"],
        "userContext": "5d2f8a1c-6b3e-4f7a-9c0d-1e2f3a4b5c6d"
      }
    ],
    "reason": "Compare two hotels in tabs that are separate from your other tabs."
  }
}
```

Each call adds independent grants. Thus concurrent `session.requestAccess` calls do not overwrite each other. See [#48](https://github.com/WICG/agentic-webdriver-bidi/issues/48) for ordering of concurrent calls.

## `session.revokeAccess`

The agent sends `session.revokeAccess` to retract access. One call can revoke more than one grant. This design is similar to `session.unsubscribe` with subscription ids.

Parameters:

- `grants`: a list of grant ids.

To process `session.revokeAccess`, the user agent:

1. Removes each grant in the session ACL (active or suspended) that has an id in `grants` and has source `"agent"`. It then updates the [actuation UI](actuation-ui.md). The user agent ignores ids that match no grant, and ids of grants with source `"user"` or `"userAgent"`.
2. Returns an empty result.

The agent can revoke only grants with source `"agent"`. Only the user or the user agent can remove grants with source `"user"` or `"userAgent"`. A grant id stays valid while the grant is suspended. A grant id is not valid after the user or the user agent removes the grant.

Other grants do not change. If a different grant contains the same command for the same navigable, the agent keeps that access.

```json
{
  "id": 4,
  "method": "session.revokeAccess",
  "params": {
    "grants": [
      "7c9e6679-7425-40de-944b-e07fc1f90ae7",
      "0b5f3c1e-2d4a-4e8b-9a6f-3c7d1e5b8a20"
    ]
  }
}
```

Agents must request access only when necessary and retract it after use, especially for actuation commands that control the [actuation UI](actuation-ui.md).

## Detailed design discussion

### Commands and events are separate lists

Events can expose page data, for example console messages or URLs of navigations. Thus the ACL controls events as well as commands. Separate lists let the agent request an event without a related command.

### Subscriptions are independent of grants

A subscription selects the events that the agent wants. A grant selects the events that the agent can receive. The user agent emits an event only if both apply. This design has these advantages:

- `session.subscribe` and `session.unsubscribe` do not change. Clients use them as usual.
- The agent subscribes one time. A suspension and a later resumption of a grant do not remove the subscription.
- A grant for an event does not start events that the agent did not ask for.

### Navigable-scoped grants with user-agent origin enforcement

The [security model](security-model.md) requires restrictions by both top-level traversable and security origin:

- A global grant holds only commands and events that do not target any navigable (such as `browsingContext.create` or `browsingContext.getTree` without `root`). It never allows a command or event in a navigable. With `browsingContext.getTree`, it shows the [tab overview](#the-tab-overview).
- A grant with a navigable in `context` scopes access to one tab. It blocks access to other user tabs ([U1](use-cases.md#u1-the-agent-uses-only-the-access-that-the-task-needs), [U7](use-cases.md#u7-the-user-adds-a-specific-tab-to-the-agent-session)). The user can revoke one tab without affecting another ([U3](use-cases.md#u3-the-user-revokes-access-during-the-task)). Different grants support different access levels per tab ([U5](use-cases.md#u5-the-agent-reads-one-tab-and-acts-in-a-different-tab)), and the grants signal which tabs need [actuation UI](actuation-ui.md).
- The user agent enforces origin rules locally. It communicates origin denials through the error of `session.requestAccess`. It communicates revocations by suspending or removing grants and sending `session.changed` with a `reason`.

Keeping origin allowlists and blocklists in the user agent avoids duplicating origin policies in the protocol, avoids disclosing origin lists to the agent, and keeps the ACL format simple. All controlled tabs still share the agent context window, so navigable-scoped grants limit operations per tab rather than isolating data between controlled tabs.

### The tab overview needs a grant

A useful overview must contain tabs without a grant. This data can be private, for example the titles or URLs of the open tabs. Thus the overview needs a global grant. This design has these advantages:

- The user or the user agent approves the overview before the agent gets it. The request can contain a `reason`.
- A session without this grant gets no data about the other tabs of the user.
- An agent that starts with `browsingContext.create` does not need the overview. It gets the navigable id from the result.
- The agent does not need a new command to find tabs. It uses an existing WebDriver BiDi command.

### Independent grants with ids

Each `session.requestAccess` call adds one grant for each requested item, and `session.revokeAccess` removes grants by id. This design has these advantages:

- The agent sends only the access that it needs for the next step, not the full ACL.
- The agent retracts access for one step with one id. It does not calculate a new full ACL.
- Concurrent requests do not overwrite each other.
- The pattern is similar to `session.subscribe` and `session.unsubscribe` with subscription ids, which clients already implement.
- Grants with source `"user"` or `"userAgent"` remain independent. The agent cannot revoke them.

### `session.requestAccess` returns full grants

The result of `session.requestAccess` contains the full grant objects, not only the grant ids. This design has these advantages:

- The result has the same grant format as `session.changed`. The agent uses one data type for the two messages.
- The agent gets the fields that the user agent sets, such as `source` and `active`, without a second message.
- The agent does not copy the request parameters to build its local copy of the ACL.

### A `source` field instead of a `null` id

Each grant has an id, also the grants that the user or the user agent adds. The `source` field identifies the party that added the grant. This design has these advantages:

- The user agent and its UI identify each grant in the same way.
- The `source` field states who can remove the grant. The agent can revoke only grants with source `"agent"`.
- The grant format has no special `null` value for the id.

### Immutable grants that the user agent can suspend

A grant does not change after the user agent adds it. The user agent can only suspend, resume, or remove the grant. This design has these advantages:

- A grant always shows the request that the user or the user agent approved. The access never becomes larger than the approved request.
- The grant id stays valid during a pause or a visit to a disallowed origin. After the user agent resumes the grant, the agent revokes it with the same id.
- The user agent does not add replacement grants when it decreases access. A replacement grant has source `"userAgent"`, and the agent cannot revoke it.
- A suspended grant shows that its navigable remains part of the session.

### One navigable for each grant

A grant applies to one navigable, to one user context, or to no navigable. It does not contain a list of navigables. This design has these advantages:

- A grant stays immutable when the user or the user agent changes the access of one navigable. The user agent suspends or removes only the grants for that navigable.
- The access of the other navigables does not change. The user can revoke one tab without an effect on another tab ([U3](use-cases.md#u3-the-user-revokes-access-during-the-task)).
- The user can take control of one tab. The user agent then suspends only the grants for that tab ([U2](use-cases.md#u2-the-user-interrupts-the-agent-and-changes-the-page)).
- When a navigable closes, the user agent removes its grants. No grant contains the id of a closed navigable.
- The approval decision is simpler. A request for one navigable cannot fail because of a different navigable.

The cost is one grant id for each navigable. An agent that needs the same access in three tabs requests three grants. The `grants` lists of `session.requestAccess` and `session.revokeAccess` decrease this cost: the agent sends one call, and the user agent can show one prompt.

### User-context grants

A user-context grant gives access to all tabs of one user context ([U10](use-cases.md#u10-the-agent-has-access-to-whole-user-contexts)). The agent does not request access for each new tab. This design has these properties:

- **One scope for each grant.** A grant has a `context` or a `userContext`, not both. The check algorithm and the grant format stay simple.
- **New user context in two steps** ([U10.1](use-cases.md#u101-the-agent-opens-new-tabs-without-asking-for-access-to-each-one)). The agent creates the user context with `browser.createUserContext`, which needs a global grant. It then requests user-context grants for the new id. This is the same pattern as `browsingContext.create` and a navigable grant. The user agent can approve the second request without a prompt, because the user context is new and empty.
- **Existing user context from the user only** ([U10.2](use-cases.md#u102-the-user-gives-the-agent-access-to-an-existing-user-context)). The user selects the user context in the user agent UI. The user agent adds a grant with source `"user"` and sends `session.changed`. The agent gets the id from that grant and can then request more commands for the same id. The protocol has no command to list user contexts or to ask for a selection.
- **New tabs.** A global grant with `browsingContext.create` allows new tabs in each user context for which the session has an active user-context grant.
- **No default user context.** The agent cannot get a user-context grant for the default user context. For tabs in the default user context, the agent uses navigable grants.
- **Suspension of the full grant.** A grant is immutable, thus the user agent cannot remove one tab from a user-context grant. A pause in one tab suspends the grant for all tabs of the user context ([U2](use-cases.md#u2-the-user-interrupts-the-agent-and-changes-the-page)).
- **No suspension on origin changes.** A tab on a disallowed origin does not suspend the grant, because the other tabs must keep their access. The origin rules block that tab.
- **Removal.** The agent can remove only a user context that this session created. The user agent can also remove these user contexts when the session ends.

## Considered alternatives

### Full ACL replacement with `session.setAcl`

An earlier version of this document had one command, `session.setAcl`. Its parameter was the full ACL: a `global` entry and a `perNavigable` map from navigable id to `commands` and `events` lists. Each call replaced the session ACL. The result contained the granted ACL and a `denied` field with the entries that were not granted.

We replaced this design for the reasons in [Independent grants with ids](#independent-grants-with-ids). The partial result with `denied` was also more complex than a success or an error.

### Per-origin entries in the ACL

Earlier designs placed origins in the ACL in two ways:

- **A `perOrigin` map alongside the per-navigable access (or an `origins` list inside each entry):** This design added cross-map resolution rules, inheritance and narrowing semantics, and edge cases on temporary navigations to unlisted origins.
- **Origin maps nested under each navigable (`[navigableId][origin]`):** This design avoids cross-map ambiguity and lets an agent request a destination origin with a `reason` before navigation. It also ties the protocol to origin-or-site syntax ([#49](https://github.com/WICG/agentic-webdriver-bidi/issues/49)) and repeats command lists across `(navigable, origin)` pairs.

Keeping origin rules in the user agent and reporting denials via `session.changed` (with `reason`) and command errors keeps the protocol simple and enforces the security model.

### Generic access control with allowlists and denylists

A more general capability can contain allowlists and denylists for modules, commands, events, and parameters. This alternative has more flexibility, but it is more complex to specify and to show to a user. This proposal uses allowlists only, with grants for specific navigables or for no navigable, and in-protocol access requests.

### ACL in `session.new`

An earlier version of this document accepted an ACL as a capability in `session.new`. The result contained the granted ACL. We replaced this design because it made two methods to request access. The request in `session.new` also had no `reason` parameter, and a user prompt could delay session creation.
