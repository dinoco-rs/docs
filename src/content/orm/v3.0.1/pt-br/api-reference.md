# Referência da API

Esta página é um índice compacto da sintaxe do schema e da superfície de API gerada — ela prioriza completude e escaneabilidade em vez de explicação. Para comportamento, tradeoffs e exemplos trabalhados, siga os links para o guia específico de cada tópico.

## Referência do schema

```dinoco
// dinoco/schema.dinoco: só bancos e workspaces
database Main {
    database          = "postgresql" // postgresql (ou postgres) | mysql | sqlite
    connection        = "direct"     // direct | pgbouncer (só PostgreSQL)
    database_url      = env("DATABASE_URL")
    replication_url   = env("REPLICATION_DATABASE_URL")
    snowflake_node_id = env("SNOWFLAKE_NODE_ID")
    prefix            = "main"       // nomes Rust em workspaces com vários bancos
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
// dinoco/entities/main/user.dinoco: models e enums
enum Role {
    USER
    ADMIN
}

model User {
    id   Integer @id @default(autoincrement())
    role Role    @default(USER)
}
```

**Chaves de database:** `database` e `database_url` são obrigatórias; `connection`, `replication_url`, `snowflake_node_id`, `prefix`, `models_folder`, `read_replicas` (blocos com `database_url` e um `replication_url` opcional), `fallback` e `transform` são opcionais. URLs e `snowflake_node_id` só aceitam `env("NOME")`. **Chaves de workspace:** `database Nome`, ou `with_multi_database true` com `databases [A, B]`. Veja [Configuração](/pt-br/docs/orm/guide/configuration) e [Vários bancos](/pt-br/docs/orm/orm/multiple-databases).

