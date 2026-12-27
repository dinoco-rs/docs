# Watch changes

`watch` streams the inserts, updates, and deletes of a model as they commit. The changes come from the database's own log, the PostgreSQL write-ahead log (logical replication) or the MySQL binary log, never from hooks around Dinoco's methods. So a watch sees every writer: your builders, plain SQL, another service, a database console. It runs in the background, and connects again by itself when the connection is lost. To react only to what your own client writes, on any database and without setup, use [hooks](/en-us/docs/orm/orm/hooks).

```rust
use dinoco::{WatchEvent, watch};

use crate::dinoco::Account;

watch::<Account>()
    .filter(|account| account.active)
    .on_event(|event| match event {
        WatchEvent::Created(account) => println!("created {}", account.id),
        WatchEvent::Updated { before, after } => println!("{} -> {}", before.email, after.email),
        WatchEvent::Deleted(account) => println!("deleted {}", account.id),
    })
    .start(&client)
    .await?;
```

## Enable it in the schema

Declare `@@with_watch_changes` on each model to stream, and `replication_url` in its `database` block:

```dinoco
// dinoco/schema.dinoco
database Main {
    database        = "postgresql"
    database_url    = env("DATABASE_URL")
    replication_url = env("REPLICATION_DATABASE_URL")
    models_folder   = "entities"
}
```

```dinoco
// dinoco/entities/account.dinoco
model Account {
    id     String  @id @default(uuid())
    email  String
    active Boolean

    @@with_watch_changes
}
```

`replication_url` is the URL of the **replication user** watches connect as, a database user of its own that the CLI creates from the URL's user name and password. Every PostgreSQL or MySQL database with a watched model must declare it. On a model, the attribute takes no arguments.

```bash
export DATABASE_URL="postgres://app:secret@db:5432/app"
export REPLICATION_DATABASE_URL="postgres://app_replica:other-secret@db:5432/app"
```

Then run `dinoco migrate generate` (or `dinoco migrate run` when deploying). The generated `connect()` reads `REPLICATION_DATABASE_URL` when it is set, so watches use that user. With several databases, a watch connects to the database of its model. A client built by hand takes the URL with `client.with_replication_url(url)` (or `DatabaseClient::with_replication_url` for each database), and without one it connects with the primary URL, whose user then needs replication privileges itself.

## What the CLI sets up

After applying migrations, `migrate generate` and `migrate run` compare the watched models with the database and create or remove what changed, printing each change in a **Watch** section:

| | PostgreSQL | MySQL |
| --- | --- | --- |
| Per watched table | A publication `dinoco_watch_<table>` (inserts, updates, deletes) and `REPLICA IDENTITY FULL`, so updates and deletes log the whole previous row | `SELECT` on the table for the replication user |
| Replication user | A role with `LOGIN REPLICATION`, the URL's password, and `SELECT` on the watched tables | A user with `REPLICATION SLAVE, REPLICATION CLIENT` and the URL's password |

- **Adding the attribute** to a model publishes its table on the next run.
- **Removing it** from a model drops the table's publication and restores its default replica identity (PostgreSQL), or revokes its `SELECT` (MySQL).
- **Removing it from every model** also drops the replication user, as long as Dinoco created it: users Dinoco creates carry the comment `dinoco replication user`, and no other user is ever dropped.
- A setup changed by hand (a dropped publication, a different replica identity) is repaired on the next run, and a run with nothing to change prints nothing.

None of this is written to migration files: the replication user's password comes from the environment and must never be committed. Every `migrate run` brings a database in line with the schema, so a deploy sets it up like any other environment. The password is never printed.

Creating the replication user takes a privileged migration user: on PostgreSQL a superuser, or on PostgreSQL 16+ a role with `CREATEROLE` and `REPLICATION`; on MySQL `CREATE USER` and the replication privileges `WITH GRANT OPTION`. When it is missing, the command fails and prints the statements to run yourself. When `replication_url` names the same user as `database_url`, Dinoco doesn't manage that user, and only warns when it lacks `REPLICATION`.

## Server requirements

| Database | Requirement |
| --- | --- |
| PostgreSQL | 14 or newer, with `wal_level = logical` (`ALTER SYSTEM SET wal_level = logical`, then restart the server). Every running watch takes one of `max_wal_senders` and one of `max_replication_slots` (10 each by default). `replication_url` must reach PostgreSQL directly, not through PgBouncer. |
| MySQL | `log_bin` on, `binlog_format = ROW`, `binlog_row_image = FULL` and an empty `binlog_row_value_options`, the defaults of MySQL 8. |
| SQLite | Not supported: SQLite has no log to read. A SQLite database's models can't declare `@@with_watch_changes`, and starting a watch returns `WatchError::Unsupported` on a SQLite client, such as the [test ambient](/en-us/docs/orm/orm/testing). |

`migrate generate` and `migrate run` warn when a server setting is missing, and starting a watch fails with `WatchError::NotConfigured`, naming the setting, until it is fixed.

## Watch a model

`watch::<M>()` builds the watch, `on_event` sets the handler, and `start(&client)` connects and runs it in the background. Only models whose schema model declares `@@with_watch_changes` can be watched; `watch::<Bank>()` on any other model fails to compile.

```rust
pub enum WatchEvent<M> {
    Created(M),
    Updated { before: M, after: M },
    Deleted(M),
}
```

