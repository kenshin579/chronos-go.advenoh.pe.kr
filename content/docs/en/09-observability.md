---
title: Observability
slug: observability
group: Operating
description: "Inspect queues and tasks with metrics, the Inspector API and the chronos CLI."
---

chronos-go is a headless library, so it ships ways to *see* what it is
doing: a `Metrics` hook for counters, an `Inspector` API for queues and
tasks, and a `chronos` CLI built on top of the Inspector.

### Recipe: metrics

`Metrics` is a single-method interface the server calls once per processed
task; the zero/nil `Metrics` disables observation entirely:

```go
type Metrics interface {
	ObserveTask(queue, kind string, outcome TaskOutcome, dur time.Duration)
}
```

`TaskOutcome` is one of `OutcomeSuccess`, `OutcomeRetry`, or
`OutcomeDeadLetter`. `OutcomeDeadLetter` covers only tasks that failed in a handler.
A task the recoverer dead-letters after a worker crash never reached a handler, so
it is reported through an optional second interface (v1.1.0+). If your `Metrics`
value also implements it, the server calls it once per queue on every recoverer
sweep, `(0, 0)` included:

```go
type RecoveryMetrics interface {
	ObserveRecovered(queue string, recovered, deadLettered int)
}
```

### Recipe: Prometheus

The core stays dependency-free; the Prometheus implementation is a separate module,
[`contrib/prometheus`](https://github.com/kenshin579/chronos-go/tree/main/contrib/prometheus)
(experimental, versioned on its own):

```bash
go get github.com/kenshin579/chronos-go/contrib/prometheus
```

Register three collectors. `NewMetrics` does not register itself, so you decide what
happens when registration fails:

```go
reg := prometheus.NewRegistry()
insp := chronos.NewInspector(rdb)

metrics := chronosprom.NewMetrics()
for _, c := range []prometheus.Collector{
	metrics,                                // processed and recovered tasks
	chronosprom.NewQueueCollector(insp),     // queue depth, paused queues
	chronosprom.NewSchedulerCollector(insp), // schedules and the leader
} {
	if err := reg.Register(c); err != nil {
		log.Printf("chronos metrics not registered: %v", err)
	}
}

srv := chronos.NewServer(rdb, chronos.ServerConfig{
	Queues:  map[string]int{"default": 1},
	Metrics: metrics,
})
http.Handle("/metrics", promhttp.HandlerFor(reg, promhttp.HandlerOpts{}))
```

`chronosprom` is the import alias for `contrib/prometheus`. If you use a
[namespace](/docs/namespaces/), pass `ns.NewInspector()` to the collectors.

A dead scheduler leaves an empty queue, which looks the same as a healthy idle one.
These queries tell them apart:

| Question | PromQL |
|---|---|
| How long since each job last fired? | `max by (kind) (time() - chronos_schedule_last_fired_timestamp_seconds)` |
| Is there exactly one leader? | `count(max by (leader_id) (chronos_scheduler_leader))` |
| Has any schedule stopped being refreshed? | `max(chronos_schedule_stale) > 0` |
| Which jobs keep skipping runs? | `max by (id, kind) (increase(chronos_schedule_skipped_total[15m])) > 10` |
| Can the collector read Redis? | `chronos_collector_up` |

`chronos_task_duration_seconds` uses buckets up to 10s by default. For batch jobs
that run for minutes, pass your own, or every percentile flattens at 10s:

```go
chronosprom.NewMetrics(chronosprom.WithDurationBuckets(
	[]float64{1, 5, 15, 30, 60, 120, 300, 600, 1800},
))
```

The full metric list is in the
[module README](https://github.com/kenshin579/chronos-go/tree/main/contrib/prometheus#metrics).
To try it with sample data, run the bundled stack from the library repo:

```bash
cd contrib/prometheus/deploy && docker compose up --build
# Grafana: http://localhost:3000  (dashboard "chronos-go")
```

### Recipe: the Inspector API

`NewInspector` wraps a Redis client and gives you the same data
programmatically — the foundation the CLI (and any future UI) is built on:

```go
rdb := redis.NewClient(&redis.Options{Addr: "127.0.0.1:6379"})
insp := chronos.NewInspector(rdb)
queues, _ := insp.Queues(context.Background())
for _, q := range queues {
	fmt.Printf("%s: pending=%d paused=%v\n", q.Queue, q.Pending, q.Paused)
}
```

`Queues` returns a `*QueueInfo` per queue with per-state counts (`Pending`,
`Active`, `Scheduled`, `Retry`, `Archived`, `Completed`) and its `Paused`
flag. `ListTasks(ctx, qname, state, limit)` lists up to `limit` tasks in one
of `"scheduled"`, `"retry"`, `"archived"`, `"completed"`, returning
`*TaskInfo` entries with retry counts, the last error, and (for chains)
`ChainPending`. `GetTask(ctx, qname, taskID)` fetches one task's full detail,
including `GroupPending` for a group member. `RunTask` and `DeleteTask` re-run or
remove a stored task. `PauseQueue`/`ResumeQueue`/`PausedQueues` administer
consumption.

`SchedulerStatus(ctx)` returns the current scheduler leader and every registered
schedule with its last-fired time, skipped count and whether it has gone stale.
[Scheduling](/docs/scheduling/) has an example.

### Recipe: the `chronos` CLI

The CLI wraps the Inspector for the terminal:

```bash
chronos [--redis addr] [--db n] queue ls                       # standalone (default)
chronos --cluster --redis n1:7000,n2:7001 queue ls             # Redis Cluster
chronos --prefix myapp queue ls                                # an app using NewNamespace(rdb, "myapp")
chronos [flags] queue pause  <queue>                            # stop consumption (~1s); unknown names are accepted and stay paused until resume
chronos [flags] queue resume <queue>
chronos [flags] task ls   <queue> <scheduled|retry|archived|completed>
chronos [flags] task run  <queue> <task-id>
chronos [flags] task rm   <queue> <task-id>
```

`--standalone` (the default) talks to a single Redis; `--cluster` takes
comma-separated seed nodes via `--redis` and — since Redis Cluster has only
database 0 — rejects `--db`. `task ls default completed` is how you inspect
retained successes, and `task run <queue> <id>` re-runs a dead-lettered
task (a chain link or group member included).

`--prefix` (v1.6.0+) names the application to read when it uses a
[namespace](/docs/namespaces/); the default is `chronos`. Put flags before the
command: `queue pause low --prefix myapp` is rejected.

### Recipe: the web console

[`contrib/webui`](https://github.com/kenshin579/chronos-go/tree/main/contrib/webui)
(experimental) is a browser console built on the Inspector: queue cards, chain and
group views, bulk re-run and delete, pause/resume, and the schedule list with its
leader. From the library repo:

```bash
cd contrib/webui && go run ./cmd/webui                 # standalone Redis
go run ./cmd/webui --cluster --redis n1:7000           # Redis Cluster
go run ./cmd/webui --prefix myapp                      # an app using NewNamespace(rdb, "myapp")
```

It listens on `127.0.0.1:8080` and has no authentication, and its actions can delete
tasks. Put it behind an authenticating proxy before you expose it.

### Gotcha: pausing only stops consumption

`queue pause` stops servers from *consuming* the queue within about a
second — enqueueing, forwarding and recovery all keep running, so work
piles up as pending rather than draining. It doesn't affect priority
weighting between queues either; see
[Queues and priority](/docs/queues-and-priority/) for how queue weights and
consumption interact.

Full signatures are on
[pkg.go.dev](https://pkg.go.dev/github.com/kenshin579/chronos-go).
