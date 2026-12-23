# Referência da API de transforms

Tudo abaixo é exportado por `dinoco::codegen::*` — seu projeto só precisa da dependência `dinoco`. Um transformer recebe a árvore de sintaxe do código que o Dinoco vai escrever, altera essa árvore, e o Dinoco renderiza o resultado.

Os acessores mutáveis são substantivos curtos (`attrs()`, `impls()`, `imports()`) porque os hooks existem para mudar coisas; a contraparte somente leitura para atributos é `attributes()`, que também funciona nas cópias que os hooks recebem.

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

Todo método tem um padrão vazio; implemente só o que precisar. Os hooks rodam nesta ordem:

1. `transform_schema`, uma vez, com todos os enums e models.
2. Para cada enum: `transform_enum` e depois `transform_variant` para cada variante.
3. Para cada model: `transform_model`, depois `transform_field` para cada campo e depois `transform_relation` para cada relação.

`transform_variant`, `transform_field` e `transform_relation` recebem o pai como uma **cópia** somente leitura, tirada depois que o hook do próprio pai rodou. `NoTransform` é o transformer que não muda nada.

## Transformer

Um `DinocoTransformer` montado a partir de closures: `on_schema`, `on_enum`, `on_variant`, `on_model`, `on_field` e `on_relation` adicionam, cada um, um hook com a assinatura do método correspondente da trait, e os hooks do mesmo tipo rodam na ordem em que foram adicionados.

```rust
Transformer::new()
    .on_model(|model| model.attrs().push(Attribute::derive("Hash")))
    .on_field(|model, field| { /* ... */ })
```

## Schema

| Método | Descrição |
| --- | --- |
| `models()` / `models_mut()` | Todos os models, na ordem do schema |
| `model(name)` / `model_mut(name)` | Um model pelo nome |
| `enums()` / `enums_mut()` | Todos os enums |
| `enum_(name)` / `enum_mut(name)` | Um enum pelo nome |
| `imports()` | Os `Imports` escritos em **todos** os arquivos gerados |
| `imports_for(&model)` | As linhas `use` do arquivo de um model: as do schema e as dele |

## Model

Uma `struct` gerada.

| Método | Descrição |
| --- | --- |
| `name()` / `table_name()` | A struct e a tabela dela |
| `fields()` / `fields_mut()` | Campos escalares, de enum e de chave many-to-many, na ordem do schema |
| `field(name)` / `field_mut(name)` / `has_field(name)` | Um campo pelo nome |
| `relations()` / `relations_mut()` | Campos que apontam para outro model |
| `relation(name)` / `relation_mut(name)` / `has_relation(name)` | Uma relação pelo nome |
| `impls()` | Os `Impls` escritos depois da struct |
| `imports()` | Os `Imports` do arquivo do model |
| `attrs()` / `attributes()` | Os atributos da struct, para alterar ou para ler |
| `has_attribute(path)` / `attribute(path)` / `attribute_mut(path)` / `remove_attribute(path)` | Um atributo pelo caminho |

Os métodos de atributo da última linha também existem em `Field`, `Relation`, `Enum` e `Variant`.

## Field

