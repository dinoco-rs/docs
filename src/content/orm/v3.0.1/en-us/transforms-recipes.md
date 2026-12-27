# Transform recipes

Each recipe is a transform file (the one a database names with `transform = { file_name = "transform.rs" }`), or the hook to put in one: as a `Transformer` closure (`.on_field(|model, field| ...)`) or as the method of a `DinocoTransformer` (`fn transform_field(&self, model: &Model, field: &mut Field)`), whichever you use.

## Add derives and imports

```rust
use dinoco::codegen::*;

pub fn transformer() -> impl DinocoTransformer {
    Transformer::new()
        .on_model(|model| {
            model.attrs().push(Attribute::derive("validator::Validate"));
            model.imports().push("validator::Validate");
        })
        .on_enum(|item| {
            item.attrs().push(Attribute::derive("strum::Display"));
            item.imports().push("strum::Display");
        })
}
```

The crate providing the derive (`validator`, `strum`) is a dependency of *your* application, so add it to your `Cargo.toml`. A derive whose last path segment Dinoco already derives (`Clone`, `Debug`, `Serialize`, `Deserialize`) is skipped, because deriving the same trait twice does not compile.

## Add attributes to fields

```rust
fn transform_field(&self, model: &Model, field: &mut Field) {
    if field.name().ends_with("_at") {
        let with = if field.ty().is_option() { "chrono::serde::ts_seconds_option" } else { "chrono::serde::ts_seconds" };
        field.attrs().push(Attribute::new("serde").meta("with", with));
    }

    if model.name() == "User" && field.name() == "password_hash" {
        field.attrs().push(Attribute::new("serde").flag("skip_serializing"));
    }

    if field.column().is_unique() && field.ty().is("String") {
        field.attrs().push(Attribute::new("validate").list("length", [Meta::name_value("max", 255)]));
    }
}
```

Attributes are written after the ones Dinoco adds. `field.column()` tells what the field is in the schema (`is_unique()`, `is_primary_key()`, `schema_type()`, `default()`), whatever its Rust type has become.

## Add methods

```rust
fn transform_model(&self, model: &mut Model) {
    let table = format!("{:?}", model.table_name());
    let soft_deleted = model.field("deleted_at").is_some_and(|field| field.ty().is_option());
    let methods = model.impls().inherent();

    if soft_deleted {
        methods.push(Method::new("is_active").returns("bool").body(quote! { self.deleted_at.is_none() }));
    }

    methods.push(Method::function("table").returns("&'static str").body(table));
}
```

Every method pushed into `impls().inherent()` shares the type's one inherent `impl` block, in the order you pushed them.

## Implement a trait

```rust
fn transform_model(&self, model: &mut Model) {
    model.imports().push("std::fmt");
    model.impls().push(
        ImplBlock::for_trait("fmt::Display").method(
            Method::new("fmt")
                .param("formatter", "&mut fmt::Formatter<'_>")
                .returns("fmt::Result")
                .body(r#"write!(formatter, "{}", self.id)"#),
        ),
    );
}
```

A trait with associated items takes them on the block:

```rust
model.impls().push(
    ImplBlock::for_trait("TryFrom<&str>")
        .assoc_type("Error", "String")
        .method(
            Method::function("try_from")
                .param("value", "&str")
                .returns("Result<Self, Self::Error>")
                .body(r#"Err(format!("cannot parse {value}"))"#),
        ),
);
```

## Enums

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

## Every file at once

```rust
fn transform_schema(&self, schema: &mut Schema) {
    schema.imports().push("std::fmt::Debug");

    for model in schema.models_mut() {
        model.attrs().push(Attribute::new("serde").meta("rename_all", "camelCase"));
    }
}
```

## Change a field's type

```rust
fn transform_field(&self, _model: &Model, field: &mut Field) {
    match field.name() {
        // String -> crate::Metadata; a nullable field becomes Option<crate::Metadata>.
        "metadata" => field.set_type("crate::Metadata"),
        // A list kept in a JSON column, read as Vec<String>.
        "tags" => field.set_type(Type::vec("String")),
        // Optional in the API, even though the column is required.
        "nickname" => {
            field.set_nullable(true);
            field.set_optional(true);
        }
        _ => {}
    }
}
```

`set_type` changes only the Rust side: Dinoco does not check that the new type works with the database column. `set_nullable` keeps the schema default in step with the new `Option<...>`, and `set_optional(true)` lets a JSON payload leave the field out (`#[serde(default)]`, plus `skip_serializing_if` when the field is nullable).

## Store an enum in a string column

```rust
fn transform_field(&self, model: &Model, field: &mut Field) {
    if model.name() == "Grant" && field.name() == "permission" {
        field.set_runtime_enum("crate::Permission");
    }
}
```