**Scalars:** `String`, `Boolean`, `Integer`, `Float`, `DateTime`, `Date`, `Json`. Adicione `?` para um scalar ou field de navegação opcional, `[]` para uma lista de relação. Fields de navegação de relação singular sempre exigem `?`, independentemente de sua foreign key local ser obrigatória ou opcional, e são gerados como `Option<Box<T>>` ([Tipos dos fields de navegação](/pt-br/docs/orm/guide/relations#tipos-dos-fields-de-navegacao)). Veja [Models e fields](/pt-br/docs/orm/guide/models) e [Relações](/pt-br/docs/orm/guide/relations).

**Atributos de field:** `@id`, `@unique`, `@unique<condição>`, `@index`, `@index<condição>`, `@index(map: "...")`, `@fulltext`, `@default(...)`, `@updated_at` (com `@default(now())`), `@relation(...)`.

**Atributos de model:** `@@ids([...])`, `@@uniques([...])`, `@@uniques<condição>([...])`, `@@indexes([...])`, `@@indexes<condição>([...])`, `@@fulltexts([...])`, `@@table_name("...")`, `@@with_watch_changes`. Todo model exige exatamente uma declaração de primary key — um `@id` ou um `@@ids`, nunca os dois. Arrays compostos preservam a ordem de field declarada. Uma condição como `<deleted_at == null && slug != "_">` cria um [índice parcial](/pt-br/docs/orm/guide/indexes#indices-parciais). Veja [Índices e constraints](/pt-br/docs/orm/guide/indexes).

Toda primary key e foreign key ganha um índice comum automático; a própria constraint da primary key fornece seu índice sem um `CREATE INDEX` redundante. Um field full-text precisa ser `String`/`String?`, e um field nunca pode pertencer ao mesmo tempo a uma declaração comum e uma full-text.

**Funções de default:** `autoincrement()`, `uuid()`, `snowflake()`, `now()`. Veja [Defaults e enums](/pt-br/docs/orm/guide/defaults-enums).

**Ações referenciais:** `Cascade`, `Restrict`, `NoAction`, `SetNull`, `SetDefault`.

## API gerada da entity

`#[derive(Entity)]` implementa metadados de tabela, conversão nativa de row por adapter, helpers tipados `Where`/`OrderBy`/`Update`/`Include`/`Count`, metadados de inserção, e:

```rust
pub fn new(required_field: RequiredType, ...) -> Self
```

`#[derive(EntityExtend)]` constrói uma projeção em vez de uma entity completa:

```rust
#[derive(Debug, EntityExtend)]
#[extend(User)]
pub struct UserSummary {
    pub id: dinoco::Uuid,
    pub email: String,
}
```

## Methods de leitura

| Builder | Methods encadeáveis | Retorno de `execute` |
| --- | --- | --- |
| `find_first::<M>()` | `where_`, `where_complex`, `select`, `includes`, `order_by`, `read_in_primary` | `Option<M>` ou `Option<S>` |
| `find_many::<M>()` | `where_`, `where_complex`, `select`, `includes`, `pluck`, `transform`, `order_by`, `take`, `skip`, `read_in_primary`, `count`, `count_transform`, `count_custom`, `count_custom_complex` | `Vec<M>` ou `Vec<S>`; `Vec<T>` com `pluck(field)`, `T` com `pluck(agregação)`, uma tupla `(T, U, ...)` com plucks de agregação encadeados, `Vec<(K, T)>` ou `Vec<(K, (T, U, ...))>` depois de `.group_by(...)`; `(Vec<M>, M::Count)` depois de um method de `count` |
| `count::<M>()` | `where_`, `where_complex`, `includes`, `remove` | `M::Count` |
| `exists::<M>()` | `where_`, `where_complex`, `read_in_primary` | `bool` |

`find_many(...).pluck(...)` aceita um field ou uma [agregação](#methods-de-agregacao), e uma agregação aceita `.group_by(...)`. Chamadas encadeadas de `.pluck(...)` calculam até oito agregações numa query só, lidas de volta numa tupla. Veja [Agregue uma coluna](/pt-br/docs/orm/orm/find-many#agregue-uma-coluna), [Agrupe a agregação](/pt-br/docs/orm/orm/find-many#agrupe-a-agregacao) e [Várias agregações de uma vez](/pt-br/docs/orm/orm/find-many#varias-agregacoes-de-uma-vez).

`find_many(...).count()` também conta as rows que os filtros do find selecionam, sem `order_by`, `take` nem `skip`. O `count_transform(|count| ...)` muda esses filtros só para o count, partindo de um builder de `count::<M>()` que os contém (`remove(|x| x.field)` tira as condições de um field), e `count_custom(|count| ...)`/`count_custom_complex(|x, m| ...)` contam com filtros próprios. O último method de `count` chamado é o que roda. Veja [Conte junto com as rows](/pt-br/docs/orm/orm/find-many#conte-junto-com-as-rows).

Todo builder de leitura executa contra `&client` ou contra o `tx` de uma closure de [transaction](#transactions). Por uma transaction, ele lê na conexão da transaction e enxerga seus writes ainda não commitados, incluindo counts de relação e includes. No `&client`, ele roda no banco do seu model; o `.with_fallback()` (no `find_first`, `find_many`, `count` e `exists`) deixa a leitura ir para o fallback desse banco quando ele não pode ser alcançado. Veja [Vários bancos](/pt-br/docs/orm/orm/multiple-databases).

Cada chamada de `order_by` adiciona uma coluna depois das anteriores (`ORDER BY a, b`), em todo builder que tem um.

Builders de include suportam `where_`, `where_complex`, `select`, `includes`, `order_by`, `take` e `skip`, em qualquer profundidade; `take` e `skip` paginam as rows de cada parent. Includes many também aceitam `pluck` (encadeado para várias agregações) e `.group_by(...)`, que carregam uma row por grupo no field da relação em vez das rows. Veja [Agregue a relação](/pt-br/docs/orm/orm/includes#agregue-a-relacao). Builders de relação do count suportam filtros tipados com `where_` e preenchem fields `Option<i64>` em `M::Count`.

## Methods de escrita

| Builder | Cadeia obrigatória | Cadeia opcional | Retorno |
| --- | --- | --- | --- |
| `insert_into::<M>()` | `values` | `on_conflict_do_nothing` ou `on_conflict_do_update`, `returning::<S>` ou `pluck` | `()`, `S` ou `T` |
| `insert_many::<M>()` | `values` | `on_conflict_do_nothing` ou `on_conflict_do_update`, `returning::<S>` ou `pluck` | `()`, `Vec<S>` ou `Vec<T>` |
| `update::<M>()` | `update` | `where_`, `returning::<S>` | `()` ou `Vec<S>` |
| `update_many::<M>()` | `update` | `where_`, `returning::<S>` | `()` ou `Vec<S>` |
| `find_and_update::<M>()` | `update` | `where_`, `where_complex` | `M` atualizado |
| `delete::<M>()` | `where_` | mais `where_`, `returning::<S>` | `()` ou `Vec<S>` |
| `delete_many::<M>()` | nenhuma | `where_`, `returning::<S>` | `()` ou `Vec<S>` |

`insert_into` e `insert_many` falham com `CreateError`, que tem uma variante por tipo de constraint (`UniqueViolation`, `ForeignKeyViolation`, `NotNullViolation`, `CheckViolation`). Veja [Trate erros de insert](/pt-br/docs/orm/orm/insert#trate-erros-de-insert). `.on_conflict_do_nothing(|x| x.email)` (uma tupla para várias colunas) ignora as rows que colidem nesse índice único, e com `returning`/`pluck` retorna a row existente. Veja [Ignore duplicados e retorne a row existente](/pt-br/docs/orm/orm/insert#ignore-duplicados-e-retorne-a-row-existente). `.on_conflict_do_update(|x| x.email, |x| x.name.excluded())` atualiza a row que colidiu em vez disso (`excluded()`, `set` e aritmética sobre a row existente), e com `returning`/`pluck` retorna a row atualizada. Veja [Atualize a row existente](/pt-br/docs/orm/orm/insert#atualize-a-row-existente).

Updates de field escalar sempre passam por `.update(|x| x.field.set(value))`.

Todo builder de escrita aceita `.with_fallback()`, que deixa a escrita ir para o fallback do seu banco quando ele não pode ser alcançado, como o `client.enable_fallback_automatic()` faz para toda query.

> [!WARNING]
> `delete` impõe seu `where_` no nível de tipo — o builder não tem `.execute()` até você chamar `.where_(...)` ao menos uma vez. `delete_many` e `update_many` não têm essa proteção; uma chamada sem filtro em qualquer um dos dois afeta toda linha da tabela, e compila normalmente.

## Writes many-to-many implícitos

Relações many-to-many implícitas expõem um `Option<Id>` virtual write-only nos dois endpoints. Um field preenchido passado para `insert_into` cria o endpoint, depois seu vínculo na pivô, nessa ordem:

```rust
let mut tag = Tag::new("documentation".to_string());
tag.task_id = Some(task.id.clone());

dinoco::insert_into::<Tag>().values(&tag).execute(&client).await?;
```

`insert_many` avalia o field virtual de forma independente em cada item — `Some(id)` cria uma linha de pivô para aquele item, `None` não cria nenhuma:

```rust
for tag in &mut tags {
    tag.task_id = Some(task.id.clone());
}

dinoco::insert_many::<Tag>().values(&tags).execute(&client).await?;
```

Para endpoints que já existem, use `.connect(value)`/`.disconnect(value)` a partir de `update`, `update_many` ou `find_and_update` em vez disso. O field virtual é excluído das listas de colunas de `INSERT`/`SELECT` reais do endpoint, e sempre volta `None` na leitura. As duas formas rodam dentro do contexto de transaction por closure como qualquer outra mutation. Veja [Relações](/pt-br/docs/orm/guide/relations#many-to-many-implicito).

## Transactions

`transaction(&client, |tx| async move { ... }).await` abre uma transaction nativa presa a uma única conexão física com a primary de cada banco que ela usa. Rode toda mutation e leitura dentro dela com `.execute(tx)`. Um `Ok(value)` retornado pela closure faz commit e produz esse valor; qualquer erro desfaz tudo. `TransactionError` diferencia falhas de create, update, delete, atomic update, commit e rollback, mantendo o erro original do driver acessível por baixo. `transaction_with_error::<E, _>(&client, |tx| async move { ... })` funciona do mesmo jeito com um tipo de erro customizado: a closure retorna `Result<T, TransactionError<E>>`, e `Err(TransactionError::Custom(error))` faz rollback e chega tipado em quem chamou.

Com vários bancos, as queries da closure rodam no banco do seu model, e a transaction faz o commit de todo banco que usou em duas fases (`TransactionError::Prepare` quando um não consegue preparar, `TransactionError::PartialCommit` quando um falha no commit depois de outro ter feito). Veja [Transactions](/pt-br/docs/orm/orm/transactions), [Erros customizados](/pt-br/docs/orm/orm/transactions#erros-customizados) e [Transactions entre bancos](/pt-br/docs/orm/orm/multiple-databases#transactions-entre-bancos).

## Observar mudanças

`watch::<M>()` transmite as mudanças de um model que declara `@@with_watch_changes`, lidas do WAL do PostgreSQL ou do binlog do MySQL. `.filter(|row| ...)` mantém as mudanças cuja linha passa, antes ou depois de um update; `.on_event(|event| ...)` recebe um handler sync ou async que retorna `()` ou um `Result`; `.start(&client).await?` conecta e o roda em segundo plano, retornando um `WatchHandle` com `stop()` e `join().await`. `.observer(&client).await` o roda no lugar, até o handler dar erro ou o stream não poder continuar. Os dois reconectam quando a conexão cai, e `.on_reconnect(|reconnect| ...)` recebe um `WatchReconnect { error, missed_changes }` quando isso acontece. Os eventos são `WatchEvent::Created(M)`, `WatchEvent::Updated { before, after }` e `WatchEvent::Deleted(M)`, na ordem dos commits. `WatchError` é `Unsupported`, `NotConfigured { table, reason }`, `Decode { table }`, `Database(DatabaseError)` ou `Handler(anyhow::Error)`. `DinocoClient::with_replication_url(url)` define a URL com que os watches conectam. Veja [Watch changes](/pt-br/docs/orm/orm/watch).

## Hooks

`hook::<M>()` roda um handler para cada linha de `M` que o client insere, atualiza ou remove, depois do commit. `.filter(|row| ...)` mantém as mudanças cuja linha passa, antes ou depois de um update; `.on_event(|event| ...)` recebe um handler sync ou async que retorna `()`; `.start(&client).await` o instala. Os handlers rodam em segundo plano, um evento por vez: as escritas não esperam por eles. `hooks()` instala vários de uma vez: `.observer(Table::Account, |event| ...)` por model, depois `.start(&client).await`. `Table` é gerado em `dinoco/mod.rs`, com um `TableOf<M>` por model (`DinocoTable` quando um model ou enum se chama `Table`). Os eventos são `HookEvent::Created(M)`, `HookEvent::Updated { before, after }` e `HookEvent::Deleted(M)`. `start` retorna um `HookHandle`: `flush().await` espera até que os eventos já na fila sejam tratados, e `stop()` remove o que ele instalou. Veja [Hooks](/pt-br/docs/orm/orm/hooks).

## Methods de filtro

| Tipo de field | Methods |
| --- | --- |
| Todo field escalar | `eq`, `neq`, `gt`, `gte`, `lt`, `lte`, `batch`, `not_in_batch`, `in_query`, `not_in_query`, `null`, `not_null` |
| `String`/`Option<String>` | `like`, `starts_with`, `ends_with` |
| Membro de `@fulltext` ou `@@fulltexts` | `fulltext` |
| `Integer`/`Float` (filtro) | `between` |
| `Integer`/`Float` (update, opcionais inclusos) | `increment`, `decrement`, `multiply`, `divide` |
| Field de relação (filtro) | `where_`, `where_complex`, `none`, `none_complex`, `every`, `every_complex`, `exists`, `exists_complex`, `not_exists`, `not_exists_complex` |
| Field de relação de lista (filtro) | `empty`, `not_empty`, mais todo method de field de relação |
| Ordenação | `asc`, `desc` |

`fulltext` funciona em `find_first`, `find_many`, `find_and_update`, builders de include one/many, e dentro de árvores `where_complex` — inclusive quando `find_and_update` roda por um contexto de transaction. Chamá-lo em qualquer membro de um grupo `@@fulltexts` pesquisa o grupo declarado inteiro, não só aquele field. O method simplesmente não existe numa `String` sem `@fulltext`.

`where_complex(|x, m| ...)` fornece `m.and`, `m.or`, `m.or_many` e `m.not`. No momento em que é usado, todo `where_` comum nesse mesmo builder é ignorado. Veja [Filtros](/pt-br/docs/orm/orm/filters) e [Where complex](/pt-br/docs/orm/orm/where-complex).

`in_query(query)`/`not_in_query(query)` recebem um `find_many(...)` ou `find_first(...)` terminado em `.pluck(...)` e compilam para `field [NOT] IN (SELECT ...)`. Veja [Filtre por uma subquery](/pt-br/docs/orm/orm/filters#filtre-por-uma-subquery).

Fields de relação filtram pelas rows relacionadas sem carregá-las, com uma subquery `EXISTS` correlacionada: `where_`/`where_complex` mantêm rows com alguma relacionada compatível, `none`/`none_complex` rows sem nenhuma, `every`/`every_complex` rows cujas relacionadas batem todas, `exists`/`not_exists` testam se há qualquer relacionada (`not_empty`/`empty` nas relações de lista), e `exists_complex`/`not_exists_complex` se há uma que bate com uma árvore (os mesmos filtros que `where_complex`/`none_complex`). Os callbacks recebem o `Where` do model relacionado, então se aninham, e funcionam em todo builder que aceita `where_`. Veja [Filtros de relação](/pt-br/docs/orm/orm/relation-filters).

## Methods de agregação

Methods de field que montam uma agregação para `find_many(...).pluck(...)`, e as chaves de grupo de `.group_by(...)`:

| Tipo de field | Methods | Volta como |
| --- | --- | --- |
| `Integer`/`Float` (opcionais inclusos) | `sum` | `i64`/`f64`, `0` sem nenhuma row |
| `Integer`/`Float` (opcionais inclusos) | `avg` | `Option<f64>` |
| `Integer`, `Float`, `String`, `DateTime`, `Date` (opcionais inclusos) | `min`, `max` | `Option<T>` |
| Todo field escalar | `count` (valores não `NULL`) | `i64` |
| `DateTime`/`Date` (chave de grupo) | `date` (ou `day`), `week`, `month`, `year` | `NaiveDate` do primeiro dia do período, `Option<NaiveDate>` quando opcional |
| `DateTime` (chave de grupo) | `date().with_timezone(&zone)`, e o mesmo depois de `day`, `week`, `month`, `year` | O mesmo, com o período calculado num fuso do `dinoco::chrono_tz` em vez de UTC (sem efeito em `Date`) |
| `DateTime` (chave de grupo) | `hour`, `minute` | `DateTime<Utc>` em que a hora ou o minuto começa, `Option<DateTime<Utc>>` quando opcional |
| Todo field escalar (chave de grupo) | o próprio field | o tipo do field |

Um field `DinocoRuntimeStruct` soma e tira média como o número que guarda e tem `min`/`max` como a sua coluna; cada um volta como a struct. Sem `.group_by(...)`, `where_`, `where_complex`, `take`, `skip` e `order_by` escolhem as rows agregadas. Com ele, `order_by` no field agrupado ordena pela chave, no field agregado pelo valor (um segundo `order_by` no field agrupado desfaz empates), e `take`/`skip` paginam os grupos. Veja [Agrupe a agregação](/pt-br/docs/orm/orm/find-many#agrupe-a-agregacao).

## Construtores de adapters

```rust
PostgresAdapter::direct(url).await?
PostgresAdapter::direct_with_pool(url, min_connections, max_connections).await?
PgBouncerAdapter::new(url).await?
MySqlAdapter::new(url)
SqliteAdapter::new(path).await.map_err(anyhow::Error::msg)?
```

Envolva em `Backend::{Postgres, PgBouncer, Mysql, Sqlite}` e passe para `DinocoClient::new` para um client com um banco. Para vários, monte um `DatabaseClient::new("Billing", backend)` por bloco `database` (`.with_read_replicas(...)`, `.with_replication_url(...)`, `.with_fallback(outro)`) e passe para `DinocoClient::from_databases(vec![...])`. Opte pelo log de queries SQL com `.with_logger(true)`, e pelo fallback automático com `client.enable_fallback_automatic()`. O `dinoco::connect()` gerado faz tudo isso a partir do schema, e retorna um builder com `min_connections`, `max_connections`, `database(nome, |pool| ...)` e `with_logger`. Veja [Clients e adapters](/pt-br/docs/orm/orm/clients-adapters).

URLs PostgreSQL aceitam `sslmode=disable|prefer|require|verify-ca|verify-full`, com o significado do libpq e `prefer` como padrão. Veja [TLS no PostgreSQL](/pt-br/docs/orm/orm/clients-adapters#tls-no-postgresql).

## Tipos de valor

A camada de parâmetros do runtime, `DinocoValue`, suporta valores null, integer, float, string, enum, boolean, bytes, JSON, UTC date-time e naive date.

Um enum do schema deriva `DinocoEnum` e é gravado como valor enum. Um enum guardado numa coluna de string deriva `DinocoRuntimeEnum` e é gravado como string; ele implementa a trait `DinocoRuntimeEnum` (`as_str`, `from_column`), `From<T> for String` e `IntoUpdateValue<String>`, então também preenche fields `String`. Veja [Enums em colunas de string](/pt-br/docs/orm/guide/defaults-enums#enums-em-colunas-de-string).

Uma struct guardada numa coluna de outro tipo deriva `DinocoRuntimeStruct`: um newtype é gravado como o seu field e lido via `TryFrom`, `#[dinoco(json)]` passa pelo serde numa coluna `Json`, e `#[dinoco(column = T)]` liga qualquer struct a `T`. Ela implementa a trait `DinocoRuntimeStruct` (`to_column`, `from_column`), `From<T> for DinocoValue` e `IntoUpdateValue<T>`. Veja [Guardar uma struct numa coluna](/pt-br/docs/orm/guide/transforms-recipes#guardar-uma-struct-numa-coluna).

Inteiros são guardados como valores de 64 bits com sinal (`i64`). `i8`, `i16`, `i32`, `isize`, `u8`, `u16` e `u32` sempre cabem e convertem com `From`. `u64`, `usize`, `u128` e `i128` podem ter valores fora dessa faixa, então convertem com `TryFrom` e retornam um erro `IntegerOutOfRange` em vez de um número truncado:

```rust
use dinoco_engine::{DinocoValue, IntegerOutOfRange};

let size = DinocoValue::try_from(file_size_in_bytes)?; // u64
let too_large: Result<DinocoValue, IntegerOutOfRange> = DinocoValue::try_from(u64::MAX);
assert!(too_large.is_err());
```

Fields gerados aparecem como `String`, `bool`, `i64`, `f64`, `serde_json::Value`, `chrono::DateTime<chrono::Utc>` e `chrono::NaiveDate`. Identificadores UUID e Snowflake gerados usam `dinoco::Uuid` e `dinoco::Snowflake` respectivamente, em vez de uma `String`/`i64` pura — veja [Models e fields](/pt-br/docs/orm/guide/models#tipos-escalares).