| Método | Descrição |
| --- | --- |
| `name()` | O nome do campo |
| `column()` | A [`Column`](#column): o que o campo é nos models |
| `ty()` | O [`FieldType`](#fieldtype), com o `Option<...>` de um campo anulável |
| `ty_mut()` | O `Type`, para editar no lugar |
| `set_type(ty)` | Troca o tipo; um campo anulável continua `Option<ty>` |
| `wrap_type(wrapper)` / `unwrap_type()` | De `T` para `wrapper<T>`, e de volta |
| `is_nullable()` / `set_nullable(bool)` | Se o tipo é `Option<...>`; envolve ou desembrulha o tipo, junto com o default do schema |
| `is_optional()` / `set_optional(bool)` | Se o serde pode omitir o campo: `#[serde(default)]` e, num campo anulável, `skip_serializing_if` |
| `set_runtime_enum(ty)` | Faz um campo `String` guardar `ty`, um enum que deriva `DinocoRuntimeEnum`; veja [Guardar um enum numa coluna de string](/pt-br/docs/orm/guide/transforms-recipes#guardar-um-enum-numa-coluna-de-string) |
| `set_runtime_struct(ty)` | Faz o campo guardar `ty`, uma struct que deriva `DinocoRuntimeStruct`; veja [Guardar uma struct numa coluna](/pt-br/docs/orm/guide/transforms-recipes#guardar-uma-struct-numa-coluna) |

Os argumentos `ty` aceitam um `&str`, uma `String` ou um `Type`.

## FieldType

O que `field.ty()` retorna: o `Type` do campo, mais o que o schema sabe sobre ele.

| Método | Descrição |
| --- | --- |
| `is_option()` / `is_vec()` / `is_box()` | O wrapper externo |
| `is_primitive()` | `bool`, `char`, `str`, os inteiros e os floats (`String` não é) |
| `is_enum()` | Um enum do schema, ou um enum de runtime definido com `set_runtime_enum` |
| `is_runtime_struct()` | Uma struct definida com `set_runtime_struct` |
| `inner_type()` / `innermost_type()` | O tipo dentro de um wrapper, ou dentro de todos eles |
| `name()` / `is(path)` | O último segmento do caminho, e uma comparação com ele |
| `generic_args()` | Os argumentos genéricos do último segmento do caminho |
| `as_type()` | O próprio `Type` |

## Column

| Método | Descrição |
| --- | --- |
| `name()` | O nome da coluna |
| `schema_type()` | O tipo no schema: `String`, `DateTime` ou o nome do enum |
| `kind()` | `ColumnKind::Scalar`, `Enum` ou `ManyToManyKey` |
| `is_list()` / `is_nullable()` | `String[]` e `?` no schema |
| `is_primary_key()` / `is_unique()` | `@id` e `@unique` |
| `default()` | O `@default(...)` como um `ColumnDefault`: `Str`, `Number`, `Bool`, `Enum`, `Now`, `Uuid`, `Snowflake`, `Autoincrement` ou `Expr` |

A coluna descreve o schema: mudar o tipo Rust do campo não a altera.

## Relation

| Método | Descrição |
| --- | --- |
| `name()` | O nome do campo |
| `target()` | O nome, no schema, do model para o qual aponta |
| `kind()` | `RelationKind::OneToOne`, `ManyToOne`, `OneToMany` ou `ManyToMany` |
| `is_list()` | Relações one-to-many e many-to-many guardam um `Vec<T>` |
| `ty()` | `Option<Box<T>>` numa relação to-one, `Vec<T>` numa lista; o derive `Entity` lê as relações a partir dele, então é somente leitura |

## Enum e Variant

`Enum` tem `name()`, `variants()`, `variants_mut()`, `variant(name)` e `variant_mut(name)` (pelo nome Rust ou pelo valor guardado), `impls()`, `imports()` (escritos em `dinoco/models/mod.rs`) e os métodos de atributo. `Variant` tem `name()` (em PascalCase), `value()` (o valor guardado no banco) e os métodos de atributo.

## Attributes

Os atributos de um item, na ordem em que são escritos.

| Método | Descrição |
| --- | --- |
| `push(attribute)` | Adiciona no fim; ignora um atributo que já existe |
| `insert(index, attribute)` | Adiciona numa posição |
| `get(path)` / `get_mut(path)` / `contains(path)` | O primeiro atributo com esse caminho |
| `get_or_insert(path)` | Esse atributo, adicionado vazio quando falta |
| `all(path)` | Todos os atributos com esse caminho |
| `remove(path)` / `retain(f)` / `clear()` | Remove atributos |
| `iter()` / `iter_mut()` / `len()` / `is_empty()` | Os atributos |
| `derives()` / `has_derive(path)` / `remove_derive(path)` | As traits derivadas, comparadas pelo último segmento do caminho |

Os derives se juntam no primeiro `#[derive(...)]`, que é escrito primeiro, depois dos doc comments.

## Attribute

| Construtor | Renderiza |
| --- | --- |
| `Attribute::new("non_exhaustive")` | `#[non_exhaustive]` |
| `Attribute::derive("Hash")` / `Attribute::derives(["Hash", "Eq"])` | `#[derive(Hash, Eq)]` |
| `Attribute::doc("text")` | `/// text`, uma linha por linha |
| `Attribute::parse(source)` | Qualquer atributo, a partir de uma string ou de um token stream do `quote!`; `Err(ParseError)` quando não é um |

| Builder | Adiciona |
| --- | --- |
| `.meta(name, value)` | `name = value` dentro dos parênteses |
| `.flag(name)` | `name` |
| `.list(name, metas)` | `name(...)` |
| `.value(value)` | Transforma em `#[path = value]` |

| Método | Descrição |
| --- | --- |
| `path()` / `is(path)` | O caminho: `serde`, `rustfmt::skip` |
| `metas()` / `get(name)` / `has(name)` | As entradas dentro dos parênteses |
| `get_value(name)` | O valor de `name = value`, ou de `#[path = value]` |
| `push(meta)` / `set(name, value)` / `remove(name)` / `retain(f)` | Edita as entradas no lugar |
| `args()` | Os `AttributeArgs`: `None`, `List`, `Value` ou `Raw` (parênteses cujo conteúdo é mantido como está) |

Um `Meta` é `Path(name)`, `NameValue(name, value)` ou `List(name, metas)`. Um `Value` é `Str` (guardado sem escape), `Bool`, `Number` ou `Expr` (escrito como está): `&str` e `String` viram `Str`, `bool` vira `Bool`, e os tipos inteiros e float viram `Number`; `Value::expr(source)` monta um `Expr` a partir de uma string ou de um token stream, e `Value::parse(source)` lê um literal.

## Type

Um tipo Rust: `Type::Path`, `Reference`, `Tuple`, `Array`, `Slice` ou `Raw` (qualquer outra coisa, como `dyn Trait`, mantida como está). `&str` e `String` viram um `Type` por parsing.

| Função | Descrição |
| --- | --- |
| `Type::parse(source)` | Lê um tipo; nunca falha |
| `Type::option(t)` / `Type::vec(t)` / `Type::boxed(t)` / `Type::reference(t)` | `Option<t>`, `Vec<t>`, `Box<t>`, `&t` |
| `Type::generic(path, args)` | `path<args...>` |
| `.wrapped(wrapper)` | Este tipo dentro de `wrapper` |

| Método | Descrição |
| --- | --- |
| `is_option()` / `is_vec()` / `is_box()` / `is_reference()` / `is_unit()` | O tipo de tipo |
| `is_primitive()` | `bool`, `char`, `str`, os inteiros e os floats |
| `name()` / `is(path)` | O último segmento do caminho; `is` compara o caminho inteiro quando ele tem vários segmentos |
| `inner_type()` / `inner_type_mut()` / `innermost_type()` | Dentro de `Option`, `Vec`, `Box`, `Rc`, `Arc`, `Cell`, `RefCell` e das coleções de um tipo só |
| `generic_args()` / `type_args()` | Os argumentos do último segmento do caminho |
| `wrap(wrapper)` / `unwrap_inner()` | No lugar |
| `as_path()` / `as_path_mut()` | O `TypePath`: `leading_colon` e `segments`, cada um um `PathSegment` com `ident` e `args` (`GenericArg::Type`, `Lifetime` ou `Const`) |

## ImplBlock

```rust
ImplBlock::inherent()                        // impl Type { ... }
ImplBlock::for_trait("TryFrom<&str>")        // impl TryFrom<&str> for Type { ... }
    .assoc_type("Error", "String")           // type Error = String;
    .constant("KIND", "&'static str", "\"user\"")
    .method(Method::new("label"))
    .raw("fn other(&self) {}")               // qualquer item, como está
    .attr(Attribute::new("allow").flag("clippy::all"))
```

Os campos dele são públicos: `trait_path: Option<Type>`, `attrs` e `items: Vec<ImplItem>` (`Method`, `Type`, `Const` ou `Raw`). `push(item)` adiciona um item no lugar, `methods()` e `method_mut(name)` alcançam os métodos, e `implements(path)` diz qual trait ele implementa. Os métodos de um impl de trait são escritos sem visibilidade.

## Method

| Builder | Descrição |
| --- | --- |
| `Method::new(name)` | Um método público que recebe `&self` e retorna `()` |
| `Method::function(name)` | Uma função associada, sem `self` |
| `.receiver(receiver)` | Como recebe o `self`: `Receiver::Ref`, `RefMut`, `Owned` ou `None` |
| `.param(name, ty)` | Adiciona um parâmetro |
| `.returns(ty)` | O tipo de retorno |
| `.body(text)` | O texto entre as chaves: uma string, um `format!` ou um token stream do `quote!` |
| `.visibility(visibility)` | Num impl inerente: `Visibility::Public`, `Crate` ou `Private` |
| `.asynchronous()` | Uma `async fn` |
| `.attr(attribute)` / `.doc(text)` | Atributos e doc comments |

Os campos dele também são públicos: `name`, `visibility`, `is_async`, `receiver`, `params: Vec<Param>`, `returns: Option<Type>`, `body`, `attrs`.

## Impls

| Método | Descrição |
| --- | --- |
| `push(block)` | Adiciona um bloco `impl` |
| `inherent()` | O bloco inerente, criado no primeiro uso e compartilhado por todos os métodos colocados nele |
| `implements(path)` / `of_trait(path)` | O impl da trait `path` |
| `iter()` / `iter_mut()` / `retain(f)` / `len()` / `is_empty()` | Os blocos |

## Imports

`push(import)` adiciona um `use`: `std::fmt`, `use std::fmt` e `use std::fmt;` são o mesmo import, escrito uma vez. `contains`, `remove`, `iter` (caminhos sem `use`/`;`), `len` e `is_empty` completam a lista. O Dinoco não resolve nem verifica imports; os de um model vão para o arquivo dele, os de um enum para `dinoco/models/mod.rs`, e os do schema para todos os arquivos. Adicionar ao `Cargo.toml` o crate que fornece um item importado continua sendo com você.

## Funções

`apply_transformer` está em `dinoco::codegen`; as outras estão no crate `dinoco_codegen`, para testes de um transform.

| Função | Descrição |
| --- | --- |
| `apply_transformer(&mut schema, &transformer)` | Roda um transformer sobre um `Schema` |
| `build_schema(&compiler_schema)` | Monta o `Schema` sem transform a partir dos models compilados de um banco |
| `compile_workspace(&project, workspace, &[])` | Compila os models de todos os bancos de um workspace |
| `generate_workspace(&project, workspace, &databases, &[("Main", &transformer)])` | Escreve `dinoco/` com um transformer por banco aplicado |
| `render_model_source(&model, &imports)` / `render_models_mod_from(&schema)` | Renderizam os arquivos sem escrevê-los — úteis em testes |
