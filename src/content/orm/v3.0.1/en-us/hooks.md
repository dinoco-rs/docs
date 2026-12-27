# Hooks

A hook runs your code for every row a client inserts, updates, or deletes. It gives you the same events as [`watch`](/en-us/docs/orm/orm/watch), but locally: Dinoco reports what goes through that client's own builders instead of reading the database log. So it works on every database, SQLite included, and needs no attribute in the schema, no replication user, and no server setting.

```rust
use dinoco::{HookEvent, hook};

use crate::dinoco::Account;

let client = crate::dinoco::connect().await?;

hook::<Account>()
    .on_event(|event| match event {
        HookEvent::Created(account) => println!("created {}", account.id),
        HookEvent::Updated { before, after } => println!("{} -> {}", before.email, after.email),
        HookEvent::Deleted(account) => println!("deleted {}", account.id),
    })
    .start(&client)
    .await;
```

`start` installs the hook and returns right away. From then on, every write of `client` on `Account` reaches the handler, for as long as the client lives. The handler runs in the background: [no write waits for it](#handlers).

## Events

```rust
pub enum HookEvent<M> {
    Created(M),
    Updated { before: M, after: M },
    Deleted(M),
}
```

- `Created` carries the inserted row, with the ids and defaults it was stored with. `Deleted` carries the row as it was, and `Updated` both versions of it.
- A write that touches several rows delivers one event per row, and one that touches none delivers nothing.
- Every field of the model is there, whatever the write asked for: `.returning::<S>()` and `.pluck(...)` still return only their own columns. Relation fields are empty, as in a query without includes.

Every write builder is covered, on the client or inside a [transaction](#transactions):

| Write | Events |
| --- | --- |
| `insert_into`, `insert_many` | `Created` per row. Rows of a nested relation are events of their own model |
| `.on_conflict_do_update(...)` | `Updated` for a row that already existed, `Created` for a new one |
| `.on_conflict_do_nothing(...)` | `Created` for the rows inserted, nothing for the skipped ones |
| `update`, `update_many`, `find_and_update` | `Updated` per row that matched, even when its values stay the same |
| `delete`, `delete_many` | `Deleted` per row |

A write that fails delivers nothing.

## Hook several models at once

`hooks()` takes one handler per model and installs them together. `Table`, which `dinoco models generate` writes in `dinoco/mod.rs`, names each model's table:

```rust
use dinoco::{HookEvent, hooks};

use crate::dinoco::Table;

hooks()
    .observer(Table::Account, |event| match event {
        HookEvent::Created(account) => println!("created {}", account.email),
        HookEvent::Updated { before, after } => println!("{} -> {}", before.email, after.email),
        HookEvent::Deleted(account) => println!("deleted {}", account.email),
    })
    .observer(Table::User, |event| {
        if let HookEvent::Created(user) = event {
            println!("welcome, {}", user.name);
        }
    })
    .start(&client)
    .await;
```

Each handler receives the events of its own model, so `account` above is an `Account` and `user` a `User`. With [several databases](/en-us/docs/orm/orm/multiple-databases), `Table` names every model as it was generated (`Table::BillingInvoice`). When a model or enum of yours is itself called `Table`, the generated one is `DinocoTable`.

A model can have any number of hooks, each with its own copy of the event. Hooks from different `start` calls run independently, so a slow one doesn't hold back the others.

## Filter the changes

`filter` takes a closure over the row and hands over only the changes it accepts:

```rust
hook::<Account>()
    .filter(|account| account.active)
    .on_event(|event| { /* ... */ })
    .start(&client)
    .await;
```

It works as in `watch`: `Created` and `Deleted` are checked against their row, and an update arrives when the row passes **before or after** it, so a row that stops passing is still reported, with both versions to compare.

## Handlers

A handler may be async:

```rust
hook::<Account>()
    .on_event(|event| async move {
        if let HookEvent::Updated { before, after } = event
            && before.email != after.email
        {
            CACHE.remove(&before.email).await;
        }
    })
    .start(&client)
    .await;
```

- **A write never waits for a handler.** Each `start` spawns a task with a queue of its own. A write leaves its events in the queue once committed and returns; the task hands them to the handler.
- **Events are handled one at a time**, in the order the writes finished. `hooks()` keeps that order across its models. Two writes running at the same time may arrive in either order. To handle events in parallel, call `tokio::spawn` in the handler.
- The queue has no size limit. If writes keep outpacing the handler, it grows in memory: hand long work to a job queue ([Rekka](/en-us/docs/rekka/guide/introduction), for example).
- A handler that isn't async still runs on a thread of the Tokio runtime, so it shouldn't block it: use an async handler, or `tokio::task::spawn_blocking`.
- **A handler returns nothing**, and one that returns a `Result` doesn't compile: the row is already written, so there is no one to give the error to. Handle it inside the handler.
- A handler that panics loses that event only. The write stays committed, and the next events are still handled.

### Wait for the handlers

`start` returns a `HookHandle`. When your code does need what a handler did, `flush` waits until every event of the writes that already returned is handled:

```rust
let handle = hook::<Account>().on_event(|event| { /* ... */ }).start(&client).await;

insert_into::<Account>().values(&account).execute(&client).await?;
handle.flush().await;
// The handler is done with `Created(account)`.
```

Use it in tests, and before your process exits: events still in the queue when the runtime stops are lost, and so they are in a crash. Work that can't be lost belongs in the same transaction as the write, such as a row in an outbox table.

`flush` doesn't cover what the handlers write themselves, whose events join the end of the queue. Don't await it inside its own handler: it would wait for itself forever.

### Write from a handler

A handler can use the client: the change it reacts to is committed, and holds no connection or lock. The client owns its hooks, so give them a `Weak` reference; an `Arc` would keep the client alive forever:

```rust
use std::sync::Arc;

let client = Arc::new(crate::dinoco::connect().await?);
let weak = Arc::downgrade(&client);

hook::<Account>()
    .on_event(move |event| {
        let client = weak.upgrade();
        async move {
            let (Some(client), HookEvent::Deleted(account)) = (client, event) else { return };
            let entry = AuditLog::new(format!("account {} deleted", account.id));
            if let Err(error) = insert_into::<AuditLog>().values(entry).execute(&client).await {
                eprintln!("audit log: {error}");
            }
        }
    })
    .start(&client)
    .await;
```

`upgrade` returns `None` when the client was dropped before the handler got to the event.

This write is a new one, after the first: when it fails, the first stays. It also reaches the hooks of its own model, so a handler that always writes to the model it observes keeps triggering itself.

### Stop a hook

Dropping the `HookHandle` changes nothing. `stop` removes what that `start` installed and leaves the client's other hooks:

```rust
let handle = hook::<Account>().on_event(|event| { /* ... */ }).start(&client).await;

// ...

handle.stop();
```

Events already in the queue are still handled. A transaction still open when `stop` is called isn't reported.

## Transactions

Events are only handed over after the commit. The writes of a [transaction](/en-us/docs/orm/orm/transactions) keep theirs until it commits, then queue them in the order the closure wrote them. `transaction(...)` doesn't wait for the handlers either. A rollback discards the events:

```rust
transaction(&client, |tx| async move {
    insert_into::<Account>().values(&account).execute(tx).await?;
    delete::<Session>().where_(|x| x.account_id.eq(&account.id)).execute(tx).await?;
    // No event was delivered yet.
    Ok(())
})
.await?;
// Committed: the handlers receive `Created(account)`, then a `Deleted` per session.
```

In a transaction [across databases](/en-us/docs/orm/orm/multiple-databases#transactions-across-databases) that ends in `TransactionError::PartialCommit`, only the events of the databases that committed are delivered. A transaction already open when the client's first hook starts isn't observed.

## What it costs

Models without hooks pay nothing: their writes run as before, down to the SQL. On a model with hooks, the write doesn't wait for the handlers, but it does read the rows it reports, in its own transaction:

| Write | PostgreSQL and SQLite | MySQL |
| --- | --- | --- |
| Insert | One statement, which returns the rows (`RETURNING`) | The insert, then a read by primary key |
| Delete | One statement, which returns the rows | The rows are read and locked, then deleted |
| Update | The rows are read and locked, updated, and read again | The same |
| `on_conflict_do_update` | The colliding rows are read and locked first | The same, and the rows are read again |

The locks (`SELECT ... FOR UPDATE`) keep another connection from changing a row between the read and the write, so `before` is always the version the update replaced. An update of many rows brings them all into memory, twice; for a bulk update nobody needs to hear about, use a client without hooks or [plain SQL](#what-hooks-don-t-see).

## What hooks don't see

A hook sees the builders of the client it was installed on, and nothing else:

- Other clients, processes, and database consoles, and SQL run on the adapter through `client.databases()`. Each instance of your service only sees its own writes.
- Rows the database changes on its own: `ON DELETE CASCADE`, `SET NULL`, and triggers.
- The links of an implicit many-to-many (`.connect(...)`, `.disconnect(...)`), whose table has no model.
- Which of two connections created a row, when both `on_conflict_do_update` the same new key at the same instant: both may report `Created`.
- A write whose future was dropped before it finished (a timeout, `tokio::select!`): it may commit without delivering its events.

To see every change, whoever makes it, use [`watch`](/en-us/docs/orm/orm/watch).

## Hooks, watch, or test methods

| | `hook` / `hooks` | [`watch`](/en-us/docs/orm/orm/watch) | [`setup_test_methods`](/en-us/docs/orm/orm/testing#observe-queries-per-model) |
| --- | --- | --- | --- |
| Sees | Writes of this client | Every writer | Queries of this client, finds included |
| Reads from | The builders | The database log | The builders |
| Receives | Whole rows, before and after | Whole rows, before and after | Inserted rows or a count, the SQL, and the error |
| Databases | All | PostgreSQL and MySQL | All |
| Setup | None | `@@with_watch_changes`, a replication user, server settings | None |
| Runs | In the background, once the write commits | In the background, as the log is read | As each query ends, committed or not |
| Made for | Reacting to your own writes: caches, notifications, audit | Reacting to anyone's writes | Tests |

They can all be installed on one client. Hooks also run on a [test ambient](/en-us/docs/orm/orm/testing), so tests can cover what your handlers do: call [`flush`](#wait-for-the-handlers) before checking it.
