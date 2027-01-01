---
title: 스케줄링
slug: scheduling
group: Core
description: "리더 선출로 여러 인스턴스에서 interval·cron 작업을 정확히 한 번 실행하기."
---

`Scheduler`는 일정이 도래할 때마다 태스크를 enqueue해서 반복 작업을
실행합니다 — 고정된 간격(interval)으로든, cron 표현식으로든. 평범한
`time.Ticker`나 cron 라이브러리와 다른 핵심 차별점은, **서비스의 모든
인스턴스가 스케줄러를 실행해도** 각 트리거가 클러스터 전체에서 정확히 한
번만 enqueue된다는 것입니다. 이것이 가능한 이유는 항상 하나의 인스턴스만
Redis 기반 리더 락을 쥐고 있고, 각 트리거가 결정적인 중복 제거 키로
enqueue되어 리더 교체가 일어나도 작업이 두 번 실행되지 않기 때문입니다.

### 레시피: 인터벌 작업

```go
sched := chronos.NewScheduler(rdb, chronos.SchedulerConfig{})

// every 30s
chronos.RegisterInterval(sched, 30*time.Second, HealthCheckArgs{})

// every 250ms (any whole number of milliseconds from 50ms)
chronos.RegisterInterval(sched, 250*time.Millisecond, PollArgs{})

sched.Start(ctx)          // safe on every instance
defer sched.Shutdown(ctx)
```

interval은 50ms 이상이어야 하고 밀리초 단위로 떨어져야 합니다(v1.4.0+, 그 전
버전은 초 단위만 지원). 트리거 시각은 정각 초를 기준으로 맞춰집니다. 예를 들어
250ms 작업은 매초 .000, .250, .500, .750에 실행됩니다. 리더는 일정마다 다음 트리거
시각에 맞춰 깨어나므로, 트리거는 제 시각에서 몇 밀리초 안에 enqueue됩니다.

### 레시피: cron 작업

```go
// standard 5-field cron
chronos.RegisterCron(sched, "0 0 * * *", DailyReportArgs{})

// in an explicit time zone
chronos.RegisterCron(sched, "CRON_TZ=Asia/Seoul 0 9 * * *", MorningReportArgs{})
```

cron 표현식은 `SchedulerConfig.Location`의 시간대로 계산하며 기본값은
`time.Local`입니다. 컨테이너는 보통 UTC로 돌기 때문에, 실행 시각이 중요하다면
`Location`을 지정하거나 해당 표현식 앞에 `CRON_TZ=`를 붙이세요. `Location`은 모든
인스턴스가 같아야 합니다.

`@every <duration>` 형식도 쓸 수 있고, 위의 interval 규칙을 그대로 따릅니다.

### 옵션과 등록 에러

두 함수 모두 일반 옵션(`WithQueue`, `WithMaxRetry`, `WithRetention`,
`WithDeadLetterDiscard`)과 일정 전용 옵션 두 가지(`WithSkipIfStillRunning`,
`WithMisfirePolicy`, 아래에서 설명)를 받습니다. 모든 일정은 `Start`를 호출하기 전에
등록하고, 반환된 에러를 확인하세요. 일정이 지킬 수 없는 설정은 등록할 때
거부됩니다(v1.3.0+).

- 50ms보다 짧거나 밀리초 단위로 떨어지지 않는 interval
- `WithTaskID`, `WithUnique`: 태스크 ID는 일정이 직접 정합니다. 실행이 겹치지 않게
  하려면 `WithSkipIfStillRunning`을 쓰세요.
- `WithProcessIn`, `WithProcessAt`: 트리거는 항상 제 시각에 enqueue됩니다.

### 레시피: 한 번에 하나만 실행하기

기본 동작에서는 작업이 주기보다 오래 걸리면 다음 실행과 겹칩니다.
`WithSkipIfStillRunning`(v1.3.0+)을 쓰면 한 번에 하나만 실행됩니다.

```go
// a 1-minute sync that sometimes takes longer than a minute
chronos.RegisterInterval(sched, time.Minute, SyncArgs{}, chronos.WithSkipIfStillRunning())
```

- 이전 실행의 태스크가 끝나지 않았으면 트리거를 건너뜁니다. 큐에서 대기 중이거나,
  실행 중이거나, 재시도를 기다리는 상태가 모두 해당합니다. 건너뛴 트리거를 나중에
  다시 실행하지는 않습니다.
- 실패한 실행은 다음 트리거 전에 재시도를 시작할 수 있을 때만 재시도하고, 그렇지
  않으면 데드레터로 보냅니다. 그래서 계속 실패하는 작업도 백오프가 아니라 원래
  일정에 맞춰 돕니다. 이 계산에는 서버의 `ForwardInterval`(기본 1초)이 포함되므로,
  주기가 1초 이하인 작업은 처음 실패하면 바로 데드레터로 가고 다음 트리거가 재시도
  역할을 합니다.
