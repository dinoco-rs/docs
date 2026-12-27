# Hooks

Um hook roda o seu código para cada linha que um client insere, atualiza ou remove. Ele entrega os mesmos eventos do [`watch`](/pt-br/docs/orm/orm/watch), mas de forma local: o Dinoco reporta o que passa pelos builders daquele client, em vez de ler o log do banco. Por isso funciona em todos os bancos, inclusive SQLite, e não exige atributo no schema, usuário de replicação nem configuração do servidor.

```rust
use dinoco::{HookEvent, hook};

use crate::dinoco::Account;

let client = crate::dinoco::connect().await?;

hook::<Account>()
    .on_event(|event| match event {
        HookEvent::Created(account) => println!("criado {}", account.id),
        HookEvent::Updated { before, after } => println!("{} -> {}", before.email, after.email),
        HookEvent::Deleted(account) => println!("removido {}", account.id),
    })
    .start(&client)
    .await;
```

`start` instala o hook e retorna na hora. A partir daí, toda escrita de `client` em `Account` chega ao handler, enquanto o client existir. O handler roda em segundo plano: [nenhuma escrita espera por ele](#handlers).

## Eventos

```rust
pub enum HookEvent<M> {
    Created(M),
    Updated { before: M, after: M },
    Deleted(M),
}
```

- `Created` traz a linha inserida, com os ids e defaults com que foi gravada. `Deleted` traz a linha como era, e `Updated` as duas versões dela.
- Uma escrita que afeta várias linhas entrega um evento por linha, e uma que não afeta nenhuma não entrega nada.
- Todo field do model vem preenchido, não importa o que a escrita pediu: `.returning::<S>()` e `.pluck(...)` continuam retornando só as próprias colunas. Os fields de relação vêm vazios, como numa query sem includes.

Todos os builders de escrita são cobertos, no client ou dentro de uma [transaction](#transactions):

| Escrita | Eventos |
| --- | --- |
| `insert_into`, `insert_many` | `Created` por linha. As linhas de uma relação aninhada são eventos do model delas |
| `.on_conflict_do_update(...)` | `Updated` para uma linha que já existia, `Created` para uma nova |
| `.on_conflict_do_nothing(...)` | `Created` para as linhas inseridas, nada para as ignoradas |
| `update`, `update_many`, `find_and_update` | `Updated` por linha encontrada, mesmo quando os valores não mudam |
| `delete`, `delete_many` | `Deleted` por linha |

Uma escrita que falha não entrega nada.

## Hooks em vários models

`hooks()` recebe um handler por model e instala todos juntos. `Table`, que o `dinoco models generate` escreve em `dinoco/mod.rs`, nomeia a tabela de cada model:

```rust
use dinoco::{HookEvent, hooks};

use crate::dinoco::Table;

hooks()
    .observer(Table::Account, |event| match event {
        HookEvent::Created(account) => println!("criado {}", account.email),
        HookEvent::Updated { before, after } => println!("{} -> {}", before.email, after.email),
        HookEvent::Deleted(account) => println!("removido {}", account.email),
    })
    .observer(Table::User, |event| {
        if let HookEvent::Created(user) = event {
            println!("boas-vindas, {}", user.name);
        }
    })
    .start(&client)
    .await;
```

Cada handler recebe os eventos do próprio model, então `account` acima é um `Account` e `user` um `User`. Com [vários bancos](/pt-br/docs/orm/orm/multiple-databases), `Table` nomeia cada model como ele foi gerado (`Table::BillingInvoice`). Quando um model ou enum seu já se chama `Table`, o gerado passa a ser `DinocoTable`.

Um model pode ter quantos hooks você quiser, cada um com a sua cópia do evento. Hooks de chamadas diferentes de `start` rodam de forma independente, então um lento não atrasa os outros.

## Filtre as mudanças

`filter` recebe uma closure sobre a linha e entrega só as mudanças que ela aceita:

```rust
hook::<Account>()
    .filter(|account| account.active)
    .on_event(|event| { /* ... */ })
    .start(&client)
    .await;
```

Funciona como no `watch`: `Created` e `Deleted` são verificados contra a linha deles, e um update chega quando a linha passa **antes ou depois** dele, então uma linha que deixa de passar continua sendo reportada, com as duas versões para comparar.

## Handlers

Um handler pode ser async:

```rust
hook::<Account>()
    .on_event(|event| async move {
        if let HookEvent::Updated { before, after } = event
            && before.email != after.email
        {
            CACHE.remove(&before.email).await;
        }
    })
    .start(&client)
    .await;
```

- **Uma escrita nunca espera um handler.** Cada `start` cria uma task com uma fila própria. A escrita deixa os eventos na fila depois do commit e retorna; a task os entrega ao handler.
- **Os eventos são tratados um de cada vez**, na ordem em que as escritas terminaram. `hooks()` mantém essa ordem entre os seus models. Duas escritas simultâneas podem chegar em qualquer ordem. Para tratar eventos em paralelo, chame `tokio::spawn` no handler.
- A fila não tem limite de tamanho. Se as escritas forem sempre mais rápidas que o handler, ela cresce na memória: passe trabalho longo para uma fila de jobs (o [Rekka](/pt-br/docs/rekka/guide/introduction), por exemplo).
- Um handler que não é async também roda numa thread do runtime do Tokio, então não deve bloqueá-la: use um handler async, ou `tokio::task::spawn_blocking`.
- **Um handler não retorna nada**, e um que retorna `Result` não compila: a linha já foi gravada, então não há a quem entregar o erro. Trate-o dentro do handler.
- Um handler que entra em panic perde só aquele evento. A escrita continua commitada, e os próximos eventos ainda são tratados.

### Espere os handlers

`start` retorna um `HookHandle`. Quando o seu código precisa do que um handler fez, `flush` espera até que todos os eventos das escritas que já retornaram sejam tratados:

```rust
let handle = hook::<Account>().on_event(|event| { /* ... */ }).start(&client).await;

insert_into::<Account>().values(&account).execute(&client).await?;
handle.flush().await;
// O handler já terminou de tratar `Created(account)`.
```

Use-o em testes e antes de o processo encerrar: os eventos ainda na fila quando o runtime para são perdidos, assim como numa queda do processo. O que não pode ser perdido deve ir na mesma transaction da escrita, como uma linha numa tabela de outbox.

`flush` não cobre o que os próprios handlers escrevem, cujos eventos entram no fim da fila. Não o aguarde dentro do próprio handler: ele esperaria por si mesmo para sempre.

### Escreva a partir de um handler

Um handler pode usar o client: a mudança a que ele reage já foi commitada, e não segura conexão nem lock. O client é dono dos seus hooks, então passe a eles uma referência `Weak`; um `Arc` manteria o client vivo para sempre:

```rust
use std::sync::Arc;

let client = Arc::new(crate::dinoco::connect().await?);
let weak = Arc::downgrade(&client);

hook::<Account>()
    .on_event(move |event| {
        let client = weak.upgrade();
        async move {
            let (Some(client), HookEvent::Deleted(account)) = (client, event) else { return };
            let entry = AuditLog::new(format!("account {} removida", account.id));
            if let Err(error) = insert_into::<AuditLog>().values(entry).execute(&client).await {
                eprintln!("audit log: {error}");
            }
        }
    })
    .start(&client)
    .await;
```

`upgrade` retorna `None` quando o client foi descartado antes de o handler chegar ao evento.

Essa é uma escrita nova, depois da primeira: quando ela falha, a primeira permanece. Ela também chega aos hooks do próprio model, então um handler que sempre escreve no model que observa dispara a si mesmo sem parar.

### Pare um hook

Descartar o `HookHandle` não muda nada. `stop` remove o que aquele `start` instalou e deixa os outros hooks do client:

```rust
let handle = hook::<Account>().on_event(|event| { /* ... */ }).start(&client).await;

// ...

handle.stop();
```

Os eventos que já estão na fila ainda são tratados. Uma transaction ainda aberta quando `stop` é chamado não é reportada.

## Transactions

Os eventos só são entregues depois do commit. As escritas de uma [transaction](/pt-br/docs/orm/orm/transactions) guardam os delas até o commit, e então os colocam na fila na ordem em que a closure escreveu. `transaction(...)` também não espera os handlers. Um rollback descarta os eventos:

```rust
transaction(&client, |tx| async move {
    insert_into::<Account>().values(&account).execute(tx).await?;
    delete::<Session>().where_(|x| x.account_id.eq(&account.id)).execute(tx).await?;
    // Nenhum evento foi entregue ainda.
    Ok(())
})
.await?;
// Commitada: os handlers recebem `Created(account)`, depois um `Deleted` por sessão.
```

Numa transaction [entre bancos](/pt-br/docs/orm/orm/multiple-databases#transactions-entre-bancos) que termina em `TransactionError::PartialCommit`, só os eventos dos bancos que fizeram commit são entregues. Uma transaction já aberta quando o primeiro hook do client começa não é observada.

## Quanto custa

Models sem hooks não pagam nada: as escritas deles rodam como antes, com o mesmo SQL. Num model com hooks, a escrita não espera os handlers, mas lê as linhas que reporta, na própria transaction:

| Escrita | PostgreSQL e SQLite | MySQL |
| --- | --- | --- |
| Insert | Um statement, que retorna as linhas (`RETURNING`) | O insert, depois uma leitura por chave primária |
| Delete | Um statement, que retorna as linhas | As linhas são lidas e travadas, depois removidas |
| Update | As linhas são lidas e travadas, atualizadas e lidas de novo | O mesmo |
| `on_conflict_do_update` | As linhas que colidem são lidas e travadas antes | O mesmo, e as linhas são lidas de novo |

Os locks (`SELECT ... FOR UPDATE`) impedem que outra conexão mude uma linha entre a leitura e a escrita, então `before` é sempre a versão que o update substituiu. Um update de muitas linhas traz todas para a memória, duas vezes; para um update em massa que ninguém precisa ouvir, use um client sem hooks ou [SQL puro](#o-que-os-hooks-nao-veem).

## O que os hooks não veem

Um hook vê os builders do client em que foi instalado, e mais nada. Ficam de fora:

- Outros clients, processos e consoles do banco, e o SQL executado direto no adapter por `client.databases()`. Cada instância do seu serviço só vê as próprias escritas.
- Linhas que o banco muda sozinho: `ON DELETE CASCADE`, `SET NULL` e triggers.
- Os vínculos de um many-to-many implícito (`.connect(...)`, `.disconnect(...)`), cuja tabela não tem model.
- Qual de duas conexões criou uma linha, quando as duas fazem `on_conflict_do_update` da mesma chave nova no mesmo instante: ambas podem reportar `Created`.
- Uma escrita cujo future foi descartado antes de terminar (um timeout, `tokio::select!`): ela pode fazer commit sem entregar os eventos.

Para ver toda mudança, não importa quem a faça, use o [`watch`](/pt-br/docs/orm/orm/watch).

## Hooks, watch ou test methods

| | `hook` / `hooks` | [`watch`](/pt-br/docs/orm/orm/watch) | [`setup_test_methods`](/pt-br/docs/orm/orm/testing#observe-as-queries-por-model) |
| --- | --- | --- | --- |
| Vê | Escritas deste client | Todo writer | Queries deste client, inclusive finds |
| Lê de | Os builders | O log do banco | Os builders |
| Recebe | Linhas inteiras, antes e depois | Linhas inteiras, antes e depois | As linhas inseridas ou uma contagem, o SQL e o erro |
| Bancos | Todos | PostgreSQL e MySQL | Todos |
| Configuração | Nenhuma | `@@with_watch_changes`, um usuário de replicação, configurações do servidor | Nenhuma |
| Roda | Em segundo plano, depois do commit da escrita | Em segundo plano, conforme o log é lido | Quando cada query termina, commitada ou não |
| Feito para | Reagir às suas próprias escritas: caches, notificações, auditoria | Reagir às escritas de qualquer um | Testes |

Todos podem ser instalados no mesmo client. Os hooks também rodam num [ambiente de teste](/pt-br/docs/orm/orm/testing), então os testes podem cobrir o que os seus handlers fazem: chame [`flush`](#espere-os-handlers) antes de verificar.
