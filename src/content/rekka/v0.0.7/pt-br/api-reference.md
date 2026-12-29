# Referência da API

Todos os itens públicos do crate `rekka`, agrupados pelo uso. Cada seção aponta para a página do guia que explica o assunto em contexto.

## Queues e QueuesBuilder

`Queues::new(redis_url)` retorna um `QueuesBuilder`; `start()` retorna o `Queues` em execução. Veja [Configuração](/pt-br/docs/rekka/operations/configuration).

| Método do `QueuesBuilder` | Descrição |
| --- | --- |
| `prefix(impl Into<String>)` | Prefixo das chaves (padrão `rekka`). |
| `data<T>(T)` / `data_arc<T>(Arc<T>)` | Valor compartilhado para `RekkaData<T>`. |
| `on_event(EventFn)` | Handler de eventos: uma função síncrona ou async que recebe o `JobEvent`, depois extractors, e não retorna nada. |
| `register::<J>(FnOnce(RekkaWorker<J>) -> Worker<J>)` | Worker da fila de `J`. |
| `register_workflow::<J>(FnOnce(RekkaWorker<J>) -> Workflow<J, O>)` | Workflow cuja entrada é a fila de `J`, o primeiro argumento do handler de `start_with`. |
| `register_recursive(&'static str, FnOnce(RekkaRecursiveWorker) -> RecursiveWorker)` | Worker recorrente. |
| `with_reconcile(TaskFn, Duration)` | Função de reconcile. |
| `completed_ttl(Duration)` | Duração das marcas de "concluído recentemente" (padrão 60 s). |
| `cleanup_interval(Duration)` | Intervalo do janitor (padrão 10 min). |
| `poll_interval(Duration)` | Espera máxima entre verificações da fila (padrão 1 s). |
| `shutdown_timeout(Duration)` | Limite do encerramento gracioso (padrão: nenhum). |
| `handle_signals(bool)` | Para o `join()` com SIGINT/SIGTERM (padrão `true`). |
| `connection_timeout(Duration)` / `response_timeout(Duration)` | Timeouts do Redis (padrão 5 s cada). |
| `buffer_dir(impl Into<PathBuf>)` / `disable_buffer()` | Buffer local dos enqueues com o Redis fora do ar (padrão `<temp>/rekka`). |
| `max_future_size(usize)` | Limite padrão do future dos handlers, em bytes (padrão 16 KiB). |
| `strict_future_size(bool)` | Faz o `start()` falhar com um future de handler acima do limite em vez de avisar (padrão `false`). |
| `start() -> Result<Queues>` | Valida, conecta e inicia tudo. |

| Método do `Queues` | Descrição |
| --- | --- |
| `immediate(J) -> Result<Enqueued>` | Enfileira para rodar agora. |
| `schedule(J, DateTime<Utc>) -> Result<Enqueued>` | Enfileira para rodar em um instante. |
| `schedule_in(J, Duration) -> Result<Enqueued>` | Enfileira para rodar depois de um tempo. |
| `immediate_many(impl IntoIterator<Item = J>) -> Result<Vec<Enqueued>>` | Enfileira vários para rodar agora. |
| `remove::<J>(impl ToTaskId) -> Result<Removed>` | Remove um job. |
| `state::<J>(impl ToTaskId) -> Result<Option<JobState>>` | Estado de um job. |
| `stats::<J>() -> Result<QueueStats>` | Contadores de uma fila. |
| `purge::<J>() -> Result<u64>` / `purge_queue(&str) -> Result<u64>` | Apaga uma fila inteira. |
| `workflow::<J>() -> WorkflowClient<J>` | Os passos do workflow cujo job de entrada é `J`, para enfileirar em qualquer um deles. |
| `client() -> &RekkaClient` | O client. |
| `cache() -> Cache` | Um cache que compartilha a conexão e o prefixo. |
| `future_sizes() -> &[FutureSize]` | Tamanho medido do future de cada handler, worker recorrente e função de reconcile. |
| `join() -> Result<()>` | Espera o encerramento (e os sinais) e então drena. |
| `shutdown() -> impl Future<Output = Result<()>>` | Começa um encerramento gracioso e espera por ele. |
| `abort()` | Para tudo imediatamente. |
| `is_running() -> bool` | Se o encerramento ainda não começou. |

## RekkaWorker

Recebido pelo closure passado a `register` e a `register_workflow`, onde as opções valem para cada passo. Veja [Workers](/pt-br/docs/rekka/queues/workers).

