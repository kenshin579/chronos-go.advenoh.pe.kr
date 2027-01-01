---
title: Scheduling
slug: scheduling
group: Core
description: "Run interval and cron jobs once across many instances via leader election."
---

A `Scheduler` fires recurring jobs — on a fixed interval or a cron
expression — by enqueueing a task each time the schedule is due. The key
differentiator from a plain `time.Ticker` or cron library: **every instance
of your service can run the scheduler**, and each trigger is still enqueued
exactly once cluster-wide. That's possible because one instance holds a
Redis-backed leader lock at any moment, and each trigger is enqueued under a
deterministic dedup key, so a leader handover can't double-fire a job.

### Recipe: interval jobs

```go
sched := chronos.NewScheduler(rdb, chronos.SchedulerConfig{})

// every 30s
chronos.RegisterInterval(sched, 30*time.Second, HealthCheckArgs{})

// every 250ms (any whole number of milliseconds from 50ms)
chronos.RegisterInterval(sched, 250*time.Millisecond, PollArgs{})

sched.Start(ctx)          // safe on every instance
defer sched.Shutdown(ctx)
```

The interval must be at least 50ms and a whole number of milliseconds
(v1.4.0+; earlier versions accept whole seconds only). Triggers fall on a grid
that starts at a whole second: a 250ms job fires at .000, .250, .500 and .750 of
each second. The leader wakes at each schedule's next trigger, so a trigger is
enqueued within a few milliseconds of its time.

### Recipe: cron jobs

```go
// standard 5-field cron
chronos.RegisterCron(sched, "0 0 * * *", DailyReportArgs{})

// in an explicit time zone
chronos.RegisterCron(sched, "CRON_TZ=Asia/Seoul 0 9 * * *", MorningReportArgs{})
```

Cron specs are evaluated in `SchedulerConfig.Location`, which defaults to
`time.Local`. Containers usually run in UTC, so set `Location` (or a `CRON_TZ=`
prefix on one spec) when the hour matters. Every instance must use the same
`Location`.

An `@every <duration>` spec is accepted too and follows the interval rules above.

### Options and registration errors

Both functions take the usual options (`WithQueue`, `WithMaxRetry`,
`WithRetention`, `WithDeadLetterDiscard`) plus two that only schedules have:
`WithSkipIfStillRunning` and `WithMisfirePolicy`, described below. Register every
schedule before calling `Start`, and check the returned error. Registration
rejects what a schedule cannot honor (v1.3.0+):

- an interval under 50ms or with a fraction of a millisecond
- `WithTaskID` and `WithUnique`: a schedule owns its task IDs. To keep runs from
  overlapping, use `WithSkipIfStillRunning`.
- `WithProcessIn` and `WithProcessAt`: each trigger is enqueued at its trigger time

### Recipe: one run at a time

By default a job that takes longer than its period overlaps its next run.
`WithSkipIfStillRunning` (v1.3.0+) runs it one at a time:

```go
// a 1-minute sync that sometimes takes longer than a minute
chronos.RegisterInterval(sched, time.Minute, SyncArgs{}, chronos.WithSkipIfStillRunning())
```

- A trigger is skipped while the previous run's task is unfinished: waiting in
  the queue, running, or waiting to retry. Skipped triggers are not replayed later.
- A failed run retries only if the retry can start before the next trigger.
  Otherwise it is dead-lettered, so a failing job keeps to its schedule rather
  than its backoff. This check includes the server's `ForwardInterval` (1s by
  default), so a job with a period of a second or less is dead-lettered on its
  first failure and its next trigger acts as the retry.
- A task stuck unfinished holds the schedule off until you delete it
  (`chronos task rm <queue> <id>` or `Inspector.DeleteTask`). Skipped triggers are
  counted in `ScheduleInfo.Skipped`, so a count that keeps growing is the sign.

### Missed triggers: `WithMisfirePolicy`

Triggers can come due while no scheduler is running, for example during a deploy
or an outage. What happens when a leader comes back depends on how many
triggers of that schedule were missed:

| Missed | `MisfireSkip` (default) | `MisfireFireOnce` |
|---|---|---|
| one | fires it, late | fires it, late |
| several | fires the latest only if it is less than a second late, otherwise none | fires the latest |

Either way the schedule then continues on its normal times. chronos-go never
replays every missed trigger.

```go
chronos.RegisterCron(sched, "*/10 * * * *", SyncArgs{},
	chronos.WithMisfirePolicy(chronos.MisfireFireOnce))
```

Use `MisfireFireOnce` when the job should catch up as soon as possible after
downtime. For a period of a second or less the two policies behave the same.

### Sub-second schedules

A sub-second job is an ordinary schedule: every trigger enqueues one task, and
the options above work the same. Three things need attention at short periods:

- **A handler slower than the period** piles up runs. Add `WithSkipIfStillRunning`.
- **`WithRetention`** keeps at most `MaxCompleted` (10,000 by default) completed
  tasks per queue. A 50ms job fills that in about 8 minutes and pushes out the
  history of every other task in the queue.
- **Many short jobs due at the same instant** are enqueued one after another. If a
  round takes longer than the period, triggers merge.

So put a short-period job on its own queue:

