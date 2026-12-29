# Events

`on_event` registers one function that receives an event for every job transition, in every queue, recurring worker, and reconcile function of the process. Use it for logs, metrics, alerts, and a history of finished jobs.

## Registering a handler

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

The handler returns nothing: the job has already moved on when it runs, so handle errors inside it. One that returns a `Result` doesn't compile.

A synchronous handler like this one runs inside the job's task, so keep it fast and never block in it. A panic inside it is caught and never affects the job.

## Async handlers

The handler may also be async, which is what you want to write to a database, call an API, or anything else that waits:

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

- **A job never waits for an async handler.** Each job leaves its events in a queue and goes on; a task of its own hands them to the handler.
- **Events are handled one at a time**, in the order the jobs emitted them, across every queue of the process. To handle them in parallel, call `tokio::spawn` in the handler.
- The queue has no size limit. If jobs keep finishing faster than the handler works, it grows in memory, payloads included, so skip the events you don't need before the first `.await`.
- **Shutdown waits for the queue.** `join()` and `shutdown()` return once the handler is done with every event, or when [`shutdown_timeout`](/en-us/docs/rekka/operations/lifecycle#shutdown-timeout) runs out. Don't await either of them inside the handler: it would wait for itself.
- A handler that panics loses that event only, and the next ones are still handled.
- Events still in the queue are lost if the process crashes or `abort()` is called. Work that can't be lost belongs in the job itself.

## Extractors

After the event, a handler, sync or async, takes up to eight [extractors](/en-us/docs/rekka/queues/handlers#extractors), like a job handler: `RekkaData<T>` for a value registered with `.data(...)`, as above, `RekkaClient` to enqueue or remove jobs, `Cache`, or your own.

```rust
async fn on_dead(event: JobEvent, client: RekkaClient, RekkaData(alerts): RekkaData<Alerts>) {
    if event.is_dead() {
        alerts.page(event.job_name(), event.error()).await;
        let _ = client.immediate(OpenTicket { task_id: format!("ticket:{}", event.task_id().unwrap_or("-")) }).await;
    }
}
```

- What is missing is reported by `start()`: `RekkaError::MissingData` for a `RekkaData<T>` without `.data(...)`, and `RekkaError::InvalidConfig` for a `JobHandler`, which only exists while a job runs.
- An extractor of your own that fails while running drops that event, with a warning in the log.
- A closure works too, and must name its argument types: `.on_event(|event: JobEvent| ...)`.
- A handler that enqueues jobs gets their events as well, so check the event first, or it triggers itself forever.

## Event kinds

| `JobEventKind` | When | Final |
| --- | --- | --- |
| `Started` | A run starts. | |
| `Succeeded` | The run succeeded. | Yes |
| `Failed` | The run failed and will be retried. | |
| `Dead` | The run failed and will not be retried. | Yes |
| `Cancelled` | The handler returned `cancel()`. | Yes |
| `Rescheduled` | The handler returned `retry_after` or `retry_at`. | |
| `Stalled` | The job's lease expired (its process stopped responding) and it went back to the queue. | |
| `Discarded` | The job was removed while it ran, and its result was ignored. | Yes |

Helpers: `is_started()`, `is_success()`, `is_failure()` (`Failed` or `Dead`), `is_dead()`, `is_cancelled()`, `is_retry()` (`Failed`, `Rescheduled`, or `Stalled`), and `is_final()` (the job left the queue for good).

## Event data

| Method | Returns |
| --- | --- |
| `source()` | `EventSource::Queue`, `EventSource::Recursive`, or `EventSource::Reconcile`. |
| `job_name()` | The queue name (`<entry>.<n>` for step `n` of a [workflow](/en-us/docs/rekka/queues/workflows)), the recurring worker's name, or `reconcile`. |
| `kind()` | The `JobEventKind`. |
| `task_id()` | `Some(id)` for queue jobs, `None` for recurring workers and reconcile. |
| `attempt()` | The attempt the event refers to. |
| `error()` | The error message, for failures. |
| `elapsed()` | How long the run took, on final, failed, and rescheduled events. |
| `retry_in()` | How long until the next attempt, when known. |
| `payload()` | The job's JSON payload. |

## Reading the job

`get_job::<T>()` deserializes the payload when the event belongs to the queue of `T`, and returns `None` otherwise. `is::<T>()` only checks the queue:

```rust
fn on_event(event: JobEvent) {
    if event.is_success()
        && let Some(job) = event.get_job::<SendEmail>()
    {
        println!("email {} delivered to {}", job.task_id, job.to);
    }
}
```

Rekka keeps a job's payload in memory during its run, and until an async handler is done with its events, only when an `on_event` handler is registered, so processes without one pay nothing for this.
