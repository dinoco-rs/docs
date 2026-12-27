# Organização do schema

O `dinoco/schema.dinoco` só configura bancos e workspaces. Os models e enums ficam em arquivos `.dinoco` dentro do `models_folder` de cada banco, divididos como fizer sentido para o domínio: um arquivo por model, um por área (contas, cobrança), uma pasta de enums compartilhados. Não existem imports: todo arquivo de uma pasta de models enxerga todas as declarações daquela pasta.

## Estrutura de projeto recomendada

```text
dinoco/
  schema.dinoco
  entities/
    account.dinoco
    business.dinoco
    shared/
      enums.dinoco
  migrations/
  models/
```

```dinoco
database Main {
    database      = "postgresql"
    database_url  = env("DATABASE_URL")
    models_folder = "entities"
}
```

`entities/` é a pasta que o `dinoco init` cria; qualquer pasta dentro de `dinoco/` serve. O `schema.dinoco` não pode declarar models nem enums, e a pasta de models não pode declarar blocos `database` nem `workspace`: cada tipo de arquivo guarda um tipo de coisa.

> [!WARNING]
> Não coloque arquivos `.dinoco` dentro de `dinoco/models/`, `dinoco/migrations/` ou `dinoco/.runner/`. A `models/` é substituída a cada geração de código, a `migrations/` guarda o histórico SQL gerenciado, e a `.runner/` é a pasta de build da CLI. Um `models_folder` dentro de qualquer uma delas é rejeitado.

## Um escopo por pasta de models

Todo arquivo `.dinoco` da pasta de models é lido, subpastas incluídas, na ordem dos caminhos, e todos compartilham um escopo só:

| Arquivo | Enxerga |
| --- | --- |
| Qualquer arquivo de uma pasta de models | Todo model e enum declarado em qualquer arquivo daquela pasta |
| Um arquivo da pasta de outro banco | Só as declarações da própria pasta |
| `schema.dinoco` | Nenhum model ou enum; ele só aponta as pastas |

Então `entities/account.dinoco` pode usar o `AccountType` de `entities/shared/enums.dinoco` direto:

```dinoco
model Account {
    id           String      @id @default(uuid())
    email        String      @unique
    account_type AccountType @default(owner)
}
```

Relações funcionam entre arquivos do mesmo jeito: `Account.sessions` e `Session.account` podem ficar em arquivos separados.

## Validação

O compilador valida a pasta como um schema só:

- Um model ou enum declarado duas vezes, no mesmo arquivo ou em dois arquivos, é rejeitado.
- Um tipo desconhecido é apontado no arquivo que o usa, com o caminho do arquivo relativo a `dinoco/`.
- `import { ... } from "..."` é erro de compilação, com um aviso para apagar a linha: a pasta já compartilha um escopo só.
- O `migrate generate`, o `models generate` e a [extensão do VS Code](/pt-br/docs/orm/tooling/vscode) leem os mesmos arquivos, então os diagnósticos do editor batem com os da CLI.

Rode `dinoco models generate` (ou o fluxo de migrations) depois de mudar qualquer arquivo: o Dinoco sempre recompila a pasta inteira, não só o arquivo que você mexeu.

## Vários bancos

Cada banco lê a sua própria pasta. Um projeto com um banco principal e um de cobrança mantém os models separados:

```text
dinoco/
  schema.dinoco
  entities/
    main/
      user.dinoco
      audit.dinoco
    billing/
      invoice.dinoco
      audit.dinoco
```

```dinoco
database Main {
    database      = "postgresql"
    database_url  = env("MAIN_DATABASE_URL")
    prefix        = "main"
    models_folder = "entities/main"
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

- As pastas de dois bancos não podem ficar uma dentro da outra. Dois bancos podem usar exatamente a mesma pasta, quando rodam os mesmos models.
- Num workspace que roda os dois, `User` é gerado como `MainUser` e `Invoice` como `BillingInvoice`. Um model que as duas pastas declaram do mesmo jeito, como o `AuditLog` acima, é gerado uma vez, sem prefixo, e lido dos dois bancos. Veja [Vários bancos](/pt-br/docs/orm/orm/multiple-databases).
- Os nomes de tabelas e enums no banco não mudam: o prefixo vale só para os nomes Rust.

## Saída Rust gerada

Com um banco, os enums e a lista de models vão para `dinoco/models/mod.rs`, e cada model ganha o seu arquivo em `dinoco/models/`. Com vários, os models de cada banco vão para `dinoco/models/<banco>/` e os compartilhados para `dinoco/models/shared/`, todos reexportados de `dinoco::models`, então o código importa do mesmo jeito.

O `dinoco/mod.rs` declara os models, as funções `connect()`, um enum `Database` com os bancos do workspace e o `Table`, com uma entrada por model para o [`hooks()`](/pt-br/docs/orm/orm/hooks#hooks-em-varios-models). Ele também declara o arquivo de transform de cada banco e o `dinoco/seed.rs`, para que editores e o `cargo check` os analisem. Os arquivos gerados são substituídos a cada geração, então nunca os edite à mão.

Para adicionar derives, atributos, imports ou métodos ao código gerado, use o [code transform](/pt-br/docs/orm/guide/transforms) do banco: `transform = { file_name = "transform.rs" }` no bloco `database` dele.

## Exemplo completo

O `dinoco/schema.dinoco` aponta o banco e a pasta dele:

```dinoco
database Main {
    database      = "sqlite"
    database_url  = env("DATABASE_URL")
    models_folder = "entities"
}
```

O `dinoco/entities/account.dinoco` declara o model:

```dinoco
model Account {
    id           String      @id @default(uuid())
    email        String      @unique
    account_type AccountType @default(owner)
}
```

O `dinoco/entities/shared/enums.dinoco` é o dono do enum:

```dinoco
enum AccountType {
    owner
    member
}
```

O `dinoco models generate` escreve `dinoco/models/account.rs`, com o `AccountType` em `dinoco/models/mod.rs`.