- `Created` carries the inserted row, `Deleted` the row as it was, and `Updated` both versions of the row.
- Changes arrive once their transaction commits, in commit order, and the changes of a rolled-back transaction never arrive.
- A statement that touches several rows delivers one event per row.
- Every field of the model is decoded, with the same types as a query: enums, JSON, dates, `NULL`s, and large values the update left unchanged. Relation fields are empty, as in a query without includes.
- `TRUNCATE` is not reported.

## Filter the changes

`filter` takes a closure over the row and delivers only the changes it accepts:

```rust
watch::<Account>()
    .filter(|account| account.active)
    .on_event(|event| { /* ... */ })
    .start(&client)
    .await?;
```

`Created` and `Deleted` are checked against their row. An update arrives as `Updated` when the row passes the filter **before or after** it, so a row that stops passing, or starts to, is still reported, with both versions to compare:

| Update | Delivered |
| --- | --- |
| Active before and after | `Updated` |
| Active before, inactive after | `Updated`, with `before.active == true` and `after.active == false` |
| Inactive before, active after | `Updated` |
| Inactive before and after | Nothing |

## Handlers

The handler is a closure that receives each event, and it may be async:

```rust
watch::<Account>()
    .on_event(|event| async move {
        if let WatchEvent::Updated { before, after } = event
            && before.email != after.email
        {
            CACHE.remove(&before.email).await;
        }
    })
    .start(&client)
    .await?;
```

- **No write waits for a handler.** A change is already committed when it is read, and the log keeps being read while the handler works, up to 256 changes ahead. The database keeps the rest, so a slow handler doesn't fill your memory.
- **Events are handled one at a time**, in commit order. To handle them in parallel, call `tokio::spawn` in the handler, or hand long work to a job queue ([Rekka](/en-us/docs/rekka/guide/introduction), for example).
- A handler returns nothing or a `Result`, whose `Err` stops the watch. An async one that uses `?` ends with `Ok::<(), anyhow::Error>(())`.
- A handler that panics loses that event only, and the watch goes on.
- A handler that isn't async still runs on a thread of the Tokio runtime, so it shouldn't block it: use an async handler, or `tokio::task::spawn_blocking`.

## Run in the background

`start` returns once connected: every change committed from then on arrives, and your code goes on. It gives you a `WatchHandle`:

```rust
let accounts = watch::<Account>()
    .on_event(|event| { /* ... */ })
    .start(&client)
    .await?;

// When shutting down:
accounts.stop();
accounts.join().await?;
```

- `stop()` closes the connection. The handler still gets the changes already read, and `join()` waits for it.
- Without `stop`, `join()` returns when the watch ends on its own, with the [error](#errors) that ended it. Nothing else reports it, so await it in a task to log it:

```rust
tokio::spawn(async move {
    if let Err(error) = accounts.join().await {
        eprintln!("account watch stopped: {error}");
    }
});
```

- Dropping the handle leaves the watch running, until the runtime ends.

To run a watch in place, use `.observer(&client).await` instead of `start`. It does the same, but only returns when the watch ends, which suits a task or a `tokio::select!` of your own. Drop its future to stop watching. There, a handler that panics panics in your task.

Each running watch holds one database connection; on PostgreSQL it also holds a temporary replication slot, which the server drops with the connection.

## Delivery and reconnection

A watch streams the changes committed from the moment it connects. Changes made while no watch runs are not delivered later, so a watch suits reacting to changes, refreshing caches, and pushing updates to clients, but it is no substitute for reading the table when a process starts.

When the connection is lost (a server restart, a failover, the network), the watch connects again by itself: at once, then after pauses that grow up to 10 seconds, for as long as it takes. A connection that dies without being closed is noticed after about a minute. Only the first connection isn't retried: when it fails, `start` returns the error.

What happens to the changes committed while disconnected depends on the database:

| | Changes made while disconnected |
| --- | --- |
| MySQL | Delivered, in order, none twice: the watch goes on from its last change in the binary log. They are missed only when the server has purged that part of the log, or when the address now leads to another server. |
| PostgreSQL | Missed. The temporary replication slot goes with the connection, as a permanent one would make the server keep its log for a process that may never return. |

`on_reconnect` tells you when the watch is streaming again, between the events from before and after:

```rust
watch::<Account>()
    .on_event(|event| { /* ... */ })
    .on_reconnect(|reconnect| async move {
        eprintln!("account watch reconnected after: {}", reconnect.error);
        if reconnect.missed_changes {
            CACHE.clear().await;
        }
    })
    .start(&client)
    .await?;
```

`missed_changes` is `true` whenever some change may be missing, always on PostgreSQL. If your code keeps a copy of the table, read it again there. Like the handler, `on_reconnect` may be async or not, and return a `Result`.

## Errors

| `WatchError` | When |
| --- | --- |
| `Unsupported(database)` | The client's database is SQLite. |
| `NotConfigured { table, reason }` | The server or the table is not set up, when the watch starts or connects again: a server setting, the table's publication or replica identity, the replication user's privileges, or a PgBouncer client without `replication_url`. `reason` says what to change. |
| `Decode { table }` | A streamed row could not be decoded into the model, usually because the table changed and the models were not regenerated. |
| `Database(error)` | The first connection failed, or the database sent something Dinoco could not read. A connection lost later is opened again instead. |
| `Handler(error)` | The handler returned an error. |
