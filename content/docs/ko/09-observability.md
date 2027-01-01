---
title: 관측성
slug: observability
group: Operating
description: "메트릭·Inspector API·chronos CLI로 큐와 태스크를 관찰하기."
---

chronos-go는 헤드리스 라이브러리이기 때문에, 지금 무슨 일이 일어나고
있는지 *들여다볼* 수 있는 수단을 함께 제공합니다: 카운터를 위한 `Metrics`
훅, 큐와 태스크를 위한 `Inspector` API, 그리고 그 위에 만들어진 `chronos`
CLI입니다.

### 레시피: 메트릭

`Metrics`는 서버가 태스크를 처리할 때마다 한 번씩 호출하는 단일 메서드
인터페이스입니다. 제로값/nil `Metrics`는 관측 자체를 비활성화합니다.

```go
type Metrics interface {
	ObserveTask(queue, kind string, outcome TaskOutcome, dur time.Duration)
}
```

`TaskOutcome`은 `OutcomeSuccess`, `OutcomeRetry`, `OutcomeDeadLetter` 중
하나입니다. `OutcomeDeadLetter`에는 핸들러에서 실패한 태스크만 들어갑니다. 워커가
죽은 뒤 recoverer가 데드레터로 보낸 태스크는 핸들러까지 가지 못했으므로, 선택해서
구현하는 두 번째 인터페이스로 따로 전달됩니다(v1.1.0+). `Metrics`에 넣은 값이 이
인터페이스도 구현하면, 서버는 recoverer가 한 번 돌 때마다 큐별로 한 번씩 호출합니다.
회수한 것이 없어도 `(0, 0)`으로 호출합니다.

```go
type RecoveryMetrics interface {
	ObserveRecovered(queue string, recovered, deadLettered int)
}
```

### 레시피: Prometheus

