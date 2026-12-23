# Receitas de transforms

Cada receita é um arquivo de transform (o que um banco aponta com `transform = { file_name = "transform.rs" }`), ou o hook para colocar em um: como closure do `Transformer` (`.on_field(|model, field| ...)`) ou como método de um `DinocoTransformer` (`fn transform_field(&self, model: &Model, field: &mut Field)`), o que você usar.

## Adicionar derives e imports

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

O crate que fornece o derive (`validator`, `strum`) é uma dependência da *sua* aplicação, então adicione-o ao seu `Cargo.toml`. Um derive cujo último segmento do caminho o Dinoco já deriva (`Clone`, `Debug`, `Serialize`, `Deserialize`) é ignorado, porque derivar a mesma trait duas vezes não compila.

## Adicionar atributos a campos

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

Os atributos são escritos depois dos que o Dinoco adiciona. `field.column()` diz o que o campo é no schema (`is_unique()`, `is_primary_key()`, `schema_type()`, `default()`), seja qual for o tipo Rust que ele tenha virado.

## Adicionar métodos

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

Todo método colocado em `impls().inherent()` compartilha o único bloco `impl` inerente do tipo, na ordem em que você os colocou.

## Implementar uma trait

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

Uma trait com itens associados os recebe no bloco:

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

## Todos os arquivos de uma vez

```rust
fn transform_schema(&self, schema: &mut Schema) {
    schema.imports().push("std::fmt::Debug");

    for model in schema.models_mut() {
        model.attrs().push(Attribute::new("serde").meta("rename_all", "camelCase"));
    }
}
```

## Mudar o tipo de um campo

```rust
fn transform_field(&self, _model: &Model, field: &mut Field) {
    match field.name() {
        // String -> crate::Metadata; um campo anulável vira Option<crate::Metadata>.
        "metadata" => field.set_type("crate::Metadata"),
        // Uma lista guardada numa coluna JSON, lida como Vec<String>.
        "tags" => field.set_type(Type::vec("String")),
        // Opcional na API, mesmo com a coluna obrigatória.
        "nickname" => {
            field.set_nullable(true);
            field.set_optional(true);
        }
        _ => {}
    }
}
```

`set_type` muda só o lado Rust: o Dinoco não verifica se o novo tipo funciona com a coluna do banco. `set_nullable` mantém o default do schema em sintonia com o novo `Option<...>`, e `set_optional(true)` deixa um payload JSON omitir o campo (`#[serde(default)]`, mais `skip_serializing_if` quando o campo é anulável).

## Guardar um enum numa coluna de string

```rust
fn transform_field(&self, model: &Model, field: &mut Field) {
    if model.name() == "Grant" && field.name() == "permission" {
        field.set_runtime_enum("crate::Permission");
    }
}
```