- 태스크가 끝나지 않은 채 멈춰 있으면 그 태스크를 지울 때까지 일정도
  멈춥니다(`chronos task rm <queue> <id>` 또는 `Inspector.DeleteTask`). 건너뛴 횟수는
  `ScheduleInfo.Skipped`에 쌓이므로, 이 값이 계속 늘면 의심해 보세요.

### 놓친 트리거: `WithMisfirePolicy`

배포나 장애로 스케줄러가 하나도 돌지 않는 사이에 트리거 시각이 지나갈 수 있습니다.
리더가 돌아왔을 때의 동작은 그 일정이 트리거를 몇 번 놓쳤는지에 따라 다릅니다.

| 놓친 횟수 | `MisfireSkip` (기본값) | `MisfireFireOnce` |
|---|---|---|
| 한 번 | 늦게라도 실행 | 늦게라도 실행 |
| 여러 번 | 마지막 트리거가 1초 미만으로 늦었을 때만 그것을 실행, 아니면 실행하지 않음 | 마지막 트리거를 한 번 실행 |

어느 쪽이든 그다음부터는 원래 일정대로 돕니다. 놓친 트리거를 전부 다시 실행하는
일은 없습니다.

```go
chronos.RegisterCron(sched, "*/10 * * * *", SyncArgs{},
	chronos.WithMisfirePolicy(chronos.MisfireFireOnce))
```

중단됐다가 돌아온 직후에 바로 따라잡아야 하는 작업이라면 `MisfireFireOnce`를 쓰세요.
주기가 1초 이하이면 두 정책의 동작이 같습니다.

### 1초보다 짧은 일정

1초보다 짧은 작업도 보통 일정과 같습니다. 트리거마다 태스크를 하나씩 enqueue하고,
위의 옵션도 똑같이 동작합니다. 다만 주기가 짧으면 세 가지를 조심해야 합니다.

- **핸들러가 주기보다 느리면** 실행이 쌓입니다. `WithSkipIfStillRunning`을 붙이세요.
- **`WithRetention`을 쓰면** 완료된 태스크가 큐마다 최대 `MaxCompleted`개(기본
  10,000개) 보관됩니다. 50ms 작업은 약 8분이면 이 한도를 채우고, 같은 큐에 있는 다른 태스크의
  기록을 밀어냅니다.
- **여러 작업이 같은 순간에 도래하면** 하나씩 차례로 enqueue됩니다. 한 바퀴 도는
  시간이 주기보다 길면 트리거가 합쳐집니다.

그러니 주기가 짧은 작업은 큐를 따로 두세요.

```go
chronos.RegisterInterval(sched, 100*time.Millisecond, PollArgs{},
	chronos.WithQueue("poll"), chronos.WithSkipIfStillRunning())
```

