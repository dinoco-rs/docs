# Seeds

Seeds colocam no banco as rows que todo ambiente precisa: roles, países, planos, configurações. Elas são código Rust em `dinoco/seed.rs`, escrito com os mesmos models e builders da aplicação, e o `dinoco seed` executa elas nos bancos de um workspace.

## Escreva uma seed

Crie o `dinoco/seed.rs` com uma função `seed`. Ela recebe um client já conectado aos bancos do workspace, então cada query vai para o banco do seu model, como na aplicação:

```rust
// dinoco/seed.rs
use dinoco::DinocoClient;

use super::models::*;

pub async fn seed(client: &DinocoClient) -> dinoco::anyhow::Result<()> {
    dinoco::insert_many::<Role>()
        .values([
            Role::new("admin".to_string(), "Administrator".to_string()),
            Role::new("member".to_string(), "Member".to_string()),
        ])
        .on_conflict_do_nothing(|role| role.id)
        .execute(client)
        .await?;

    Ok(())
}
```

A seed fica dentro do módulo `dinoco` gerado, então `super::models::*` (ou `super::*`) traz os models. Além dos models, uma seed pode usar o `dinoco` e as dependências do `Cargo.toml` do seu pacote, mas não o resto do seu crate: veja [O que uma seed pode usar](#o-que-uma-seed-pode-usar).

Depois de criar o arquivo, rode `dinoco models generate` uma vez, para o `dinoco/mod.rs` gerado declará-lo:

```rust
/// `dinoco/seed.rs` (or `dinoco/seed/mod.rs`), declared so editors and `cargo check`
/// analyze it; `dinoco seed` runs it through the Dinoco runner.
pub mod seed;
```

Assim o rust-analyzer e o `cargo check` analisam a seed junto com o resto da aplicação, e uma seed que não bate mais com os models falha a compilação ali primeiro. A sua aplicação também pode chamar `dinoco::seed::seed(&client)` ela mesma, por exemplo em testes.

## Rode as seeds

```bash
dinoco seed
dinoco seed --workspace production
```

O `dinoco seed` resolve os bancos do workspace, escolhidos do mesmo jeito que no [`dinoco migrate run`](/pt-br/docs/orm/tooling/cli#dinoco-migrate-run), conecta neles (fora os fallbacks), roda a `seed` uma vez e reporta o resultado. Um erro retornado pela seed, ou um panic, faz o comando falhar com exit code `1` e a mensagem. Rode depois das migrations, para que toda tabela que as seeds escrevem já exista:

```bash
dinoco migrate run --workspace production
dinoco seed --workspace production
```

## Mantenha as seeds idempotentes

O `dinoco seed` roda todas as seeds toda vez; ele não registra quais rows escreveu. Escreva cada seed de forma que rodar de novo não mude nada, o que também a deixa segura num pipeline de deploy:

- insira com [`on_conflict_do_nothing`](/pt-br/docs/orm/orm/insert#ignore-duplicados-e-retorne-a-row-existente) num field único, para pular as rows que já existem;
- para também atualizar as rows existentes, atualize-as pelo field único com `update_many`;
- para aplicar tudo ou nada, envolva a seed numa [transaction](/pt-br/docs/orm/orm/transactions) e passe o `tx` para os builders.

## Divida as seeds em arquivos

Para mais do que algumas tabelas, use `dinoco/seed/mod.rs` no lugar de `dinoco/seed.rs`, com um arquivo por grupo. A `seed` dele roda as outras em ordem: os parents antes das rows que apontam para eles.

```
dinoco/seed/
├── mod.rs
├── countries.rs
└── roles.rs
```

```rust
// dinoco/seed/mod.rs
mod countries;
mod roles;

pub async fn seed(client: &dinoco::DinocoClient) -> dinoco::anyhow::Result<()> {
    countries::seed(client).await?;
    roles::seed(client).await?;
    Ok(())
}
```

```rust
// dinoco/seed/roles.rs
use super::super::models::*;

pub async fn seed(client: &dinoco::DinocoClient) -> dinoco::anyhow::Result<()> {
    // ...
    Ok(())
}
```

Use um dos dois layouts: o Rust rejeita um módulo com `seed.rs` e `seed/mod.rs` ao mesmo tempo.

## Como as seeds rodam

O `dinoco seed` compila e roda a seed pelo **runner do Dinoco**, o projeto Cargo em `dinoco/.runner/` (ignorado pelo Git por conta própria) que também roda os [code transforms](/pt-br/docs/orm/guide/transforms#onde-o-transform-roda). O programa de seed dele inclui o `dinoco/mod.rs` gerado com `#[path]`, como um módulo chamado `dinoco` como na sua aplicação (models e seed incluídos), conecta nos bancos do workspace e chama a `seed` no runtime Tokio multi-thread que o `#[tokio::main]` monta.

O runner compila no target directory do seu projeto, com uma cópia do seu `Cargo.lock` e as mesmas dependências do seu pacote, então reaproveita o que a sua aplicação já compilou: a primeira execução compila o runner, e as seguintes só recompilam o que mudou. O seu crate em si não é compilado, então a sua `main` nunca roda, nem nenhum outro código da aplicação. Ele precisa de uma toolchain Rust onde o `dinoco seed` roda, e imprime os erros do Cargo se a seed não compila.

A seed roda no diretório onde você roda o `dinoco seed`, com as variáveis de ambiente dele, então pode ler arquivos relativos ao projeto, como `std::fs::read_to_string("dinoco/seed/countries.csv")`. Só o pacote do diretório atual é usado, mesmo na raiz de um workspace.

## O que uma seed pode usar

| De onde | Disponível numa seed |
| --- | --- |
| Os models e enums gerados | Sim: `super::models::*`, `super::*`, ou `super::super::models::*` a partir de um arquivo em `dinoco/seed/` |
| `dinoco` | Sim |
| As `[dependencies]` do seu pacote | Sim, com as mesmas versões e features: `serde_json`, `uuid`, um crate do workspace por path, ... |
| As `[dev-dependencies]` e `[build-dependencies]` do seu pacote | Não |
| Outros módulos do seu crate (`crate::config`, `crate::services`, ...) | Não: o runner compila os models e a seed, não o seu crate |
| `connect()` e as outras funções do `dinoco/mod.rs` gerado | Não precisa: use o `client` que a seed recebe, já conectado |

Quando uma seed precisa de código que a sua aplicação também usa, como um hasher de senha ou os defaults de uma row de configuração, mova esse código para um crate próprio (uma dependência por path no seu workspace): a aplicação e a seed passam a poder usá-lo.
