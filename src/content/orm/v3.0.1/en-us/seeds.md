# Seeds

Seeds put the rows every environment needs into the database: roles, countries, plans, settings. They are Rust code in `dinoco/seed.rs`, written with the same models and builders as the application, and `dinoco seed` runs them against the databases of a workspace.

## Write a seed

Create `dinoco/seed.rs` with a `seed` function. It receives a client already connected to the workspace's databases, so each query goes to the database of its model, as in the application:

```rust
// dinoco/seed.rs
use dinoco::DinocoClient;

use super::models::*;

pub async fn seed(client: &DinocoClient) -> dinoco::anyhow::Result<()> {
    dinoco::insert_many::<Role>()
        .values([
            Role::new("admin".to_string(), "Administrator".to_string()),
            Role::new("member".to_string(), "Member".to_string()),
        ])
        .on_conflict_do_nothing(|role| role.id)
        .execute(client)
        .await?;

    Ok(())
}
```

The seed lives inside the generated `dinoco` module, so `super::models::*` (or `super::*`) brings the models in. Besides the models, a seed can use `dinoco` and the dependencies in your package's `Cargo.toml`, but not the rest of your crate: see [What a seed can use](#what-a-seed-can-use).

After creating the file, run `dinoco models generate` once, so the generated `dinoco/mod.rs` declares it:

```rust
/// `dinoco/seed.rs` (or `dinoco/seed/mod.rs`), declared so editors and `cargo check`
/// analyze it; `dinoco seed` runs it through the Dinoco runner.
pub mod seed;
```

That way rust-analyzer and `cargo check` analyze the seed with the rest of the application, and a seed that no longer matches the models fails to compile there first. Your application can also call `dinoco::seed::seed(&client)` itself, for example in tests.

## Run the seeds

```bash
dinoco seed
dinoco seed --workspace production
```

`dinoco seed` resolves the databases of the workspace, chosen the same way as in [`dinoco migrate run`](/en-us/docs/orm/tooling/cli#dinoco-migrate-run), connects to them (fallbacks aside), runs `seed` once, and reports the result. An error returned by the seed, or a panic, fails the command with exit code `1` and the message. Run it after the migrations, so every table the seeds write already exists:

```bash
dinoco migrate run --workspace production
dinoco seed --workspace production
```

## Keep seeds idempotent

`dinoco seed` runs every seed every time; it does not record which rows it wrote. Write each seed so that running it again changes nothing, which also makes it safe in a deploy pipeline:

- insert with [`on_conflict_do_nothing`](/en-us/docs/orm/orm/insert#skip-duplicates-and-return-the-existing-row) on a unique field, so rows already there are skipped;
- to also bring existing rows up to date, update them by their unique field with `update_many`;
- to apply all or nothing, wrap the seed in a [transaction](/en-us/docs/orm/orm/transactions) and pass `tx` to the builders.

## Split seeds into files

For more than a few tables, use `dinoco/seed/mod.rs` instead of `dinoco/seed.rs`, with one file per group. Its `seed` runs the others in order: parents before the rows that reference them.

```
dinoco/seed/
├── mod.rs
├── countries.rs
└── roles.rs
```

```rust
// dinoco/seed/mod.rs
mod countries;
mod roles;

pub async fn seed(client: &dinoco::DinocoClient) -> dinoco::anyhow::Result<()> {
    countries::seed(client).await?;
    roles::seed(client).await?;
    Ok(())
}
```

```rust
// dinoco/seed/roles.rs
use super::super::models::*;

pub async fn seed(client: &dinoco::DinocoClient) -> dinoco::anyhow::Result<()> {
    // ...
    Ok(())
}
```

Use one of the two layouts: Rust rejects a module with both `seed.rs` and `seed/mod.rs`.

## How seeds run

`dinoco seed` builds and runs the seed through the **Dinoco runner**, the Cargo project in `dinoco/.runner/` (self-ignored by Git) that also runs [code transforms](/en-us/docs/orm/guide/transforms#where-the-transform-runs). Its seed program includes the generated `dinoco/mod.rs` with `#[path]`, as a module named `dinoco` as in your application (models and seed included), connects to the workspace's databases, and calls `seed` on the multi-threaded Tokio runtime that `#[tokio::main]` builds.

The runner builds into your project's target directory, with a copy of your `Cargo.lock` and the same dependencies as your package, so it reuses what your application already compiled: the first run builds the runner, and later runs rebuild only what changed. Your crate itself is not built, so your `main` never runs, and neither does any other code of the application. It needs a Rust toolchain wherever `dinoco seed` runs, and prints Cargo's errors if the seed does not compile.

The seed runs in the directory where you run `dinoco seed`, with its environment variables, so it can read files relative to the project, such as `std::fs::read_to_string("dinoco/seed/countries.csv")`. Only the package in the current directory is used, even at the root of a workspace.

## What a seed can use

| From | Available in a seed |
| --- | --- |
| The generated models and enums | Yes: `super::models::*`, `super::*`, or `super::super::models::*` from a file in `dinoco/seed/` |
| `dinoco` | Yes |
| Your package's `[dependencies]` | Yes, with the same versions and features: `serde_json`, `uuid`, a workspace crate by path, ... |
| Your package's `[dev-dependencies]` and `[build-dependencies]` | No |
| Other modules of your crate (`crate::config`, `crate::services`, ...) | No: the runner builds the models and the seed, not your crate |
| `connect()` and the other functions of the generated `dinoco/mod.rs` | Not needed: use the `client` the seed receives, already connected |

When a seed needs code your application also uses, such as a password hasher or the defaults of a settings row, move that code into a crate of its own (a path dependency in your workspace): your application and the seed can then both use it.