| Método | Descrição |
| --- | --- |
| `retry(RetryPolicy)` | Política de retry (padrão `RetryAfterRange(1s, 30s)`). |
| `max_attempts(u32)` | Total de execuções contando a primeira (padrão 10). |
| `unlimited_attempts()` | Sem limite de tentativas. |
| `concurrency(usize)` | Jobs em paralelo por processo (padrão 1). |
| `concurrency_by_key(Fn(&J) -> impl ToString)` | Um job rodando por key em todos os processos. |
| `timeout(Duration)` | Limite por execução. |
| `lease(Duration)` | Duração da lease (padrão 30 s, no mínimo 100 ms). |
| `max_future_size(usize)` | Limite do future deste handler, em bytes (padrão: o do builder). |
| `build_fn(JobFn) -> Worker<J>` | Termina com o handler. |
| `start_with(JobFn) -> Workflow<J, O>` | Começa um workflow com o primeiro passo (no `register_workflow`). |

## Workflows

Veja [Workflows](/pt-br/docs/rekka/queues/workflows).

| Item | Descrição |
| --- | --- |
| `Workflow<J, O>` | Um workflow cujo job de entrada é `J` e cujo último passo retorna `O`. `then(JobFn) -> Workflow<J, O2>` acrescenta um passo que recebe `O`. |
| `WorkflowClient<J>` | `step::<I>(&str) -> WorkflowStep<J, I>`, pelo nome da função do handler do passo, cujo primeiro argumento é `I`; `step_at::<I>(usize) -> WorkflowStep<J, I>`, pela posição. |
| `WorkflowStep<J, I>` | `immediate(task_id, I)`, `schedule(task_id, I, DateTime<Utc>)`, `schedule_in(task_id, I, Duration)`, `immediate_many(impl IntoIterator<Item = (task_id, I)>)`, que retornam `Enqueued` como em uma fila, e `concurrency_by_key(Fn(&I) -> impl ToString)`. |
| `StepResult<T>` | `Next(T)`, a entrada do próximo passo, ou `Outcome(RekkaExecutionResult)`. `From<RekkaExecutionResult>`. |
| `BuildWorkflow<J>` | Implementado para o closure do `register_workflow`; tira a saída do último passo dos parâmetros de tipo do método. Você nunca o implementa. |
| `IntoStepResult` | Tipos de retorno dos passos: `Result<T, E: Display>`, `StepResult<T>`, `Result<StepResult<T>, E: Display>` e `()`, com `T: Serialize + DeserializeOwned`. |

## RekkaRecursiveWorker

Recebido pelo closure passado a `register_recursive`. Veja [Workers recorrentes](/pt-br/docs/rekka/queues/recurring).

| Método | Descrição |
| --- | --- |
| `interval(Duration)` | Tempo entre os inícios das execuções (padrão 60 s, no mínimo 10 ms). |
| `lease(Duration)` | Tempo para outra instância assumir (padrão 30 s, no mínimo 100 ms). |
| `max_future_size(usize)` | Limite do future desta tarefa, em bytes (padrão: o do builder). |
| `build_fn(TaskFn) -> RecursiveWorker` | Termina com a tarefa. |

## RekkaClient e ReconcileHandler

O `RekkaClient` tem os mesmos métodos de enfileiramento, `workflow`, `remove`, `state`, `stats`, `purge`, `purge_queue` e `cache` do `Queues`. É barato de clonar e é um extractor. Veja [Jobs e enfileiramento](/pt-br/docs/rekka/queues/jobs).

| Método do `ReconcileHandler` | Descrição |
| --- | --- |
| `add(J) -> Result<Enqueued>` | Cria o job para rodar agora, se ele não existe e não acabou de terminar. |
| `add_at(J, DateTime<Utc>) -> Result<Enqueued>` | O mesmo, para rodar em um instante. |
| `add_many(impl IntoIterator<Item = J>) -> Result<usize>` | O mesmo, em lote; retorna quantos foram criados. |
| `client() -> &RekkaClient` | O client. |

## Handlers

| Item | Descrição |
| --- | --- |
| `JobHandler` | Extractor da execução atual: `queue()`, `task_id()`, `attempt()`, `max_attempts()`, `is_last_attempt()` e os construtores de resultado `success()`, `err(impl Display)`, `cancel()`, `retry_at(DateTime<Utc>)`, `retry_after(Duration)`. |
| `RekkaExecutionResult` | `Success`, `Error(String)`, `Cancel`, `RetryAt(DateTime<Utc>)`, `RetryAfter(Duration)`. |
| `IntoExecutionResult` | Implementado para `RekkaExecutionResult`, `()` e `Result<T: IntoExecutionResult, E: Display>`. |
| `IntoTaskResult` | Tipos de retorno de tarefas recorrentes e de reconcile: `()` e `Result<(), E: Display>`. |
| `JobFn<J, M>` / `TaskFn<M>` | Implementados para `async fn`s que recebem o job (`JobFn`) e até oito extractors; você nunca os implementa. |
| `FutureSize` | Um item de `Queues::future_sizes()`: `source()`, `name()`, `size()`, `limit()`, `exceeds_limit()`. |
| `RetryPolicy` | `RetryImmediate`, `RetryAfterRange(Duration, Duration)`, `Cancel`. |

Veja [Handlers e extractors](/pt-br/docs/rekka/queues/handlers) e [Retries e falhas](/pt-br/docs/rekka/queues/retries).

