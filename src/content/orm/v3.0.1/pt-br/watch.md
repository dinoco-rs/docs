# Watch changes

`watch` transmite os inserts, updates e deletes de um model conforme eles são commitados. As mudanças vêm do próprio log do banco, o write-ahead log do PostgreSQL (logical replication) ou o binary log do MySQL, nunca de hooks em volta dos métodos do Dinoco. Por isso um watch enxerga todo writer: seus builders, SQL puro, outro serviço, um console do banco. Ele roda em segundo plano e reconecta sozinho quando a conexão cai. Para reagir só ao que o seu próprio client escreve, em qualquer banco e sem configuração, use [hooks](/pt-br/docs/orm/orm/hooks).

```rust
use dinoco::{WatchEvent, watch};

use crate::dinoco::Account;

watch::<Account>()
    .filter(|account| account.active)
    .on_event(|event| match event {
        WatchEvent::Created(account) => println!("criado {}", account.id),
        WatchEvent::Updated { before, after } => println!("{} -> {}", before.email, after.email),
        WatchEvent::Deleted(account) => println!("removido {}", account.id),
    })
    .start(&client)
    .await?;
```

## Habilite no schema

Declare `@@with_watch_changes` em cada model a transmitir, e `replication_url` no bloco `database` dele:

```dinoco
// dinoco/schema.dinoco
database Main {
    database        = "postgresql"
    database_url    = env("DATABASE_URL")
    replication_url = env("REPLICATION_DATABASE_URL")
    models_folder   = "entities"
}
```

```dinoco
// dinoco/entities/account.dinoco
model Account {
    id     String  @id @default(uuid())
    email  String
    active Boolean

    @@with_watch_changes
}
```

`replication_url` é a URL do **usuário de replicação** com que os watches se conectam, um usuário do banco só para isso, que a CLI cria a partir do nome e da senha da URL. Todo banco PostgreSQL ou MySQL com um model observado precisa declará-la. No model, o atributo não recebe argumentos.

```bash
export DATABASE_URL="postgres://app:secret@db:5432/app"
export REPLICATION_DATABASE_URL="postgres://app_replica:other-secret@db:5432/app"
```

Depois rode `dinoco migrate generate` (ou `dinoco migrate run` no deploy). O `connect()` gerado lê `REPLICATION_DATABASE_URL` quando ela está definida, então os watches usam esse usuário. Com vários bancos, um watch conecta no banco do seu model. Um client montado à mão recebe a URL com `client.with_replication_url(url)` (ou `DatabaseClient::with_replication_url` para cada banco), e sem ela conecta com a URL da primary, cujo usuário precisa então ter privilégios de replicação.

## O que a CLI configura

Depois de aplicar as migrations, `migrate generate` e `migrate run` comparam os models observados com o banco e criam ou removem o que mudou, mostrando cada mudança numa seção **Watch**:

| | PostgreSQL | MySQL |
| --- | --- | --- |
| Por tabela observada | Uma publication `dinoco_watch_<tabela>` (inserts, updates, deletes) e `REPLICA IDENTITY FULL`, para que updates e deletes registrem a linha anterior inteira | `SELECT` na tabela para o usuário de replicação |
| Usuário de replicação | Um role com `LOGIN REPLICATION`, a senha da URL e `SELECT` nas tabelas observadas | Um usuário com `REPLICATION SLAVE, REPLICATION CLIENT` e a senha da URL |

- **Adicionar o atributo** a um model publica a tabela dele na próxima execução.
- **Removê-lo** de um model remove a publication da tabela e restaura a replica identity padrão (PostgreSQL), ou revoga o `SELECT` (MySQL).
- **Removê-lo de todos os models** também remove o usuário de replicação, desde que o Dinoco o tenha criado: os usuários que o Dinoco cria levam o comentário `dinoco replication user`, e nenhum outro usuário é removido.
- Uma configuração alterada à mão (uma publication removida, outra replica identity) é reparada na próxima execução, e uma execução sem nada a mudar não mostra nada.

Nada disso vai para os arquivos de migration: a senha do usuário de replicação vem do ambiente e nunca pode ser commitada. Todo `migrate run` alinha o banco com o schema, então um deploy configura o banco como qualquer outro ambiente. A senha nunca é exibida.

