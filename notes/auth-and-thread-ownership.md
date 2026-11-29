# Auth and Thread Ownership

## Diagram

```mermaid
sequenceDiagram
    participant FE as Frontend
    participant S as Agent Server
    participant AU as authenticate handler
    participant H as auth.on handlers

    FE->>S: request + Authorization: Bearer JWT
    S->>AU: verify token
    AU-->>S: user { identity, permissions }
    alt creating a thread
        S->>H: threads:create
        H->>H: user has the permission? (no: reject 403)
        H-->>S: stamp metadata.owner = user.identity<br/>+ return { owner } filter
    else reading / searching threads
        S->>H: threads:read / threads:search
        H-->>S: filter { readers contains user.identity }
    else running on a thread
        S->>H: threads:create_run
        H-->>S: filter { writers contains user.identity }
    else changing sharing / deleting
        S->>H: threads:update / threads:delete
        H-->>S: filter { owner: user.identity }
    end
    S-->>FE: only threads the caller may access
```

Two steps: **authenticate** (who are you?) then **authorize** (what may you touch?). Access is just metadata on the thread (owner, readers, writers) plus a filter on every action.

---

## What / why

An agent server holds many users' conversations. Without auth and ownership checks, anyone with a thread id can read or continue someone else's chat. Handlers make "this thread belongs to this user" enforced at the server, not in the UI.

## Core concepts

| Concept | Meaning |
|---|---|
| **Authentication** | Verify the credential (JWT) and return the user (`identity`, optional `permissions`) |
| **Authorization** | Handlers decide what that user may do with each resource |
| **Owner metadata** | `metadata.owner = user.identity` stamped when a thread is created |
| **Filter** | A handler returns a filter (e.g. `{ owner: identity }`) that scopes reads/searches/runs |
| **Resource handlers** | Specific events: `threads:create`, `threads:read`, `threads:update`, `threads:delete`, `threads:search`, `threads:create_run`, `assistants:*`, `store` |
| **Global handler** | A catch-all (`*`) as a safe default |

## Key API (Agent Server)

| Thing | Purpose |
|---|---|
| `new Auth()` (from the SDK auth module) | Create the auth object, exported from your auth file |
| `auth.authenticate(async (request) => user)` | Verify token; throw an auth error to reject |
| `auth.on("threads:create", handler)` | Stamp the owner on new threads |
| `auth.on("threads", handler)` | Resource-wide: return filters for read/update/search |
| `auth.on("*", handler)` | Default rule for everything not covered |
| `auth` path in `langgraph.json` | Tells the server where your auth file is |
| Handler args: `{ value, user }` | `value.metadata` is mutable; `user.identity` is the caller |

## Permissions in the `threads:create` handler

The create handler does three jobs, in this order:

| Job | How |
|---|---|
| 1. **Check permission** | Read the user's permissions (set by `authenticate`) and reject with a 403 error if the required one is missing |
| 2. **Stamp the owner** | Write `metadata.owner = user.identity` on the new thread |
| 3. **Return a filter** | `{ owner: user.identity }` so the creator keeps access |

| Handler return | Effect |
|---|---|
| nothing / `true` | Allow, no filter |
| `false` | Deny (403) |
| filter object | Allow, scoped to resources whose metadata matches |
| thrown 403 error | Deny with your own message |

Where permissions come from: the object your `authenticate` handler returns (for example `permissions: ["read", "write"]`) is what handlers see. Decide the names yourself (`threads:create`, `write`, ...) and check them consistently.

Handler precedence: the **most specific** handler wins. A `threads:create` handler replaces a general `threads` or global handler for creates, so it must repeat the permission check and owner stamp itself. Keep a global default that denies anything unhandled.

## Sharing a thread with multiple users

One owner, many readers and writers. Store the access lists in thread metadata and filter on them.

| Metadata key | Holds | Set by |
|---|---|---|
| `owner` | The creator's identity | `threads:create` handler (overwrite anything the client sent) |
| `readers` | List of identities that may read; **includes the owner** | `threads:create`, then the owner when sharing |
| `writers` | List of identities that may run on the thread; **includes the owner** | `threads:create`, then the owner when sharing |

| Event | Handler returns (filter) | Meaning |
|---|---|---|
| `threads:create` | `{ owner: identity }` (after the permission check and stamping `owner`, `readers`, `writers`) | Creator keeps full access |
| `threads:read`, `threads:search` | `{ readers: { $contains: identity } }` | Owner **and** shared readers can open and list the thread |
| `threads:create_run` | `{ writers: { $contains: identity } }` | Only writers can continue the conversation |
| `threads:update`, `threads:delete` | `{ owner: identity }` | Only the owner can change sharing or delete |

How sharing is done: the owner updates the thread metadata (for example adding a user id to `readers`). That request goes through `threads:update`, so only the owner passes.