`crate::Permission` deriva [`DinocoRuntimeEnum`](/pt-br/docs/orm/guide/defaults-enums#enums-em-colunas-de-string), e a coluna continua `String` no schema. Use `set_runtime_enum` em vez de `set_type`: ele também marca o field com `#[dinoco(enum)]`, para que um `Option<crate::Permission>` não seja tomado por uma relação, e transforma um `@default("permission:view-users")` de string nessa variante. O enum precisa implementar `Debug`, `Clone` e `Default`, além de `Serialize`/`Deserialize` quando o model os deriva.

## Guardar uma struct numa coluna

`set_runtime_struct` troca um field por uma struct que deriva `DinocoRuntimeStruct`, enquanto a coluna mantém o tipo do schema: um newtype como `Amount(i64)` sobre uma coluna `Integer`, ou uma struct serde sobre uma coluna `Json`.

```rust
fn transform_field(&self, model: &Model, field: &mut Field) {
    match (model.name(), field.name()) {
        ("Transaction", "amount" | "charged_fees") => field.set_runtime_struct("crate::Amount"),
        ("Transaction", "metadata") => field.set_runtime_struct("crate::TransactionMetadata"),
        _ => {}
    }
}
```

Use-o em vez de `set_type`: ele também marca o field com `#[dinoco(scalar)]`, para que um `Option<crate::Amount>` não seja confundido com uma relação, e transforma um `@default(...)` do schema na struct lida desse valor. Como um enum de runtime, a struct precisa implementar `Debug`, `Clone` e `Default` (os models implementam `Default`), além de `Serialize`/`Deserialize` quando o model os deriva.

### Um newtype sobre uma coluna

Uma tuple struct com um field é guardada como esse field, e lida de volta via `TryFrom` do tipo da coluna — que o `From` fornece, então uma conversão simples basta:

```rust
#[derive(Debug, Clone, Copy, Default, PartialEq, Serialize, Deserialize, DinocoRuntimeStruct)]
pub struct Amount(i64);

impl From<i64> for Amount {
    fn from(cents: i64) -> Self {
        Amount(cents)
    }
}
```

Implemente `TryFrom<i64>` no lugar para recusar valores: uma row cuja coluna a struct recusa falha ao decodificar, com o erro na mensagem.

### Uma struct em JSON

`#[dinoco(json)]` guarda qualquer tipo serde numa coluna `Json`, escrito com `serde_json::to_value` e lido com `serde_json::from_value`:

```rust
#[derive(Debug, Clone, Default, Serialize, Deserialize, DinocoRuntimeStruct)]
#[dinoco(json)]
pub struct TransactionMetadata {
    pub source: String,
    pub tags: Vec<String>,
}
```

### Qualquer struct sobre uma coluna

`#[dinoco(column = i64)]` liga qualquer outra struct a um tipo de coluna: ela é escrita via `From<&Self> for i64` e lida via `TryFrom<i64>`.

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

### O que o field suporta

A struct é lida e escrita onde o field estiver: inserts, updates (`x.amount.set(Amount(5))`), filtros (`x.amount.gt(Amount(100))`, e o tipo da própria coluna também serve: `x.amount.gt(100)`), `pluck`, chaves de `group_by`, includes e transactions. Sobre um número, `sum` e `avg` funcionam, e sobre qualquer coluna ordenável, `min` e `max`; cada um volta como a struct (`Amount`, `Option<Amount>`). Updates aritméticos (`increment`, ...) e `between` continuam só com os tipos simples.

## Migrar de custom_derives

Troque cada entrada de `custom_derives` de um bloco `config` da 2.x por um hook. Uma entrada com `into = "enum"` vira um hook `on_enum`, e `into = "struct"` um hook `on_model`:

```dinoco
config {
    custom_derives = [
        { into = "enum",   derive = "ZodSchema", import = "use zod_rs::prelude::*;" },
        { into = "struct", derive = "Validate",  import = "use validator::Validate;" }
    ]
}
```

vira, no arquivo de transform que o banco aponta (`transform = { file_name = "transform.rs" }` no bloco `database` dele):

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

e a chave `custom_derives` some junto com o bloco `config`. Diferente do `custom_derives`, um transform pode olhar o model e aplicar um derive só a alguns deles.

## Testar um transform

Os renderizadores são funções comuns, então um transform pode ser testado sem tocar no sistema de arquivos, a partir de qualquer crate que dependa de `dinoco_codegen` e `dinoco_compiler`:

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

Aqui `transformer()` é o de [Adicionar derives e imports](#adicionar-derives-e-imports). A árvore pode ser verificada diretamente (`attributes()`, `field(...)`, `ty()`), e o arquivo renderizado como texto.

## Limites

- O transformer roda no runner do Dinoco: ele enxerga o schema e a árvore gerada, não os tipos da sua aplicação.
- Models, enums, campos e relações não podem ser renomeados: as relações, a lista de módulos gerada e o derive `Entity` se referem aos nomes do schema. Os tipos das relações são somente leitura pelo mesmo motivo.
- O Dinoco renderiza a árvore como Rust válido, mas não a compila. Um erro de digitação num corpo de método ou um tipo que não existe aparece na próxima vez que você compilar a aplicação, no arquivo gerado.
