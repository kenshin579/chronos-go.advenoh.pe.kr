---
title: Redis 하나를 여러 앱이 함께 쓰기
slug: namespaces
group: Operating
description: "앱마다 키 접두사를 나눠 Redis 하나를 안전하게 함께 쓰기."
---

chronos-go가 쓰는 모든 키는 기본적으로 `chronos:`로 시작합니다. 그래서 같은 Redis
데이터베이스를 쓰는 두 앱은 키도 함께 쓰게 됩니다. 가장 문제가 되는 키는
`chronos:leader`입니다. 어느 프로세스가 일정을 실행할지 정하는 단 하나의 락이라 두 앱
중 하나만 쥘 수 있고, **락을 못 쥔 앱은 일정이 멈추는데 로그에는 아무것도 남지
않습니다**.

`Namespace`(v1.2.0+)를 쓰면 앱마다 접두사가 달라지고, 리더 락과 큐, 일정 레지스트리도
앱별로 나뉩니다.

### 레시피: 앱마다 네임스페이스 하나

```go
ns := chronos.NewNamespace(rdb, "myapp")

client := ns.NewClient()
srv := ns.NewServer(chronos.ServerConfig{Queues: map[string]int{"default": 1}})
sched := ns.NewScheduler(chronos.SchedulerConfig{})
insp := ns.NewInspector()
```

나머지 코드는 그대로입니다. `chronos.Enqueue`, `RegisterCron`, 체인과 그룹에는
네임스페이스에서 만든 client나 scheduler를 넘기면 됩니다.

네 가지는 모두 같은 `Namespace`에서 만드세요. client가 쓰는 접두사와 server가 읽는
접두사가 다르면 태스크가 enqueue만 되고 처리되지 않으며, 에러도 나지 않습니다.

패키지 함수인 `NewClient`, `NewServer`, `NewScheduler`, `NewInspector`는 기본 접두사
`chronos`를 씁니다. Redis를 혼자 쓰는 앱이라면 그대로 써도 되고, 옮길 것도 없습니다.

### 접두사 정하기

앞뒤의 콜론은 잘라내므로 `"myapp"`과 `"myapp:"`은 같은 접두사입니다. 접두사가
비어 있거나 중괄호, glob 문자(`*`, `?`, `[`, `]`), 공백, 제어 문자가 들어 있으면
`NewNamespace`가 패닉을 일으킵니다. 그대로 두면 에러 없이 키가 엉뚱한 곳으로 가기
때문입니다.

접두사는 단일 Redis와 [Redis Cluster](/ko/docs/redis-cluster/)에서 똑같이 동작합니다.
단일 Redis라면 논리 데이터베이스를 나눠도(`SELECT 1`) 앱이 분리되지만, 클러스터에는
데이터베이스 0만 있습니다.

### 레시피: 앱 하나의 큐 보기

`chronos` CLI와 `contrib/webui` 명령은 한 번에 앱 하나만 보여 줍니다. 어느 앱을 볼지는
`--prefix`(v1.6.0+)로 지정합니다.

```bash
chronos --prefix myapp queue ls
cd contrib/webui && go run ./cmd/webui --prefix myapp   # from the library repo
```

플래그를 빼면 기본 접두사 `chronos`를 읽습니다. 아무 앱도 쓰지 않는 접두사를 넣으면
에러 없이 큐가 하나도 나오지 않으니, 있어야 할 큐가 안 보이면 접두사부터 확인하세요.
CLI 플래그는 명령 앞에 씁니다. `chronos queue pause default --prefix myapp`처럼 뒤에
쓰면 에러가 납니다.

코드에서는 네임스페이스에서 만든 Inspector를 쓰세요. 웹 콘솔은 직접 만든 서버에
핸들러로 붙일 수도 있습니다.

```go
http.ListenAndServe("127.0.0.1:8081", webui.Handler(ns.NewInspector()))
```

웹 콘솔에는 인증 기능이 없으므로 localhost에서만 열거나 인증하는 프록시 뒤에 두세요.

### 주의: 접두사를 바꾸기 전에 남은 태스크를 비우세요

운영 중인 앱의 접두사를 바꾸면 이전 큐는 그대로 남고, 새 접두사를 쓰는 서버는 그 큐를
읽지 않습니다. enqueue를 먼저 멈추고, 대기·지연·재시도 중인 태스크를 워커가 모두
끝낸 다음에 바꾸세요.

전체 시그니처는
[pkg.go.dev](https://pkg.go.dev/github.com/kenshin579/chronos-go)에
문서화되어 있습니다.