Why the owner is inside the lists: a filter with several keys is a logical **AND**, so "owner **or** reader" can't be written as two keys. Put the owner in `readers` and `writers` and filter on the single list.

Filter operators: exact match (shorthand or `$eq`) and `$contains` for list membership.

## Ownership flow in practice

| Step | What happens |
|---|---|
| 1. Frontend creates the thread **explicitly** | `client.threads.create()` with the user's token |
| 2. `threads:create` handler | Writes `owner` into the thread metadata |
| 3. Frontend binds `useStream` to that `threadId` | All later calls carry the token |
| 4. Every read/run/search | Filter by `owner`, or by the `readers` / `writers` lists when threads are shared (see above) |

## Custom backend equivalent

| Concern | Do this |
|---|---|
| Authenticate | Express middleware verifies the JWT, sets `req.user` |
| Ownership and sharing | A table `thread_id → owner`, plus a members table `(thread_id, user_id, role: reader / writer)`; create the rows when the thread is made, and let only the owner edit them |
| Authorize | Check ownership on every route that takes a `thread_id` |
| Thread ids | Generate server-side or verify them; never trust the client |
| Store namespace | Use `[userId, ...]` derived from `req.user` (see the memory sheet) |

## When to use / not

| Need | Use |
|---|---|
| Multi-user app | Always: authenticate + ownership |
| Per-user thread lists | `threads:search` filtered by owner |
| Role-based rules (admin vs user) | `permissions` on the user + checks in handlers |
| Single-user local prototype | Auth can wait, but add it before sharing |

## Gotchas

- **Stamp the owner at creation.** If the thread is created implicitly, with no `threads:create` handler or without the user's token, it has no owner, and filters then hide it from everyone or expose it to everyone.
- **Create the thread explicitly before binding `useStream`,** so the create handler runs under the right user.
- **Filters are what protect you, not metadata alone.** Stamping an owner without filtering reads and runs enforces nothing.
- **Don't trust client-supplied metadata on create.** Overwrite `owner`, `readers`, and `writers` in the handler, or a client can create a thread that lists other users (or itself) with access it shouldn't have.
- **Lock sharing changes to the owner.** If readers or writers can update thread metadata, they can add themselves or others. Keep `threads:update` filtered by `owner`.
- **Filters combine with AND.** Use one list that includes the owner rather than trying to express owner OR reader.
- **Remember `threads:search`.** If it isn't filtered by `readers`, shared threads won't show up in lists (or unrelated ones will).
- **Thread metadata is readable by anyone who can read the thread.** Store user ids in the lists, not emails or secrets.
- **A `threads:create` handler with no permission check lets any authenticated user create threads.** Authentication proves who they are, not what they may do.
- **Specific handlers override general ones.** Registering `threads:create` means your `threads` handler does not run for creates; don't rely on it to stamp the owner.
- **Cover every resource.** Missing handlers for `threads:search` or `threads:create_run` leave holes; add a `*` default that denies.
- **The token must reach every call:** frontend client, `useStream` headers, and any direct SDK calls.
- **Verify JWTs properly:** signature, expiry, issuer/audience. Don't just decode.
- **Never derive identity from the request body or model output.** Only from the verified token.
- **Expired tokens mid-stream** kill the connection; plan refresh and reconnect.
- **Don't put secrets in thread metadata;** it's returned by search and read APIs.
- **Same rule for the store:** namespace memories by user identity or they leak across users.

## Recall questions

1. What's the difference between `authenticate` and the `on` handlers?
2. How is a thread tied to its owner?
3. Why create the thread before binding `useStream`?
4. What happens if you stamp owner metadata but don't return filters?
5. Where must a custom backend check ownership?
6. Where should identity come from?
7. What three jobs does a `threads:create` handler do, and what does it do if the user lacks permission?
8. If you register both a `threads` handler and a `threads:create` handler, which runs when a thread is created?
9. What filter lets a non-owner read a shared thread, and why is the owner included in that list?
10. Which event should be restricted to the owner so readers can't grant themselves access?

<details>
<summary>Answers</summary>

1. `authenticate` verifies who the caller is; `on` handlers authorize what they can do per resource.
2. A `threads:create` handler writes `metadata.owner = user.identity`.
3. So the create handler runs with the user's identity and stamps the owner before any run.
4. Nothing is enforced; other users can still read or run on the thread.
5. On every route that accepts a `thread_id`.
6. Only from the verified token (never from the body, query, or model).
7. Check permission, stamp the owner in metadata, return an owner filter; without permission it rejects with a 403 error.
8. Only the more specific `threads:create` handler.
9. `{ readers: { $contains: identity } }`; filters with several keys are AND, so the owner is put inside the same list to match too.
10. `threads:update` (and `threads:delete`), filtered by `owner`.

</details>