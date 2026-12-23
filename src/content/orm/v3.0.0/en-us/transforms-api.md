# Transform API reference

Everything below is exported by `dinoco::codegen::*` — your project only needs the `dinoco` dependency. A transformer receives the syntax tree of the code Dinoco is about to write, changes it, and Dinoco renders the result.

Mutable accessors are short nouns (`attrs()`, `impls()`, `imports()`) because hooks exist to change things; their read-only counterpart for attributes is `attributes()`, which also works on the snapshots hooks receive.

## DinocoTransformer

```rust
pub trait DinocoTransformer {
    fn transform_schema(&self, _schema: &mut Schema) {}
    fn transform_enum(&self, _item: &mut Enum) {}
    fn transform_variant(&self, _item: &Enum, _variant: &mut Variant) {}
    fn transform_model(&self, _model: &mut Model) {}
    fn transform_field(&self, _model: &Model, _field: &mut Field) {}
    fn transform_relation(&self, _model: &Model, _relation: &mut Relation) {}
}
```

Every method has an empty default; implement only what you need. Hooks run in this order:

1. `transform_schema`, once, with every enum and model.
2. For each enum: `transform_enum`, then `transform_variant` for each variant.
3. For each model: `transform_model`, then `transform_field` for each field, then `transform_relation` for each relation.

`transform_variant`, `transform_field`, and `transform_relation` receive their parent as a read-only **snapshot** taken after the parent's own hook ran. `NoTransform` is the transformer that changes nothing.

## Transformer

A `DinocoTransformer` built from closures: `on_schema`, `on_enum`, `on_variant`, `on_model`, `on_field`, and `on_relation` each add a hook with the signature of the matching trait method, and hooks of one kind run in the order they were added.

```rust
Transformer::new()
    .on_model(|model| model.attrs().push(Attribute::derive("Hash")))
    .on_field(|model, field| { /* ... */ })
```

## Schema

| Method | Description |
| --- | --- |
| `models()` / `models_mut()` | Every model, in schema order |
| `model(name)` / `model_mut(name)` | A model by name |
| `enums()` / `enums_mut()` | Every enum |
| `enum_(name)` / `enum_mut(name)` | An enum by name |
| `imports()` | The `Imports` written into **every** generated file |
| `imports_for(&model)` | The `use` lines of a model's file: the schema's and its own |

## Model

A generated `struct`.

| Method | Description |
| --- | --- |
| `name()` / `table_name()` | The struct and its table |
| `fields()` / `fields_mut()` | Scalar, enum, and many-to-many key fields, in schema order |
| `field(name)` / `field_mut(name)` / `has_field(name)` | A field by name |
| `relations()` / `relations_mut()` | Fields that point to another model |
| `relation(name)` / `relation_mut(name)` / `has_relation(name)` | A relation by name |
| `impls()` | The `Impls` written after the struct |
| `imports()` | The `Imports` of the model's file |
| `attrs()` / `attributes()` | The struct's attributes, to change or to read |
| `has_attribute(path)` / `attribute(path)` / `attribute_mut(path)` / `remove_attribute(path)` | One attribute by path |

The attribute methods of the last row are on `Field`, `Relation`, `Enum`, and `Variant` too.

## Field

