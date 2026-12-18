# Access control lists

> [!NOTE]
> This document is a part of the [Agentic extensions for WebDriver BiDi](../README.md#introduction) proposal. The proposal is in incubation. All names and data shapes can change.

An access control list (ACL) defines the access of a [restricted session](restricted-sessions.md). This document describes the access levels and the allowed and acquired access of a navigable. It also describes the ACL format, the algorithm that checks whether the ACL allows a command or event, and the `session.requestAccess` and `session.revokeAccess` commands. See [Actuation UI](actuation-ui.md) for how the acquired access controls actuation UI, [Security model](security-model.md) for the security principles, and [Use cases](use-cases.md) for the user tasks behind this design.

The user agent sends the [`session.changed`](restricted-sessions.md#sessionchanged) event when the user or the user agent changes the allowed access or the ACL. It also sends the event when an approved access request raises the allowed access.

## Access levels

The access of the session to a top-level traversable (tab) has one of these levels:

- `none`: no access.
- `read`: the agent can observe the navigable without changing it. Examples are screenshots, locating nodes, and events.
- `act`: the agent can also change the navigable the way a user can. Examples are trusted input, navigation, user prompts, and closing the tab.
- `mutate`: the agent can also change the navigable in ways a user cannot. An example is agent-authored script.

The levels are ordered: `none` < `read` < `act` < `mutate`. Each level includes all lower levels. Thus a grant with level `act` also allows the `read` commands and events.

Each command and event that targets a navigable has one level. The specification defines the level, so all user agents use the same levels:

| Level | Commands | Events |
| :--- | :--- | :--- |
| `read` | `browsingContext.getTree` with `root`, `browsingContext.captureScreenshot`, `browsingContext.locateNodes` | All events in [Commands and events](commands-and-events.md#commands-and-events-in-a-restricted-session) |
| `act` | `browsingContext.close`, `browsingContext.handleUserPrompt`, `browsingContext.navigate`, `browsingContext.reload`, `browsingContext.traverseHistory`, `input.performActions`, `input.releaseActions` | None |
| `mutate` | `script.callFunction`, `script.evaluate` | None |

`browsingContext.create` and `browsingContext.getTree` without `root` do not target a navigable. They have no level. They need a [grant with `context: null`](#the-access-control-list) (see [Open question: operations without a navigable target](#open-question-operations-without-a-navigable-target)).

## Allowed and acquired access

Each top-level traversable has two access levels in a session:

- **Allowed access** is the highest level that the user or the user agent allows for the navigable. The user sets it, for example when the user shares a tab with the agent ([U7](use-cases.md#u7-the-user-adds-a-specific-tab-to-the-agent-session)). The user agent sets it from its defaults and policies. An approved `session.requestAccess` call raises it.
- **Acquired access** is the highest level of the active grants for the navigable. It is `none` if no active grant is for the navigable. The agent acquires access with [`session.requestAccess`](#sessionrequestaccess) and releases it with [`session.revokeAccess`](#sessionrevokeaccess).

Only acquired access lets the agent send commands and receive events. Allowed access does not. Allowed access only controls whether a request needs approval:

- A request at or below the allowed access of the navigable needs no approval. The user agent does not show a prompt.
- A request above the allowed access needs approval from the user or the user agent. If the request is approved, the user agent raises the allowed access to the requested level.

Allowed access shows no UI. The user agent shows [actuation UI](actuation-ui.md) and observation UI from the acquired access only. The user agent can list the shared navigables in its own settings UI.

The agent learns its allowed access from the `allowed` field of [`session.changed`](restricted-sessions.md#sessionchanged). A navigable that is not in `allowed` has allowed access `none`. A shared navigable is a top-level traversable with allowed access above `none`. A default level for all other navigables is a possible extension (see [#26](https://github.com/WICG/agentic-webdriver-bidi/issues/26)).

The user and the user agent change the allowed access as follows:

- **Raise:** for example, the user shares a tab, or the user approves a request. Existing grants do not change.
- **Lower or remove:** for example, the user stops sharing a tab ([U3](use-cases.md#u3-the-user-revokes-access-during-the-task)). The user agent removes each grant for the navigable with a level above the new allowed access. Thus the acquired access of a navigable never exceeds its allowed access.
- **New navigable:** the user agent can select the allowed access of a new navigable. Examples are a tab that the agent creates and a tab that a page opens. For a tab that the agent creates, it can allow `act`, so that the agent can navigate the tab without a prompt.
- **Closed navigable:** the navigable leaves the allowed access, and the user agent removes its grants (see [#37](https://github.com/WICG/agentic-webdriver-bidi/issues/37)).

After each of these changes, the user agent sends `session.changed`. A pause or an origin change does not change the allowed access. The user agent [suspends grants](#active-and-suspended-grants) instead.

## The access control list

The ACL is the list of the access grants of the session. The agent adds grants with [`session.requestAccess`](#sessionrequestaccess) and removes them with [`session.revokeAccess`](#sessionrevokeaccess). The user agent removes grants when the allowed access decreases or when a navigable closes. Each access grant has these fields:

- `grant`: the id of the grant. The user agent generates an id that is unique in the session.
- `reason`: the `reason` text of the `session.requestAccess` call that requested the grant, or `null`. The user agent stores this text. It can use the text to examine if the agent uses the access for the stated purpose.
- `context`: the top-level traversable (navigable) to which the grant applies, or `null`.
- `level`: the [access level](#access-levels) of the grant: `"read"`, `"act"`, or `"mutate"`. Only a grant for a navigable has this field.
- `commands`: the names of the commands that the agent can send. Only a grant with `context: null` has this field.
- `active`: `true` if the grant gives access. `false` if the user agent suspended the grant.

The value of `context` selects the scope of the grant:

- A grant with a navigable id in `context` is a grant for the navigable. It allows the commands and events at its `level` and at the lower levels in that navigable.
- A grant with `context: null` contains only commands that do not target any navigable: `browsingContext.create` and `browsingContext.getTree`. It never allows a command or event in a navigable (see [Open question: operations without a navigable target](#open-question-operations-without-a-navigable-target)).

`browsingContext.getTree` is valid in both types of grant:

- In a grant with `context: null`, it allows the command without `root`. The result is an overview of the shared navigables.
- A grant for a navigable allows the command with `root` in that navigable. It also adds the child navigables of that navigable to the result of the command without `root`.

```js
[
  {
    grant: "<grant id>",
    reason: string | null,
    context: navigableId,
    level: "read" | "act" | "mutate",
    active: boolean
  },
  {
    grant: "<grant id>",
    reason: string | null,
    context: null,
    commands: [...commandName],
    active: boolean
  }
]
```

### Active and suspended grants

A grant is active or suspended. A grant is active if `active` is `true`. A suspended grant has `active: false` and gives no access. The access of the session is the union of all active grants. Two grants can be for the same navigable. For example, the agent requests `act` to act in a tab, and `read` to continue to read the tab after it revokes the `act` grant. A command or event is allowed in a navigable if at least one active grant for the navigable has its level or a higher level.

A grant is immutable. Its id, `reason`, `context`, `level`, and `commands` do not change after the user agent adds the grant. Only the `active` state changes:

- The user agent can suspend a grant. Examples are a pause by the user ([U2](use-cases.md#u2-the-user-interrupts-the-agent-and-changes-the-page)) and a navigation to a disallowed origin ([U9](use-cases.md#u9-the-user-completes-part-of-a-task-manually-instead-of-granting-access)).
- The user agent can resume a suspended grant. The grant then gives the same access with the same id.
- The agent cannot suspend or resume a grant. The agent can revoke a suspended grant.
- A suspension applies to one grant. The other grants stay active.
- A suspension does not change the allowed access.

The user or the user agent can change the allowed access or the ACL. After each of these changes, the user agent sends [`session.changed`](restricted-sessions.md#sessionchanged) with the allowed access and all grants, active and suspended. If navigables are shared when a new session starts, the user agent sends `session.changed` with their allowed access.

Access control is a property of the session. Read operations return data only from the navigables for which an active grant in the session allows the operation. They return no data from a navigable without a grant or from a navigable with only suspended grants. Allowed access alone does not give data. The only exception is the [tab overview](#the-tab-overview) of `browsingContext.getTree` without `root`. The suspended grants indicate that the navigable remains part of the session (for example, when paused by the user in [U2](use-cases.md#u2-the-user-interrupts-the-agent-and-changes-the-page)).

Requesting a level for a navigable implicitly requests the same level for the origin that is hosted in that navigable at the time of the request. ACL requests do not implicitly request access to any other origins.

The ACL does not list origins. The user agent enforces origin restrictions locally according to the [security model](security-model.md). Its origin rules set a level limit for each origin, which is the highest level that the rules allow on that origin. They can also block single commands on an origin. Such a command fails with an error, and the grant stays active. The user agent suspends or resumes the affected grants when origin eligibility changes (see [#49](https://github.com/WICG/agentic-webdriver-bidi/issues/49) on site-level scoping and opaque origins).

Event subscriptions are independent of the grants. The agent uses `session.subscribe` and `session.unsubscribe` as usual. The user agent filters out events that the acquired access or origin rules do not allow before it emits them (see [#29](https://github.com/WICG/agentic-webdriver-bidi/issues/29) for subscriptions). A subscription to an event that no active grant allows is valid. The user agent keeps the subscription and does not emit the event. When a later grant allows the event, the user agent starts to emit it. `session.changed` needs no subscription. The user agent always sends it.

The ACL does not control these commands and events. They are always available in a restricted session:

- `session.status`
- `session.end`
- `session.subscribe`
- `session.unsubscribe`
- `session.requestAccess`
- `session.revokeAccess`
- `session.changed`

### The tab overview

`browsingContext.getTree` without `root` gives the agent an overview of the shared navigables. The agent can send it only if an active grant with `context: null` contains `browsingContext.getTree`.

With this grant, the result contains only the shared navigables, if the origin rules of the user agent allow them. A shared navigable is a top-level traversable with allowed access above `none`. The result can contain shared navigables without an active grant. For a top-level traversable without an active grant, the result contains no child navigables. This is the same result as `maxDepth: 0`.

The overview discloses data about navigables that the agent did not acquire, for example the URL of each tab. Thus the agent must request this grant, and the user or the user agent must approve it. The grant does not allow any other command in these tabs. To read a tab or to act in it, the agent requests a grant for that navigable.

The agent uses the overview to find an existing tab, for example a tab that the user shares ([U7](use-cases.md#u7-the-user-adds-a-specific-tab-to-the-agent-session)), or a new tab that a page opened ([U4.1](use-cases.md#u41-the-task-needs-access-to-a-new-tab-on-an-allowed-site)). An agent that only uses the navigables that it creates does not need this grant. `browsingContext.create` returns the id of the new navigable.

### Open question: operations without a navigable target

`browsingContext.create` and `browsingContext.getTree` without `root` do not target a navigable, so they have no level. This document keeps grants with `context: null` and a `commands` list for these two commands. The options are:

1. **No grants without a navigable.** Each grant has a `context`. `browsingContext.create` is always available, and the user agent can deny it. The user agent adds the new navigable to the allowed access. The tab overview contains only shared navigables, and the agent can acquire them without a prompt. Thus the overview needs no grant.
   - **Pros:** One grant format. All access is per navigable.
   - **Cons:** The agent gets the URLs of shared navigables without a grant and without UI. The agent cannot request tab creation in advance with a `reason`.
2. **Levels in grants with `context: null`.** A grant with level `read` allows the tab overview. A grant with level `act` also allows `browsingContext.create`.
   - **Pros:** One grant format. The levels have the same meaning for the browser as for a navigable.
   - **Cons:** Each level includes the lower levels. Thus an agent that can create tabs also gets the overview.
3. **A `commands` list in grants with `context: null`** (this document).
   - **Pros:** The access to the two commands stays separate and needs approval.
   - **Cons:** The grant format has two forms: a level for a navigable, and a list of commands without a navigable.

## Checking if the ACL allows a command or event

When the agent sends a command or the user agent prepares an event, the user agent checks the session ACL and its origin rules (see [#30](https://github.com/WICG/agentic-webdriver-bidi/issues/30) for error codes, [#8](https://github.com/WICG/agentic-webdriver-bidi/issues/8) for pausing instead of aborting, and [#35](https://github.com/WICG/agentic-webdriver-bidi/issues/35) for pause/resume):

1. **Always-available session operations.** If the operation is `session.status`, `session.end`, `session.subscribe`, `session.unsubscribe`, `session.requestAccess`, `session.revokeAccess`, or `session.changed`, allow it.
2. **`browsingContext.getTree` without `root`.** Allow the command only if an active grant with `context: null` contains `browsingContext.getTree` in `commands`. Return each shared navigable `T` in the [tab overview](#the-tab-overview), if the user agent allows its document origin. Return the child navigables of `T` only if an active grant for `T` exists, and the user agent allows it for the document origin of each child. An event for new tabs or action feedback is a separate topic ([#5](https://github.com/WICG/agentic-webdriver-bidi/issues/5)).
3. **Operations without a navigable target.** If the command does not target any navigable (such as `browsingContext.create`), allow it only if an active grant with `context: null` contains it.
4. **Navigable and origin check.** For a command targeting navigable `N` with document origin `O`, or an event from `(N, O)`:
   - Let `T` be the top-level traversable of `N`.
   - Let `L` be the [level](#access-levels) of the command or event.
   - Require an active grant for `T` with level `L` or a higher level. Thus the acquired access of `T` must be `L` or higher.
   - Require the user agent's origin rules to allow level `L` and the operation on `O` (this also covers cross-origin iframes; see [#36](https://github.com/WICG/agentic-webdriver-bidi/issues/36) and [#50](https://github.com/WICG/agentic-webdriver-bidi/issues/50)). An initial `about:blank` top-level traversable with an opaque origin (such as a tab from `browsingContext.create`) passes this check. Step 5 still checks any navigation target origin.
5. **Navigation target check.** For a navigation or redirect to target origin `T`, require the user agent's origin rules to allow `T` (the user agent may pause and ask the user for confirmation; see [U4.2](use-cases.md#u42-the-task-needs-access-to-a-new-site-in-the-same-tab) and [#8](https://github.com/WICG/agentic-webdriver-bidi/issues/8)). Otherwise block the navigation or redirect before sending the request.
6. **Subresources.** Subresource origins loaded by an allowed top-level document do not need separate origin approval, provided the session cannot run agent-authored script that sends requests to disallowed origins (see [#45](https://github.com/WICG/agentic-webdriver-bidi/issues/45)).

### Origin changes on a controlled navigable

When a controlled navigable `N` attempts or undergoes an origin change:

- **Navigation blocked before sending the request:** `N` stays on its current allowed document and the grants do not change. The user agent fails the command (or sends `session.changed` with a `reason`).
- **Navigable transitions to a disallowed origin** (for example, user navigation, an origin revocation, or manual checkout in [U9](use-cases.md#u9-the-user-completes-part-of-a-task-manually-instead-of-granting-access)): the user agent suspends each grant for `N`. It sends [`session.changed`](restricted-sessions.md#sessionchanged) with the updated `grants` and a `reason`.
- **Navigable transitions to an origin with a lower level limit:** the user agent suspends each grant for `N` with a level above the level limit of the new origin. Grants at or below the limit stay active. The agent can request a new grant at the lower level. The user agent sends `session.changed` with the updated `grants` and a `reason`.
- **Navigable returns to an origin that allows the suspended grants** (for example, the tab returns from the payment site to the shop): the user agent can resume the grants. It can ask the user first. The grant ids do not change. The user agent sends `session.changed` with the updated `grants` and a `reason`.

## `session.requestAccess`

The agent sends `session.requestAccess` to acquire access. One call can request more than one grant. Each requested grant contains one level for one navigable, or a list of commands that do not target any navigable.

Parameters:

- `grants`: a list of requested grants. Each item has these fields:
  - `context`: an optional top-level traversable. If `context` is `null` or absent, the item contains a list of commands that do not target any navigable.
  - `level`: the requested [access level](#access-levels): `"read"`, `"act"`, or `"mutate"`. An item for a navigable must have this field. An item without a navigable must not have it.
  - `commands`: the names of the requested commands. An item without a navigable must have this field. It can contain only `browsingContext.create` and `browsingContext.getTree`. An item for a navigable must not have it.
- `reason`: an optional text from the agent that explains the full request. The user agent may deny a request without a `reason`.

Two items can be for the same navigable. For example, the agent requests `act` to act in a tab, and `read` to continue to read the tab after it revokes the `act` grant.

To process `session.requestAccess`, the user agent:

1. Returns an error if the request is invalid. Examples are:
   - An empty `grants` list.
   - An item for a navigable without a valid `level`, or with `commands`.
   - An item without a navigable with a `level`, without `commands`, or with an empty `commands` list.
   - A `commands` list with commands other than `browsingContext.create` and `browsingContext.getTree`.
   - A `context` that is not a top-level traversable.
2. Returns an error if its origin rules disallow the requested level for the current document origin of the navigable of an item. The user agent allows an initial `about:blank` top-level traversable with an opaque origin (such as a tab from `browsingContext.create`) in `context`. The agent can then request `act` to use `browsingContext.navigate` before the [navigation target check](#checking-if-the-acl-allows-a-command-or-event) checks the destination origin.
3. Requests user or user-agent approval for each item above the [allowed access](#allowed-and-acquired-access) of its navigable. It also requests approval for each item without a navigable that the active grants do not contain. The approval request uses `params.reason` if provided. Items at or below the allowed access need no approval. The user agent can show all items in one prompt.
4. Returns an error if the user or the user agent denies any item or any part of an item. The error can contain a reason from the user agent.
5. For each navigable with an item above its allowed access, raises the allowed access to the highest requested level for that navigable.
6. Adds one new grant with a new grant id to the session ACL for each item, and updates the [actuation UI](actuation-ui.md).
7. Returns `{ grants }` with the new [access grant](#the-access-control-list) objects. Each object has all fields of the grant, including its id. The objects are in the same sequence as the items in `params.grants`.
8. If step 5 raised the allowed access of a navigable, sends [`session.changed`](restricted-sessions.md#sessionchanged) after the result. The event contains the new allowed access and all grants, including the new grants.

The user agent grants the full request or returns an error. An error does not change the ACL or the allowed access. To get a partial result, the agent sends separate requests (see [#30](https://github.com/WICG/agentic-webdriver-bidi/issues/30) for error codes).

In this example, the agent requests access to read two navigables that the user did not share:

```json
{
  "id": 2,
  "method": "session.requestAccess",
  "params": {
    "grants": [
      {
        "context": "A1B2C3",
        "level": "read"
      },
      {
        "context": "D4E5F6",
        "level": "read"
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
        "reason": "Compare the two product pages that the user selected.",
        "context": "A1B2C3",
        "level": "read",
        "active": true
      },
      {
        "grant": "0b5f3c1e-2d4a-4e8b-9a6f-3c7d1e5b8a20",
        "reason": "Compare the two product pages that the user selected.",
        "context": "D4E5F6",
        "level": "read",
        "active": true
      }
    ]
  }
}
```

The result contains only the new grants. It does not contain the other grants in the ACL. The agent uses the `grant` field of each object in [`session.revokeAccess`](#sessionrevokeaccess).

The user approved the request, so the user agent raised the allowed access of the two navigables. After the result, the user agent sends `session.changed`:

```json
{
  "type": "event",
  "method": "session.changed",
  "params": {
    "allowed": [
      {
        "context": "A1B2C3",
        "level": "read"
      },
      {
        "context": "D4E5F6",
        "level": "read"
      }
    ],
    "grants": [
      {
        "grant": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
        "reason": "Compare the two product pages that the user selected.",
        "context": "A1B2C3",
        "level": "read",
        "active": true
      },
      {
        "grant": "0b5f3c1e-2d4a-4e8b-9a6f-3c7d1e5b8a20",
        "reason": "Compare the two product pages that the user selected.",
        "context": "D4E5F6",
        "level": "read",
        "active": true
      }
    ]
  }
}
```

In this example, the agent requests access to a command that does not target a navigable:

```json
{
  "id": 3,
  "method": "session.requestAccess",
  "params": {
    "grants": [
      {
        "context": null,
        "commands": ["browsingContext.create"]
      }
    ],
    "reason": "Open a new tab for the search."
  }
}
```

Each call adds independent grants. Thus concurrent `session.requestAccess` calls do not overwrite each other, also for the same navigable. See [#48](https://github.com/WICG/agentic-webdriver-bidi/issues/48) for ordering of concurrent calls.

## `session.revokeAccess`

The agent sends `session.revokeAccess` to release access. One call can revoke more than one grant. This design is similar to `session.unsubscribe` with subscription ids.

Parameters:

- `grants`: a list of grant ids.

To process `session.revokeAccess`, the user agent:

1. Removes each grant in the session ACL (active or suspended) that has an id in `grants`. It then updates the [actuation UI](actuation-ui.md). The user agent ignores ids that match no grant.
2. Returns an empty result.

`session.revokeAccess` does not change the allowed access. Thus the agent can acquire the same access again without a prompt. The user agent does not send `session.changed` for this command. A grant id stays valid while the grant is suspended. A grant id is not valid after the user agent removes the grant.

Other grants do not change. If a different active grant for the same navigable has the same level or a higher level, the agent keeps that access.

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

Agents must request access only when necessary and release it after use, especially the `act` and `mutate` levels, which control the [actuation UI](actuation-ui.md). The release does not change the allowed access. Thus the agent can release access after each step and acquire it again without a prompt.

## Detailed design discussion

### Access levels instead of command lists

A grant for a navigable has one level. It does not list commands and events. This design has these advantages:

- The user agent can show a request in words that a user understands: read the tab, act in the tab, or run script in the tab.
- The agent does not need the names of commands and events to request access. An agent harness maps its tools to levels (see [Agent prompt example](agent-prompt-example.md)).
- The levels match the UI. `read` can show observation UI. `act` and `mutate` show [actuation UI](actuation-ui.md).
- The user agent compares a request with the allowed access in one step.
- The specification defines the level of each command and event. Thus all user agents use the same boundaries between the levels. Different boundaries in different browsers are the main risk of named presets in [#26](https://github.com/WICG/agentic-webdriver-bidi/issues/26).

The cost is less precise access. An agent that needs only screenshots gets all `read` commands and events. A grant also allows the commands that the specification adds to its level later. The user agent can still block single commands with its origin rules.

### Each level includes the lower levels

The levels are ordered, and each level includes the lower levels. This design has these advantages:

- The levels match the risk. Script can read and change the page. Input and navigation have no use if the agent cannot see the result.
- The acquired access of a navigable is one level: the highest level of its active grants. The user agent shows one UI state for each navigable.
- The agent can hold an `act` grant and a `read` grant for one tab. When it revokes the `act` grant, the tab changes from actuation UI to observation UI.

### Events need read access

Events can expose page data, for example console messages or URLs of navigations. Thus all events from a navigable need `read` access to the navigable. The agent cannot receive events from a navigable that it did not acquire.

### Separate allowed and acquired access

The access to a navigable has two levels: allowed access and acquired access. This design has these advantages:

- The user can share a tab before the agent uses it, for example when the session starts ([U7](use-cases.md#u7-the-user-adds-a-specific-tab-to-the-agent-session)). The tab shows no actuation UI until the agent acquires access.
- The actuation UI shows the access that the agent acquired, not the access that the user allows. The user agent shows the UI before the first action, and removes it when the agent releases the access. It does not guess from the commands.
- The agent can release access after each step and acquire it again without a prompt. Thus the agent has no reason to keep access longer than necessary.
- The agent gives a reason for each acquisition. The user agent stores the reason with the grant.
- The agent knows which navigables the user shared, and at which level. It does not send requests to find out.

### Subscriptions are independent of grants

A subscription selects the events that the agent wants. The acquired access selects the events that the agent can receive. The user agent emits an event only if both apply. This design has these advantages:

- `session.subscribe` and `session.unsubscribe` do not change. Clients use them as usual.
- The agent subscribes one time. A suspension and a later resumption of a grant do not remove the subscription.
- A grant does not start events that the agent did not ask for.

### Navigable-scoped grants with user-agent origin enforcement

The [security model](security-model.md) requires restrictions by both top-level traversable and security origin:

- A grant with `context: null` holds only commands that do not target any navigable (`browsingContext.create` or `browsingContext.getTree` without `root`). It never allows a command or event in a navigable. With `browsingContext.getTree`, it shows the [tab overview](#the-tab-overview).
- A grant with a navigable in `context` scopes access to one tab. It blocks access to other user tabs ([U1](use-cases.md#u1-the-agent-uses-only-the-access-that-the-task-needs), [U7](use-cases.md#u7-the-user-adds-a-specific-tab-to-the-agent-session)). The user can revoke one tab without affecting another ([U3](use-cases.md#u3-the-user-revokes-access-during-the-task)). Different grants give different levels per tab ([U5](use-cases.md#u5-the-agent-reads-one-tab-and-acts-in-a-different-tab)), and the levels of the grants signal which tabs need [actuation UI](actuation-ui.md).
- The user agent enforces origin rules locally. It communicates origin denials through the error of `session.requestAccess`. It communicates revocations by suspending or removing grants and sending `session.changed` with a `reason`.

Keeping origin allowlists and blocklists in the user agent avoids duplicating origin policies in the protocol, avoids disclosing origin lists to the agent, and keeps the ACL format simple. All controlled tabs still share the agent context window, so navigable-scoped grants limit operations per tab rather than isolating data between controlled tabs.

### The tab overview needs a grant

A useful overview must contain tabs that the agent did not acquire. This data can be private, for example the titles or URLs of the open tabs. Thus the overview needs a grant with `context: null` (see [Open question: operations without a navigable target](#open-question-operations-without-a-navigable-target)). This design has these advantages:

- The user or the user agent approves the overview before the agent gets it. The request can contain a `reason`.
- A session without this grant gets no data about the other tabs of the user.
- An agent that starts with `browsingContext.create` does not need the overview. It gets the navigable id from the result.
- The agent does not need a new command to find tabs. It uses an existing WebDriver BiDi command.

### Independent grants with ids

Each `session.requestAccess` call adds one grant for each requested item, and `session.revokeAccess` removes grants by id. This design has these advantages:

- The agent sends only the access that it needs for the next step, not the full ACL.
- The agent releases access for one step with one id. It does not calculate a new full ACL.
- Concurrent requests do not overwrite each other, also for the same navigable.
- The pattern is similar to `session.subscribe` and `session.unsubscribe` with subscription ids, which clients already implement.

### `session.requestAccess` returns full grants

The result of `session.requestAccess` contains the full grant objects, not only the grant ids. This design has these advantages:

- The result has the same grant format as `session.changed`. The agent uses one data type for the two messages.
- The agent gets the fields that the user agent sets, such as `grant` and `active`, without a second message.
- The agent does not copy the request parameters to build its local copy of the ACL.

### Immutable grants that the user agent can suspend

A grant does not change after the user agent adds it. The user agent can only suspend, resume, or remove the grant. This design has these advantages:

- A grant always shows the request that the user or the user agent approved. The access never becomes larger than the approved request.
- The grant id stays valid during a pause or a visit to a disallowed origin. After the user agent resumes the grant, the agent revokes it with the same id.
- The user agent does not add replacement grants when it decreases access. It removes the grants above the new allowed access. The agent can then request a grant at a lower level without a prompt.
- A suspended grant shows that its navigable remains part of the session.

### One navigable for each grant

A grant applies to one navigable or to no navigable. It does not contain a list of navigables. This design has these advantages:

- A grant stays immutable when the user or the user agent changes the access of one navigable. The user agent suspends or removes only the grants for that navigable.
- The access of the other navigables does not change. The user can revoke one tab without an effect on another tab ([U3](use-cases.md#u3-the-user-revokes-access-during-the-task)).
- The user can take control of one tab. The user agent then suspends only the grants for that tab ([U2](use-cases.md#u2-the-user-interrupts-the-agent-and-changes-the-page)).
- When a navigable closes, the user agent removes its grants. No grant contains the id of a closed navigable.
- The approval decision is simpler. A request for one navigable cannot fail because of a different navigable.

The cost is one grant id for each navigable. An agent that needs the same access in three tabs requests three grants. The `grants` lists of `session.requestAccess` and `session.revokeAccess` decrease this cost: the agent sends one call, and the user agent can show one prompt.

This document does not add grants for user contexts ([U10](use-cases.md#u10-the-agent-has-access-to-whole-user-contexts)). A future `userContext` field can add them. A grant then has `context` or `userContext`, not both. The user can pause such a grant only for the full user context.

## Considered alternatives

### Command and event lists in grants

An earlier version of this document had `commands` and `events` lists in each grant for a navigable. The agent requested the exact commands and events that it needed. This design gave more precise access, but it had these problems:

- The user agent had to show a list of command names to a user, or translate the list into words that a user understands.
- Each agent had to map its tools to the names of commands and events.
- The actuation UI depended on a separate list of actuation commands.
- With allowed access, a comparison of a request with the allowed access needs set operations on lists.

The levels act as named presets ([#26](https://github.com/WICG/agentic-webdriver-bidi/issues/26)). The specification defines them, so their boundaries are the same in all user agents.

### Allowed access that permits commands

Allowed access could permit the commands up to its level, with no acquisition. Then the user agent cannot know when the agent starts and stops to use a tab. It must show UI on each shared tab, or guess from the commands. A guess shows the UI late, and the UI can flicker between two actions (see [Actuation UI](actuation-ui.md#the-acl-is-the-signal-for-actuation-ui)). With acquisition, the agent tells the user agent its intent and a reason before the first command.

### Grants from the user or the user agent

An earlier version of this document had a `source` field in each grant. The user and the user agent added grants with source `"user"` or `"userAgent"`, and the agent could not revoke them. A grant from the user with an actuation command showed actuation UI also when the agent did not use the tab. The agent could not remove that UI. Now the user and the user agent change only the allowed access, and each grant comes from the agent.

### Full ACL replacement with `session.setAcl`

An earlier version of this document had one command, `session.setAcl`. Its parameter was the full ACL: a `global` entry and a `perNavigable` map from navigable id to `commands` and `events` lists. Each call replaced the session ACL. The result contained the granted ACL and a `denied` field with the entries that were not granted.

We replaced this design for the reasons in [Independent grants with ids](#independent-grants-with-ids). The partial result with `denied` was also more complex than a success or an error.

### Per-origin entries in the ACL

Earlier designs placed origins in the ACL in two ways:

- **A `perOrigin` map alongside the per-navigable access (or an `origins` list inside each entry):** This design added cross-map resolution rules, inheritance and narrowing semantics, and edge cases on temporary navigations to unlisted origins.
- **Origin maps nested under each navigable (`[navigableId][origin]`):** This design avoids cross-map ambiguity and lets an agent request a destination origin with a `reason` before navigation. It also ties the protocol to origin-or-site syntax ([#49](https://github.com/WICG/agentic-webdriver-bidi/issues/49)) and repeats command lists across `(navigable, origin)` pairs.

Keeping origin rules in the user agent and reporting denials via `session.changed` (with `reason`) and command errors keeps the protocol simple and enforces the security model.

### Generic access control with allowlists and denylists

A more general capability can contain allowlists and denylists for modules, commands, events, and parameters. This alternative has more flexibility, but it is more complex to specify and to show to a user. This proposal uses access levels for specific navigables, a small allowlist of commands without a navigable, and in-protocol access requests.

### ACL in `session.new`

An earlier version of this document accepted an ACL as a capability in `session.new`. The result contained the granted ACL. We replaced this design because it made two methods to request access. The request in `session.new` also had no `reason` parameter, and a user prompt could delay session creation.
