# CLI reference

The `dinoco` binary is the entry point for every project workflow, whether you run it in a terminal, in CI, or in a deploy pipeline. Run it from the Cargo project root: paths like `dinoco/schema.dinoco` are always resolved relative to the current directory.

## Global options

These options work with every command:

| Option | Effect |
| --- | --- |
| `--non-interactive` | Never prompt. A command that needs a decision stops with exit code `2` and names the option that provides it. |
| `--no-color` | Disable colored output. The `NO_COLOR` environment variable does the same. |
| `-v`, `--version` | Print the version. |
| `-h`, `--help` | Print help for the command, with examples. |

## Interactive and non-interactive use

The CLI only asks questions when standard input and standard error are both terminals, `--non-interactive` was not passed, and the `CI` environment variable is not set. Otherwise it never waits for input. It takes every decision from a command-line option, and when an option is missing it stops with exit code `2` and an error that names the option to pass:

```text
error: This migration needs approval.

help: Review the plan above, then pass --yes to approve it.
```

Answers written to a pipe (`echo y | dinoco migrate generate`) are not read. Pass the matching option instead.

The CLI never picks a workspace, a rename, or an enum replacement on your behalf (a schema with a single workspace uses it, since there is nothing to pick). When one of those is needed and nobody can be asked, the command fails before it writes or applies anything.

## Output, colors, and errors

Results go to standard output: section headings, aligned fields, and planned changes marked `+` (addition), `~` (modification), and `-` (removal). Warnings, errors, and progress go to standard error, so redirecting standard output captures only the results.

Colors are used only when the stream is a terminal. `NO_COLOR` and `--no-color` turn them off, and `CLICOLOR_FORCE=1` turns them on for redirected output. Redirected output contains no ANSI escape codes unless you force them.

Errors follow one shape: what failed, the facts it failed on, why (when that is known), and what to do next.

```text
error: Unable to connect to the database.

  Database:  PostgreSQL
  Location:  postgresql://***@127.0.0.1:5432/app

Caused by:
  Failed to create the configured minimum PostgreSQL connections
  Error occurred while creating a new object: error connecting to server
  error connecting to server
  Connection refused (os error 61)

help: Check that the database is running and reachable from this machine.
help: Check that the connection URL and its credentials are correct.
```

The lines under `Caused by:` come from the database driver, unchanged except for hidden credentials.

Connection URLs are always printed with their credentials hidden: the `user:password@` part and password-like query parameters (`password`, `pass`, `pwd`, `sslpassword`, `token`, `secret`) are replaced by `***`.

## Exit codes

| Code | Meaning |
| --- | --- |
| `0` | Success, including "no changes were found". |
| `1` | The operation failed: a connection, schema, SQL, or file error. |
| `2` | The command line is invalid, or a decision is required and no option provided it. |
| `130` | You cancelled a prompt (Esc or Ctrl+C). Nothing was changed. |

## dinoco init

```bash
dinoco init
dinoco init --database postgresql --connection direct
```

Creates `dinoco/migrations/`, `dinoco/entities/` for the models, and a formatted starter `dinoco/schema.dinoco` with a `database Main` block, `database_url = env("DATABASE_URL")` already wired up and `models_folder = "entities"`.

| Option | Values |
| --- | --- |
| `--database` | `postgresql`, `mysql`, or `sqlite`. Asked for when omitted; required without a terminal. |
| `--connection` | `direct` or `pgbouncer`. PostgreSQL only. Asked for when omitted; `direct` without a terminal. |

> [!NOTE]
> If a schema already exists at that path, `init` leaves it untouched and says so instead of overwriting your work. Re-running it is always safe.

The `DINOCO_CLI_INIT_DATABASE` and `DINOCO_CLI_INIT_POSTGRES_CONNECTION` environment variables still answer the same two questions, for scripts written for earlier releases.

## dinoco migrate generate

```bash
dinoco migrate generate
```

This is the complete development-loop command. It compiles and validates the models, inspects the live database, shows the plan, asks for approval, writes and applies the migration, and regenerates the Rust models. In a workspace with several databases, it plans and applies each database in turn, then regenerates the models once.

The output starts with the **Target**: the workspace (when there is one), the database, its fallback when it has one, its location with credentials hidden, the models folder, and the migrations directory (`dinoco/migrations/<database>/`). Every later step uses exactly that target. Then come the **Migration Plan**, with one line per change and a count by kind, the **Data Impact** of destructive changes, and the **Actions** that approval will run. Generating the files and applying them are listed as separate steps, and so is applying the migration to the database's [fallback](/en-us/docs/orm/guide/configuration#fallback-database).

In a terminal, the approval prompt offers to proceed, to show the migration SQL first, or to cancel. When the plan contains destructive changes, the prompt starts on **Cancel**, so pressing Enter alone never approves data loss.