Criar o usuário de replicação exige um usuário de migration privilegiado: no PostgreSQL um superuser, ou no PostgreSQL 16+ um role com `CREATEROLE` e `REPLICATION`; no MySQL `CREATE USER` e os privilégios de replicação `WITH GRANT OPTION`. Quando falta o privilégio, o comando falha e mostra os comandos para você rodar. Quando `replication_url` usa o mesmo usuário de `database_url`, o Dinoco não gerencia esse usuário e só avisa quando falta `REPLICATION` a ele.

## Requisitos do servidor

| Banco | Requisito |
| --- | --- |
| PostgreSQL | 14 ou mais recente, com `wal_level = logical` (`ALTER SYSTEM SET wal_level = logical`, depois reinicie o servidor). Cada watch em execução ocupa um de `max_wal_senders` e um de `max_replication_slots` (10 de cada por padrão). `replication_url` precisa chegar ao PostgreSQL diretamente, não pelo PgBouncer. |
| MySQL | `log_bin` ligado, `binlog_format = ROW`, `binlog_row_image = FULL` e `binlog_row_value_options` vazio, o padrão do MySQL 8. |
| SQLite | Sem suporte: o SQLite não tem log para ler. Os models de um banco SQLite não podem declarar `@@with_watch_changes`, e iniciar um watch retorna `WatchError::Unsupported` num client SQLite, como o [test ambient](/pt-br/docs/orm/orm/testing). |

`migrate generate` e `migrate run` avisam quando falta uma configuração do servidor, e iniciar um watch falha com `WatchError::NotConfigured`, citando a configuração, até ela ser corrigida.

## Observe um model

`watch::<M>()` monta o watch, `on_event` define o handler e `start(&client)` conecta e o roda em segundo plano. Só models cujo model do schema declara `@@with_watch_changes` podem ser observados; `watch::<Bank>()` em qualquer outro model não compila.

```rust
pub enum WatchEvent<M> {
    Created(M),
    Updated { before: M, after: M },
    Deleted(M),
}
```

- `Created` traz a linha inserida, `Deleted` a linha como era, e `Updated` as duas versões da linha.
- As mudanças chegam quando a transaction delas faz commit, na ordem dos commits, e as mudanças de uma transaction com rollback nunca chegam.
- Um statement que altera várias linhas entrega um evento por linha.
- Todo field do model é decodificado, com os mesmos tipos de uma query: enums, JSON, datas, `NULL`s e valores grandes que o update não alterou. Os fields de relação vêm vazios, como numa query sem includes.
- `TRUNCATE` não é reportado.

## Filtre as mudanças

`filter` recebe uma closure sobre a linha e entrega só as mudanças que ela aceita:

```rust
watch::<Account>()
    .filter(|account| account.active)
    .on_event(|event| { /* ... */ })
    .start(&client)
    .await?;
```

`Created` e `Deleted` são verificados contra a linha deles. Um update chega como `Updated` quando a linha passa no filtro **antes ou depois** dele, então uma linha que deixa de passar, ou passa a passar, continua sendo reportada, com as duas versões para comparar:

| Update | Entregue |
| --- | --- |
| Ativa antes e depois | `Updated` |
| Ativa antes, inativa depois | `Updated`, com `before.active == true` e `after.active == false` |
| Inativa antes, ativa depois | `Updated` |
| Inativa antes e depois | Nada |

## Handlers

O handler é uma closure que recebe cada evento, e pode ser async:

```rust
watch::<Account>()
    .on_event(|event| async move {
        if let WatchEvent::Updated { before, after } = event
            && before.email != after.email
        {
            CACHE.remove(&before.email).await;
        }
    })
    .start(&client)
    .await?;
```

- **Nenhuma escrita espera um handler.** Uma mudança já está commitada quando é lida, e o log continua sendo lido enquanto o handler trabalha, até 256 mudanças à frente. O banco guarda o resto, então um handler lento não enche a memória.
- **Os eventos são tratados um de cada vez**, na ordem dos commits. Para tratá-los em paralelo, chame `tokio::spawn` no handler, ou passe trabalho longo para uma fila de jobs (o [Rekka](/pt-br/docs/rekka/guide/introduction), por exemplo).
- Um handler não retorna nada ou retorna um `Result`, cujo `Err` para o watch. Um async que usa `?` termina com `Ok::<(), anyhow::Error>(())`.
- Um handler que entra em panic perde só aquele evento, e o watch continua.
- Um handler que não é async também roda numa thread do runtime do Tokio, então não deve bloqueá-la: use um handler async, ou `tokio::task::spawn_blocking`.

