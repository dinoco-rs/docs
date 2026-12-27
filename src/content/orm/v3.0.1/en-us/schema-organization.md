# Schema organization

`dinoco/schema.dinoco` only configures databases and workspaces. The models and enums live in `.dinoco` files inside each database's `models_folder`, split however suits the domain: one file per model, one per area (accounts, billing), a folder of shared enums. There are no imports: every file of a models folder sees every declaration of that folder.

## Recommended project layout

```text
dinoco/
  schema.dinoco
  entities/
    account.dinoco
    business.dinoco
    shared/
      enums.dinoco
  migrations/
  models/
```

```dinoco
database Main {
    database      = "postgresql"
    database_url  = env("DATABASE_URL")
    models_folder = "entities"
}
```

`entities/` is the folder `dinoco init` creates; any folder inside `dinoco/` works. `schema.dinoco` can't declare models or enums, and the models folder can't declare `database` or `workspace` blocks: each kind of file holds one kind of thing.

> [!WARNING]
> Don't put `.dinoco` files inside `dinoco/models/`, `dinoco/migrations/`, or `dinoco/.runner/`. `models/` is replaced on every code generation, `migrations/` holds the managed SQL history, and `.runner/` is the CLI's build folder. A `models_folder` inside any of them is rejected.

## One scope per models folder

Every `.dinoco` file under the models folder is read, subfolders included, in path order, and all of them share one scope:

| File | Sees |
| --- | --- |
| Any file of a models folder | Every model and enum declared in any file of that folder |
| A file of another database's folder | Only its own folder's declarations |
| `schema.dinoco` | No models or enums; it only names folders |

So `entities/account.dinoco` can use `AccountType` from `entities/shared/enums.dinoco` as is:

```dinoco
model Account {
    id           String      @id @default(uuid())
    email        String      @unique
    account_type AccountType @default(owner)
}
```

Relations work across files the same way: `Account.sessions` and `Session.account` can live in separate files.

## Validation

The compiler validates the folder as one schema:

- A model or enum declared twice, in the same file or in two files, is rejected.
- An unknown type is reported in the file that uses it, with the file's path relative to `dinoco/`.
- `import { ... } from "..."` is a compile error that says to delete it: the folder already shares one scope.
- `migrate generate`, `models generate`, and the [VS Code extension](/en-us/docs/orm/tooling/vscode) read the same files, so the editor's diagnostics match the CLI's.

Run `dinoco models generate` (or the migration workflow) after changing any file: Dinoco always recompiles the whole folder, not just the file you touched.

## Several databases

Each database reads its own folder. A project with a main database and a billing database keeps their models apart:

```text
dinoco/
  schema.dinoco
  entities/
    main/
      user.dinoco
      audit.dinoco
    billing/
      invoice.dinoco
      audit.dinoco
```

```dinoco
database Main {
    database      = "postgresql"
    database_url  = env("MAIN_DATABASE_URL")
    prefix        = "main"
    models_folder = "entities/main"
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

- Folders of two databases can't be nested. Two databases may use the very same folder, when they run the same models.
- In a workspace that runs both, `User` is generated as `MainUser` and `Invoice` as `BillingInvoice`. A model both folders declare the same way, like `AuditLog` above, is generated once, unprefixed, and read from both databases. See [Multiple databases](/en-us/docs/orm/orm/multiple-databases).
- Table and enum names in the database don't change: the prefix only applies to Rust names.

## Generated Rust output

With one database, enums and the list of models land in `dinoco/models/mod.rs`, and each model gets its own file in `dinoco/models/`. With several, each database's models go to `dinoco/models/<database>/` and the shared ones to `dinoco/models/shared/`, all re-exported from `dinoco::models`, so code imports them the same way.

`dinoco/mod.rs` declares the models, the `connect()` functions, a `Database` enum with the workspace's databases, and `Table`, with an entry per model for [`hooks()`](/en-us/docs/orm/orm/hooks#hook-several-models-at-once). It also declares each database's transform file and `dinoco/seed.rs`, so editors and `cargo check` analyze them. Generated files are replaced on every generation, so never edit them by hand.

To add derives, attributes, imports, or methods to the generated code, use the database's [code transform](/en-us/docs/orm/guide/transforms): `transform = { file_name = "transform.rs" }` in its `database` block.

## Complete example

`dinoco/schema.dinoco` names the database and its folder:

```dinoco
database Main {
    database      = "sqlite"
    database_url  = env("DATABASE_URL")
    models_folder = "entities"
}
```

`dinoco/entities/account.dinoco` declares the model:

```dinoco
model Account {
    id           String      @id @default(uuid())
    email        String      @unique
    account_type AccountType @default(owner)
}
```

`dinoco/entities/shared/enums.dinoco` owns the enum:

```dinoco
enum AccountType {
    owner
    member
}
```

`dinoco models generate` writes `dinoco/models/account.rs`, with `AccountType` in `dinoco/models/mod.rs`.