`crate::Permission` derives [`DinocoRuntimeEnum`](/en-us/docs/orm/guide/defaults-enums#enums-in-string-columns), and the column stays `String` in the schema. Use `set_runtime_enum` rather than `set_type`: it also marks the field `#[dinoco(enum)]`, so an `Option<crate::Permission>` is not taken for a relation, and turns a string `@default("permission:view-users")` into that variant. The enum must implement `Debug`, `Clone`, and `Default`, plus `Serialize`/`Deserialize` when the model derives them.

## Store a struct in a column

`set_runtime_struct` switches a field to a struct that derives `DinocoRuntimeStruct`, while the column keeps its schema type: a newtype such as `Amount(i64)` over an `Integer` column, or a serde struct over a `Json` column.

```rust
fn transform_field(&self, model: &Model, field: &mut Field) {
    match (model.name(), field.name()) {
        ("Transaction", "amount" | "charged_fees") => field.set_runtime_struct("crate::Amount"),
        ("Transaction", "metadata") => field.set_runtime_struct("crate::TransactionMetadata"),
        _ => {}
    }
}
```

Use it rather than `set_type`: it also marks the field `#[dinoco(scalar)]`, so an `Option<crate::Amount>` is not taken for a relation, and turns a schema `@default(...)` into the struct read from that value. Like a runtime enum, the struct must implement `Debug`, `Clone`, and `Default` (models implement `Default`), plus `Serialize`/`Deserialize` when the model derives them.

### A newtype over a column

A tuple struct with one field is stored as that field, and read back through `TryFrom` the column's type — which `From` provides, so a plain conversion is enough:

```rust
#[derive(Debug, Clone, Copy, Default, PartialEq, Serialize, Deserialize, DinocoRuntimeStruct)]
pub struct Amount(i64);

impl From<i64> for Amount {
    fn from(cents: i64) -> Self {
        Amount(cents)
    }
}
```

Implement `TryFrom<i64>` instead to reject values: a row whose column the struct refuses fails to decode, with the error in the message.

### A JSON struct

`#[dinoco(json)]` stores any serde type in a `Json` column, written with `serde_json::to_value` and read with `serde_json::from_value`:

```rust
#[derive(Debug, Clone, Default, Serialize, Deserialize, DinocoRuntimeStruct)]
#[dinoco(json)]
pub struct TransactionMetadata {
    pub source: String,
    pub tags: Vec<String>,
}
```

### Any struct over a column

`#[dinoco(column = i64)]` maps any other struct to a column type: it is written through `From<&Self> for i64` and read through `TryFrom<i64>`.

```rust
#[derive(Debug, Clone, Copy, Default, Serialize, Deserialize, DinocoRuntimeStruct)]
#[dinoco(column = i64)]
pub struct Money {
    cents: u32,
}

impl From<&Money> for i64 {
    fn from(money: &Money) -> Self {
        i64::from(money.cents)
    }
}

impl TryFrom<i64> for Money {
    type Error = std::num::TryFromIntError;

    fn try_from(cents: i64) -> Result<Self, Self::Error> {
        Ok(Money { cents: u32::try_from(cents)? })
    }
}
```

### What the field supports

The struct is read and written wherever the field is: inserts, updates (`x.amount.set(Amount(5))`), filters (`x.amount.gt(Amount(100))`, and the column's own type works too: `x.amount.gt(100)`), `pluck`, `group_by` keys, includes, and transactions. Over a number, `sum` and `avg` work, and over any ordered column `min` and `max`; each is read back as the struct (`Amount`, `Option<Amount>`). Arithmetic updates (`increment`, ...) and `between` stay with the plain types.

## Migrate from custom_derives

Replace each `custom_derives` entry of a 2.x `config` block with a hook. An entry with `into = "enum"` becomes an `on_enum` hook, and `into = "struct"` an `on_model` hook:

```dinoco
config {
    custom_derives = [
        { into = "enum",   derive = "ZodSchema", import = "use zod_rs::prelude::*;" },
        { into = "struct", derive = "Validate",  import = "use validator::Validate;" }
    ]
}
```

becomes, in the transform file the database names (`transform = { file_name = "transform.rs" }` in its `database` block):

```rust
use dinoco::codegen::*;

pub fn transformer() -> impl DinocoTransformer {
    Transformer::new()
        .on_enum(|item| {
            item.attrs().push(Attribute::derive("ZodSchema"));
            item.imports().push("use zod_rs::prelude::*;");
        })
        .on_model(|model| {
            model.attrs().push(Attribute::derive("Validate"));
            model.imports().push("use validator::Validate;");
        })
}
```

and the `custom_derives` key goes away with the `config` block. Unlike `custom_derives`, a transform can look at the model and apply a derive to only some of them.

## Test a transform

The renderers are ordinary functions, so a transform can be tested without touching the filesystem, from any crate that depends on `dinoco_codegen` and `dinoco_compiler`:

```rust
let schema = dinoco_compiler::compile("model User { id String @id  deleted_at DateTime? }")?;
let mut generated = dinoco_codegen::build_schema(&schema);
dinoco_codegen::apply_transformer(&mut generated, &transformer());

let user = generated.model("User").unwrap();
assert!(user.attributes().has_derive("Validate"));
assert!(user.field("deleted_at").unwrap().ty().is_option());

let source = dinoco_codegen::render_model_source(user, &generated.imports_for(user));
assert!(source.contains("use validator::Validate;"));
```

Here `transformer()` is the one from [Add derives and imports](#add-derives-and-imports). The tree can be checked directly (`attributes()`, `field(...)`, `ty()`), and the rendered file as text.

## Limits

- The transformer runs in the Dinoco runner: it sees the schema and the generated tree, not your application's types.
- Models, enums, fields, and relations cannot be renamed: relations, the generated module list, and the `Entity` derive refer to the schema names. Relation types are read-only for the same reason.
- Dinoco renders the tree as valid Rust but does not compile it. A typo in a method body or a type that doesn't exist surfaces the next time you build your application, in the generated file.
