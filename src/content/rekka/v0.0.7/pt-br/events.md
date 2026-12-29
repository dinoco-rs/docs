# Eventos

`on_event` registra uma função que recebe um evento para cada transição de job, em todas as filas, workers recorrentes e funções de reconcile do processo. Use para logs, métricas, alertas e um histórico de jobs finalizados.

## Registrando um handler

```rust
use rekka::{JobEvent, Queues};

fn log_event(event: JobEvent) {
    if event.is_failure() {
        eprintln!("{} {:?} failed on attempt {}: {:?}", event.job_name(), event.task_id(), event.attempt(), event.error());
    }
}

let queues = Queues::new(redis_url)
    .on_event(log_event)
    .register::<SendEmail>(|w| w.build_fn(send_email))
    .start()
    .await?;
```

O handler não retorna nada: o job já seguiu em frente quando ele roda, então trate os erros dentro dele. Um handler que retorna `Result` não compila.

Um handler síncrono como este roda dentro da task do job, então mantenha-o rápido e nunca bloqueie nele. Um pânico dentro dele é capturado e nunca afeta o job.

## Handlers async

O handler também pode ser async, que é o que você quer para gravar em um banco, chamar uma API ou qualquer outra coisa que espere:

```rust
async fn log_event(event: JobEvent, RekkaData(db): RekkaData<Database>) {
    if !event.is_final() {
        return;
    }
    if let Err(error) = db.save_to_history(&event).await {
        eprintln!("job history: {error}");
    }
}

let queues = Queues::new(redis_url)
    .data(db)
    .on_event(log_event)
    .register::<SendEmail>(|w| w.build_fn(send_email))
    .start()
    .await?;
```

- **Um job nunca espera por um handler async.** Cada job deixa seus eventos em uma fila e segue em frente; uma task própria os entrega ao handler.
- **Os eventos são tratados um de cada vez**, na ordem em que os jobs os emitiram, em todas as filas do processo. Para tratá-los em paralelo, chame `tokio::spawn` no handler.
- A fila não tem limite de tamanho. Se os jobs terminarem sempre mais rápido do que o handler trabalha, ela cresce em memória, com os payloads, então descarte os eventos de que você não precisa antes do primeiro `.await`.
- **O encerramento espera a fila.** `join()` e `shutdown()` retornam quando o handler terminar todos os eventos, ou quando o [`shutdown_timeout`](/pt-br/docs/rekka/operations/lifecycle#timeout-de-encerramento) estourar. Não aguarde nenhum dos dois dentro do handler: ele esperaria por si mesmo.
- Um handler que entra em pânico perde só aquele evento, e os próximos continuam sendo tratados.
- Os eventos que ainda estão na fila se perdem se o processo cair ou se `abort()` for chamado. Trabalho que não pode se perder deve ficar no próprio job.

## Extractors

Depois do evento, um handler, síncrono ou async, recebe até oito [extractors](/pt-br/docs/rekka/queues/handlers#extractors), como um handler de job: `RekkaData<T>` para um valor registrado com `.data(...)`, como acima, `RekkaClient` para enfileirar ou remover jobs, `Cache`, ou um seu.

```rust
async fn on_dead(event: JobEvent, client: RekkaClient, RekkaData(alerts): RekkaData<Alerts>) {
    if event.is_dead() {
        alerts.page(event.job_name(), event.error()).await;
        let _ = client.immediate(OpenTicket { task_id: format!("ticket:{}", event.task_id().unwrap_or("-")) }).await;
    }
}
```

- O que falta aparece no `start()`: `RekkaError::MissingData` para um `RekkaData<T>` sem `.data(...)`, e `RekkaError::InvalidConfig` para um `JobHandler`, que só existe enquanto um job roda.
- Um extractor seu que falha durante a execução descarta aquele evento, com um aviso no log.
- Uma closure também serve, e precisa dizer o tipo dos argumentos: `.on_event(|event: JobEvent| ...)`.
- Um handler que enfileira jobs também recebe os eventos deles, então confira o evento antes, ou ele dispara a si mesmo para sempre.

## Tipos de evento

| `JobEventKind` | Quando | Final |
| --- | --- | --- |
| `Started` | Uma execução começa. | |
| `Succeeded` | A execução teve sucesso. | Sim |
| `Failed` | A execução falhou e vai ser tentada de novo. | |
| `Dead` | A execução falhou e não vai ser tentada de novo. | Sim |
| `Cancelled` | O handler retornou `cancel()`. | Sim |
| `Rescheduled` | O handler retornou `retry_after` ou `retry_at`. | |
| `Stalled` | A lease do job expirou (o processo dele parou de responder) e ele voltou para a fila. | |
| `Discarded` | O job foi removido enquanto rodava, e o resultado foi ignorado. | Sim |

Helpers: `is_started()`, `is_success()`, `is_failure()` (`Failed` ou `Dead`), `is_dead()`, `is_cancelled()`, `is_retry()` (`Failed`, `Rescheduled` ou `Stalled`) e `is_final()` (o job saiu da fila de vez).

## Dados do evento

| Método | Retorna |
| --- | --- |
| `source()` | `EventSource::Queue`, `EventSource::Recursive` ou `EventSource::Reconcile`. |
| `job_name()` | O nome da fila (`<entrada>.<n>` no passo `n` de um [workflow](/pt-br/docs/rekka/queues/workflows)), o nome do worker recorrente ou `reconcile`. |
| `kind()` | O `JobEventKind`. |
| `task_id()` | `Some(id)` para jobs de fila, `None` para workers recorrentes e reconcile. |
| `attempt()` | A tentativa a que o evento se refere. |
| `error()` | A mensagem de erro, nas falhas. |
| `elapsed()` | Quanto tempo a execução levou, nos eventos finais, de falha e de reagendamento. |
| `retry_in()` | Quanto falta para a próxima tentativa, quando se sabe. |
| `payload()` | O payload JSON do job. |

## Lendo o job

`get_job::<T>()` desserializa o payload quando o evento pertence à fila de `T`, e retorna `None` caso contrário. `is::<T>()` só confere a fila:

```rust
fn on_event(event: JobEvent) {
    if event.is_success()
        && let Some(job) = event.get_job::<SendEmail>()
    {
        println!("email {} delivered to {}", job.task_id, job.to);
    }
}
```

O Rekka só mantém o payload de um job em memória durante a execução, e até um handler async terminar os eventos dele, quando há um handler `on_event` registrado, então processos sem ele não pagam nada por isso.
