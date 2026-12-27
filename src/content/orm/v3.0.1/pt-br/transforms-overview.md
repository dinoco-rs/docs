# Visão geral dos code transforms

O Dinoco gera seus models, mas o Rust gerado raramente é a palavra final: você quer atributos `serde` nos campos de timestamp, um derive `Validate`, um helper `is_active()`, um impl de `Display`. Os **code transforms** permitem mudar o que é gerado — derives, atributos, tipos, imports, métodos, impls de trait — a partir de um arquivo Rust do seu projeto, sem editar código gerado que seria sobrescrito na próxima execução.

> [!WARNING]
> Os transforms substituem a configuração `custom_derives`, que foi **removida**. Um schema que ainda declara `custom_derives` agora falha ao compilar com uma mensagem apontando para cá. Veja [Migrar de custom_derives](/pt-br/docs/orm/guide/transforms-recipes#migrar-de-custom-derives).

## Como funciona

1. `dinoco models generate` (ou `dinoco migrate generate`) compila a pasta de models de cada banco.
2. O Dinoco monta uma **árvore de sintaxe** do Rust que vai escrever: cada model e enum, com seus atributos, campos e respectivos tipos, relações, variantes, imports e blocos `impl`.
3. Se o banco declara `transform = { file_name = "..." }`, a CLI compila e executa esse arquivo pelo [runner do Dinoco](#onde-o-transform-roda). O seu `transformer()` recebe a árvore **mutável**, uma peça por vez, e a altera.
4. O Dinoco renderiza o resultado em `dinoco/models/`.

Não há linguagem de template: um transform é Rust comum editando valores tipados — um `Attribute` é um caminho com entradas, um `Type` é um caminho com argumentos genéricos —, então o que você escreve é checado pelo compilador, e o Dinoco o renderiza como Rust válido.

## O arquivo de transform

Crie um arquivo Rust em `dinoco/`, por exemplo `dinoco/transform.rs`, e aponte ele no bloco do banco no `schema.dinoco`:

```dinoco
database Main {
    database      = "postgresql"
    database_url  = env("DATABASE_URL")
    models_folder = "entities"
    transform     = { file_name = "transform.rs" }
}
```

O arquivo precisa expor uma função, `transformer()`, que retorna algo que implementa `DinocoTransformer`. O jeito mais curto é o builder `Transformer`, com uma closure por tipo de item:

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

Depois gere como sempre:

```bash
dinoco models generate      # ou: dinoco migrate generate
```

Sempre que o `transform` do banco aponta um arquivo, os dois comandos o aplicam. Remova a chave `transform` e a próxima geração volta à saída padrão. Cada banco tem o seu transform, ou nenhum: num workspace com vários bancos, um transform enxerga só os models do seu banco, com os [nomes com prefixo](/pt-br/docs/orm/orm/multiple-databases#nomes-dos-models-e-prefixos), e um model que os bancos compartilham é transformado pelo primeiro banco que o declara. `dinoco::codegen::*` traz tudo que aparece nesta página direto do crate `dinoco`, sem precisar da dependência `dinoco_codegen`.

## Os hooks

O `Transformer` recebe uma closure por hook, e cada chamada `on_*` adiciona mais uma, executadas na ordem em que foram adicionadas:

| Método do builder | Roda para | Recebe |
| --- | --- | --- |
| `on_schema` | Uma vez | O `Schema` inteiro (todos os models e enums) |
| `on_enum` | Cada enum | `&mut Enum` |
| `on_variant` | Cada variante de enum | O `&Enum` pai (somente leitura) e `&mut Variant` |
| `on_model` | Cada model | `&mut Model` |
| `on_field` | Cada campo escalar, de enum e de chave many-to-many | O `&Model` pai e `&mut Field` |
| `on_relation` | Cada campo que aponta para outro model | O `&Model` pai e `&mut Relation` |

Quando o transform cresce, implemente a trait `DinocoTransformer` numa struct: os métodos dela são os mesmos hooks (`transform_schema`, `transform_enum`, `transform_variant`, `transform_model`, `transform_field`, `transform_relation`), cada um com um padrão vazio.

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

Os hooks rodam nesta ordem: o hook do schema; para cada enum, o hook dele e depois o de cada variante; para cada model, o hook dele, depois o de cada campo e depois o de cada relação. Um hook de campo ou de variante recebe o pai como uma cópia somente leitura, tirada depois que o hook do próprio pai rodou.

## A árvore de sintaxe

Todo item da árvore tem a mesma forma para atributos, então o que funciona num model funciona num campo, numa relação, num enum e numa variante:

| Tipo | O que é | Leitura | Alteração |
| --- | --- | --- | --- |
| `Model` | Uma `struct` gerada | `name()`, `table_name()`, `fields()`, `field(name)`, `relations()`, `relation(name)` | `attrs()`, `field_mut(name)`, `impls()`, `imports()` |
| `Field` | Um campo escalar, de enum ou de chave many-to-many | `name()`, `ty()`, `column()`, `is_nullable()`, `is_optional()` | `attrs()`, `set_type`, `wrap_type`, `set_nullable`, `set_optional`, `set_runtime_enum`, `set_runtime_struct` |
| `Relation` | Um campo que aponta para outro model | `name()`, `target()`, `kind()`, `is_list()`, `ty()` | `attrs()` |
| `Enum` | Um `enum` gerado | `name()`, `variants()`, `variant(name)` | `attrs()`, `variant_mut(name)`, `impls()`, `imports()` |
| `Variant` | Uma variante de um enum | `name()`, `value()` | `attrs()` |
| `Attribute` | `#[path]`, `#[path(...)]`, `#[path = value]` | `path()`, `metas()`, `get(name)`, `get_value(name)`, `has(name)` | `meta`, `flag`, `list`, `set`, `remove` |
| `Type` | Um tipo Rust | `is_option()`, `is_vec()`, `is_primitive()`, `inner_type()`, `name()`, `is(path)` | `wrap`, `unwrap_inner`, `Type::option(...)`, `Type::generic(...)` |

`attrs()` retorna os `Attributes` do item para alterá-los; `attributes()` só os lê, e é o que você usa nas cópias somente leitura. Todos os tipos e métodos estão na [referência da API](/pt-br/docs/orm/guide/transforms-api).

## Atributos

Um `Attribute` é montado a partir do caminho e das entradas, e renderizado como Rust válido:

```rust
Attribute::new("serde").meta("rename_all", "camelCase");      // #[serde(rename_all = "camelCase")]
Attribute::new("serde").flag("default").meta("rename", "id"); // #[serde(default, rename = "id")]
Attribute::new("validate").list("length", [Meta::name_value("min", 1)]); // #[validate(length(min = 1))]
Attribute::new("deprecated").value("use `name`");             // #[deprecated = "use `name`"]
Attribute::new("non_exhaustive");                             // #[non_exhaustive]
Attribute::doc("The user's display name.");                   // /// The user's display name.
```

Um valor `&str` é uma string literal, então `"camelCase"` é escrito com as aspas; números e booleanos são escritos como literais (`.meta("min", 1)`, `.meta("skip", true)`), e `Value::expr("chrono::Utc::now()")` escreve qualquer expressão como está. Um atributo que você já tem como texto — ou como um token stream do `quote!` — é lido para a mesma árvore:

```rust
let attribute = Attribute::parse(r#"#[serde(with = "chrono::serde::ts_seconds")]"#).expect("an attribute");
let attribute = Attribute::parse(quote! { #[validate(email)] }).expect("an attribute");
```

Cada item lê e edita os próprios atributos pelo caminho:

```rust
fn transform_field(&self, _model: &Model, field: &mut Field) {
    if field.has_attribute("deprecated") {
        field.remove_attribute("deprecated");
    }

    // Edita um atributo que o Dinoco ou outro hook adicionou.
    if let Some(serde) = field.attribute_mut("serde") {
        serde.set("rename", "createdAt");   // substitui `rename = ...` ou o adiciona
        serde.remove("skip_serializing");
    }

    let skipped = field.attribute("serde").is_some_and(|serde| serde.has("skip"));
}
```

`attrs().push(...)` ignora um atributo que já está lá, então um hook que roda duas vezes nunca o duplica.

## Derives

Um derive também é um atributo:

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

Os derives sempre se juntam no único `#[derive(...)]` do item, escrito antes de todos os outros atributos, para que os atributos que um derive introduz possam vir depois dele. Uma trait já derivada é ignorada, comparada pelo último segmento do caminho: derivar `serde::Serialize` num model que já deriva `::dinoco::serde::Serialize` não muda nada. `attributes().has_derive("Clone")` verifica se existe um, e `attrs().remove_derive("Clone")` o remove.

## Tipos de campos

`field.ty()` descreve o tipo Rust do campo, com o `Option<...>` de um campo anulável:

```rust
fn transform_field(&self, _model: &Model, field: &mut Field) {
    field.ty().is_option();        // Option<...>
    field.ty().is_vec();           // Vec<...>, uma lista escalar
    field.ty().is_primitive();     // bool, char, os inteiros e floats (String não é)
    field.ty().is_enum();          // um enum do schema, ou um enum de runtime
    field.ty().inner_type();       // Some(T) para Option<T>, Vec<T>, Box<T>, ...
    field.ty().is("DateTime");     // o último segmento do caminho do tipo
    field.column().schema_type();  // o tipo nos models: "DateTime"
}
```

E o altera:

```rust
field.set_type("crate::DocumentNumber");       // String -> crate::DocumentNumber (um campo anulável continua Option<...>)
field.wrap_type("Vec");                        // T -> Vec<T>
field.set_nullable(true);                      // T -> Option<T>; false tira o Option
field.set_optional(true);                      // o serde pode omitir o campo
field.set_runtime_enum("crate::Permission");   // um enum guardado numa coluna de string
field.set_runtime_struct("crate::Amount");     // uma struct guardada numa coluna de outro tipo
```

`set_nullable` mantém o default do schema em sintonia: um `#[dinoco(default = ...)]` é envolvido em `Some(...)`, ou tirado dele. `set_optional(true)` adiciona `#[serde(default)]` e, num campo anulável, `skip_serializing_if = "::core::option::Option::is_none"`, para que um payload JSON possa omitir o campo; ele não muda a coluna. Para qualquer outra coisa, `field.ty_mut()` dá o próprio `Type` para editar no lugar.

Use `set_runtime_enum` e `set_runtime_struct` em vez de `set_type` para esses tipos: eles também marcam o campo para o derive `Entity` e leem o `@default` do schema pelo novo tipo. Veja [Guardar um enum numa coluna de string](/pt-br/docs/orm/guide/transforms-recipes#guardar-um-enum-numa-coluna-de-string) e [Guardar uma struct numa coluna](/pt-br/docs/orm/guide/transforms-recipes#guardar-uma-struct-numa-coluna).

## Imports

Um **import** é uma linha `use` escrita no topo de um arquivo gerado, para que os derives, traits e tipos que você referencia sejam resolvidos. O Dinoco não adivinha o que o seu transform precisa: tudo que você usa num atributo, tipo, método ou impl precisa ser importado — com `imports().push(...)`, no item que o usa.

```rust
fn transform_model(&self, model: &mut Model) {
    model.imports().push("lib::Trait");          // `use` e `;` são opcionais
    model.imports().push("use lib::Trait;");     // o mesmo import, escrito uma vez
    model.imports().push("lib::{Trait, Other}"); // grupos funcionam
    model.imports().push("std::fmt as std_fmt"); // renomeações também
}
```

- Os imports de um model vão para **o arquivo dele**; os de um enum vão para `dinoco/models/mod.rs`, onde ficam os enums; `schema.imports()` (no `on_schema`) vai para **todos** os arquivos gerados.
- Os imports são ordenados e escritos uma vez por arquivo.
- O crate que fornece um import é uma dependência da *sua aplicação* — adicione-o ao seu `Cargo.toml`. O Dinoco escreve a linha `use` e não verifica se ela resolve.
- Os caminhos são resolvidos a partir do arquivo gerado, que fica em `dinoco/models/`. Use `crate::...` para o seu próprio código, ou um caminho absoluto de crate.

## Métodos

Os métodos vão para o bloco `impl` inerente do tipo, criado no primeiro uso e compartilhado por todos os métodos que você colocar nele:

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

`Method::new` recebe `&self`; `.receiver(...)` escolhe `Receiver::RefMut`, `Receiver::Owned` ou `Receiver::None`, e `Method::function` é uma função associada. `.visibility(Visibility::Crate)` e `.asynchronous()` cobrem o resto. `body` aceita qualquer coisa que implemente `ToString`: uma string, um `format!` ou um token stream do `quote! { ... }`, escrito numa linha com tokens espaçados que o `rustfmt` arruma.

## Traits

Um impl de trait é um `ImplBlock` colocado em `impls()`. Os métodos dele são escritos sem visibilidade, como o Rust exige. **Importe a trait que você implementa**, ou escreva o caminho completo:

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

    // Tipos e constantes associados.
    model.imports().push("lib::Repository");
    model.impls().push(
        ImplBlock::for_trait("Repository")
            .assoc_type("Id", "String")
            .constant("KIND", "&'static str", r#""user""#)
            .method(Method::new("id").returns("Self::Id").body("self.id.clone()")),
    );

    // Uma trait marcadora, sem nada para implementar.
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

Traits genéricas recebem os argumentos no caminho: `ImplBlock::for_trait("From<UserId>")`. `impls().implements("Display")` diz se o tipo já tem um.

## Enums

Tudo acima também funciona para enums, e o `on_variant` alcança cada variante:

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

## Tudo junto

```rust
use dinoco::codegen::*;

pub fn transformer() -> impl DinocoTransformer {
    Transformer::new()
        .on_schema(|schema| {
            schema.imports().push("crate::traits::Auditable"); // todos os arquivos gerados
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

Rodar isso em `model User { id String @id  deleted_at DateTime? }` produz:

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

Mais exemplos para copiar estão nas [receitas](/pt-br/docs/orm/guide/transforms-recipes).

## Onde o transform roda

O transform é compilado e executado pela CLI através do **runner do Dinoco**, um pequeno projeto Cargo que ela gera em `dinoco/.runner/` (ignorado pelo Git por conta própria) e que inclui o arquivo de transform de cada banco com `#[path]`; as [seeds](/pt-br/docs/orm/tooling/seeds) rodam pelo mesmo runner. Ele compila no diretório target do seu projeto, com uma cópia do seu `Cargo.lock` e com o mesmo `dinoco` que a sua aplicação usa — o mesmo caminho quando você depende de um checkout local —, então reaproveita o que a aplicação já compilou e só recompila quando um transform muda. Ele precisa de uma toolchain Rust onde quer que `dinoco models generate` rode, e imprime os erros do Cargo se um transform não compila. Um transform que falha interrompe a geração; o Dinoco nunca volta para a saída sem transform.

O transform pode usar `dinoco::codegen::*` (que inclui o `quote!`) e a `std` — mas **não** os módulos da sua aplicação nem as outras dependências dela. Por isso os tipos e traits que você *menciona* no código gerado são só texto: eles precisam existir na sua aplicação, não no transform.

O `dinoco/mod.rs` gerado também declara cada arquivo de transform:

```rust
/// `dinoco/transform.rs`, the transform of `Main`, declared so editors and
/// `cargo check` analyze it; the Dinoco CLI applies it when generating models.
#[path = "transform.rs"]
mod transform;
```

Assim o arquivo faz parte da árvore de módulos da sua aplicação: o rust-analyzer dá autocompletar e erros nele, e o `cargo check` o compila com o resto do código (os itens dele não são usados ali, e o `dinoco/mod.rs` permite isso). É por isso que o import é `dinoco::codegen::*`: `dinoco` é o único crate do Dinoco de que a sua aplicação depende. Depois de adicionar ou remover o `transform` de um banco, rode `dinoco models generate` de novo para o `dinoco/mod.rs` acompanhar.

## O código gerado continua gerado

Os arquivos gerados são reescritos por completo a cada execução, então coloque as customizações no transform — nunca em `dinoco/models/`. Como o transformer roda a cada geração, o resultado é reproduzível, revisável no Git e idêntico em todas as máquinas.

Os atributos do próprio Dinoco fazem parte da árvore que você recebe (`#[derive(Debug, Clone, Entity, ...)]`, `#[dinoco(...)]`, `#[serde(crate = ...)]`). Você pode inspecioná-los, e remover um é permitido, mas pode fazer o código gerado parar de compilar — a decisão é sua. O Dinoco renderiza a árvore como Rust válido, mas não a compila: um corpo de método, um tipo que não existe ou um import que falta aparece na próxima vez que você compilar a aplicação, no arquivo gerado.
