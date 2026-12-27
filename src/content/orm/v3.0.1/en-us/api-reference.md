# API reference

This page is a compact index of the schema syntax and generated API surface — it favors completeness and scannability over explanation. For behavior, tradeoffs, and worked examples, follow the links to the focused guide for each topic.

## Schema reference

```dinoco
// dinoco/schema.dinoco: databases and workspaces only
database Main {
    database          = "postgresql" // postgresql (or postgres) | mysql | sqlite
    connection        = "direct"     // direct | pgbouncer (PostgreSQL only)
    database_url      = env("DATABASE_URL")
    replication_url   = env("REPLICATION_DATABASE_URL")
    snowflake_node_id = env("SNOWFLAKE_NODE_ID")
    prefix            = "main"       // Rust names in multi-database workspaces
    models_folder     = "entities/main"

    read_replicas [
        { database_url = env("DATABASE_REPLICA_URL") }
    ]

    fallback MainStandby
    transform = { file_name = "transform_main.rs" }
}

database MainStandby {
    database     = "postgresql"
    database_url = env("STANDBY_DATABASE_URL")
}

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

```dinoco
// dinoco/entities/main/user.dinoco: models and enums
enum Role {
    USER
    ADMIN
}

model User {
    id   Integer @id @default(autoincrement())
    role Role    @default(USER)
}
```

**Database keys:** `database` and `database_url` are required; `connection`, `replication_url`, `snowflake_node_id`, `prefix`, `models_folder`, `read_replicas` (blocks with `database_url` and an optional `replication_url`), `fallback`, and `transform` are optional. URLs and `snowflake_node_id` only accept `env("NAME")`. **Workspace keys:** `database Name`, or `with_multi_database true` with `databases [A, B]`. See [Configuration](/en-us/docs/orm/guide/configuration) and [Multiple databases](/en-us/docs/orm/orm/multiple-databases).

**Scalars:** `String`, `Boolean`, `Integer`, `Float`, `DateTime`, `Date`, `Json`. Append `?` for an optional scalar or navigation field, `[]` for a relation list. Singular relation navigation fields always require `?`, independently of whether their local foreign key is required or optional, and generate as `Option<Box<T>>` ([Navigation field types](/en-us/docs/orm/guide/relations#navigation-field-types)). See [Models and fields](/en-us/docs/orm/guide/models) and [Relations](/en-us/docs/orm/guide/relations).

**Field attributes:** `@id`, `@unique`, `@unique<condition>`, `@index`, `@index<condition>`, `@index(map: "...")`, `@fulltext`, `@default(...)`, `@updated_at` (with `@default(now())`), `@relation(...)`.

**Model attributes:** `@@ids([...])`, `@@uniques([...])`, `@@uniques<condition>([...])`, `@@indexes([...])`, `@@indexes<condition>([...])`, `@@fulltexts([...])`, `@@table_name("...")`, `@@with_watch_changes`. Every model requires exactly one primary-key declaration — one `@id` or one `@@ids`, never both. Composite arrays preserve their declared field order. A condition such as `<deleted_at == null && slug != "_">` makes a [partial index](/en-us/docs/orm/guide/indexes#partial-indexes). See [Indexes and constraints](/en-us/docs/orm/guide/indexes).

Every primary key and foreign key gets an automatic standard index; the primary key's own constraint supplies its index without a redundant `CREATE INDEX`. A full-text field must be `String`/`String?`, and a field can never belong to both a standard and a full-text declaration at once.

**Default functions:** `autoincrement()`, `uuid()`, `snowflake()`, `now()`. See [Defaults and enums](/en-us/docs/orm/guide/defaults-enums).

**Referential actions:** `Cascade`, `Restrict`, `NoAction`, `SetNull`, `SetDefault`.

## Generated entity API

`#[derive(Entity)]` implements table metadata, native per-adapter row conversion, typed `Where`/`OrderBy`/`Update`/`Include`/`Count` helpers, insertion metadata, and:

```rust
pub fn new(required_field: RequiredType, ...) -> Self
```

`#[derive(EntityExtend)]` builds a projection instead of a full entity:

```rust
#[derive(Debug, EntityExtend)]
#[extend(User)]
pub struct UserSummary {
    pub id: dinoco::Uuid,
    pub email: String,
}
```