코어에는 외부 의존성이 없고, Prometheus 구현체는 별도 모듈인
[`contrib/prometheus`](https://github.com/kenshin579/chronos-go/tree/main/contrib/prometheus)에
있습니다(실험적 모듈, 버전도 따로 관리).

```bash
go get github.com/kenshin579/chronos-go/contrib/prometheus
```

collector 세 개를 등록합니다. `NewMetrics`는 스스로 등록하지 않으므로, 등록에
실패했을 때 어떻게 할지는 여러분이 정합니다.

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

`chronosprom`은 `contrib/prometheus`의 import 별칭입니다.
[네임스페이스](/ko/docs/namespaces/)를 쓴다면 collector에 `ns.NewInspector()`를
넘기세요.

스케줄러가 죽으면 큐가 비는데, 정상적으로 쉬고 있는 큐와 겉모습이 같습니다. 아래
쿼리로 구분할 수 있습니다.

| 알고 싶은 것 | PromQL |
|---|---|
| 작업마다 마지막 실행 후 얼마나 지났나? | `max by (kind) (time() - chronos_schedule_last_fired_timestamp_seconds)` |
| 리더가 정확히 하나인가? | `count(max by (leader_id) (chronos_scheduler_leader))` |
| 갱신이 끊긴 일정이 있나? | `max(chronos_schedule_stale) > 0` |
| 계속 건너뛰는 작업이 있나? | `max by (id, kind) (increase(chronos_schedule_skipped_total[15m])) > 10` |
| collector가 Redis를 읽고 있나? | `chronos_collector_up` |

`chronos_task_duration_seconds`의 기본 버킷은 10초까지입니다. 몇 분씩 걸리는 배치
작업이라면 버킷을 직접 지정하세요. 그러지 않으면 모든 퍼센타일이 10초에서 멈춥니다.

```go
chronosprom.NewMetrics(chronosprom.WithDurationBuckets(
	[]float64{1, 5, 15, 30, 60, 120, 300, 600, 1800},
))
```

전체 메트릭 목록은
[모듈 README](https://github.com/kenshin579/chronos-go/tree/main/contrib/prometheus#metrics)에
있습니다. 샘플 데이터로 먼저 보고 싶다면 라이브러리 저장소에 있는 스택을 띄우세요.

```bash
cd contrib/prometheus/deploy && docker compose up --build
# Grafana: http://localhost:3000  (dashboard "chronos-go")
```

### 레시피: Inspector API

`NewInspector`는 Redis 클라이언트를 감싸서 동일한 데이터를 프로그래밍 방식으로
제공합니다 — CLI(그리고 향후 어떤 UI든)가 만들어지는 토대입니다.

```go
rdb := redis.NewClient(&redis.Options{Addr: "127.0.0.1:6379"})
insp := chronos.NewInspector(rdb)
queues, _ := insp.Queues(context.Background())
for _, q := range queues {
	fmt.Printf("%s: pending=%d paused=%v\n", q.Queue, q.Pending, q.Paused)
}
```

`Queues`는 큐마다 상태별 카운트(`Pending`, `Active`, `Scheduled`, `Retry`,
`Archived`, `Completed`)와 `Paused` 플래그를 담은 `*QueueInfo`를
반환합니다. `ListTasks(ctx, qname, state, limit)`은 `"scheduled"`,
`"retry"`, `"archived"`, `"completed"` 중 하나의 상태에서 최대 `limit`개의
태스크를 나열하며, 재시도 횟수, 마지막 에러, (체인의 경우) `ChainPending`을
담은 `*TaskInfo` 항목들을 반환합니다. `GetTask(ctx, qname, taskID)`는 태스크
하나의 전체 상세 정보를 가져오며, 그룹 멤버라면 `GroupPending`도 채워 줍니다.
`RunTask`와 `DeleteTask`는 저장된 태스크를 다시 실행하거나 지웁니다.
`PauseQueue`/`ResumeQueue`/`PausedQueues`는 소비를 관리합니다.

`SchedulerStatus(ctx)`는 현재 스케줄러 리더와 등록된 모든 일정을 반환합니다. 일정마다
마지막 실행 시각, 건너뛴 횟수, 갱신이 끊겼는지가 들어 있습니다. 예제는
[스케줄링](/ko/docs/scheduling/)에 있습니다.

### 레시피: `chronos` CLI

CLI는 터미널을 위해 Inspector를 감싸는 도구입니다.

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

`--standalone`(기본값)은 단일 Redis에 연결하고, `--cluster`는 `--redis`로
쉼표로 구분된 시드 노드들을 받으며 — Redis Cluster는 데이터베이스 0만
가지므로 — `--db`를 거부합니다. 보관된 성공 기록을 살펴보려면 `task ls
default completed`를 사용하고, `task run <queue> <id>`는 데드레터된
태스크(체인 링크나 그룹 멤버도 포함)를 다시 실행합니다.

[네임스페이스](/ko/docs/namespaces/)를 쓰는 앱을 볼 때는 `--prefix`(v1.6.0+)로 그 앱의
접두사를 지정합니다. 기본값은 `chronos`입니다. 플래그는 명령 앞에 쓰세요.
`queue pause low --prefix myapp`처럼 뒤에 쓰면 에러가 납니다.

### 레시피: 웹 콘솔

[`contrib/webui`](https://github.com/kenshin579/chronos-go/tree/main/contrib/webui)(실험적
모듈)는 Inspector로 만든 브라우저 콘솔입니다. 큐 카드, 체인·그룹 보기, 일괄 재실행과
삭제, 일시정지·재개, 리더와 일정 목록을 제공합니다. 라이브러리 저장소에서
실행합니다.

```bash
cd contrib/webui && go run ./cmd/webui                 # standalone Redis
go run ./cmd/webui --cluster --redis n1:7000           # Redis Cluster
go run ./cmd/webui --prefix myapp                      # an app using NewNamespace(rdb, "myapp")
```

`127.0.0.1:8080`에서 열리며 인증 기능이 없고, 태스크를 지우는 동작도 있습니다. 외부에
공개하려면 먼저 인증하는 프록시 뒤에 두세요.

### 주의: 일시정지는 소비만 멈춥니다

`queue pause`는 약 1초 안에 서버가 해당 큐를 *소비*하는 것만 멈춥니다 —
enqueue, forward, 복구는 모두 계속 동작하므로, 처리되지 않은 작업이
pending 상태로 쌓입니다. 큐 사이의 우선순위 가중치에도 영향을 주지
않습니다. 큐 가중치와 소비가 어떻게 상호작용하는지는
[큐와 우선순위](/ko/docs/queues-and-priority/) 문서를 참고하세요.

전체 시그니처는
[pkg.go.dev](https://pkg.go.dev/github.com/kenshin579/chronos-go)에
문서화되어 있습니다.