## Rode em segundo plano

`start` retorna assim que conecta: toda mudança commitada a partir daí chega, e o seu código segue. Ele entrega um `WatchHandle`:

```rust
let accounts = watch::<Account>()
    .on_event(|event| { /* ... */ })
    .start(&client)
    .await?;

// Ao encerrar:
accounts.stop();
accounts.join().await?;
```

- `stop()` fecha a conexão. O handler ainda recebe as mudanças já lidas, e `join()` espera por ele.
- Sem `stop`, `join()` retorna quando o watch termina por conta própria, com o [erro](#erros) que o encerrou. Nada mais avisa, então aguarde-o numa task para registrar:

```rust
tokio::spawn(async move {
    if let Err(error) = accounts.join().await {
        eprintln!("o watch de accounts parou: {error}");
    }
});
```

- Descartar o handle deixa o watch rodando, até o runtime terminar.

Para rodar um watch no lugar, use `.observer(&client).await` em vez de `start`. Ele faz o mesmo, mas só retorna quando o watch termina, o que serve para uma task ou um `tokio::select!` seu. Descarte o future dele para parar de observar. Nele, um handler que entra em panic gera o panic na sua task.

Cada watch em execução ocupa uma conexão com o banco; no PostgreSQL ele também ocupa um slot de replicação temporário, que o servidor remove junto com a conexão.

## Entrega e reconexão

Um watch transmite as mudanças commitadas a partir do momento em que conecta. Mudanças feitas enquanto nenhum watch roda não são entregues depois, então um watch serve para reagir a mudanças, atualizar caches e enviar atualizações para clients, mas não substitui ler a tabela quando um processo inicia.

Quando a conexão cai (um restart do servidor, um failover, a rede), o watch reconecta sozinho: na hora, depois com pausas que crescem até 10 segundos, pelo tempo que for preciso. Uma conexão que morre sem ser fechada é percebida depois de cerca de um minuto. Só a primeira conexão não é repetida: quando ela falha, `start` retorna o erro.

O que acontece com as mudanças commitadas durante a queda depende do banco:

| | Mudanças feitas durante a queda |
| --- | --- |
| MySQL | Entregues, em ordem, nenhuma repetida: o watch continua da última mudança no binary log. Elas só se perdem quando o servidor já apagou aquela parte do log, ou quando o endereço agora leva a outro servidor. |
| PostgreSQL | Perdidas. O slot de replicação temporário some com a conexão, já que um permanente faria o servidor guardar o log para um processo que pode nunca voltar. |

`on_reconnect` avisa quando o watch voltou a transmitir, entre os eventos de antes e os de depois:

```rust
watch::<Account>()
    .on_event(|event| { /* ... */ })
    .on_reconnect(|reconnect| async move {
        eprintln!("o watch de accounts reconectou depois de: {}", reconnect.error);
        if reconnect.missed_changes {
            CACHE.clear().await;
        }
    })
    .start(&client)
    .await?;
```

`missed_changes` é `true` sempre que alguma mudança pode ter se perdido, o que no PostgreSQL é sempre. Se o seu código mantém uma cópia da tabela, leia-a de novo ali. Como o handler, `on_reconnect` pode ser async ou não, e retornar um `Result`.

## Erros

| `WatchError` | Quando |
| --- | --- |
| `Unsupported(database)` | O banco do client é SQLite. |
| `NotConfigured { table, reason }` | O servidor ou a tabela não está configurado, quando o watch começa ou reconecta: uma configuração do servidor, a publication ou a replica identity da tabela, os privilégios do usuário de replicação, ou um client PgBouncer sem `replication_url`. `reason` diz o que mudar. |
| `Decode { table }` | Uma linha transmitida não pôde ser decodificada no model, geralmente porque a tabela mudou e os models não foram regenerados. |
| `Database(error)` | A primeira conexão falhou, ou o banco enviou algo que o Dinoco não conseguiu ler. Uma conexão perdida depois é reaberta. |
| `Handler(error)` | O handler retornou um erro. |
