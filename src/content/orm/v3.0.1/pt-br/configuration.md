# Configuração

O `dinoco/schema.dinoco` é só configuração. Ele declara os bancos com que o projeto conversa, em blocos `database`, e quais deles rodam juntos, num bloco `workspace`. Models e enums ficam em arquivos `.dinoco` dentro da pasta de models de cada banco. Connection strings nunca aparecem como literal: toda URL é uma referência a uma variável de ambiente.

> [!TIP]
> O `dinoco init` escreve um bloco `database Main` e cria `dinoco/entities/` para os models dele. Comece por aí e adicione bancos conforme o projeto crescer.

## Blocos database

```dinoco
database Main {
    database          = "postgresql"
    connection        = "direct"
    database_url      = env("DATABASE_URL")
    replication_url   = env("REPLICATION_DATABASE_URL")
    snowflake_node_id = env("SNOWFLAKE_NODE_ID")
    prefix            = "main"
    models_folder     = "entities/main"

    read_replicas [
        {
            database_url    = env("DATABASE_REPLICA_1")
            replication_url = env("REPLICATION_REPLICA_1")
        },
        { database_url = env("DATABASE_REPLICA_2") }
    ]

    fallback MainFallback
    transform = { file_name = "transform_main.rs" }
}
```

O nome depois de `database` (`Main`) é como o resto do projeto se refere a ele: nos workspaces, no `fallback`, no `--database` da CLI e no enum `Database` gerado. Toda chave é opcional, menos `database` e `database_url`:

- `database`: `"postgresql"` (ou `"postgres"`), `"mysql"` ou `"sqlite"`. Decide qual dialeto SQL é gerado.
- `database_url`: sempre `env("NOME")`. Veja [Variáveis de ambiente](#variaveis-de-ambiente).
- `connection`: só PostgreSQL, `"direct"` (o padrão) ou `"pgbouncer"`.
- `replication_url`: a URL com que os [watches](/pt-br/docs/orm/orm/watch) conectam. Veja [URL de replicação](#url-de-replicacao).
- `snowflake_node_id`: de onde os IDs Snowflake tiram o node ID. Veja [IDs Snowflake](#ids-snowflake).
- `prefix`: vai na frente dos nomes Rust dos models e enums do banco quando um workspace roda vários bancos. Veja [Vários bancos](/pt-br/docs/orm/orm/multiple-databases#nomes-dos-models-e-prefixos).
- `models_folder`: a pasta de `dinoco/` com os arquivos `.dinoco` do banco. Veja [Pasta de models](#pasta-de-models).
- `read_replicas`: réplicas que atendem leituras. Veja [Réplicas de leitura](#replicas-de-leitura).
- `fallback`: o banco que assume quando este não pode ser alcançado. Veja [Banco de fallback](#banco-de-fallback).
- `transform`: o code transform aplicado aos models gerados do banco. Veja [Transforms por banco](#transforms-por-banco).

O `=` entre a chave e o valor é opcional. O formatter escreve o `=` para strings, `env(...)` e objetos, e tira para referências, booleanos e listas (`fallback MainFallback`, `read_replicas [...]`).

> [!NOTE]
> Um schema que ainda declara uma chave antiga falha ao compilar, com um aviso apontando o substituto: `config { ... }` (agora são blocos `database`), `imports` e `import { ... } from` (um banco lê todos os arquivos da sua pasta de models), `min_connection`, `max_connection` e `with_logger` (agora definidos na conexão, veja [Pool de conexões e logger de queries](#pool-de-conexoes-e-logger-de-queries)), `custom_derives` (use um [code transform](/pt-br/docs/orm/guide/transforms)), `migration_engine` e `query_mode`.

## Pasta de models

O `models_folder` aponta uma pasta dentro de `dinoco/`. Todo arquivo `.dinoco` dela é lido, subpastas incluídas, e todos compartilham um escopo só: um model em `account.dinoco` pode usar um enum declarado em `shared/enums.dinoco` sem importar nada.

```text
dinoco/
  schema.dinoco          <- só bancos e workspaces
  entities/
    main/
      account.dinoco
      shared/enums.dinoco
    billing/
      invoice.dinoco
```

- O caminho é relativo a `dinoco/`, precisa ficar dentro dele (sem `..`, sem caminho absoluto) e precisa existir.
- Não pode ficar dentro de `dinoco/models/`, `dinoco/migrations/` ou `dinoco/.runner/`, que o Dinoco escreve.
- Dois bancos podem usar a mesma pasta, para rodar os mesmos models em dois servidores. Pastas de bancos diferentes não podem ficar uma dentro da outra, porque a de fora leria os arquivos da de dentro.
- Todo banco que um workspace roda precisa de `models_folder`. Um fallback não declara nenhuma: ele usa a do primário.

Veja [Organização do schema](/pt-br/docs/orm/guide/schema-organization) para organizar os arquivos.

## Workspaces

Um projeto com um banco só não precisa de bloco `workspace`: a CLI e o código gerado usam esse banco. Com mais de um, o bloco `workspace` diz quais bancos rodam em cada ambiente:

```dinoco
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

- `database Nome` roda um banco. Os models dele são gerados sem prefixo, em `dinoco/models/`.
- `with_multi_database true` com `databases [A, B]` roda vários. Cada query vai para o banco do seu model. Veja [Vários bancos](/pt-br/docs/orm/orm/multiple-databases).
- Um workspace declara `database` ou `databases`, nunca os dois, e `databases` lista pelo menos dois bancos, cada um uma vez.
- Um fallback não pode aparecer num workspace: ele só roda quando o primário não pode ser alcançado.
- O `schema.dinoco` tem no máximo um bloco `workspace`.

Escolha o workspace com `--workspace dev` (ou `-w dev`) no `migrate generate`, `migrate run`, `models generate`, `seed` e `db reset`. Sem a flag, um schema com um workspace só usa ele; senão a CLI pergunta num terminal e para sem um. Um banco não pertence a nenhum workspace em particular, e as migrations dele ficam em `dinoco/migrations/<banco>/` seja qual for o workspace que as roda. Num workspace com vários bancos, todo comando menos o `seed` pergunta em seguida qual banco usar, todos ou um; o `--database Billing` (ou `-d Billing`) responde, e sozinho escolhe o workspace que roda o Billing. Veja [Workspaces](/pt-br/docs/orm/tooling/cli#workspaces) na referência da CLI.

As migrations ficam sempre por banco, em `dinoco/migrations/<banco>/` (`main`, `billing`), então dois bancos nunca dividem um histórico. Os models gerados são do workspace escolhido: gere de novo depois de trocar de workspace.

### Models salvos por banco

Com um bloco `workspace`, cada vez que `migrate generate` ou `models generate` roda para um banco, o Dinoco também salva os models que usou ao lado das migrations desse banco:

```text
dinoco/
  schema.dinoco
  entities/main/
    account.dinoco
    shared/enums.dinoco
  migrations/
    main/
      1721320123456_generated/
      schema/                <- cópia salva do Main
        account.dinoco
        shared/enums.dinoco
```

- A cópia mostra de onde o banco foi gerado da última vez. Se você continuar editando `entities/main/`, `migrations/main/schema/` continua com o que o Main tem.
- Só as cópias dos bancos escolhidos são escritas, cada uma substituída por inteiro. Os arquivos mantêm o caminho que têm dentro da pasta de models.
- Sua pasta de models nunca é alterada. A cópia é só um registro, então faça commit dela junto com as migrations.
- A pasta `schema/` nunca é lida como migration. Projetos sem `workspace` não ganham cópia, porque a pasta de models é o único schema deles.

### Aplicar os models de outro banco

Uma cópia salva pode ser aplicada em outro banco. Digamos que o workspace `dev` roda o `DevMain` e o `prod` roda o `ProdMain`, os dois com `models_folder = "entities/main"`. Você gerou o DevMain, continuou editando os models, e agora o ProdMain deve receber exatamente o que o DevMain tem, sem o trabalho em andamento:

```bash
dinoco migrate generate --workspace prod --database ProdMain --schema-from DevMain
```

Num terminal a opção não é necessária: o `migrate generate` pergunta quais models aplicar, os da pasta de models ou a cópia salva de outro banco.

- Os models vêm de `migrations/dev_main/schema/`. A conexão vem do bloco `database` do ProdMain.
- Depois que a migration é aplicada, `migrations/prod_main/schema/` é substituída pela cópia do DevMain, registrando o que o ProdMain tem agora. A pasta de models não muda.
- O `--schema-from` aponta os models de um banco, então um workspace com vários bancos precisa do `--database` também.
- O `models generate` também aceita `--schema-from`, e o transform do banco é aplicado como sempre.

## Banco de fallback

O `fallback` aponta o banco que assume quando este não pode ser alcançado:

```dinoco
database Main {
    database      = "postgresql"
    database_url  = env("DATABASE_URL")
    models_folder = "entities/main"

    fallback MainStandby
}

database MainStandby {
    database     = "postgresql"
    database_url = env("STANDBY_DATABASE_URL")
}
```

- O fallback usa os models do primário, então não declara `models_folder`, `prefix`, `transform` nem `fallback` próprios, e precisa ser do mesmo tipo de banco.
- Ele recebe as mesmas migrations: `migrate generate` e `migrate run` aplicam cada migration do primário no fallback também, a partir de `dinoco/migrations/<primário>/`.
- Um banco só pode ser fallback de um banco, e um fallback não roda sozinho num workspace.
- `db reset` e `seed` só trabalham nos primários.

As queries só vão para o fallback quando o primário não pode ser alcançado, e só quando o client ou a query pede. Veja [Fallback](/pt-br/docs/orm/orm/multiple-databases#fallback).

## Transforms por banco

O `transform` de um banco aponta o arquivo Rust que customiza os models gerados dele:

```dinoco
database Main {
    database      = "sqlite"
    database_url  = env("DATABASE_URL")
    models_folder = "entities/main"
    transform     = { file_name = "transform_main.rs" }
}
```

O caminho é relativo a `dinoco/` e termina em `.rs`. Cada banco tem o seu transform, ou nenhum: um banco sem `transform` gera os models como foram declarados. Um model que vários bancos compartilham é transformado pelo primeiro banco do workspace que o declara. Veja [Code transforms](/pt-br/docs/orm/guide/transforms).

## Variáveis de ambiente

`database_url`, `replication_url` (do banco e de cada réplica), o `database_url` de cada réplica e `snowflake_node_id` aceitam **só** `env("NOME")`. Uma string literal em qualquer um deles é erro de compilação. É isso que deixa o schema seguro para commit.

```bash
export DATABASE_URL="postgres://postgres:postgres@localhost:5432/app"
export DATABASE_REPLICA_1="postgres://reader:secret@replica-1:5432/app"
```

A variável é lida duas vezes, de forma independente: pela CLI quando planeja ou aplica uma migration, e pelo `dinoco::connect()` gerado em runtime. Os dois ambientes precisam dela.

## PostgreSQL

Use `connection = "direct"` (ou omita) para uma connection string comum de PostgreSQL, e `connection = "pgbouncer"` quando a URL aponta para um endpoint do PgBouncer:

```dinoco
database Main {
    database      = "postgresql"
    connection    = "pgbouncer"
    database_url  = env("DATABASE_URL")
    models_folder = "entities"
}
```

Os dois modos usam o mesmo compilador SQL e a mesma API gerada. A diferença está no tratamento de conexões e statements, nunca no schema ou no código gerado.

A criptografia segue o `sslmode` da URL (`disable`, `prefer` por padrão, `require`, `verify-ca` ou `verify-full`), na CLI e no `connect()` gerado. Veja [TLS no PostgreSQL](/pt-br/docs/orm/orm/clients-adapters#tls-no-postgresql).

## Pool de conexões e logger de queries

O tamanho do pool e o logger de queries são definidos onde a aplicação conecta, não no schema:

```rust
let client = dinoco::connect()
    .min_connections(5)
    .max_connections(20)
    .with_logger(true)
    .await?;
```

- `min_connections` e `max_connections` definem o pool de todo banco PostgreSQL conectado direto. O padrão é `2` e `10`. O PgBouncer faz o pool do lado dele, e MySQL e SQLite tiram as configurações de pool da URL.
- `.database(Database::Billing, |pool| pool.max_connections(50))` dá a um banco um pool só dele. Esse banco precisa conectar direto no PostgreSQL, e o fallback dele usa os mesmos tamanhos.
- `with_logger(true)` imprime o SQL e os parâmetros de toda query, em todos os bancos. Vem desligado.

Veja [Conexão gerada](/pt-br/docs/orm/orm/clients-adapters#conexao-gerada).

> [!WARNING]
> Os parâmetros logados podem ter dados da aplicação: e-mails, tokens num filtro, tudo que uma query toca. Só ligue o logger onde isso for aceitável, e nunca deixe ligado por padrão em produção.

## MySQL

O MySQL tem um modo de conexão só:

```dinoco
database Main {
    database      = "mysql"
    database_url  = env("DATABASE_URL")
    models_folder = "entities"
}
```

Uma connection string típica é `mysql://user:password@localhost:3306/database`.

Conexões MySQL do pool mantêm os prepared statements entre queries: o Dinoco não reseta a conexão quando ela volta para o pool, o que economiza uma ida ao banco por query. O Dinoco não deixa estado de sessão para trás, e o driver faz rollback de transações abertas. Se SQL puro na sua aplicação muda variáveis de sessão, volte a resetar com `?reset_connection=true` na URL; uma URL que define `reset_connection` é sempre respeitada.

## SQLite

No SQLite, a URL é um caminho de arquivo. Caminhos relativos partem da pasta `dinoco/`, o que deixa o arquivo do banco ao lado do schema durante o desenvolvimento:

```dinoco
database Main {
    database      = "sqlite"
    database_url  = env("DATABASE_URL")
    models_folder = "entities"
}
```

```bash
export DATABASE_URL="database.sqlite"
```

## Réplicas de leitura

Cada réplica é um bloco com o seu próprio `database_url`, e opcionalmente o seu próprio `replication_url`:

```dinoco
read_replicas [
    { database_url = env("DATABASE_REPLICA_1") },
    { database_url = env("DATABASE_REPLICA_2") }
]
```

O `connect()` gerado conecta todas as réplicas de todos os bancos que o workspace roda. `find_first` e `find_many` alternam entre as réplicas de um banco em round-robin; sem réplicas, as leituras vão para o primário. Duas coisas nunca tocam uma réplica:

- **Escritas.** Todo insert, update e delete roda no primário.
- **Uma leitura que pede o primário.** Chame `.read_in_primary()` no `find_first`/`find_many` quando a leitura precisa ver uma escrita que acabou de acontecer. O `find_and_update` é uma escrita, então roda sempre no primário.

> [!NOTE]
> Os comandos de migration nunca usam réplicas. `migrate generate` e `migrate run` conectam no `database_url` de cada banco (e no do fallback dele); as réplicas se atualizam pela replicação do próprio banco.

## URL de replicação

Um banco cujos models declaram `@@with_watch_changes` também precisa dizer com qual usuário os [watches](/pt-br/docs/orm/orm/watch) conectam, quando é PostgreSQL ou MySQL:

```dinoco
database Main {
    database        = "postgresql"
    database_url    = env("DATABASE_URL")
    replication_url = env("REPLICATION_DATABASE_URL")
    models_folder   = "entities"
}
```

`migrate generate` e `migrate run` criam esse usuário a partir do nome e da senha da URL, com privilégios de replicação e leitura nas tabelas observadas, e o removem quando nenhum model observa mais nada. O `connect()` gerado lê a variável quando ela existe, então os watches conectam com ela, enquanto as queries continuam usando o `database_url`. Ela precisa chegar direto no banco: o PgBouncer não carrega conexões de replicação. O SQLite não tem `replication_url`. O `replication_url` de uma réplica é aceito, mas os watches sempre conectam no primário. Veja [O que a CLI configura](/pt-br/docs/orm/orm/watch#o-que-a-cli-configura).

## IDs Snowflake

Um banco cujos models usam `@default(snowflake())` também precisa declarar de onde vem o node ID; sem ele, os models não compilam:

```dinoco
database Main {
    database          = "postgresql"
    database_url      = env("DATABASE_URL")
    snowflake_node_id = env("SNOWFLAKE_NODE_ID")
    models_folder     = "entities"
}
```

```bash
export SNOWFLAKE_NODE_ID="7"
```

> [!DANGER]
> Todo processo rodando ao mesmo tempo que gera Snowflakes precisa usar um node ID **diferente**. Dois processos com o mesmo node ID podem gerar IDs repetidos sob carga. É o único erro desta página que corrompe dados em silêncio em vez de falhar de forma visível.