Once the migration is applied, even when the schema had no changes, a **Watch** section lists what changed in the database's [watch setup](/en-us/docs/orm/orm/watch#what-the-cli-sets-up) for the models that declare `@@with_watch_changes`.

### Options

| Option | Effect |
| --- | --- |
| `-w`, `--workspace <NAME>` | Workspace to use. See [Workspaces](#workspaces). |
| `-d`, `--database <NAME>` | Only this database of the workspace. See [Workspaces](#workspaces). |
| `--schema-from <DATABASE>` | Apply the models saved for database `DATABASE` instead of the models folder. See [Workspaces](#workspaces). |
| `-y`, `--yes` | Approve the plan without asking. Plans with destructive changes need `--allow-destructive`. |
| `--allow-destructive` | Approve the plan, including changes that drop or rewrite data. Implies `--yes`. |
| `--create-only` | Write the migration files without applying them. |
| `--accept-renames` | Confirm every rename the planner inferred. |
| `--rename <MAPPING>` | Confirm one inferred rename: `TABLE.OLD=NEW` for a column, `OLD=NEW` for a table. Repeatable. |
| `--no-rename <MAPPING>` | Plan an inferred rename as a removal plus an addition instead. Same format. Repeatable. |
| `--replace-enum-value <MAPPING>` | Move rows off a removed enum value: `ENUM.VALUE=REPLACEMENT`. Repeatable. |
| `--repair-drift` | Approve repairing schema drift (changes made outside Dinoco migrations). |
| `--adopt-baseline` | Approve adopting existing tables that already match the schema as the migration baseline. |

A `--rename` that matches no inferred rename, a malformed mapping, or a replacement value that is not allowed fails with exit code `2`. A typo is never ignored. `--rename`, `--no-rename`, and `--replace-enum-value` describe one database's tables, so in a workspace with several databases they need `--database`.

See [Migrations](/en-us/docs/orm/tooling/migrations) for how renames and enum replacements are planned.

### Create the migration without applying it

```bash
dinoco migrate generate --create-only --yes
```

`--create-only` plans against the live database and writes `up.sql` and `down.sql`, but it does not apply the migration, record it, or regenerate the models. Review the SQL, then run `dinoco migrate run` to apply it and `dinoco models generate` to update the Rust code.

`--create-only` only works when the migration is the whole change. When the database first needs a drift repair, a baseline adoption, or an upgrade of migration history from an earlier release, those change the database, so the command stops with exit code `2` and asks you to run it without `--create-only`.

### In CI

```bash
dinoco migrate generate --non-interactive --yes \
  --rename user.username=display_name \
  --replace-enum-value Status.Processing=Pending
```

Required environment: whatever variable each database's `database_url` names (and its fallback's), plus `SNOWFLAKE_NODE_ID` (or whatever the schema names instead) if any field uses `snowflake()`. PostgreSQL and MySQL plans are computed from the schema without creating any table; SQLite builds the desired schema in a temporary database file that is deleted afterwards.

## dinoco migrate run

```bash
dinoco migrate run
```

Applies every pending `up.sql` in directory order and records each one in `dinoco_migrations`, then reports how many were applied, or that the database is already up to date. This is the command for a deploy pipeline, run after the generated migration files went through review. It never plans a new migration and never prompts, except to pick a workspace and a database.

Use `--workspace name`/`-w name` to apply one workspace's pending migrations, and `--database name`/`-d name` for one of its databases. A database with a fallback applies the same migrations to the fallback right after.

Like `migrate generate`, it then brings the database's [watch setup](/en-us/docs/orm/orm/watch#what-the-cli-sets-up) in line with the models that declare `@@with_watch_changes`: publications, replica identity, and the replication user, created or dropped as the attribute was added or removed. It is never written to migration files, since the replication user's password comes from the environment.

## dinoco models generate

```bash
dinoco models generate
```

Compiles and validates the models of the workspace's databases, then rebuilds the generated Rust module tree, without connecting to a database or touching migrations. A database that declares `transform = { file_name = "..." }` gets that transform applied to its models (see [Code transforms](/en-us/docs/orm/guide/transforms)); the same happens in `migrate generate`. Use it after switching branches, or whenever only the generated code is stale.

This command also accepts `--workspace name`/`-w name`, `--database name`/`-d name`, and `--schema-from name` to generate a database's models from the copy saved for another database. Files of `dinoco/models/` that the selected workspace doesn't generate are removed, so two workspaces' generated code never mixes.

## dinoco seed

```bash
dinoco seed
dinoco seed --workspace production
```

Runs the `seed` function of `dinoco/seed.rs` (or `dinoco/seed/mod.rs`) against the databases of the workspace, chosen and shown in the **Target** section the same way as in `migrate run`; fallbacks aren't seeded. It fails with exit code `2`, before connecting or building anything, when there is no seed, when both layouts exist, or when the models have not been generated yet (run `dinoco models generate` first); an error or panic in the seed, or a seed that does not compile, fails it with exit code `1`. The seed is built and run by the Dinoco runner. See [Seeds](/en-us/docs/orm/tooling/seeds).

## dinoco db reset

```bash
dinoco db reset
dinoco db reset --workspace dev
```

Deletes every table of each database of the workspace (or of the one `--database` names), Dinoco's migration history included, with all of its rows, and every enum type (PostgreSQL keeps enums as types of their own; MySQL and SQLite keep them in their columns). On PostgreSQL it also drops the [watch](/en-us/docs/orm/orm/watch) publications, which would outlive their tables. Run `dinoco migrate run` afterwards to create the schema again from the migrations.

The command shows the **Target** and lists everything it is about to drop, then asks twice:

1. A yes/no question, `no` by default.
2. A random 8-digit confirmation code, printed right above the prompt, that you type back.

A `no`, a wrong code, or `Esc` cancels with exit code `130` and changes nothing. Both answers are always asked in a terminal: without one (`--non-interactive`, `CI`, or no TTY) the command fails with exit code `2` after listing what it would drop, and no option or environment variable skips the confirmations. A database with no tables or enums is left alone without asking, and fallbacks are never reset. When the schema defines workspaces, it asks which one to reset, or takes `--workspace name`/`-w name`, and then which of its databases, or takes `--database name`/`-d name`.

> [!DANGER]
> A reset can't be undone. Check the **Target** before typing the code: it names the database and workspace that are about to be emptied.

## Workspaces

When the schema defines workspaces, every command needs to know which one to use:

- `--workspace name` selects it. An unknown name fails with exit code `2` and lists the defined workspaces.
- When the schema defines a single workspace, it is used, and the **Target** section shows it.
- `--database name` without `--workspace` picks the workspace that runs that database. When several do, the CLI asks among them, and without a terminal it fails with exit code `2`.
- Otherwise the CLI asks which workspace to use, listing each one with its databases. Without a terminal, the command fails with exit code `2` and asks for `--workspace`.

A database belongs to no workspace in particular: a workspace only groups the databases one part of the application uses, and each database keeps its migrations in `dinoco/migrations/<database>/` whichever workspace runs them. So in a workspace with several databases, `migrate generate`, `migrate run`, `models generate`, and `db reset` then ask which database to use: all of them, the first choice, or one. `seed` always runs on all of them.

- `--database name` (`-d name`) answers that question. An unknown name fails with exit code `2` and lists the workspace's databases, and a fallback's name points to its primary.
- Without a terminal and without `--database`, the command works on every database of the workspace, so deploy pipelines don't change.
- A schema without workspaces has one database, which is used.

`migrate generate` and `models generate` then ask which models to use, for one database, when another database already has [saved models](/en-us/docs/orm/guide/configuration#saved-models-per-database): the models folder, the models you edit, or the copy saved for another database, such as DevMain's when you target ProdMain. The **Target** section shows the models that were picked.

- `--schema-from name` answers that question: `dinoco migrate generate -w prod -d ProdMain --schema-from DevMain` applies DevMain's saved models to ProdMain. A name that isn't a `database` block, or a database without saved models yet, fails with exit code `2`, and so does a workspace with several databases without `--database`.
- Without a terminal and without `--schema-from`, the models folder is used.
- When the models come from another database, they are saved as the selected database's copy once the command succeeds. Only the models and enums come from the copy: the connection still comes from the selected database's block, and no file you edit is changed.

## Environment variables from earlier releases

These variables keep working, so existing scripts don't break. New scripts should use the options instead.

| Variable | Equivalent |
| --- | --- |
| `DINOCO_CLI_CONFIRM_MIGRATION=true` | Approves the plan as shown, destructive changes and inferred renames included, like `--allow-destructive --accept-renames`. Removed enum values that rows still use are left unchanged, with a warning. |
| `DINOCO_CLI_CONFIRM_DESTRUCTIVE=true` | The same, for plans with destructive changes. |
| `DINOCO_CLI_CONFIRM_DRIFT=true` | `--repair-drift --adopt-baseline`. |
| `DINOCO_CLI_INIT_DATABASE`, `DINOCO_CLI_INIT_POSTGRES_CONNECTION` | `init --database`, `init --connection`. |

## Recommended workflow

```bash
# One time, when setting up the project
dinoco init

# After every change to the models
dinoco migrate generate

# When deploying to another environment
dinoco migrate run
dinoco seed

# When one database should get the models another one was generated with
dinoco migrate generate --workspace prod --database ProdMain --schema-from DevMain

# When only one database of the workspace changed
dinoco migrate generate --workspace prod --database Billing

# When only the generated Rust code is stale
dinoco models generate
```

> [!TIP]
> The CLI loads a local `.env` file when one is present. Commit a safe `.env.example` documenting which variables a fresh clone needs, and never commit the real `.env` with credentials in it.