## Read methods

| Builder | Chainable methods | Return from `execute` |
| --- | --- | --- |
| `find_first::<M>()` | `where_`, `where_complex`, `select`, `includes`, `order_by`, `read_in_primary` | `Option<M>` or `Option<S>` |
| `find_many::<M>()` | `where_`, `where_complex`, `select`, `includes`, `pluck`, `transform`, `order_by`, `take`, `skip`, `read_in_primary`, `count`, `count_transform`, `count_custom`, `count_custom_complex` | `Vec<M>` or `Vec<S>`; `Vec<T>` from `pluck(field)`, `T` from `pluck(aggregate)`, a tuple `(T, U, ...)` from chained aggregate plucks, `Vec<(K, T)>` or `Vec<(K, (T, U, ...))>` after `.group_by(...)`; `(Vec<M>, M::Count)` after a `count` method |
| `count::<M>()` | `where_`, `where_complex`, `includes`, `remove` | `M::Count` |
| `exists::<M>()` | `where_`, `where_complex`, `read_in_primary` | `bool` |

`find_many(...).pluck(...)` takes a field or an [aggregate](#aggregate-methods), and an aggregate takes `.group_by(...)`. Chained `.pluck(...)` calls compute up to eight aggregates in one query, read back as a tuple. See [Aggregate a column](/en-us/docs/orm/orm/find-many#aggregate-a-column), [Group the aggregate](/en-us/docs/orm/orm/find-many#group-the-aggregate), and [Several aggregates at once](/en-us/docs/orm/orm/find-many#several-aggregates-at-once).

`find_many(...).count()` also counts the rows the find's filters match, without `order_by`, `take`, or `skip`. `count_transform(|count| ...)` changes those filters for the count only, starting from a `count::<M>()` builder that holds them (`remove(|x| x.field)` drops a field's conditions), and `count_custom(|count| ...)`/`count_custom_complex(|x, m| ...)` count with filters of their own. The last `count` method called is the one that runs. See [Count with the rows](/en-us/docs/orm/orm/find-many#count-with-the-rows).

Every read builder executes against `&client` or the `tx` of a [transaction](#transactions) closure. Through a transaction it reads on the transaction's connection and sees its uncommitted writes, relation counts and includes included. On `&client` it runs on its model's database; `.with_fallback()` (on `find_first`, `find_many`, `count`, and `exists`) lets it move to that database's fallback when the database can't be reached. See [Multiple databases](/en-us/docs/orm/orm/multiple-databases).

Each `order_by` call adds a column after the previous ones (`ORDER BY a, b`), in every builder that has one.

Include builders support `where_`, `where_complex`, `select`, `includes`, `order_by`, `take`, and `skip`, at any depth; `take` and `skip` page each parent's rows. Many includes also take `pluck` (chained for several aggregates) and `.group_by(...)`, which load one row per group into the relation field instead of the rows. See [Aggregate the relation](/en-us/docs/orm/orm/includes#aggregate-the-relation). Count relation builders support typed `where_` filters and populate `Option<i64>` fields on `M::Count`.

## Write methods

| Builder | Required chain | Optional chain | Return |
| --- | --- | --- | --- |
| `insert_into::<M>()` | `values` | `on_conflict_do_nothing` or `on_conflict_do_update`, `returning::<S>` or `pluck` | `()`, `S` or `T` |
| `insert_many::<M>()` | `values` | `on_conflict_do_nothing` or `on_conflict_do_update`, `returning::<S>` or `pluck` | `()`, `Vec<S>` or `Vec<T>` |
| `update::<M>()` | `update` | `where_`, `returning::<S>` | `()` or `Vec<S>` |
| `update_many::<M>()` | `update` | `where_`, `returning::<S>` | `()` or `Vec<S>` |
| `find_and_update::<M>()` | `update` | `where_`, `where_complex` | updated `M` |
| `delete::<M>()` | `where_` | more `where_`, `returning::<S>` | `()` or `Vec<S>` |
| `delete_many::<M>()` | none | `where_`, `returning::<S>` | `()` or `Vec<S>` |

`insert_into` and `insert_many` fail with `CreateError`, which has one variant per constraint kind (`UniqueViolation`, `ForeignKeyViolation`, `NotNullViolation`, `CheckViolation`). See [Handle insert errors](/en-us/docs/orm/orm/insert#handle-insert-errors). `.on_conflict_do_nothing(|x| x.email)` (a tuple for several columns) skips rows that collide on that unique index instead, and with `returning`/`pluck` returns the existing row. See [Skip duplicates and return the existing row](/en-us/docs/orm/orm/insert#skip-duplicates-and-return-the-existing-row). `.on_conflict_do_update(|x| x.email, |x| x.name.excluded())` updates the colliding row instead (`excluded()`, `set`, and arithmetic on the existing row), and with `returning`/`pluck` returns it as updated. See [Update the existing row](/en-us/docs/orm/orm/insert#update-the-existing-row).

Scalar field updates always go through `.update(|x| x.field.set(value))`.

Every write builder takes `.with_fallback()`, which lets the write move to its database's fallback when the database can't be reached, as `client.enable_fallback_automatic()` does for every query.

> [!WARNING]
> `delete` enforces its `where_` at the type level — the builder has no `.execute()` until you call `.where_(...)` at least once. `delete_many` and `update_many` don't have that protection; an unfiltered call to either affects every row in the table, and it compiles.

## Implicit many-to-many writes

Implicit many-to-many relations expose a write-only virtual `Option<Id>` on both endpoints. A populated field passed to `insert_into` creates the endpoint, then its pivot link, in that order:

```rust
let mut tag = Tag::new("documentation".to_string());
tag.task_id = Some(task.id.clone());

dinoco::insert_into::<Tag>().values(&tag).execute(&client).await?;
```

`insert_many` evaluates the virtual field independently on every item — `Some(id)` creates a pivot row for that item, `None` creates none:

```rust
for tag in &mut tags {
    tag.task_id = Some(task.id.clone());
}

dinoco::insert_many::<Tag>().values(&tags).execute(&client).await?;
```

For endpoints that already exist, use `.connect(value)`/`.disconnect(value)` from `update`, `update_many`, or `find_and_update` instead. The virtual field is excluded from the endpoint's real `INSERT`/`SELECT` column lists and always reads back `None`. Both forms run inside the closure transaction context just like any other mutation. See [Relations](/en-us/docs/orm/guide/relations#implicit-many-to-many).

## Transactions

`transaction(&client, |tx| async move { ... }).await` opens a native transaction pinned to one physical primary connection of each database it touches. Run every mutation and read inside with `.execute(tx)`. An `Ok(value)` returned by the closure commits and yields that value; any error rolls back everything. `TransactionError` distinguishes create, update, delete, atomic-update, commit, and rollback failures while still preserving the original driver error underneath. `transaction_with_error::<E, _>(&client, |tx| async move { ... })` works the same way with a custom error type: its closure returns `Result<T, TransactionError<E>>`, and `Err(TransactionError::Custom(error))` rolls back and reaches the caller typed.

With several databases, the closure's queries run on their model's database, and the transaction commits every database it touched in two phases (`TransactionError::Prepare` when one can't prepare, `TransactionError::PartialCommit` when one fails to commit after another did). See [Transactions](/en-us/docs/orm/orm/transactions), [Custom errors](/en-us/docs/orm/orm/transactions#custom-errors), and [Transactions across databases](/en-us/docs/orm/orm/multiple-databases#transactions-across-databases).

## Watch changes

`watch::<M>()` streams the changes of a model that declares `@@with_watch_changes`, read from the PostgreSQL WAL or the MySQL binlog. `.filter(|row| ...)` keeps the changes whose row passes, before or after an update; `.on_event(|event| ...)` takes a sync or async handler returning `()` or a `Result`; `.start(&client).await?` connects and runs it in the background, returning a `WatchHandle` with `stop()` and `join().await`. `.observer(&client).await` runs it in place, until the handler errors or the stream can't go on. Both connect again when the connection is lost, and `.on_reconnect(|reconnect| ...)` receives a `WatchReconnect { error, missed_changes }` when they do. Events are `WatchEvent::Created(M)`, `WatchEvent::Updated { before, after }`, and `WatchEvent::Deleted(M)`, in commit order. `WatchError` is `Unsupported`, `NotConfigured { table, reason }`, `Decode { table }`, `Database(DatabaseError)`, or `Handler(anyhow::Error)`. `DinocoClient::with_replication_url(url)` sets the URL watches connect with. See [Watch changes](/en-us/docs/orm/orm/watch).

## Hooks

`hook::<M>()` runs a handler for every row of `M` the client inserts, updates, or deletes, once committed. `.filter(|row| ...)` keeps the changes whose row passes, before or after an update; `.on_event(|event| ...)` takes a sync or async handler returning `()`; `.start(&client).await` installs it. Handlers run in the background, one event at a time: writes don't wait for them. `hooks()` installs several at once: `.observer(Table::Account, |event| ...)` per model, then `.start(&client).await`. `Table` is generated in `dinoco/mod.rs`, with a `TableOf<M>` per model (`DinocoTable` when a model or enum is called `Table`). Events are `HookEvent::Created(M)`, `HookEvent::Updated { before, after }`, and `HookEvent::Deleted(M)`. `start` returns a `HookHandle`: `flush().await` waits until the events queued so far are handled, and `stop()` removes what it installed. See [Hooks](/en-us/docs/orm/orm/hooks).

## Filter methods

| Field kind | Methods |
| --- | --- |
| Every scalar field | `eq`, `neq`, `gt`, `gte`, `lt`, `lte`, `batch`, `not_in_batch`, `in_query`, `not_in_query`, `null`, `not_null` |
| `String`/`Option<String>` | `like`, `starts_with`, `ends_with` |
| `@fulltext` or `@@fulltexts` member | `fulltext` |
| `Integer`/`Float` (filter) | `between` |
| `Integer`/`Float` (update, optional included) | `increment`, `decrement`, `multiply`, `divide` |
| Relation field (filter) | `where_`, `where_complex`, `none`, `none_complex`, `every`, `every_complex`, `exists`, `exists_complex`, `not_exists`, `not_exists_complex` |
| List relation field (filter) | `empty`, `not_empty`, plus every relation field method |
| Ordering | `asc`, `desc` |

`fulltext` works in `find_first`, `find_many`, `find_and_update`, one/many include builders, and inside `where_complex` trees — including when `find_and_update` runs through a transaction context. Calling it on any member of an `@@fulltexts` group searches the whole declared group, not just that field. The method simply doesn't exist on a `String` without `@fulltext`.

`where_complex(|x, m| ...)` provides `m.and`, `m.or`, `m.or_many`, and `m.not`. The moment it's used, every plain `where_` on that same builder is ignored. See [Filters](/en-us/docs/orm/orm/filters) and [Where complex](/en-us/docs/orm/orm/where-complex).

`in_query(query)`/`not_in_query(query)` take a `find_many(...)` or `find_first(...)` ending in `.pluck(...)` and compile to `field [NOT] IN (SELECT ...)`. See [Filter by a subquery](/en-us/docs/orm/orm/filters#filter-by-a-subquery).

Relation fields filter by related rows without loading them, through a correlated `EXISTS` subquery: `where_`/`where_complex` keep rows with a matching related row, `none`/`none_complex` rows without one, `every`/`every_complex` rows whose related rows all match, `exists`/`not_exists` test for any related row (`not_empty`/`empty` on list relations), and `exists_complex`/`not_exists_complex` for one matching a tree (the same filters as `where_complex`/`none_complex`). Their callbacks receive the related model's `Where`, so they nest, and they work in every builder that takes a `where_`. See [Relation filters](/en-us/docs/orm/orm/relation-filters).

## Aggregate methods

Field methods that build an aggregate for `find_many(...).pluck(...)`, and the group keys of `.group_by(...)`:

| Field kind | Methods | Read back as |
| --- | --- | --- |
| `Integer`/`Float` (optional included) | `sum` | `i64`/`f64`, `0` over no rows |
| `Integer`/`Float` (optional included) | `avg` | `Option<f64>` |
| `Integer`, `Float`, `String`, `DateTime`, `Date` (optional included) | `min`, `max` | `Option<T>` |
| Every scalar field | `count` (non-`NULL` values) | `i64` |
| `DateTime`/`Date` (group key) | `date` (or `day`), `week`, `month`, `year` | `NaiveDate` of the period's first day, `Option<NaiveDate>` when optional |
| `DateTime` (group key) | `date().with_timezone(&zone)`, and the same after `day`, `week`, `month`, `year` | The same, with the period computed in a `dinoco::chrono_tz` zone instead of UTC (a no-op on `Date`) |
| `DateTime` (group key) | `hour`, `minute` | `DateTime<Utc>` the hour or minute starts at, `Option<DateTime<Utc>>` when optional |
| Every scalar field (group key) | the field itself | the field's type |

A `DinocoRuntimeStruct` field sums and averages like the number it holds and has a `min`/`max` like its column; each is read back as the struct. Without `.group_by(...)`, `where_`, `where_complex`, `take`, `skip`, and `order_by` pick the rows aggregated. With it, `order_by` on the grouped field orders by key, on the aggregated field by value (a second `order_by` on the grouped field breaks ties), and `take`/`skip` page the groups. See [Group the aggregate](/en-us/docs/orm/orm/find-many#group-the-aggregate).

## Adapter constructors

```rust
PostgresAdapter::direct(url).await?
PostgresAdapter::direct_with_pool(url, min_connections, max_connections).await?
PgBouncerAdapter::new(url).await?
MySqlAdapter::new(url)
SqliteAdapter::new(path).await.map_err(anyhow::Error::msg)?
```

Wrap one in `Backend::{Postgres, PgBouncer, Mysql, Sqlite}` and pass it to `DinocoClient::new` for a client with one database. For several, build a `DatabaseClient::new("Billing", backend)` per `database` block (`.with_read_replicas(...)`, `.with_replication_url(...)`, `.with_fallback(other)`) and pass them to `DinocoClient::from_databases(vec![...])`. Opt into SQL query logging with `.with_logger(true)`, and into automatic fallback with `client.enable_fallback_automatic()`. The generated `dinoco::connect()` does all of this from the schema, and returns a builder with `min_connections`, `max_connections`, `database(name, |pool| ...)`, and `with_logger`. See [Clients and adapters](/en-us/docs/orm/orm/clients-adapters).

PostgreSQL URLs take `sslmode=disable|prefer|require|verify-ca|verify-full`, with libpq's meaning and `prefer` as the default. See [PostgreSQL TLS](/en-us/docs/orm/orm/clients-adapters#postgresql-tls).

## Value types

The runtime's parameter layer, `DinocoValue`, supports null, integer, float, string, enum, boolean, bytes, JSON, UTC date-time, and naive-date values.

A schema enum derives `DinocoEnum` and is written as an enum value. An enum kept in a string column derives `DinocoRuntimeEnum` and is written as a string; it implements the `DinocoRuntimeEnum` trait (`as_str`, `from_column`), `From<T> for String`, and `IntoUpdateValue<String>`, so it also fills `String` fields. See [Enums in string columns](/en-us/docs/orm/guide/defaults-enums#enums-in-string-columns).

A struct kept in a column of another type derives `DinocoRuntimeStruct`: a newtype is written as its field and read through `TryFrom`, `#[dinoco(json)]` goes through serde in a `Json` column, and `#[dinoco(column = T)]` maps any struct to `T`. It implements the `DinocoRuntimeStruct` trait (`to_column`, `from_column`), `From<T> for DinocoValue`, and `IntoUpdateValue<T>`. See [Store a struct in a column](/en-us/docs/orm/guide/transforms-recipes#store-a-struct-in-a-column).

Integers are stored as 64-bit signed values (`i64`). `i8`, `i16`, `i32`, `isize`, `u8`, `u16`, and `u32` always fit and convert with `From`. `u64`, `usize`, `u128`, and `i128` can hold values outside that range, so they convert with `TryFrom` and return an `IntegerOutOfRange` error instead of a wrapped or truncated number:

```rust
use dinoco_engine::{DinocoValue, IntegerOutOfRange};

let size = DinocoValue::try_from(file_size_in_bytes)?; // u64
let too_large: Result<DinocoValue, IntegerOutOfRange> = DinocoValue::try_from(u64::MAX);
assert!(too_large.is_err());
```

Generated fields surface as `String`, `bool`, `i64`, `f64`, `serde_json::Value`, `chrono::DateTime<chrono::Utc>`, and `chrono::NaiveDate`. Generated UUID and Snowflake identifiers use `dinoco::Uuid` and `dinoco::Snowflake` respectively, rather than a bare `String`/`i64` — see [Models and fields](/en-us/docs/orm/guide/models#scalar-types).
