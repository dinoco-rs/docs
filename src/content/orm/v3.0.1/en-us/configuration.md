# Configuration

`dinoco/schema.dinoco` is configuration only. It declares the databases the project talks to, in `database` blocks, and which of them run together, in a `workspace` block. Models and enums live in `.dinoco` files inside each database's models folder. Connection strings never appear as literals: every URL is a reference to an environment variable.

> [!TIP]
> `dinoco init` writes a `database Main` block and creates `dinoco/entities/` for its models. Start from there and add databases as the project grows.

## Database blocks

```dinoco
database Main {
    database          = "postgresql"
    connection        = "direct"
    database_url      = env("DATABASE_URL")
    replication_url   = env("REPLICATION_DATABASE_URL")
    snowflake_node_id = env("SNOWFLAKE_NODE_ID")
    prefix            = "main"
    models_folder     = "entities/main"

    read_replicas [
        {
            database_url    = env("DATABASE_REPLICA_1")
            replication_url = env("REPLICATION_REPLICA_1")
        },
        { database_url = env("DATABASE_REPLICA_2") }
    ]

    fallback MainFallback
    transform = { file_name = "transform_main.rs" }
}
```

The name after `database` (`Main`) is how the rest of the project refers to it: in workspaces, in `fallback`, in the CLI's `--database`, and in the generated `Database` enum. Every key is optional except `database` and `database_url`:

- `database`: `"postgresql"` (or `"postgres"`), `"mysql"`, or `"sqlite"`. It decides which SQL dialect is generated.
- `database_url`: always `env("NAME")`. See [Environment variables](#environment-variables).
- `connection`: PostgreSQL only, `"direct"` (the default) or `"pgbouncer"`.
- `replication_url`: the URL [watches](/en-us/docs/orm/orm/watch) connect with. See [Replication URL](#replication-url).
- `snowflake_node_id`: where Snowflake IDs take their node ID from. See [Snowflake IDs](#snowflake-ids).
- `prefix`: added to the Rust names of the database's models and enums when a workspace runs several databases. See [Multiple databases](/en-us/docs/orm/orm/multiple-databases#model-names-and-prefixes).
- `models_folder`: the folder of `dinoco/` with the database's `.dinoco` files. See [Models folder](#models-folder).
- `read_replicas`: replicas that serve reads. See [Read replicas](#read-replicas).
- `fallback`: the database that takes over when this one can't be reached. See [Fallback database](#fallback-database).
- `transform`: the code transform applied to the database's generated models. See [Transforms per database](#transforms-per-database).

The `=` between a key and its value is optional. The formatter writes it for strings, `env(...)` and objects, and leaves it out for references, booleans and lists (`fallback MainFallback`, `read_replicas [...]`).

> [!NOTE]
> A schema that still declares an old key fails to compile with a pointer to what replaces it: `config { ... }` (now `database` blocks), `imports` and `import { ... } from` (a database reads every file of its models folder), `min_connection`, `max_connection` and `with_logger` (now set when connecting, see [Connection pool and query logging](#connection-pool-and-query-logging)), `custom_derives` (use a [code transform](/en-us/docs/orm/guide/transforms)), `migration_engine`, and `query_mode`.

## Models folder

`models_folder` names a folder inside `dinoco/`. Every `.dinoco` file in it, subfolders included, is read, and all of them share one scope: a model in `account.dinoco` can use an enum declared in `shared/enums.dinoco` without importing anything.

```text
dinoco/
  schema.dinoco          <- databases and workspaces only
  entities/
    main/
      account.dinoco
      shared/enums.dinoco
    billing/
      invoice.dinoco
```

- The path is relative to `dinoco/`, must stay inside it (no `..`, no absolute path), and must exist.
- It can't be inside `dinoco/models/`, `dinoco/migrations/`, or `dinoco/.runner/`, which Dinoco writes.
- Two databases may use the same folder, to run the same models against two servers. Folders of different databases can't be nested, because the outer one would read the inner one's files.
- Every database a workspace runs needs a `models_folder`. A fallback declares none: it uses its primary's.

See [Schema organization](/en-us/docs/orm/guide/schema-organization) for how to lay out the files.

## Workspaces

A project with a single database needs no `workspace` block: the CLI and the generated code use that database. With more than one, the `workspace` block says which databases run in each environment:

```dinoco
workspace {
    dev {
        database Main
    }

    prod {
        with_multi_database true
        databases [Main, Billing]
    }
}
```

- `database Name` runs one database. Its models are generated without prefixes, in `dinoco/models/`.
- `with_multi_database true` with `databases [A, B]` runs several. Each query goes to the database of its model. See [Multiple databases](/en-us/docs/orm/orm/multiple-databases).
- A workspace declares `database` or `databases`, never both, and `databases` lists at least two databases, each once.
- A fallback can't appear in a workspace: it runs only when its primary can't be reached.
- `schema.dinoco` holds one `workspace` block at most.

Select a workspace with `--workspace dev` (or `-w dev`) on `migrate generate`, `migrate run`, `models generate`, `seed`, and `db reset`. Without the flag, a schema with a single workspace uses it; otherwise the CLI asks in a terminal and stops without one. A database belongs to no workspace in particular, and its migrations stay in `dinoco/migrations/<database>/` whichever workspace runs them. In a workspace with several databases, every command but `seed` then asks which database to use, all or one; `--database Billing` (or `-d Billing`) answers it, and alone it picks the workspace that runs Billing. See [Workspaces](/en-us/docs/orm/tooling/cli#workspaces) in the CLI reference.

Migrations are always kept per database, in `dinoco/migrations/<database>/` (`main`, `billing`), so two databases never share a history. The generated models are written for the selected workspace: generate again after switching workspaces.

### Saved models per database

With a `workspace` block, each time `migrate generate` or `models generate` runs for a database, Dinoco also saves the models it used next to that database's migrations:

```text
dinoco/
  schema.dinoco
  entities/main/
    account.dinoco
    shared/enums.dinoco
  migrations/
    main/
      1721320123456_generated/
      schema/                <- Main's saved copy
        account.dinoco
        shared/enums.dinoco
```

- The copy shows what the database was last generated from. After you keep editing `entities/main/`, `migrations/main/schema/` still holds what Main has.
- Only the selected databases' copies are written, each replaced as a whole. Files keep their paths inside the models folder.
- Your models folder is never changed. The copy is only a record, so commit it with the migrations.
- The `schema/` folder is never read as a migration. Projects without `workspace` get no copy, because the models folder is their only schema.

### Apply another database's models

A saved copy can be applied to another database. Say the `dev` workspace runs `DevMain` and `prod` runs `ProdMain`, both with `models_folder = "entities/main"`. You generated DevMain, kept editing the models, and now ProdMain should get exactly what DevMain has, without the work in progress:

```bash
dinoco migrate generate --workspace prod --database ProdMain --schema-from DevMain
```

In a terminal you don't need the option: `migrate generate` asks which models to apply, the models folder or the copy saved for another database.

- The models come from `migrations/dev_main/schema/`. The connection comes from ProdMain's `database` block.
- Once the migration is applied, `migrations/prod_main/schema/` is replaced with DevMain's copy, so it records what ProdMain now has. The models folder isn't changed.
- `--schema-from` names one database's models, so a workspace with several databases needs `--database` too.
- `models generate` accepts `--schema-from` as well, and the database's transform is applied as usual.

## Fallback database

`fallback` names the database that takes over when this one can't be reached:

```dinoco
database Main {
    database      = "postgresql"
    database_url  = env("DATABASE_URL")
    models_folder = "entities/main"

    fallback MainStandby
}

database MainStandby {
    database     = "postgresql"
    database_url = env("STANDBY_DATABASE_URL")
}
```

- The fallback uses its primary's models, so it declares no `models_folder`, `prefix`, `transform`, or `fallback` of its own, and it must use the same kind of database.
- It receives the same migrations: `migrate generate` and `migrate run` apply each migration of the primary to its fallback too, from `dinoco/migrations/<primary>/`.
- A database can be the fallback of one database only, and a fallback can't run in a workspace on its own.
- `db reset` and `seed` work on the primaries only.

Queries move to the fallback only when the primary can't be reached, and only when the client or the query asks for it. See [Fallback](/en-us/docs/orm/orm/multiple-databases#fallback).

## Transforms per database

A database's `transform` names the Rust file that customizes its generated models:

```dinoco
database Main {
    database      = "sqlite"
    database_url  = env("DATABASE_URL")
    models_folder = "entities/main"
    transform     = { file_name = "transform_main.rs" }
}
```

The path is relative to `dinoco/` and ends in `.rs`. Each database has its own transform, or none: a database without `transform` generates its models as declared. A model that several databases share is transformed by the first database of the workspace that declares it. See [Code transforms](/en-us/docs/orm/guide/transforms).

## Environment variables

`database_url`, `replication_url` (on the database and on each replica), every replica's `database_url`, and `snowflake_node_id` accept **only** `env("NAME")`. A literal string in any of them is a compile error. This is what keeps a schema safe to commit.

```bash
export DATABASE_URL="postgres://postgres:postgres@localhost:5432/app"
export DATABASE_REPLICA_1="postgres://reader:secret@replica-1:5432/app"
```

The variable is read twice, independently: by the CLI when it plans or applies a migration, and by the generated `dinoco::connect()` at runtime. Both environments need it set.

## PostgreSQL

Use `connection = "direct"` (or leave it out) for a regular PostgreSQL connection string, and `connection = "pgbouncer"` when the URL points at a PgBouncer endpoint:

```dinoco
database Main {
    database      = "postgresql"
    connection    = "pgbouncer"
    database_url  = env("DATABASE_URL")
    models_folder = "entities"
}
```

Both modes share the same SQL compiler and the same generated API. The difference is in connection and statement handling, never in the schema or the generated code.

Encryption follows the URL's `sslmode` (`disable`, `prefer` by default, `require`, `verify-ca`, or `verify-full`), in the CLI and in the generated `connect()` alike. See [PostgreSQL TLS](/en-us/docs/orm/orm/clients-adapters#postgresql-tls).

## Connection pool and query logging

Pool sizes and the query logger are set where the application connects, not in the schema:

```rust
let client = dinoco::connect()
    .min_connections(5)
    .max_connections(20)
    .with_logger(true)
    .await?;
```

- `min_connections` and `max_connections` size the pool of every PostgreSQL database connected directly. They default to `2` and `10`. PgBouncer pools on its side, and MySQL and SQLite take their pool settings from the URL.
- `.database(Database::Billing, |pool| pool.max_connections(50))` gives one database a pool of its own. That database must connect to PostgreSQL directly, and its fallback uses the same sizes.
- `with_logger(true)` prints the SQL and bound parameters of every query, on every database. It's off by default.

See [Generated connection](/en-us/docs/orm/orm/clients-adapters#generated-connection).

> [!WARNING]
> Logged parameters can contain application data: emails, tokens in a filter, anything a query touches. Only enable the logger where that's acceptable, and never leave it on by default in production.

## MySQL

MySQL has a single connection mode:

```dinoco
database Main {
    database      = "mysql"
    database_url  = env("DATABASE_URL")
    models_folder = "entities"
}
```

A typical connection string looks like `mysql://user:password@localhost:3306/database`.

Pooled MySQL connections keep their prepared statements between queries: Dinoco doesn't reset a connection when it returns to the pool, which saves a round trip per query. Dinoco leaves no session state behind, and the driver rolls back open transactions. If raw SQL in your application changes session variables, opt back in with `?reset_connection=true` in the URL; a URL that sets `reset_connection` is always respected.

## SQLite

For SQLite, the URL is a file path. Relative paths resolve from the `dinoco/` folder, which keeps the database file next to the schema during development:

```dinoco
database Main {
    database      = "sqlite"
    database_url  = env("DATABASE_URL")
    models_folder = "entities"
}
```

```bash
export DATABASE_URL="database.sqlite"
```

## Read replicas

Each replica is a block with its own `database_url`, and optionally its own `replication_url`:

```dinoco
read_replicas [
    { database_url = env("DATABASE_REPLICA_1") },
    { database_url = env("DATABASE_REPLICA_2") }
]
```

The generated `connect()` connects every replica of every database the workspace runs. `find_first` and `find_many` alternate across a database's replicas round-robin; with no replicas, reads go to the primary. Two things never touch a replica:

- **Writes.** Every insert, update, and delete runs on the primary.
- **A read that opts out.** Call `.read_in_primary()` on `find_first`/`find_many` when a read must see a write that just happened. `find_and_update` is a write, so it always runs on the primary.

> [!NOTE]
> Migration commands never use replicas. `migrate generate` and `migrate run` connect to each database's `database_url` (and its fallback's); replicas catch up through the database's own replication.

## Replication URL

A database whose models declare `@@with_watch_changes` must also say which user [watches](/en-us/docs/orm/orm/watch) connect as, when it is PostgreSQL or MySQL:

```dinoco
database Main {
    database        = "postgresql"
    database_url    = env("DATABASE_URL")
    replication_url = env("REPLICATION_DATABASE_URL")
    models_folder   = "entities"
}
```

`migrate generate` and `migrate run` create that user from the URL's name and password, with replication privileges and read access to the watched tables, and drop it once no model watches anymore. The generated `connect()` reads the variable when it is set, so watches connect with it, while queries keep using `database_url`. It must reach the database directly: PgBouncer can't carry replication connections. SQLite has no `replication_url`. A replica's `replication_url` is accepted, but watches always connect to the primary. See [What the CLI sets up](/en-us/docs/orm/orm/watch#what-the-cli-sets-up).

## Snowflake IDs

A database whose models use `@default(snowflake())` must also declare where the node ID comes from; without it the models fail to compile:

```dinoco
database Main {
    database          = "postgresql"
    database_url      = env("DATABASE_URL")
    snowflake_node_id = env("SNOWFLAKE_NODE_ID")
    models_folder     = "entities"
}
```

```bash
export SNOWFLAKE_NODE_ID="7"
```

> [!DANGER]
> Every concurrently running process that generates Snowflakes must use a **distinct** node ID. Two processes sharing one can generate colliding IDs under load. This is the one mistake on this page that silently corrupts data instead of failing loudly.
