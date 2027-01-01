---
title: Sharing a Redis database
slug: namespaces
group: Operating
description: "Give each application its own key prefix so several can share one Redis."
---

By default every key chronos-go writes starts with `chronos:`. Two applications
on the same Redis database therefore share the same keys, and the one that hurts
most is `chronos:leader`: the single lock that decides which process fires
schedules. Only one of the two applications can hold it, so **the other one stops
firing its schedules, and nothing is logged**.

A `Namespace` (v1.2.0+) gives each application its own prefix, and with it its
own leader lock, queues and schedule registry.

### Recipe: one namespace per application

```go
ns := chronos.NewNamespace(rdb, "myapp")

client := ns.NewClient()
srv := ns.NewServer(chronos.ServerConfig{Queues: map[string]int{"default": 1}})
sched := ns.NewScheduler(chronos.SchedulerConfig{})
insp := ns.NewInspector()
```

Everything else stays the same: `chronos.Enqueue`, `RegisterCron`, chains and
groups take the client or scheduler you built from the namespace.

Create all four from the same `Namespace`. If the client writes under one prefix
and the server reads another, tasks are enqueued but never processed, with no
error anywhere.

The package-level `NewClient`, `NewServer`, `NewScheduler` and `NewInspector` use
the default `chronos` prefix. An application that has Redis to itself can keep
using them and has nothing to migrate.

### Choosing a prefix

Leading and trailing colons are trimmed, so `"myapp"` and `"myapp:"` are the same
prefix. `NewNamespace` panics on a prefix that is empty or contains braces, glob
characters (`*`, `?`, `[`, `]`), whitespace or control characters, because each of
those would misroute keys without an error.

A prefix works the same on standalone Redis and on
[Redis Cluster](/docs/redis-cluster/). Separate logical databases (`SELECT 1`) also
keep applications apart on standalone Redis, but a cluster has only database 0.

### Recipe: look at one application's queues

The `chronos` CLI and the `contrib/webui` command show one application at a time.
Name it with `--prefix` (v1.6.0+):

```bash
chronos --prefix myapp queue ls
cd contrib/webui && go run ./cmd/webui --prefix myapp   # from the library repo
```

Without the flag they read the default `chronos` prefix, and a prefix that no
application uses shows no queues rather than an error. So if a queue you expect is
missing, check the prefix first. CLI flags go before the command;
`chronos queue pause default --prefix myapp` is rejected.

In your own code, use the Inspector from the namespace. The web console also runs
as a handler in your own server:

```go
http.ListenAndServe("127.0.0.1:8081", webui.Handler(ns.NewInspector()))
```

The console ships no authentication, so keep it on localhost or behind a proxy
that authenticates.

### Gotcha: drain tasks before changing the prefix

Changing the prefix of a running application leaves its old queues behind: a
server on the new prefix does not read them. Stop enqueueing, let the workers
finish what is pending, delayed and waiting to retry, and only then switch.

Full signatures are on
[pkg.go.dev](https://pkg.go.dev/github.com/kenshin579/chronos-go).
