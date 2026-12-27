# Vários bancos

Um workspace com `with_multi_database true` roda vários bancos a partir de um client só. Cada model pertence ao banco cuja pasta de models o declara, e toda query vai para lá sozinha: o código não aponta um banco para ler um usuário ou gravar uma fatura. Cada banco também pode ter um fallback que assume quando ele não pode ser alcançado.

```dinoco
database Main {
    database      = "postgresql"
    database_url  = env("MAIN_DATABASE_URL")
    prefix        = "main"
    models_folder = "entities/main"

    fallback MainStandby
}

database MainStandby {
    database     = "postgresql"
    database_url = env("MAIN_STANDBY_URL")
}

database Billing {
    database      = "postgresql"
    database_url  = env("BILLING_DATABASE_URL")
    prefix        = "billing"
    models_folder = "entities/billing"
}

workspace {
    prod {
        with_multi_database true
        databases [Main, Billing]
    }
}
```

Veja [Configuração](/pt-br/docs/orm/guide/configuration) para todas as chaves de um bloco `database`.

## Roteamento pelo model

O `dinoco::connect()` conecta todos os bancos do workspace (e os fallbacks e réplicas deles) num `DinocoClient` só. Os models gerados guardam o banco deles, então o mesmo `&client` serve para todos:

```rust
let client = dinoco::connect().await?;

let user = dinoco::find_first::<MainUser>()
    .where_(|x| x.email.eq("ana@example.com"))
    .execute(&client)
    .await?;

dinoco::insert_into::<BillingInvoice>()
    .values(BillingInvoice { id: 1, total: 990 })
    .execute(&client)
    .await?;
```

Um builder escolhe o banco uma vez, então os includes, o count e as escritas aninhadas dele rodam no mesmo banco. Models de bancos diferentes nunca se relacionam: cada pasta é um escopo próprio, então uma relação não consegue apontar para o model de outro banco.

## Nomes dos models e prefixos

Num workspace com vários bancos, todo model e enum é gerado com o `prefix` do seu banco na frente, em PascalCase: com `prefix = "billing"`, `Invoice` vira `BillingInvoice` e `InvoiceStatus` vira `BillingInvoiceStatus`. O prefixo separa no Rust os models `User` de dois bancos.

- Só os nomes Rust mudam. Tabelas, colunas e valores de enum no banco mantêm os nomes do schema.
- Um workspace com um banco ignora o `prefix`: os models mantêm os nomes, então a mesma pasta gera `User` no `dev` e `MainUser` num `prod` com vários bancos.
- Dois bancos que gerariam o mesmo nome com definições diferentes dão erro, pedindo um `prefix`.
- Os code transforms enxergam os nomes com prefixo.

## Models compartilhados

Um model que vários bancos do workspace declaram do mesmo jeito (mesmos fields, mesmos atributos) é gerado uma vez, em `dinoco/models/shared/`, sem prefixo. É assim que uma tabela que todo banco tem, como um log de auditoria, fica com um tipo só:

- **Leituras tentam cada banco por vez**, na ordem de `databases [...]`. O `find_first` passa para o próximo banco quando o atual não tem a row ou não pode ser alcançado. O `find_many` retorna as rows do primeiro banco que tiver alguma. `count`, `exists` e agregações só passam adiante quando um banco não pode ser alcançado.
- **Escritas rodam no primeiro banco** da lista que declara o model, assim como as leituras e escritas dele dentro de uma [transaction](#transactions-entre-bancos).
- Um model que dois bancos declaram diferente não é compartilhado: cada banco gera o seu, com prefixo.

```rust
// Procurado no Main, depois no Billing.
let entry = dinoco::find_first::<AuditLog>()
    .where_(|x| x.message.eq("invoice paid"))
    .execute(&client)
    .await?;
```

## Fallback

Um banco com `fallback` tem um segundo banco pronto para assumir. Uma query só vai para ele quando o banco dela **não pode ser alcançado**: o servidor está fora do ar ou inacessível, a conexão caiu ou estourou o tempo, ou o pool não tinha conexão para dar. Um erro da própria query, como violação de unique, falha de foreign key ou erro de sintaxe, nunca muda de banco.

O fallback recebe as mesmas migrations do primário, então tem as mesmas tabelas. Manter os dados dele em dia (por replicação, por exemplo) fica a cargo da configuração do banco.

### Fallback automático

O `enable_fallback_automatic()` deixa toda query do client mudar de banco:

```rust
let client = dinoco::connect().await?;
client.enable_fallback_automatic();
```

Ele recebe `&self`, então um client compartilhado pela aplicação pode ligar ou desligar a qualquer momento. O `disable_fallback_automatic()` desliga, e o `is_fallback_automatic()` diz se está ligado.

### Uma query

Sem o fallback automático, uma query pede o fallback com `.with_fallback()`:

```rust
let users = dinoco::find_many::<MainUser>()
    .with_fallback()
    .execute(&client)
    .await?;

dinoco::insert_into::<MainUser>()
    .values(user)
    .with_fallback()
    .execute(&client)
    .await?;
```

O `.with_fallback()` existe no `find_first`, `find_many`, `count`, `exists`, `insert_into`, `insert_many`, `update`, `update_many`, `delete`, `delete_many` e `find_and_update`, leituras e escritas.

### Quando o primário está fora no início

O PostgreSQL conectado direto abre o pool quando a aplicação inicia, então um servidor inacessível faz o `connect()` falhar. Um banco com fallback, e o próprio fallback, são a exceção: quando não podem ser alcançados no início, o pool deles é criado sem conexão e conecta no primeiro uso, e as queries que podem mudar de banco vão para o fallback até o primário voltar. O PgBouncer e o MySQL já conectam no primeiro uso.

## Transactions entre bancos

O `dinoco::transaction(&client, |tx| ...)` cobre todo banco que a closure usa. Cada query roda no banco do seu model, e a transaction de cada banco começa na primeira query da closure nele:

```rust
dinoco::transaction(&client, |tx| async move {
    // Main
    dinoco::insert_into::<DinocoUser>().values(user).execute(tx).await?;
    // Billing
    dinoco::insert_into::<BillingInvoice>().values(invoice).execute(tx).await?;
    Ok(())
})
.await?;
```

Quando a closure retorna `Ok`, o Dinoco faz o commit dos bancos que ela usou em duas fases:

1. Cada banco prepara a sua parte: `PREPARE TRANSACTION` no PostgreSQL, `XA PREPARE` no MySQL. A partir daí o banco guarda a parte, mesmo se a conexão cair, até ela receber commit ou rollback. Se um banco não consegue preparar, todos os bancos fazem rollback e o resultado é `TransactionError::Prepare`.
2. Com todos os bancos preparados, cada um faz commit: `COMMIT PREPARED`, `XA COMMIT`.

Quando a closure retorna `Err`, ou a transaction é solta antes de terminar (um timeout, uma task cancelada), todo banco que ela usou faz rollback.

- Uma closure que usa um banco só faz o commit dele como qualquer outra transaction, sem a fase de preparação e sem nada para configurar.
- As leituras na closure enxergam as escritas ainda sem commit em cada banco. Um model que vários bancos declaram lê e grava no primeiro banco dele.
- Depois que o primeiro banco faz commit, o commit vai até o fim mesmo se quem chamou parar de esperar.
- Com o fallback automático ligado, o começo da transaction de um banco vai para o fallback quando o banco não pode ser alcançado. Depois que a transaction de um banco rodou um statement, ela fica nesse banco.
- Um banco que falha ao começar faz falhar a query que precisou dele. Quando a closure então retorna esse erro, o resultado é `TransactionError::Begin`.

### O que cada banco precisa

- O **PostgreSQL** só prepara com `max_prepared_transactions` acima de `0`, e o padrão é `0`. Configure com pelo menos o número de transactions que você roda ao mesmo tempo, por exemplo igual ao `max_connections`, e reinicie o servidor. Sem isso, uma transaction que usa o PostgreSQL e outro banco falha com `TransactionError::Prepare` e faz rollback.
- O **MySQL** usa transactions XA, que o InnoDB suporta sem configuração.
- O **SQLite** não prepara. O Dinoco faz o commit dele depois que os outros bancos prepararam e antes de eles fazerem commit, então o commit dele decide: se falha, os outros fazem rollback. Com dois bancos SQLite numa transaction, o segundo faz commit depois do primeiro, e uma falha nele deixa o primeiro com commit feito.

### Um commit que falha no meio

Depois que o primeiro banco fez commit, um banco que falha no commit não desfaz os outros. Quando a conexão dele caiu, o Dinoco faz o commit de novo numa conexão nova. Se isso também falha, o resultado é `TransactionError::PartialCommit`:

```rust
match dinoco::transaction(&client, |tx| async move { /* ... */ Ok(()) }).await {
    Err(dinoco::TransactionError::PartialCommit { committed, pending, source }) => {
        // committed: ["Main"]
        // pending: [PendingCommit { database: "Billing", prepared_id: Some("dinoco-…-1") }]
        eprintln!("committed on {committed:?}, pending: {pending:?}: {source}");
    }
    other => other?,
}
```

Uma parte preparada segura os locks das linhas até ser finalizada. Finalize à mão quando o banco dela voltar: no PostgreSQL, `SELECT gid FROM pg_prepared_xacts` lista as partes esperando e `COMMIT PREPARED 'id'` faz o commit de uma; no MySQL, `XA RECOVER` lista e `XA COMMIT 'id'` faz o commit de uma. Uma parte SQLite não tem `prepared_id`: ela fez rollback.

## Pools e logger por banco

O `connect()` retorna um builder. Os tamanhos definidos nele valem para todo banco conectado direto no PostgreSQL, e o `.database(...)` dá a um banco um pool só dele:

```rust
use crate::dinoco::Database;

let client = dinoco::connect()
    .max_connections(20)
    .database(Database::Billing, |pool| pool.min_connections(5).max_connections(50))
    .with_logger(true)
    .await?;
```

O fallback de um banco usa os mesmos tamanhos de pool do banco. Veja [Pool de conexões e logger de queries](/pt-br/docs/orm/guide/configuration#pool-de-conexoes-e-logger-de-queries).

## Limites

- O fallback cobre só falhas de conexão. Um banco que responde com erro não está "fora do ar".
- Ir para o fallback não move dados: as leituras no fallback veem o que ele tem.
- Uma transaction entre bancos é atômica no PostgreSQL e no MySQL, por um commit em duas fases, exceto quando um banco falha no commit depois de outro ter feito (veja [Um commit que falha no meio](#um-commit-que-falha-no-meio)). Dois bancos SQLite numa transaction não são.
- Um `find_many` com count num model compartilhado lê as rows e o count de um banco só, o primeiro que responde.
- Os [watches](/pt-br/docs/orm/orm/watch) seguem o banco do model, e sempre conectam no primário.