하한 50ms는 측정해서 정한 값입니다. 50ms 작업을 한 개, 열 개씩 10분 동안 macOS와
Linux에서 돌렸을 때 놓친 트리거가 없었습니다. 트리거 시각부터 태스크가 큐에 들어갈
때까지 걸린 시간은 p50 1~5ms, p99 3~18ms였습니다.
[전체 측정표와 주기별 비용](https://github.com/kenshin579/chronos-go#sub-second-schedules)은
라이브러리 README에 있습니다.

### 리더 선출은 어떻게 동작하나

한 번에 오직 하나의 스케줄러 인스턴스만 실제로 enqueue합니다 — 선출된
**리더**입니다. 내부적으로 이는 Redis `SET NX PX` 락입니다: 락이 비어
있으면 획득하고, 이미 자신이 쥐고 있으면 갱신(`PEXPIRE`)하며, TTL은
`SchedulerConfig.LeaderTTL`(기본 5초)입니다. 모든 인스턴스는 또한
pub/sub 채널을 구독합니다 — 리더는 `Shutdown`될 때 락을 삭제함과 동시에
사임 알림을 발행해서, 팔로워가 TTL이 다 지나기를 기다리지 않고 즉시
재선출할 수 있게 합니다. 리더가 사임 없이 죽으면(크래시, 네트워크
파티션) 락은 그냥 만료되고 다른 인스턴스가 `LeaderTTL` 이내에 이를
넘겨받습니다.

어느 경우든 각 트리거는 핸드오프 구간보다 오래 살아남는 결정적인 중복
제거 키(`<schedule>:<trigger-unix-ms>`)로 enqueue됩니다. 그래서 split-brain
순간 — 이전 리더는 여전히 자신이 리더라고 믿고, 새 리더는 방금 넘겨받은
상황 — 에도 두 쪽 다 같은 트리거에 대해 같은 중복 제거 키를 만들어내고,
두 번째 enqueue는 아무 일도 하지 않습니다. 단, 모든 인스턴스가 같은 일정을
등록하고 시계도 대체로 맞아 있어야 합니다.

리더 락은 Redis 데이터베이스와 키 접두사마다 하나입니다. 서로 다른 앱이 Redis
데이터베이스를 함께 쓴다면 앱마다 [네임스페이스](/ko/docs/namespaces/)를 나누세요.
그러지 않으면 한쪽 일정이 조용히 멈춥니다.

### 리더가 죽으면 어떻게 되나

페일오버는 자동이라 별도로 조율할 게 없습니다:

- **정상 종료**(롤링 배포, 스케일다운): 리더가 락을 해제하고 사임을
  게시하므로, standby가 **즉시** 선출됩니다.
- **크래시·노드 손실**(OOM, `SIGKILL`, 네트워크 분리): 리더가 갱신을 멈추면
  락이 만료되고, standby가 **`LeaderTTL` 이내**에 이어받습니다(기본 5s; 리더는
  `LeaderTTL/2`마다 갱신).

스케줄러는 일정마다 마지막 실행 시각을 Redis에 저장하므로, 새 리더는 공백 동안 어떤
트리거가 지나갔는지 압니다. 주기가 공백보다 긴 작업은 트리거를 많아야 한 번 놓치고,
새 리더가 그것을 늦게 실행합니다. 주기가 더 짧은 작업은 여러 번 놓치며, 이때는 위의
misfire 정책을 따릅니다. 예를 들어 공백이 5초였다면 1초 작업은 마지막 트리거만
실행하고 그 앞의 트리거는 사라집니다. *같은* 트리거를 다시 실행하는 일은 중복 제거
키가 막아 줍니다.

죽은 pod가 (스케줄러가 아니라 워커로서) 태스크를 **실행 중**이었다면, 그건
별개의 보장입니다: recoverer가 `XAUTOCLAIM`으로 처리 중이던 태스크를 회수해
다른 워커가 재실행합니다 — [재시도와 안정성](/ko/docs/retries-and-reliability/) 참고.

**`LeaderTTL` 튜닝:** TTL이 짧을수록 페일오버가 빠르지만 갱신이 잦아집니다.
너무 짧으면 갱신이 잠깐 지연될 때 성급하게 넘어갈 위험이 있습니다. 기본 5s가
대부분의 배포에 적당합니다.

### 일정이 살아 있는지 확인하기

등록된 일정은 레지스트리에 기록되므로, 아직 한 번도 실행되지 않은 일정도 조회할 수
있습니다.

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

`Stale`은 1분 동안 어떤 스케줄러도 이 항목을 갱신하지 않았다는 뜻입니다. 일정의
주기나 표현식을 바꾸면 ID도 새로 생기고, 이전 항목은 stale 상태가 된 뒤 실행 중인
스케줄러가 지웁니다(v1.2.1+). `LastFired`는 최대 1초에 한 번만 저장되므로, 1초보다
짧은 작업에서는 실제 마지막 트리거보다 최대 1초 뒤처질 수 있습니다. 웹 콘솔에서도
같은 목록을 볼 수 있고, Prometheus collector로 내보내 알림을 걸 수도 있습니다 —
[관측성](/ko/docs/observability/) 참고.

### 주의: 스케줄러는 enqueue만 합니다

`Scheduler.Start`는 도래한 태스크를 큐에 올릴 뿐, 실행하지는 않습니다.
스케줄러가 enqueue한 것을 실제로 처리하려면 어딘가에 — 흔히 같은 프로세스
안에 — `Mux`에 워커가 등록된 `Server`가 함께 실행되고 있어야 합니다. 둘
다 실행하세요.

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

스케줄러만 실행 중이라면 트리거는 대기 중인 태스크로 계속 쌓이기만 하고
아무도 처리하지 않습니다.

### 주의: v1.3 이하에서 올릴 때

v1.4.0에서 일정 시각을 저장하는 방식이 바뀌었고, 이전 데이터를 옮겨 주는 버전은
v1.4뿐입니다. v1.4를 먼저 거치고, 워커를 스케줄러보다 먼저 올리고, 이전 스케줄러를
모두 멈춘 뒤에 새 스케줄러를 띄우세요. 자세한 순서는
[v1.4.0](https://github.com/kenshin579/chronos-go/releases/tag/v1.4.0)과
[v1.5.0](https://github.com/kenshin579/chronos-go/releases/tag/v1.5.0) 릴리스 노트에
있습니다.

전체 시그니처는
[pkg.go.dev](https://pkg.go.dev/github.com/kenshin579/chronos-go)에
문서화되어 있습니다.
