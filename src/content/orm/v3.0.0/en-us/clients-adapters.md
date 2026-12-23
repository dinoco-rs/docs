# Clients and adapters

A `DinocoClient` holds the databases of an application: each one a primary `Backend`, with optional read-replica backends and an optional fallback database. Every query builder takes `&DinocoClient` by reference, so one client is meant to be created once and shared across your whole application — not rebuilt per request.

## Generated connection

The generated `dinoco/mod.rs` exports a `connect()` function that reads the environment variables named in each `database` block of the workspace, then builds every database's primary, replica, and fallback adapters for you. It returns a builder: await it as is, or set the pool and the query logger first:

```rust
mod dinoco;

#[tokio::main]
async fn main() -> anyhow::Result<()> {
    let client = dinoco::connect().await?;
    // Use &client in every query.
    Ok(())
}
```

```rust
let client = dinoco::connect()
    .min_connections(5)
    .max_connections(20)
    .database(dinoco::Database::Billing, |pool| pool.max_connections(50))
    .with_logger(true)
    .await?;
```

`min_connections` and `max_connections` (defaults `2` and `10`) apply to every PostgreSQL database connected directly, and `.database(...)` gives one of them its own sizes. See [Connection pool and query logging](/en-us/docs/orm/guide/configuration#connection-pool-and-query-logging), and [Multiple databases](/en-us/docs/orm/orm/multiple-databases) for routing, fallback, and transactions with several databases.

When the crate is compiled for its own tests (`cfg(test)`), `connect()` returns an in-memory test database built from the schema instead. `connect_database()` always connects to the real database, and `connect_test()` always returns the test database. See [Testing](/en-us/docs/orm/orm/testing#the-generated-connect-in-tests).

Use this path for anything the schema already describes, replicas and fallbacks included. Building a client by hand — the rest of this page — is for the minority of cases where you need explicit control over adapter construction, or replica configuration that changes at runtime rather than at deploy time. `DinocoClient::new(backend)` builds a client with one database; for several, build one `DatabaseClient::new("Billing", backend)` per `database` block, named like the block (`.with_read_replicas(...)`, `.with_fallback(other)`), and pass them to `DinocoClient::from_databases(vec![...])`.

## PostgreSQL Direct

Direct uses the pooled PostgreSQL adapter:

```rust
use dinoco::{Backend, DinocoClient, PostgresAdapter};

let adapter = PostgresAdapter::direct(
    "postgres://postgres:postgres@localhost:5432/app"
).await?;
let client = DinocoClient::new(Backend::Postgres(adapter));
```

The constructor is `async` because it establishes and validates the connection pool immediately, rather than lazily on first use.

## PostgreSQL with PgBouncer

Reach for the PgBouncer adapter specifically when the URL you're connecting to is a PgBouncer endpoint, not PostgreSQL directly:

```rust
use dinoco::{Backend, DinocoClient, PgBouncerAdapter};

let adapter = PgBouncerAdapter::new(
    "postgres://app:secret@pgbouncer:6432/app"
).await?;
let client = DinocoClient::new(Backend::PgBouncer(adapter));
```

Direct and PgBouncer share the exact same PostgreSQL `SqlCompiler`, so query semantics and generated migration types are identical between them — only connection handling differs.

## PostgreSQL TLS

Both PostgreSQL adapters encrypt the connection according to the URL's `sslmode`, with the meaning libpq and `psql` give it:

| `sslmode` | Encrypted | Server certificate |
| --- | --- | --- |
| `disable` | Never. | Not checked. |
| `prefer` (default) | When the server supports TLS, plaintext otherwise. | Not checked. |
| `require` | Always. Fails when the server has no TLS. | Not checked. |
| `verify-ca` | Always. | Must chain to a trusted root. |
| `verify-full` | Always. | Must chain to a trusted root and be issued for the host. |

```rust
use dinoco::PostgresAdapter;

let adapter = PostgresAdapter::direct(
    "postgres://app:secret@ep-example.us-east-2.aws.neon.tech/app?sslmode=verify-full&channel_binding=require"
).await?;
```

Hosted databases that only accept TLS, such as Neon, connect with any mode but `disable`. The trusted roots are Mozilla's, compiled into the binary through `webpki-roots`, so the same build connects from macOS, Linux, and minimal containers without a system certificate store. A server whose certificate comes from a private CA, such as Amazon RDS, Supabase, or a self-signed local server, fails `verify-ca` and `verify-full`: connect to it with `require`. `sslrootcert` and client certificates aren't supported.

The CLI connects through the same adapter, so `dinoco migrate` follows the `sslmode` in `database_url` too. TLS runs on `rustls`, with the crypto provider the application installed as the process default, or `ring` when there is none. `ring` has no post-quantum key exchange; for it, install `aws-lc-rs` as the default provider before connecting: `rustls::crypto::aws_lc_rs::default_provider().install_default()`. `sslnegotiation=direct` (PostgreSQL 17+) also works.

> [!WARNING]
> `prefer` and `require` stop eavesdropping, but not a server impersonating yours. Use `verify-full` when the server's certificate comes from a public CA. Otherwise, add `channel_binding=require` with password (SCRAM) authentication: it ties the login to the TLS session, so an impersonating server can't complete it.

## MySQL

```rust
use dinoco::{Backend, DinocoClient, MySqlAdapter};

let adapter = MySqlAdapter::new("mysql://app:secret@localhost:3306/app");
let client = DinocoClient::new(Backend::Mysql(adapter));
```

Unlike the PostgreSQL adapters, this constructor isn't `async` — the adapter connects lazily, on the first query that actually runs.

Pooled connections keep their prepared statements: they are not reset when they return to the pool unless the URL sets `reset_connection`. See [MySQL configuration](/en-us/docs/orm/guide/configuration#mysql).

## SQLite

```rust
use dinoco::{Backend, DinocoClient, SqliteAdapter};

let adapter = SqliteAdapter::new("dinoco/database.sqlite")
    .await
    .map_err(anyhow::Error::msg)?;
let client = DinocoClient::new(Backend::Sqlite(adapter));
```

Use a path under `dinoco/` for a project-local database — the adapter creates the file if it doesn't already exist, or opens it if it does.

## Read replicas

Build each replica with the same adapter family as the primary, then attach all of them to the client together:

```rust
use dinoco::{Backend, DinocoClient, PostgresAdapter};

let primary = PostgresAdapter::direct(primary_url).await?;
let replica_a = PostgresAdapter::direct(replica_a_url).await?;
let replica_b = PostgresAdapter::direct(replica_b_url).await?;

let client = DinocoClient::new(Backend::Postgres(primary))
    .with_read_replicas(vec![
        Backend::Postgres(replica_a),
        Backend::Postgres(replica_b),
    ]);
```

Reads alternate across the attached replicas using a lock-free round-robin index; with an empty vector, every read simply goes to the primary instead.

## Cargo features

Every adapter is behind a Cargo feature of `dinoco`, and all of them are enabled by default. An application that talks to one database can turn the others off to skip compiling their drivers:

```toml
[dependencies]
dinoco = { version = "3.0.0", default-features = false, features = ["postgres"] }
```

| Feature | Enables |
| --- | --- |
| `sqlite` | `SqliteAdapter` (bundled SQLite through `rusqlite`). |
| `postgres` | `PostgresAdapter` and `PgBouncerAdapter` (`tokio-postgres`). |
| `mysql` | `MySqlAdapter` (`mysql_async`). |
| `cli` | The `dinoco` command line tool, `TestAmbient`, and `dinoco::codegen`. Enables every adapter. |

Without `cli`, `TestAmbient::create` returns an error instead of building the in-memory test database, so generated `connect_test()` code still compiles. If you also depend on `dinoco_engine` directly, disable its default features too and enable the same adapters.

## Execution rules

- Inserts, updates, and deletes always run against `client.backend` — the primary. There is no configuration that routes a write to a replica.
- `find_and_update` always uses the primary too, since it's fundamentally a write dressed up as a read-and-mutate operation.
- `find_first`, `find_many`, relation includes, and counts all use the read path, which is replica-eligible.
- `.read_in_primary()` forces one specific find (and everything it `.includes(...)`) onto the primary, overriding replica routing for that call only.
- The closure transaction API always pins itself to one physical connection from the primary backend for its entire duration.
- Row decoding is adapter-specific: SQLite, deadpool-pooled PostgreSQL, native PostgreSQL, and MySQL each implement their own direct row conversion, so there's no generic "row" abstraction layer adding overhead in between.

> [!WARNING]
> Construct a client once and keep it alive for your application's lifetime — a `DinocoClient`, and the connection pool(s) it owns, are meant to be long-lived. Recreating adapters per request throws away pooling entirely and puts connection setup directly on your hot path.
