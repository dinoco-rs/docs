# Multiple databases

A workspace with `with_multi_database true` runs several databases from one client. Each model belongs to the database whose models folder declares it, and every query goes there on its own: the code doesn't name a database to read a user or write an invoice. Each database can also have a fallback that takes over when it can't be reached.

```dinoco
database Main {
    database      = "postgresql"
    database_url  = env("MAIN_DATABASE_URL")
    prefix        = "main"
    models_folder = "entities/main"

    fallback MainStandby
}

database MainStandby {
    database     = "postgresql"
    database_url = env("MAIN_STANDBY_URL")
}

database Billing {
    database      = "postgresql"
    database_url  = env("BILLING_DATABASE_URL")
    prefix        = "billing"
    models_folder = "entities/billing"
}

workspace {
    prod {
        with_multi_database true
        databases [Main, Billing]
    }
}
```

See [Configuration](/en-us/docs/orm/guide/configuration) for every key of a `database` block.

## Routing by model

`dinoco::connect()` connects every database of the workspace (and their fallbacks and replicas) into one `DinocoClient`. The generated models record their database, so the same `&client` works for all of them:

```rust
let client = dinoco::connect().await?;

let user = dinoco::find_first::<MainUser>()
    .where_(|x| x.email.eq("ana@example.com"))
    .execute(&client)
    .await?;

dinoco::insert_into::<BillingInvoice>()
    .values(BillingInvoice { id: 1, total: 990 })
    .execute(&client)
    .await?;
```

A builder picks its database once, so its includes, its count, and its nested writes run on the same database. Models of different databases never relate to each other: each folder is its own scope, so a relation can't point to another database's model.

## Model names and prefixes

In a workspace with several databases, every model and enum is generated with its database's `prefix` in front, in PascalCase: with `prefix = "billing"`, `Invoice` becomes `BillingInvoice` and `InvoiceStatus` becomes `BillingInvoiceStatus`. The prefix keeps two databases' `User` models apart in Rust.

- Only Rust names change. Tables, columns, and enum values in the database keep the names of the schema.
- A workspace with one database ignores `prefix`: its models keep their names, so the same folder generates `User` in `dev` and `MainUser` in a multi-database `prod`.
- Two databases that would generate the same name with different definitions are an error that asks for a `prefix`.
- Code transforms see the prefixed names.

## Shared models

A model that several databases of the workspace declare the same way (same fields, same attributes) is generated once, in `dinoco/models/shared/`, without a prefix. It's how a table that every database has, such as an audit log, keeps one type:

- **Reads try each database in turn**, in the order of `databases [...]`. `find_first` moves to the next database when the current one has no row or can't be reached. `find_many` returns the rows of the first database that has any. `count`, `exists`, and aggregates move on only when a database can't be reached.
- **Writes run on the first database** of the list that declares the model, and so do its reads and writes inside a [transaction](#transactions-across-databases).
- A model that two databases declare differently isn't shared: each database generates its own, prefixed.

```rust
// Searched in Main, then in Billing.
let entry = dinoco::find_first::<AuditLog>()
    .where_(|x| x.message.eq("invoice paid"))
    .execute(&client)
    .await?;
```

## Fallback

A database with `fallback` has a second database ready to take over. A query moves to it only when its database **can't be reached**: the server is down or unreachable, the connection dropped or timed out, or the pool had no connection to give. An error of the query itself, such as a unique violation, a foreign key failure, or a syntax error, never moves.

The fallback receives the same migrations as its primary, so it has the same tables. Keeping its data in sync (through replication, for example) is up to the database setup.

### Automatic fallback

`enable_fallback_automatic()` lets every query of the client move:

```rust
let client = dinoco::connect().await?;
client.enable_fallback_automatic();
```

It takes `&self`, so a client shared across the application can turn it on or off at any time. `disable_fallback_automatic()` stops it, and `is_fallback_automatic()` tells whether it's on.

### One query

Without automatic fallback, a query opts in with `.with_fallback()`:

```rust
let users = dinoco::find_many::<MainUser>()
    .with_fallback()
    .execute(&client)
    .await?;

dinoco::insert_into::<MainUser>()
    .values(user)
    .with_fallback()
    .execute(&client)
    .await?;
```

`.with_fallback()` exists on `find_first`, `find_many`, `count`, `exists`, `insert_into`, `insert_many`, `update`, `update_many`, `delete`, `delete_many`, and `find_and_update`, reads and writes alike.

### When the primary is down at startup

PostgreSQL connected directly opens its pool when the application starts, so an unreachable server makes `connect()` fail. A database with a fallback, and the fallback itself, are the exception: when they can't be reached at startup, their pool is created unconnected and connects on first use, and queries allowed to move go to the fallback until the primary is back. PgBouncer and MySQL connect on first use anyway.

## Transactions across databases

`dinoco::transaction(&client, |tx| ...)` covers every database the closure touches. Each query runs on its model's database, and each database's transaction begins at the closure's first query there:

```rust
dinoco::transaction(&client, |tx| async move {
    // Main
    dinoco::insert_into::<DinocoUser>().values(user).execute(tx).await?;
    // Billing
    dinoco::insert_into::<BillingInvoice>().values(invoice).execute(tx).await?;
    Ok(())
})
.await?;
```

When the closure returns `Ok`, Dinoco commits the databases it touched in two phases:

1. Each database prepares its part: `PREPARE TRANSACTION` on PostgreSQL, `XA PREPARE` on MySQL. From then on the database keeps the part, even if the connection drops, until it is committed or rolled back. If a database can't prepare, every database rolls back and the result is `TransactionError::Prepare`.
2. Once every database is prepared, each one commits: `COMMIT PREPARED`, `XA COMMIT`.

When the closure returns `Err`, or the transaction is dropped before it finishes (a timeout, a cancelled task), every database it touched rolls back.

- A closure that touches one database commits it like any other transaction, with no prepare step and nothing to configure.
- Reads in the closure see its uncommitted writes on each database. A model several databases declare reads and writes its first database there.
- Once the first database commits, the commit runs to the end even if the caller stops waiting.
- With automatic fallback on, beginning a database's transaction moves to its fallback when the database can't be reached. Once a database's transaction ran a statement, it stays on that database.
- A database that fails to begin fails the query that needed it. When the closure then returns that error, the result is `TransactionError::Begin`.

### What each database needs

- **PostgreSQL** prepares only when `max_prepared_transactions` is above `0`, and its default is `0`. Set it at least as high as the number of transactions you run at once, for example equal to `max_connections`, and restart the server. Without it, a transaction that touches PostgreSQL and another database fails with `TransactionError::Prepare` and rolls back.
- **MySQL** uses XA transactions, which InnoDB supports with no setting.
- **SQLite** can't prepare. Dinoco commits it after the other databases prepared and before they commit, so its commit decides: if it fails, the others roll back. With two SQLite databases in one transaction, the second commits after the first, and a failure there leaves the first one committed.

### A commit that fails halfway

After the first database committed, a database that fails to commit doesn't undo the others. When its connection broke, Dinoco commits it again on a fresh connection. If that fails too, the result is `TransactionError::PartialCommit`:

```rust
match dinoco::transaction(&client, |tx| async move { /* ... */ Ok(()) }).await {
    Err(dinoco::TransactionError::PartialCommit { committed, pending, source }) => {
        // committed: ["Main"]
        // pending: [PendingCommit { database: "Billing", prepared_id: Some("dinoco-…-1") }]
        eprintln!("committed on {committed:?}, pending: {pending:?}: {source}");
    }
    other => other?,
}
```

A prepared part keeps its row locks until it is finished. Finish it by hand once its database is back: on PostgreSQL, `SELECT gid FROM pg_prepared_xacts` lists the waiting parts and `COMMIT PREPARED 'id'` commits one; on MySQL, `XA RECOVER` lists them and `XA COMMIT 'id'` commits one. A SQLite part has no `prepared_id`: it rolled back.

## Pools and logging per database

`connect()` returns a builder. Sizes set on it apply to every database connected to PostgreSQL directly, and `.database(...)` gives one database a pool of its own:

```rust
use crate::dinoco::Database;

let client = dinoco::connect()
    .max_connections(20)
    .database(Database::Billing, |pool| pool.min_connections(5).max_connections(50))
    .with_logger(true)
    .await?;
```

A database's fallback uses the same pool sizes as the database. See [Connection pool and query logging](/en-us/docs/orm/guide/configuration#connection-pool-and-query-logging).

## Limits

- Fallback covers connection failures only. A database that answers with an error is not "down".
- Moving to the fallback doesn't move data: reads on the fallback see what it has.
- A transaction across databases is atomic on PostgreSQL and MySQL, through a two-phase commit, except when a database fails to commit after another one did (see [A commit that fails halfway](#a-commit-that-fails-halfway)). Two SQLite databases in one transaction aren't.
- `find_many` with a count on a shared model reads both the rows and the count from one database, the first that answers.
- [Watches](/en-us/docs/orm/orm/watch) follow their model's database, and always connect to the primary.