## Extractors

| Item | Descrição |
| --- | --- |
| `FromContext` | Trait dos extractors: `from_context(&RekkaContext) -> Result<Self>` e um `validate(&RekkaContext) -> Result<()>` opcional. |
| `RekkaContext` | `data::<T>() -> Option<Arc<T>>`, `has_data::<T>() -> bool`, `client() -> &RekkaClient`, `job() -> Option<&JobHandler>`. |
| `RekkaData<T>` | Dado registrado; uma tuple struct sobre `Arc<T>` que faz deref para `T`. |
| `JobHandler`, `RekkaClient`, `Cache`, `ReconcileHandler` | Também são extractors. O `JobHandler` só em handlers de job e passos de workflow. |

## Status

| Item | Valores |
| --- | --- |
| `Enqueued` | `Created`, `Updated`, `AfterCurrentRun`, `AlreadyExists`, `RecentlyCompleted`, `Buffered`. |
| `Removed` | `NotFound`, `Removed`, `DiscardAfterRun`. |
| `JobState` | `Waiting { run_in: Duration, attempts: u32 }`, `Running { attempt: u32 }`, `Blocked { attempts: u32 }`. |
| `QueueStats` | `waiting`, `ready`, `running`, `locked_keys` (todos `u64`). |

Veja [Inspecionar e remover jobs](/pt-br/docs/rekka/queues/managing-jobs).

## Eventos

| Item | Descrição |
| --- | --- |
| `JobEvent` | `source()`, `job_name()`, `kind()`, `task_id()`, `attempt()`, `error()`, `elapsed()`, `retry_in()`, `payload()`, `get_job::<T>()`, `is::<T>()` e os helpers `is_*`. |
| `JobEventKind` | `Started`, `Succeeded`, `Failed`, `Dead`, `Cancelled`, `Rescheduled`, `Stalled`, `Discarded`. |
| `EventSource` | `Queue`, `Recursive`, `Reconcile`. |
| `EventFn<M>` | Implementado para funções, síncronas ou async, que recebem o `JobEvent` e até oito extractors; você nunca o implementa. |
| `EventOutput` | Tipos de retorno dos handlers de `on_event`: `()` e futures de `()`. |

Veja [Eventos](/pt-br/docs/rekka/queues/events).

## Cache

| Item | Descrição |
| --- | --- |
| `Cache` | `new(url)`, `builder(url)`, `insert`, `insert_with_ttl`, `insert_many`, `get`, `get_many`, `contains`, `remove`, `remove_many`, `clear`. |
| `CacheBuilder` | `prefix`, `connection_timeout`, `response_timeout`, `connect() -> Result<Cache>`. |
| `RekkaCache` | Trait: `const NAMESPACE: &'static str`, `const TTL: Option<Duration>`, `fn cache_key(&self) -> String`. |

Veja [Tipos de cache](/pt-br/docs/rekka/cache/cache-types) e [Leitura e escrita](/pt-br/docs/rekka/cache/cache-operations).

## Jobs

| Item | Descrição |
| --- | --- |
| `RekkaQueue` | Trait: `const NAME: &'static str` e `fn task_id(&self) -> String`. Exige `Serialize + DeserializeOwned + Send + 'static`. |
| `ToTaskId` | Converte qualquer valor `Display` em um `task_id`. |
| `#[derive(RekkaQueue)]` | Atributos `name`, `crate` e `task_id` em um campo. |
| `#[derive(RekkaCache)]` | Atributos `key` (um campo, ou um template como `"payments-{business_id}"`), `ttl`, `name` e `crate`. |

## Erros

`rekka::Result<T>` é `std::result::Result<T, RekkaError>`. `RekkaError` é non-exhaustive:

| Variante | Quando |
| --- | --- |
| `Redis(redis::RedisError)` | O Redis não pôde ser alcançado ou retornou um erro. |
| `Serialization(serde_json::Error)` | Um job ou valor de cache não pôde ser codificado. |
| `MissingData(&'static str)` | Um `RekkaData<T>` sem `.data(...)` para `T`. |
| `InvalidConfig(String)` | Configuração inválida no builder. |
| `InvalidTaskId` | Um `task_id` vazio. |
| `InvalidStep(String)` | O passo escolhido em um `WorkflowClient` não existe, é ambíguo ou precisa de uma key de concorrência. |
| `InvalidKey` | Uma key de cache vazia. |
| `ShutdownTimeout { abandoned: usize }` | O encerramento gracioso estourou o `shutdown_timeout`; `abandoned` jobs voltaram para as filas. |
| `Protocol(String)` | O Redis respondeu algo inesperado. |
| `Buffer(std::io::Error)` | O buffer local não pôde ser lido ou gravado. |

## Re-exports

`rekka::chrono` re-exporta o crate `chrono`, para o `DateTime<Utc>` de `schedule`, `add_at` e `retry_at`.