| Method | Description |
| --- | --- |
| `name()` | The field name |
| `column()` | The [`Column`](#column): what the field is in the models |
| `ty()` | The [`FieldType`](#fieldtype), with the `Option<...>` of a nullable field |
| `ty_mut()` | The `Type`, to edit in place |
| `set_type(ty)` | Replaces the type; a nullable field stays `Option<ty>` |
| `wrap_type(wrapper)` / `unwrap_type()` | `T` to `wrapper<T>`, and back |
| `is_nullable()` / `set_nullable(bool)` | Whether the type is `Option<...>`; wraps or unwraps it, along with the schema default |
| `is_optional()` / `set_optional(bool)` | Whether serde may leave the field out: `#[serde(default)]`, and `skip_serializing_if` on a nullable field |
| `set_runtime_enum(ty)` | Makes a `String` field hold `ty`, an enum deriving `DinocoRuntimeEnum`; see [Store an enum in a string column](/en-us/docs/orm/guide/transforms-recipes#store-an-enum-in-a-string-column) |
| `set_runtime_struct(ty)` | Makes the field hold `ty`, a struct deriving `DinocoRuntimeStruct`; see [Store a struct in a column](/en-us/docs/orm/guide/transforms-recipes#store-a-struct-in-a-column) |

`ty` arguments take a `&str`, a `String`, or a `Type`.

## FieldType

What `field.ty()` returns: the field's `Type`, plus what the schema knows about it.

| Method | Description |
| --- | --- |
| `is_option()` / `is_vec()` / `is_box()` | The outer wrapper |
| `is_primitive()` | `bool`, `char`, `str`, the integers, and the floats (`String` is not) |
| `is_enum()` | A schema enum, or a runtime enum set with `set_runtime_enum` |
| `is_runtime_struct()` | A struct set with `set_runtime_struct` |
| `inner_type()` / `innermost_type()` | The type inside one wrapper, or inside all of them |
| `name()` / `is(path)` | The last path segment, and a comparison with it |
| `generic_args()` | The generic arguments of the last path segment |
| `as_type()` | The `Type` itself |

## Column

| Method | Description |
| --- | --- |
| `name()` | The column name |
| `schema_type()` | The type in the schema: `String`, `DateTime`, or the enum's name |
| `kind()` | `ColumnKind::Scalar`, `Enum`, or `ManyToManyKey` |
| `is_list()` / `is_nullable()` | `String[]` and `?` in the schema |
| `is_primary_key()` / `is_unique()` | `@id` and `@unique` |
| `default()` | The `@default(...)` as a `ColumnDefault`: `Str`, `Number`, `Bool`, `Enum`, `Now`, `Uuid`, `Snowflake`, `Autoincrement`, or `Expr` |

The column describes the schema: changing the field's Rust type doesn't change it.

## Relation

| Method | Description |
| --- | --- |
| `name()` | The field name |
| `target()` | The schema name of the model it points to |
| `kind()` | `RelationKind::OneToOne`, `ManyToOne`, `OneToMany`, or `ManyToMany` |
| `is_list()` | One-to-many and many-to-many relations hold a `Vec<T>` |
| `ty()` | `Option<Box<T>>` for a to-one relation, `Vec<T>` for a list; the `Entity` derive reads relations from it, so it is read-only |

## Enum and Variant

`Enum` has `name()`, `variants()`, `variants_mut()`, `variant(name)` and `variant_mut(name)` (by Rust name or stored value), `impls()`, `imports()` (written into `dinoco/models/mod.rs`), and the attribute methods. `Variant` has `name()` (PascalCase), `value()` (the value stored in the database), and the attribute methods.

## Attributes

The attributes of an item, in the order they are written.

| Method | Description |
| --- | --- |
| `push(attribute)` | Adds at the end; skips an attribute already present |
| `insert(index, attribute)` | Adds at a position |
| `get(path)` / `get_mut(path)` / `contains(path)` | The first attribute with that path |
| `get_or_insert(path)` | That attribute, added empty when missing |
| `all(path)` | Every attribute with that path |
| `remove(path)` / `retain(f)` / `clear()` | Removes attributes |
| `iter()` / `iter_mut()` / `len()` / `is_empty()` | The attributes |
| `derives()` / `has_derive(path)` / `remove_derive(path)` | The derived traits, compared by the last path segment |

Derives merge into the first `#[derive(...)]`, which is written first, after any doc comments.

## Attribute

| Constructor | Renders |
| --- | --- |
| `Attribute::new("non_exhaustive")` | `#[non_exhaustive]` |
| `Attribute::derive("Hash")` / `Attribute::derives(["Hash", "Eq"])` | `#[derive(Hash, Eq)]` |
| `Attribute::doc("text")` | `/// text`, one line per line |
| `Attribute::parse(source)` | Any attribute, from a string or a `quote!` token stream; `Err(ParseError)` when it isn't one |

| Builder | Adds |
| --- | --- |
| `.meta(name, value)` | `name = value` inside the parentheses |
| `.flag(name)` | `name` |
| `.list(name, metas)` | `name(...)` |
| `.value(value)` | Makes it `#[path = value]` |

| Method | Description |
| --- | --- |
| `path()` / `is(path)` | The path: `serde`, `rustfmt::skip` |
| `metas()` / `get(name)` / `has(name)` | The entries inside the parentheses |
| `get_value(name)` | The value of `name = value`, or of `#[path = value]` |
| `push(meta)` / `set(name, value)` / `remove(name)` / `retain(f)` | Edits the entries in place |
| `args()` | The `AttributeArgs`: `None`, `List`, `Value`, or `Raw` (parentheses whose content is kept verbatim) |

A `Meta` is `Path(name)`, `NameValue(name, value)`, or `List(name, metas)`. A `Value` is `Str` (held unescaped), `Bool`, `Number`, or `Expr` (written as is): `&str` and `String` convert to `Str`, `bool` to `Bool`, and the integer and float types to `Number`; `Value::expr(source)` builds an `Expr` from a string or a token stream, and `Value::parse(source)` reads a literal.

## Type

A Rust type: `Type::Path`, `Reference`, `Tuple`, `Array`, `Slice`, or `Raw` (anything else, such as `dyn Trait`, kept verbatim). `&str` and `String` convert to a `Type` by parsing.

| Function | Description |
| --- | --- |
| `Type::parse(source)` | Reads a type; never fails |
| `Type::option(t)` / `Type::vec(t)` / `Type::boxed(t)` / `Type::reference(t)` | `Option<t>`, `Vec<t>`, `Box<t>`, `&t` |
| `Type::generic(path, args)` | `path<args...>` |
| `.wrapped(wrapper)` | This type inside `wrapper` |

| Method | Description |
| --- | --- |
| `is_option()` / `is_vec()` / `is_box()` / `is_reference()` / `is_unit()` | The kind of type |
| `is_primitive()` | `bool`, `char`, `str`, the integers, and the floats |
| `name()` / `is(path)` | The last path segment; `is` compares the whole path when it has several segments |
| `inner_type()` / `inner_type_mut()` / `innermost_type()` | Inside `Option`, `Vec`, `Box`, `Rc`, `Arc`, `Cell`, `RefCell`, and the single-type collections |
| `generic_args()` / `type_args()` | The arguments of the last path segment |
| `wrap(wrapper)` / `unwrap_inner()` | In place |
| `as_path()` / `as_path_mut()` | The `TypePath`: `leading_colon` and `segments`, each a `PathSegment` with `ident` and `args` (`GenericArg::Type`, `Lifetime`, or `Const`) |

## ImplBlock

```rust
ImplBlock::inherent()                        // impl Type { ... }
ImplBlock::for_trait("TryFrom<&str>")        // impl TryFrom<&str> for Type { ... }
    .assoc_type("Error", "String")           // type Error = String;
    .constant("KIND", "&'static str", "\"user\"")
    .method(Method::new("label"))
    .raw("fn other(&self) {}")               // any item, verbatim
    .attr(Attribute::new("allow").flag("clippy::all"))
```

Its fields are public: `trait_path: Option<Type>`, `attrs`, and `items: Vec<ImplItem>` (`Method`, `Type`, `Const`, or `Raw`). `push(item)` adds an item in place, `methods()` and `method_mut(name)` reach its methods, and `implements(path)` tells which trait it implements. Methods of a trait impl are written without a visibility.

## Method

| Builder | Description |
| --- | --- |
| `Method::new(name)` | A public method taking `&self`, returning `()` |
| `Method::function(name)` | An associated function, without `self` |
| `.receiver(receiver)` | How it takes `self`: `Receiver::Ref`, `RefMut`, `Owned`, or `None` |
| `.param(name, ty)` | Adds a parameter |
| `.returns(ty)` | The return type |
| `.body(text)` | The text between the braces: a string, a `format!`, or a `quote!` token stream |
| `.visibility(visibility)` | In an inherent impl: `Visibility::Public`, `Crate`, or `Private` |
| `.asynchronous()` | An `async fn` |
| `.attr(attribute)` / `.doc(text)` | Attributes and doc comments |

Its fields are public too: `name`, `visibility`, `is_async`, `receiver`, `params: Vec<Param>`, `returns: Option<Type>`, `body`, `attrs`.

## Impls

| Method | Description |
| --- | --- |
| `push(block)` | Adds an `impl` block |
| `inherent()` | The inherent block, created on first use and shared by every method pushed into it |
| `implements(path)` / `of_trait(path)` | The trait impl for `path` |
| `iter()` / `iter_mut()` / `retain(f)` / `len()` / `is_empty()` | The blocks |

## Imports

`push(import)` adds a `use`: `std::fmt`, `use std::fmt`, and `use std::fmt;` are the same import, written once. `contains`, `remove`, `iter` (paths without `use`/`;`), `len`, and `is_empty` complete it. Dinoco doesn't resolve or check imports; a model's go into its file, an enum's into `dinoco/models/mod.rs`, and the schema's into every file. The crate that provides an imported item is still yours to add to `Cargo.toml`.

## Functions

`apply_transformer` is in `dinoco::codegen`; the others are in the `dinoco_codegen` crate, for tests of a transform.

| Function | Description |
| --- | --- |
| `apply_transformer(&mut schema, &transformer)` | Runs a transformer over a `Schema` |
| `build_schema(&compiler_schema)` | Builds the untransformed `Schema` from a database's compiled models |
| `compile_workspace(&project, workspace, &[])` | Compiles the models of every database of a workspace |
| `generate_workspace(&project, workspace, &databases, &[("Main", &transformer)])` | Writes `dinoco/` with a transformer per database applied |
| `render_model_source(&model, &imports)` / `render_models_mod_from(&schema)` | Render the files without writing them — useful in tests |
