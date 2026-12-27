# Code transforms overview

Dinoco generates your models, but the generated Rust is rarely the last word: you want `serde` attributes on timestamp fields, a `Validate` derive, an `is_active()` helper, a `Display` impl. **Code transforms** let you change what gets generated — derives, attributes, types, imports, methods, trait impls — from a Rust file in your project, without editing generated code that would be overwritten on the next run.

> [!WARNING]
> Transforms replace the `custom_derives` setting, which was **removed**. A schema that still declares `custom_derives` now fails to compile with a message pointing here. See [Migrate from custom_derives](/en-us/docs/orm/guide/transforms-recipes#migrate-from-custom-derives).

## How it works

1. `dinoco models generate` (or `dinoco migrate generate`) compiles each database's models folder.
2. Dinoco builds a **syntax tree** of the Rust it is about to write: every model and enum, with its attributes, fields and their types, relations, variants, imports, and `impl` blocks.
3. If the database declares `transform = { file_name = "..." }`, the CLI builds and runs that file through the [Dinoco runner](#where-the-transform-runs). Your `transformer()` receives the tree **mutably**, one piece at a time, and changes it.
4. Dinoco renders the result to `dinoco/models/`.

There is no template language: a transform is ordinary Rust that edits typed values — an `Attribute` is a path with entries, a `Type` is a path with generic arguments — so what you write is checked by the compiler, and Dinoco renders it as valid Rust.

## The transform file

Create a Rust file in `dinoco/`, say `dinoco/transform.rs`, and name it in the database's block of `schema.dinoco`:

```dinoco
database Main {
    database      = "postgresql"
    database_url  = env("DATABASE_URL")
    models_folder = "entities"
    transform     = { file_name = "transform.rs" }
}
```

The file must expose one function, `transformer()`, returning something that implements `DinocoTransformer`. The shortest way is the `Transformer` builder, with one closure per kind of item:

```rust
use dinoco::codegen::*;

pub fn transformer() -> impl DinocoTransformer {
    Transformer::new()
        .on_model(|model| {
            model.attrs().push(Attribute::derive("Hash"));
            model.attrs().push(Attribute::new("serde").meta("rename_all", "camelCase"));
        })
        .on_field(|_model, field| {
            if field.name() == "password_hash" {
                field.attrs().push(Attribute::new("serde").flag("skip_serializing"));
            }
        })
}
```

Then generate as usual:

```bash
dinoco models generate      # or: dinoco migrate generate
```

Whenever the database's `transform` names a file, both commands apply it. Remove the `transform` key and the next generation is back to the plain output. Each database has its own transform, or none: in a workspace with several databases, a transform sees only its database's models, with their [prefixed names](/en-us/docs/orm/orm/multiple-databases#model-names-and-prefixes), and a model the databases share is transformed by the first database that declares it. `dinoco::codegen::*` brings in everything on this page straight from the `dinoco` crate, with no `dinoco_codegen` dependency.

## The hooks

`Transformer` takes one closure per hook, and each `on_*` call adds another one, run in the order they were added:

| Builder method | Runs for | Receives |
| --- | --- | --- |
| `on_schema` | Once | The whole `Schema` (every model and enum) |
| `on_enum` | Every enum | `&mut Enum` |
| `on_variant` | Every enum variant | The parent `&Enum` (read-only) and `&mut Variant` |
| `on_model` | Every model | `&mut Model` |
| `on_field` | Every scalar, enum, and many-to-many key field | The parent `&Model` and `&mut Field` |
| `on_relation` | Every field pointing to another model | The parent `&Model` and `&mut Relation` |

When a transform grows, implement the `DinocoTransformer` trait on a struct instead: its methods are the same hooks (`transform_schema`, `transform_enum`, `transform_variant`, `transform_model`, `transform_field`, `transform_relation`), each with an empty default.

```rust
use dinoco::codegen::*;

struct Project;

impl DinocoTransformer for Project {
    fn transform_model(&self, model: &mut Model) {
        model.attrs().push(Attribute::derive("Hash"));
    }

    fn transform_field(&self, model: &Model, field: &mut Field) {
        if model.name() == "User" && field.name() == "password_hash" {
            field.attrs().push(Attribute::new("serde").flag("skip_serializing"));
        }
    }
}

pub fn transformer() -> impl DinocoTransformer {
    Project
}
```

Hooks run in this order: the schema hook; for every enum its hook, then each variant's; for every model its hook, then each field's, then each relation's. A field or variant hook receives its parent as a read-only snapshot taken after the parent's own hook ran.

## The syntax tree

Every item of the tree has the same shape for attributes, so what works on a model works on a field, a relation, an enum, and a variant:

| Type | What it is | Read | Change |
| --- | --- | --- | --- |
| `Model` | A generated `struct` | `name()`, `table_name()`, `fields()`, `field(name)`, `relations()`, `relation(name)` | `attrs()`, `field_mut(name)`, `impls()`, `imports()` |
| `Field` | A scalar, enum, or many-to-many key field | `name()`, `ty()`, `column()`, `is_nullable()`, `is_optional()` | `attrs()`, `set_type`, `wrap_type`, `set_nullable`, `set_optional`, `set_runtime_enum`, `set_runtime_struct` |
| `Relation` | A field pointing to another model | `name()`, `target()`, `kind()`, `is_list()`, `ty()` | `attrs()` |
| `Enum` | A generated `enum` | `name()`, `variants()`, `variant(name)` | `attrs()`, `variant_mut(name)`, `impls()`, `imports()` |
| `Variant` | One variant of an enum | `name()`, `value()` | `attrs()` |
| `Attribute` | `#[path]`, `#[path(...)]`, `#[path = value]` | `path()`, `metas()`, `get(name)`, `get_value(name)`, `has(name)` | `meta`, `flag`, `list`, `set`, `remove` |
| `Type` | A Rust type | `is_option()`, `is_vec()`, `is_primitive()`, `inner_type()`, `name()`, `is(path)` | `wrap`, `unwrap_inner`, `Type::option(...)`, `Type::generic(...)` |

`attrs()` returns the item's `Attributes` to change them; `attributes()` reads them, which is what you use on the read-only snapshots. Every type and method is in the [API reference](/en-us/docs/orm/guide/transforms-api).

## Attributes

An `Attribute` is built from its path and its entries, and rendered as valid Rust:

```rust
Attribute::new("serde").meta("rename_all", "camelCase");      // #[serde(rename_all = "camelCase")]
Attribute::new("serde").flag("default").meta("rename", "id"); // #[serde(default, rename = "id")]
Attribute::new("validate").list("length", [Meta::name_value("min", 1)]); // #[validate(length(min = 1))]
Attribute::new("deprecated").value("use `name`");             // #[deprecated = "use `name`"]
Attribute::new("non_exhaustive");                             // #[non_exhaustive]
Attribute::doc("The user's display name.");                   // /// The user's display name.
```

A `&str` value is a string literal, so `"camelCase"` is written with its quotes; numbers and booleans are written as literals (`.meta("min", 1)`, `.meta("skip", true)`), and `Value::expr("chrono::Utc::now()")` writes any expression as is. An attribute you already have as text — or as a `quote!` token stream — is parsed into the same tree:

```rust
let attribute = Attribute::parse(r#"#[serde(with = "chrono::serde::ts_seconds")]"#).expect("an attribute");
let attribute = Attribute::parse(quote! { #[validate(email)] }).expect("an attribute");
```

Each item reads and edits its attributes by path:

```rust
fn transform_field(&self, _model: &Model, field: &mut Field) {
    if field.has_attribute("deprecated") {
        field.remove_attribute("deprecated");
    }

    // Edit an attribute Dinoco or another hook added.
    if let Some(serde) = field.attribute_mut("serde") {
        serde.set("rename", "createdAt");   // replaces `rename = ...` or adds it
        serde.remove("skip_serializing");
    }

    let skipped = field.attribute("serde").is_some_and(|serde| serde.has("skip"));
}
```

`attrs().push(...)` skips an attribute that is already there, so a hook that runs twice never duplicates one.

## Derives

A derive is an attribute too:

```rust
fn transform_model(&self, model: &mut Model) {
    model.attrs().push(Attribute::derive("Hash"));
    model.attrs().push(Attribute::derives(["PartialEq", "validator::Validate"]));
    model.imports().push("validator::Validate");
}
```

```rust
#[derive(Debug, Clone, Entity, ::dinoco::serde::Serialize, ::dinoco::serde::Deserialize, Hash, PartialEq, validator::Validate)]
pub struct User { /* ... */ }
```

Derives always merge into the item's one `#[derive(...)]`, written before every other attribute so the attributes a derive introduces can follow it. A trait already derived is skipped, compared by the last path segment: deriving `serde::Serialize` on a model that already derives `::dinoco::serde::Serialize` changes nothing. `attributes().has_derive("Clone")` checks for one, and `attrs().remove_derive("Clone")` takes one out.

## Field types

`field.ty()` describes the field's Rust type, with the `Option<...>` of a nullable field:

```rust
fn transform_field(&self, _model: &Model, field: &mut Field) {
    field.ty().is_option();        // Option<...>
    field.ty().is_vec();           // Vec<...>, a scalar list
    field.ty().is_primitive();     // bool, char, the integers and floats (String is not)
    field.ty().is_enum();          // a schema enum, or a runtime enum
    field.ty().inner_type();       // Some(T) for Option<T>, Vec<T>, Box<T>, ...
    field.ty().is("DateTime");     // the type's last path segment
    field.column().schema_type();  // the type in the models: "DateTime"
}
```

And changes it:

```rust
field.set_type("crate::DocumentNumber");       // String -> crate::DocumentNumber (a nullable field stays Option<...>)
field.wrap_type("Vec");                        // T -> Vec<T>
field.set_nullable(true);                      // T -> Option<T>; false takes the Option out
field.set_optional(true);                      // serde may leave the field out
field.set_runtime_enum("crate::Permission");   // an enum stored in a string column
field.set_runtime_struct("crate::Amount");     // a struct stored in a column of another type
```

`set_nullable` keeps the schema default in step: a `#[dinoco(default = ...)]` is wrapped in `Some(...)`, or taken out of it. `set_optional(true)` adds `#[serde(default)]`, and, on a nullable field, `skip_serializing_if = "::core::option::Option::is_none"`, so a JSON payload may leave the field out; it doesn't change the column. For anything else, `field.ty_mut()` gives the `Type` itself to edit in place.

Use `set_runtime_enum` and `set_runtime_struct` rather than `set_type` for those types: they also mark the field for the `Entity` derive and read the schema `@default` through the new type. See [Store an enum in a string column](/en-us/docs/orm/guide/transforms-recipes#store-an-enum-in-a-string-column) and [Store a struct in a column](/en-us/docs/orm/guide/transforms-recipes#store-a-struct-in-a-column).

## Imports

An **import** is a `use` line written at the top of a generated file, so the derives, traits, and types you reference resolve. Dinoco does not guess what your transform needs: whatever you use in an attribute, type, method, or impl has to be imported — with `imports().push(...)`, on the item that uses it.

```rust
fn transform_model(&self, model: &mut Model) {
    model.imports().push("lib::Trait");          // `use` and `;` are optional
    model.imports().push("use lib::Trait;");     // the same import, written once
    model.imports().push("lib::{Trait, Other}"); // groups work
    model.imports().push("std::fmt as std_fmt"); // so do renames
}
```

- A model's imports go into **its own file**; an enum's go into `dinoco/models/mod.rs`, where the enums live; `schema.imports()` (in `on_schema`) goes into **every** generated file.
- Imports are sorted and written once per file.
- The crate that provides an import is a dependency of *your application* — add it to your `Cargo.toml`. Dinoco writes the `use` line and does not check that it resolves.
- Paths are resolved from the generated file, which sits in `dinoco/models/`. Use `crate::...` for your own code, or an absolute crate path.

## Methods

Methods go into the type's inherent `impl` block, created on first use and shared by every method you push into it:

```rust
fn transform_model(&self, model: &mut Model) {
    let table = format!("{:?}", model.table_name());
    let methods = model.impls().inherent();

    methods.push(Method::new("is_active").returns("bool").body("self.deleted_at.is_none()"));

    methods.push(
        Method::new("with_name")
            .receiver(Receiver::Owned)
            .param("name", "String")
            .returns("Self")
            .body("Self { name, ..self }")
            .attr(Attribute::new("must_use"))
            .doc("Returns a copy with a new name."),
    );

    methods.push(Method::function("table").returns("&'static str").body(table));
}
```

```rust
impl User {
    pub fn is_active(&self) -> bool {
        self.deleted_at.is_none()
    }

    /// Returns a copy with a new name.
    #[must_use]
    pub fn with_name(self, name: String) -> Self {
        Self { name, ..self }
    }

    pub fn table() -> &'static str {
        "user"
    }
}
```

`Method::new` takes `&self`; `.receiver(...)` picks `Receiver::RefMut`, `Receiver::Owned`, or `Receiver::None`, and `Method::function` is an associated function. `.visibility(Visibility::Crate)` and `.asynchronous()` cover the rest. `body` takes anything that implements `ToString`: a string, a `format!`, or a `quote! { ... }` token stream, written on one token-spaced line that `rustfmt` tidies.

## Traits

A trait impl is an `ImplBlock` pushed into `impls()`. Its methods are written without a visibility, as Rust requires. **Import the trait you implement**, or write its full path:

```rust
fn transform_model(&self, model: &mut Model) {
    model.imports().push("std::fmt");
    model.impls().push(
        ImplBlock::for_trait("fmt::Display").method(
            Method::new("fmt")
                .param("formatter", "&mut fmt::Formatter<'_>")
                .returns("fmt::Result")
                .body(r#"write!(formatter, "User({})", self.id)"#),
        ),
    );

    // Associated types and constants.
    model.imports().push("lib::Repository");
    model.impls().push(
        ImplBlock::for_trait("Repository")
            .assoc_type("Id", "String")
            .constant("KIND", "&'static str", r#""user""#)
            .method(Method::new("id").returns("Self::Id").body("self.id.clone()")),
    );

    // A marker trait with nothing to implement.
    model.impls().push(ImplBlock::for_trait("lib::Marker"));
}
```

```rust
impl fmt::Display for User {
    fn fmt(&self, formatter: &mut fmt::Formatter<'_>) -> fmt::Result {
        write!(formatter, "User({})", self.id)
    }
}

impl Repository for User {
    type Id = String;

    const KIND: &'static str = "user";

    fn id(&self) -> Self::Id {
        self.id.clone()
    }
}

impl lib::Marker for User {
}
```

Generic traits take their arguments in the path: `ImplBlock::for_trait("From<UserId>")`. `impls().implements("Display")` tells whether a type already has one.

## Enums

Everything above works for enums too, and `on_variant` reaches each variant:

```rust
pub fn transformer() -> impl DinocoTransformer {
    Transformer::new()
        .on_enum(|item| {
            item.attrs().push(Attribute::derive("Hash"));

            let arms = item
                .variants()
                .map(|variant| format!("Self::{} => {:?},", variant.name(), variant.value()))
                .collect::<String>();
            item.impls().inherent().push(Method::new("label").returns("&'static str").body(format!("match self {{ {arms} }}")));
        })
        .on_variant(|item, variant| {
            if item.name() == "Status" && variant.value() == "legacy" {
                variant.attrs().push(Attribute::new("deprecated"));
            }
        })
}
```

## Everything at once

```rust
use dinoco::codegen::*;

pub fn transformer() -> impl DinocoTransformer {
    Transformer::new()
        .on_schema(|schema| {
            schema.imports().push("crate::traits::Auditable"); // every generated file
        })
        .on_model(|model| {
            model.attrs().push(Attribute::derive("Hash"));

            if model.has_field("deleted_at") {
                model.impls().inherent().push(Method::new("is_active").returns("bool").body("self.deleted_at.is_none()"));
            }

            model.impls().push(
                ImplBlock::for_trait("Auditable")
                    .method(Method::new("audit_id").returns("String").body("self.id.to_string()")),
            );
        })
        .on_field(|_model, field| {
            if field.name().ends_with("_at") && field.ty().is_option() {
                field.attrs().push(Attribute::new("serde").meta("with", "chrono::serde::ts_seconds_option"));
            }
        })
}
```

Running it on `model User { id String @id  deleted_at DateTime? }` produces:

```rust
#[allow(unused_imports)]
use super::*;
use dinoco::Entity;
use crate::traits::Auditable;

#[derive(Debug, Clone, Entity, ::dinoco::serde::Serialize, ::dinoco::serde::Deserialize, Hash)]
#[serde(crate = "::dinoco::serde")]
#[dinoco(table_name = "user")]
pub struct User {
    #[dinoco(primary_key)]
    pub id: String,

    #[serde(with = "chrono::serde::ts_seconds_option")]
    pub deleted_at: Option<::dinoco::chrono::DateTime<::dinoco::chrono::Utc>>,

}

impl User {
    pub fn is_active(&self) -> bool {
        self.deleted_at.is_none()
    }
}

impl Auditable for User {
    fn audit_id(&self) -> String {
        self.id.to_string()
    }
}
```

More copyable examples are in the [recipes](/en-us/docs/orm/guide/transforms-recipes).

## Where the transform runs

The transform is compiled and run by the CLI through the **Dinoco runner**, a small Cargo project it generates in `dinoco/.runner/` (self-ignored by Git) that `#[path]`-includes each database's transform file; [seeds](/en-us/docs/orm/tooling/seeds) run through the same runner. It builds into your project's target directory with a copy of your `Cargo.lock`, and with the same `dinoco` your application uses — the same path when you depend on a local checkout — so it reuses what your application already compiled and rebuilds only when a transform changes. It needs a Rust toolchain wherever `dinoco models generate` runs, and prints Cargo's errors if a transform does not compile. A failing transform stops the generation; Dinoco never falls back to untransformed output.

The transform can use `dinoco::codegen::*` (which includes `quote!`) and `std` — but **not** your application's modules or its other dependencies. That is why the types and traits you *mention* in generated code are only text: they need to exist in your application, not in the transform.

The generated `dinoco/mod.rs` also declares every transform file:

```rust
/// `dinoco/transform.rs`, the transform of `Main`, declared so editors and
/// `cargo check` analyze it; the Dinoco CLI applies it when generating models.
#[path = "transform.rs"]
mod transform;
```

So the file is part of your application's module tree: rust-analyzer gives you completion and errors in it, and `cargo check` compiles it with the rest of your code (its items are unused there, and `dinoco/mod.rs` allows that). This is why the import is `dinoco::codegen::*`: `dinoco` is the only Dinoco crate your application depends on. After you add or remove a database's `transform`, run `dinoco models generate` again so `dinoco/mod.rs` picks it up.

## Generated output is still generated

Generated files are fully rewritten on every run, so put customizations in the transform — never in `dinoco/models/`. Because the transformer runs on every generation, its result is reproducible, reviewable in Git, and identical on every machine.

Dinoco's own attributes are part of the tree you receive (`#[derive(Debug, Clone, Entity, ...)]`, `#[dinoco(...)]`, `#[serde(crate = ...)]`). You can inspect them, and removing one is allowed but can stop the generated code from compiling — that is your call. Dinoco renders the tree as valid Rust, but does not compile it: a method body, a type that doesn't exist, or a missing import shows up the next time you build your application, in the generated file.