```go
chronos.RegisterInterval(sched, 100*time.Millisecond, PollArgs{},
	chronos.WithQueue("poll"), chronos.WithSkipIfStillRunning())
```

The 50ms floor is measured. In 10-minute runs of one and ten 50ms jobs, on macOS
and on Linux, the leader lost no trigger. The delay from a trigger to its task
reaching the queue was 1–5ms at p50 and 3–18ms at p99. The library README has the
[full table and the cost per period](https://github.com/kenshin579/chronos-go#sub-second-schedules).

### How the leader election works

Only one scheduler instance actually enqueues at a time — the elected
**leader**. Internally this is a Redis `SET NX PX` lock: an instance acquires
it if it's vacant, or renews it (`PEXPIRE`) if it already holds it, with a
TTL of `SchedulerConfig.LeaderTTL` (default 5s). Every instance also
subscribes to a pub/sub channel; on `Shutdown`, the leader deletes the lock
*and* publishes a resignation notice so a follower can re-elect immediately
instead of waiting out the full TTL. If the leader dies without resigning
(crash, network partition), the lock simply expires and another instance
picks it up within `LeaderTTL`.

Either way, each trigger is enqueued under a deterministic dedup key
(`<schedule>:<trigger-unix-ms>`) that outlives the handover window. So even in
a split-brain moment — old leader still believes it's leader, new leader has
just taken over — both would produce the same dedup key for the same
trigger, and the second enqueue is a no-op. This relies on every instance
registering the same schedules with reasonably synchronized clocks.

The lock is one key per Redis database and key prefix. If two different
applications share a Redis database, give each its own
[namespace](/docs/namespaces/), or one of them silently stops firing.

### When the leader dies

Failover is automatic — you don't coordinate anything:

- **Graceful shutdown** (rolling deploy, scale-down): the leader releases the
  lock *and* publishes a resignation, so a standby is elected **immediately**.
- **Crash or node loss** (OOM, `SIGKILL`, network partition): the leader stops
  renewing, its lock expires, and a standby takes over **within `LeaderTTL`**
  (default 5s; the leader renews at `LeaderTTL/2`).

The scheduler persists each schedule's last-fired time in Redis, so the new
leader sees which triggers came due during the gap. A job whose period is longer
than the gap misses at most one trigger, and the new leader fires it late. A job
with a shorter period misses several, and the misfire policy above decides: after
a 5s gap, a 1s job fires only its latest trigger and the earlier ones are lost. The
dedup key makes a re-fire of the *same* trigger a no-op.

If the pod that went down was **running** a task (as a worker, not the
scheduler), that's a separate guarantee: the recoverer reclaims the in-flight
task with `XAUTOCLAIM` and another worker re-runs it — see
[Retries & reliability](/docs/retries-and-reliability/).

**Tuning `LeaderTTL`:** a shorter TTL fails over faster but renews more often;
too short risks a premature hand-off if one renewal is briefly delayed. The 5s
default suits most deployments.

### Checking that schedules are alive

Registered schedules are published to a registry, so you can list them even
before they first fire:

```go
st, err := insp.SchedulerStatus(ctx)
if err != nil {
	return err
}
fmt.Println("leader:", st.LeaderID)
for _, s := range st.Schedules {
	fmt.Printf("%s %s last=%s skipped=%d stale=%v\n",
		s.Kind, s.Spec, s.LastFired.Format(time.RFC3339), s.Skipped, s.Stale)
}
```

`Stale` means no scheduler has refreshed the entry for a minute. Changing a
schedule's spec gives it a new ID, and a running scheduler removes the old entry
once it goes stale (v1.2.1+). `LastFired` is saved at most once a second, so for a
sub-second job it can trail the latest trigger by up to a second. The web console
shows the same list, and the Prometheus collector exports it for alerts — see
[Observability](/docs/observability/).

### Gotcha: the scheduler only enqueues

`Scheduler.Start` puts due tasks onto a queue; it does not execute them. You
still need a `Server` (with workers registered on a `Mux`) running somewhere
— often the same process — to actually process what the scheduler
enqueues. Run both:

```go
srv := chronos.NewServer(rdb, chronos.ServerConfig{
	Queues: map[string]int{"default": 1},
})
mux := chronos.NewMux()
chronos.AddHandler(mux, func(ctx context.Context, t *chronos.Task[HealthCheckArgs]) error {
	return runHealthCheck(ctx)
})

sched := chronos.NewScheduler(rdb, chronos.SchedulerConfig{})
chronos.RegisterInterval(sched, 30*time.Second, HealthCheckArgs{})

srv.Start(ctx, mux)
sched.Start(ctx)
```

If only the scheduler runs, triggers pile up as pending tasks and nothing
ever handles them.

### Gotcha: upgrading from v1.3 or earlier

v1.4.0 changed how schedule times are stored, and only v1.4 migrates the old data.
Go through v1.4 first, upgrade workers before schedulers, and stop every old
scheduler before starting a new one. The steps are in the
[v1.4.0](https://github.com/kenshin579/chronos-go/releases/tag/v1.4.0) and
[v1.5.0](https://github.com/kenshin579/chronos-go/releases/tag/v1.5.0) release
notes.

Full signatures are on
[pkg.go.dev](https://pkg.go.dev/github.com/kenshin579/chronos-go).
