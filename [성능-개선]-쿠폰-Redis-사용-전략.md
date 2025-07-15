본 문서는 쿠폰 발급 시스템 내 Redis 활용 전략을 중심으로 **빠른 재고 관리**, **중복 방지 및 동시성 제어를 위한 설계 방안을 설명**합니다.

<br>

## 1. 개요

### 📌 Redis란?

> Redis는 In-Memory 기반의 Key-Value NoSQL 저장소입니다.
빠른 성능 및 다양한 자료구조, TTL 지원 등 캐시, 세션 저장소, 분산 락, 메시지 브로커 등의 용도로 널리 사용됩니다.
> 

<br>

### 📈 Redis 도입 배경

- **In-Memory 기반의 빠른 Read/Write 성능**
    
    → 급증하는 트래픽에 대응하여 낮은 응답 지연과 높은 처리 성능을 보장
    
    → DB 부하 최소화
    
- **동시성 제어**, **중복 제어**, TTL 만료 제어 등 다양한 목적에 적합

<br>

## 2. Redis 사용 목적

| 목적 구분 | 사용 방식 |
| --- | --- |
| 사용자 중복 방지 | `Set` 자료구조를 통한 발급 이력 관리 |
| 재고 관리 | `Hash` (RMap)을 활용한 수량 관리 |
| 동시성 제어 | **분산 락** 및 **Lua Script 기반 원자성 처리** |
| 만료 제어 (TTL) | 쿠폰 만료 시간 등 자동 삭제 처리 |

<br>

## 3. Redis 클라이언트 선택

### ⛔ RedisTemplate ( Spring )

- Spring Data Redis에서 제공하는 기본 템플릿
- 다양한 자료구조를 지원 ( opsForValue, opsForSet , … )
- **분산 락 등 고급 기능은 미흡**

<br>

### ✅ Redisson

- Redisson은 고급 분산 프로그래밍을 위한 Java 기반 Redis 클라이언트
- `RLock`, `RSet`, `RMap`등 고급 분산 객체를 지원함
- **동시성 제어와 복잡한 구조 제어가 필요한 경우 매우 유리함**

<br>

> 💡 **선택 이유 :** 
`RedisTemplate`은 Lock, TTL 처리, 복잡한 자료구조 제어에 한계가 있어
**Redisson에서 제공하는 고급 분산 객체(RSet, RMap)를 활용**하여 특히 동시성 제어 및 데이터 일관성 확보에 유리하다고 판단했습니다.
> 

<br>

## 4. Redis 자료구조 및 선택 이유

### 📚 Redis에서 지원하는 주요 자료구조

| 자료구조 | 설명 | 대표 명령어 | 대표 사용 예시 |
| --- | --- | --- | --- |
| **String** | 가장 기본적인 key-value 저장 구조 | `GET`, `SET`, `INCR`, `SETEX` | 세션, 캐시, 단일 값 저장 |
| **List** | 순서 있는 문자열 리스트, **양방향 큐** | `LPUSH`, `RPUSH`, `LPOP`, `BRPOP` | 작업 큐, 알림 목록 |
| **Set** | 중복 없는 유일한 값의 집합, 순서 없음 | `SADD`, `SREM`, `SISMEMBER` | 좋아요/팔로우, 중복 방지 |
| **Sorted Set (ZSet)** | 점수(score) 기반 정렬된 Set | `ZADD`, `ZRANGE`, `ZREM` | 랭킹, 시간순 정렬 목록 |
| **Hash** | 필드-값 구조의 Map, **다중 필드 저장** | `HSET`, `HGET`, `HDEL`, `HINCRBY` | 사용자 정보, 재고 관리 |
| **Bitmap** | 비트값 저장 (0/1), 압축 효율 ↑ | `SETBIT`, `GETBIT`, `BITCOUNT` | 출석 체크, Feature Flag |
| **HyperLogLog** | 정확도 낮지만 메모리 효율 극대화된 집합 수 추정 | `PFADD`, `PFCOUNT` | UV(Unique Visitor) 추정 |
| **Geo** | 위경도 좌표 기반 위치 저장/탐색 | `GEOADD`, `GEORADIUS`, `GEODIST` | 근처 매장 찾기, 거리 계산 |
| **Stream** | 로그/이벤트 기반 메시지 큐 구조 | `XADD`, `XREAD`, `XGROUP` | Kafka-like 처리, 실시간 이벤트 |
| **Pub/Sub** | 채널 기반 메시지 브로드캐스트 | `PUBLISH`, `SUBSCRIBE` | 실시간 알림, 채팅, TTL 만료 |
| **Keyspace Notification** | TTL 이벤트, 키 변경 이벤트 감지 | 설정: `notify-keyspace-events` | 만료 후 이벤트 트리거 |

<br>

## ✅  사용한 자료구조

| 자료구조 | 도구 | 사용 목적 | 사용 이유 |
| --- | --- | --- | --- |
| **RMap** (`Hash`) | Redisson | 쿠폰 메타데이터 관리<br> (ex: sync_triggered 여부) | - 필드별로 빠르게 접근 가능<br> - 구조적으로 재사용성 높음 |
| **RSet** (`Set`) | Redisson | 중복 발급 방지용 유저 ID 관리 | - 중복 제거 자동 보장<br> - 빠른 포함 여부 체크 |
| **Key TTL + Bucket** (`String`) | Redisson | TTL 이벤트 트리거 키<br> (ex: `coupon_ttl_{id}`) | - TTL 만료 시 이벤트 발생<br> (`__keyevent@0__:expired`) |
| **Lua Script + Hash** | Lua Script + Redis | 쿠폰 사용량 증감<br> Rollback 제어 | - 원자성 보장 (`MULTI` 없이)<br> - `HINCRBY`, `DEL`, `SETNX` 조합 |
| **Keyspace Notification** | Redis Pub/Sub | TTL 만료 감지 및 이벤트 발행 | - Redis 레벨에서 실시간 이벤트 가능 |

<br>

## 5. 동시성 제어 전략

### Redisson Lock vs Lua Script

| 방식 | 특징 |
| --- | --- |
| Redisson Lock | Java API 기반의 락 처리 (RLock), 간편하지만 Latency 존재 |
| **✅ Lua Script** | Redis 내부에서 원자적으로 실행되어 **Race Condition 방지**에 최적화 |

<br>

## 6. Lua Script 기반 원자성 처리

### 📌 사용 배경

- Redis는 **기본적으로 단일 명령어에 대해서만 원자성을 보장**
- 여러 명령어를 조합하여 실행할 경우, Race Condition이 발생 가능
- `Redisson Lock`은 분산 환경에서 락 획득 및 해제 과정에서 네트워크 왕복 비용과 블로킹 이슈로 인해 **성능 저하가 발생**
- 이를 방지하고 **동시성 환경에서도 원자적으로 재고 제어 및 검증 로직을 수행하기 위해** Lua Script를 도입함

<br>

### 🚫 MULTI/EXEC는 사용하지 않은 이유

- `MULTI`/`EXEC`는 트랜잭션처럼 보이나, 실제로는 **명령어를 예약 큐에 등록**한 후 `EXEC` 시점에 실행하는 구조로, **중간 명령 실패에 대해 자동 롤백이 불가능함**
- `Lua Script`는 **Redis 서버 내에서 하나의 명령처럼 실행**되며, **원자성이 완전히 보장**

<br>

### 사용한 명령어

| 명령어 | 설명 |
| --- | --- |
| `redis.call()` | Lua에서 Redis 명령어 실행 |
| `SET key val 'EX' seconds` | TTL 설정과 함께 값 저장 |
| `SETNX` | key 존재하지 않을 때만 저장 |
| `HINCRBY` | Hash 내 필드 정수 증감 |
| `EXISTS key` | key 존재 여부 확인 |
| `DEL key` | key 삭제 |
| `tonumber()` | 문자열 → 숫자 변환 |

<br>

## Lua Script: 쿠폰 발급 처리

```java
local metaKey = KEYS[1]
local total = tonumber(redis.call('HGET', metaKey, 'total'))
local used = tonumber(redis.call('HGET', metaKey, 'used')) or 0

if not total then
    return -1 -- 쿠폰 없음
end

if used == total then
    return 0 -- 품절
end

redis.call('HINCRBY', metaKey, 'used', 1)
return 1 -- 정상 발급
```

- `metaKey`에 저장된 쿠폰 정보에서 `total`(총 발급 가능 수량)과 `used`(현재 사용량)를 조회
- `total`이 없으면 쿠폰 자체가 없다고 판단하여 -1 반환
- 현재 사용량(`used`)이 총량(`total`)과 같으면 품절 상태로 0 반환

> **쿠폰 재고 상태를 원자적으로 확인**하고, **발급 시 사용량을 늘리는 작업을 하나의 스크립트 내에서 처리**

<br>

### Lua Script: 쿠폰 롤백 처리

```java
local rollbackFlagKey = KEYS[2]

if redis.call('EXISTS', rollbackFlagKey) == 1 then
    return -1
end

redis.call('SET', rollbackFlagKey, '1', 'EX', 30)
local used = tonumber(redis.call('HGET', KEYS[1], 'used') or '0')

if used <= 0 then
    redis.call('DEL', rollbackFlagKey)
    return 0
end

redis.call('HINCRBY', KEYS[1], 'used', -1)
redis.call('DEL', rollbackFlagKey)
return 1
```

- `rollbackFlagKey`로 중복 롤백 여부를 확인하고, 이미 롤백 중일 시 -1 반환
- 롤백 중임을 표시하는 플래그를 30초 TTL과 함께 설정
- `used` 값이 0 이하이면 롤백할 필요가 없으므로 플래그를 삭제하고 0 반환
- 정상적인 경우 `used` 값을 1 감소시켜 재고 사용량을 복구하고 플래그를 삭제한 후 1 반환

> **중복 롤백을 방지**하고, **쿠폰 사용량을 안전하게 원자적으로 감소시키는 작업을 수행**

<br>

## Lua Scrpit 캐시 등록

- Lua Script는 Redis 서버에서 실행되는 코드
- **매번 EVAL로 스크립트를 서버에 보내면 네트워크 비용, 파싱 비용이 발생할 것을 우려**
- 따라서 **스크립트를 미리 서버에 등록하여 해시값으로 호출**하는 방식이 성능상 유리하다고 판단

<br>

### 스크립트 등록

```java
@PostConstruct
public void loadScript(){
    // LuaScript를 Redis에 등록하고 SHA1 해시값으로 등록함
    RScript script = redissonClient.getScript();
    luaScriptSha = script.scriptLoad(LUA_SCRIPT);
}
```

- `loadScript()` 메서드는 스프링 빈 생성 직후 (`@PostConstruct`) 자동 호출
- Lua Script를 Redis 서버에 등록하고, 해당 스크립트의 SHA1 해시값을 `luaScriptSha` 변수에 저장

<br>

### 예외 처리 : Redis 내 Lua Script 캐시 소실 시

- **Redis 서버 재시작 및 장애로 인해 메모리가 초기화**되면 등록된 **Lua Script 캐시가 사라지는 현상 우**려
- **호출 시 스크립트가 없다면 `NOSCRIPT`에러가 발생**하여, 이를 감지해 전체 스크립트를 Redis에 전송하며 재등록하는 로직을 구현

```java
public int checkAndDecreaseRedisStock(Long couponId) {
    String metaKey = "coupon_meta_" + couponId;
    String ttlKey = "coupon_ttl_" + couponId;
    RScript script = redissonClient.getScript();

    List<Object> keys = List.of(metaKey);
    Long result;
    // Redis 서버 재시작시, SHA 캐시가 사라지므로 try-catch를 사용하여 캐시 재 등록
    try{
        result = script.evalSha(
                RScript.Mode.READ_WRITE,
                luaScriptSha, // 재사용을 위해 캐싱된 LuaScript 사용
                RScript.ReturnType.INTEGER,
                keys
        );
    } catch (Exception e){
        if (e.getMessage().contains("NOSCRIPT")) {
            // fallback: Lua 스크립트를 다시 eval로 실행하면서 등록
            result = script.eval(
                    RScript.Mode.READ_WRITE,
                    LUA_SCRIPT,
                    RScript.ReturnType.INTEGER,
                    keys
            );
            // 재등록된 SHA 값으로 다시 저장
            luaScriptSha = script.scriptLoad(LUA_SCRIPT);
        } else {
            throw e;
        }
    }
```

<br>

### 도입 효과

- **네트워크 비용 절감**
    
    스크립트를 매번 전송하는 대신 해시값만 Redis에 전달해 네트워크 트래픽 최소화
    
- **서버 파싱 비용 감소**
    
    Redis는 등록된 스크립트를 내부 캐시에 저장하여 재파싱 없이 바로 실행 가능
    
- **응답 속도 향상**
    
    캐싱된 스크립트는 빠르게 실행되어 서비스 전체 응답 속도 개선

<br>
    

## 7. TTL(Time to Live) 전략

### 도입 이유

- TTL은 임시 데이터 자동 만료 처리 특성을 통해 별도의 스케줄링 없이 자원 해제가 가능
- 쿠폰 발급 시 재고를 동기화를 할 때 동기화 시점을 맞추기에 스케줄러보다 적합하다고 판단

<br>

### TTL 전략

| 항목 | 전략 |
| --- | --- |
| TTL 키 구성 | `coupon_ttl_{couponId}` |
| TTL 대상 | 쿠폰의 만료 타이머, 동기화 타이밍 제어 |
| 설정 방식 | `redissonClient.getBucket(...).set(..., TTL, TimeUnit)` |
| 만료 감지 방식 | Redis Expired Key 이벤트 감지 (`__keyevent@0__:expired`) |
| 후처리 방식 | TTL 만료 감지 → 이벤트 발행 (`CouponSyncTriggerEvent`) |

<br>

### TTL 설정 코드

```java
// TTL 키에 TTL 설정
redissonClient.getBucket(ttlKey, StringCodec.INSTANCE)
        .set("1", 10, TimeUnit.SECONDS);  // TTL이 종료되면 Redis Expired Event 발생
```

- 쿠폰이 발급 시, TTL 키(ttlkey)가 함께 생성되며 Redis에 등록
- 이 TTL 키가 만료되면 Redis의 `Keyspace Notifaction` 매커니즘을 통해 **`__keyevent@0**:expired` 이벤트가 발생
→ 해당 이벤트는 실시간으로 감지되어 쿠폰 동기화 로직을 트리거하는 데에 사용

<br>

### TTL 만료 이벤트 ( 쿠폰 재고 동기화 ) 리스너 구성

```java
@Component
@RequiredArgsConstructor
public class RedisKeyExpirationListener {

    private final RedissonClient redissonClient;
    private final ApplicationEventPublisher publisher;

    @PostConstruct
    public void registerExpirationListener() {
        // Redis 키 TTL 만료 이벤트 구독 ( DB 0 기준 )
        redissonClient.getTopic("__keyevent@0__:expired", StringCodec.INSTANCE)
                .addListener(String.class, (channel, expiredKey) -> {
                    log.info("Redis TTL 만료 감지: {}", expiredKey);

                    if (expiredKey.startsWith("coupon_ttl_")) {
                        try {
                            Long couponId = Long.parseLong(expiredKey.replace("coupon_ttl_", ""));

                            String metaKey = "coupon_meta_" + couponId;
                            RMap<String, String> couponMeta = redissonClient.getMap(metaKey, StringCodec.INSTANCE);

                            String syncTriggered = couponMeta.getOrDefault("sync_triggered", "0");
                            if ("1".equals(syncTriggered)) {
                                log.info("이미 동기화된 쿠폰입니다. 이벤트 발행하지 않음: couponId={}", couponId);
                                return;
                            }

                            log.info("TTL 만료로 쿠폰 동기화 이벤트 발행: couponId={}", couponId);
                            publisher.publishEvent(new CouponSyncTriggerEvent(couponId));
                        } catch (Exception e) {
                            log.error("쿠폰 ID 파싱 실패: {}", expiredKey, e);
                        }
                    }
                });
    }
}
```

- Redisson의 `getTopic("__keyevent@0__:expired"` 을 통해 Redis DB 0번 ( 기본 ) 에 속한 키들의 TTL 만료 이벤트를 실시간으로 구독
- 스프링 빈 생성 시점에 `@PostConstruct` 메서드에서 **구독 리스너를 등록해 애플리케이션 시작과 동시에 이벤트 수신 대기 상태 유지**
- `addListener(String.class, (channel, expiredKey) -> { ... })`  **콜백 함수로 만료된 키를 수신하여 비즈니스 로직 수행**
- 만료된 키가 특정 접두사(`coupon_ttl_`)를 가지는지 판별하여, **쿠폰 동기화가 필요한 경우에만 이벤트 발행** 처리
- 동기화 여부 플래그(`sync_triggered`)를 확인하여 중복 이벤트 발행 방지

<br>

### ⚠️ TTL 기반 동기화의 한계

- Redis의 TTL 만료 이벤트는 Redis의 `best-effort` 방식 알림으로, 네트워크 이슈, Redis 장애 등으로 TTL 이벤트가 누락될 가능성이 존재합니다.
- 이를 보완하기 위해 TTL 기반 처리 외에도 별도의 보완 수단이 필요하며, 추후에는 Kafka 기반의 재시도 매커니즘을 추가로 도입하여 동기화 안정성을 강화할 계획입니다.

<br>

<details>
<summary><strong>💡Keyspace Notifiaction 동작 원리 </strong></summary>

Redis는 `Keyspace Notifaction` 기능을 통해 키의 생성, 삭제, 만료 등의 이벤트를 **Pub/Sub 채널을 통해 알림으로 발송합니다.**<br>
[Redis 공식 문서](https://redis.io/docs/latest/develop/pubsub/keyspace-notifications/)

TTL이 설정된 키가 만료되면, 다음과 같은 방식으로 이벤트가 트리거 됩니다.

<br>

| 용어 | 설명 |
| --- | --- |
| **Keyspace Notification** | Redis 내 키의 상태 변화(예: 만료, 삭제 등)를 이벤트로 발행하는 Pub/Sub 메커니즘 |
| **Event 채널** | 이벤트 종류에 따라 별도 채널명을 가짐 (예: `__keyevent@0__:expired`) |
| **Redis 설정** | `notify-keyspace-events` 설정을 통해 이벤트 발행 범위 및 타입 지정 |
| **구독 방식** | Redisson의 `getTopic()` 또는 Redis 클라이언트의 `SUBSCRIBE` 명령 사용 |

> ex) 쿠폰 만료 TTL이 10초로 설정되었다면, 10초 후에 내부적으로 `__keyevent@0__:expired` 이벤트가 발행됩니다.

<br>

### Keyspace Notifiaction 이벤트 흐름

```bash
쿠폰 발급 → TTL 키 생성 (ex: coupon_ttl_1) → TTL 설정
↓
Redis 내에서 TTL 만료 시 → __keyevent@0__:expired 이벤트 발행
↓
Redisson 리스너가 해당 이벤트 수신
↓
쿠폰 동기화 로직 트리거 (CouponSyncTriggerEvent 발행)
```

<br>

### Keyspace Notification의 제약사항

- **이벤트 보장 X**
    
    TTL 만료 이벤트는 Redis 내부 Pub/Sub에 의해 브로드캐스트되지만, 수신 보장이 없습니다.
    
    - Redis Pub/Sub이 단방향 브로드캐스트 방식이므로, 네트워크 장애나 클라이언트 미구독시 이벤트가 소실될 수 있습니다.

</details>

<br>

## ⚠️ Keyspace Notification 설정 주의사항

- `notify-keyspace-events` 설정이 미비할 경우 TTL 만료 이벤트가 정상적으로 발생하지 않을 수 있습니다.
- Redis에서 TTL 만료 이벤트를 수신하려면**, `notify-keyspace-events`** 설정에 만료 이벤트(`Ex`)가 포함되어야 하며, **미설정 시 TTL 이벤트 수신이 불가능합니다.**

<br>

### Keyspace Notification 설정 방법

TTL 만료 이벤트를 수신하기 위해 Redis 서버에 아래 설정이 필요합니다.

**redis-cli (Console) 설정** 

```bash
# redis-cli의 경우
redis-cli CONFIG SET notify-keyspace-events Ex
```

**docker 설정**

```bash
redis:
  ...
  command:
	  ...
    - --notify-keyspace-events
    - Ex
```

| 옵션 | 설명 |
| --- | --- |
| `E` | 키 이벤트(만료 등) 관련 Notification 활성화 |
| `x` | 만료 이벤트 (`expired`) 관련 이벤트 활성화 |

<br>

## 8. TTL 기반 보완책: Jitter 및 분산 TTL 전략 ( 미적용 )

### Jitter

- TTL에 랜덤한 변동값(오차)을 추가해서 동일한 시간에 많은 키가 한꺼번에 만료되지 않도록 하는 기법

> ex) TTL이 모두 300초로 설정되어 있다면 → 300초 후 수만 개의 키가 동시에 만료됨 → Redis & 후처리 서비스에 부하

<br>

다음과 같이 TTL을 300 +- N초 식으로 무작위 편차를 주면 만료 시점이 분산되어 트래픽 스파이크 완화 가능

```java
int baseTtl = 300;
int jitter = ThreadLocalRandom.current().nextInt(-30, 30); // -30초 ~ +30초
int ttlWithJitter = baseTtl + jitter;

bucket.set("1", ttlWithJitter, TimeUnit.SECONDS);
```

<br>

### 분산 TTL

- TTL 설정 시 각 인스턴스/사용자/작업마다 다른 TTL을 주어 만료 시점을 균등하게 분산시키는 전략

> ex) 모든 유저의 세션 TTL을 `1800초`로 설정하면, 로그인 시간이 비슷한 유저는 **세션도 동시에 만료됨**

<br>

다음과 같이 유저 ID 해시값으로 TTL을 분산하여 만료 이벤트를 분산시킬 수 있음

```java
long baseTtl = 1800;
long spread = userId % 60; // 유저 ID 기준 분산
bucket.set("token", "val", baseTtl + spread, TimeUnit.SECONDS);
```

<br>

### Jitter vs 분산 TTL

| 개념 | 정의 | 적용 방식 | 적용 시나리오 |
| --- | --- | --- | --- |
| **Jitter** | TTL에 **무작위 ± 편차**를 주어 만료 시점 분산 | `baseTtl + Random(-x, +x)` | 대규모 TTL 키 동시 만료 시점 분산 필요할 때 |
| **분산 TTL** | **식별자 기반 TTL 분산** (ID, 해시 등) | `baseTtl + (userId % N)` | 사용자별 세션 등 개별 TTL 만료 시점 분산 필요할 때 |

<br>

### 현재 미적용 상태

- **현재 구현은 단일 TTL 키로 동기화 시점을 맞추는 구조로, Jitter 및 분산 TTL 전략은 적용하지 않았음**
- 이로 인해 TTL 만료 시점 집중으로 인한 부하 스파이크 가능성 존재



## 향후 개선 방향

- TTL 키 생성 시 만료 시간을 일정 범위 내 랜덤하게 조정하여 Jitter 적용
- TTL 키를 분산하여 여러 개의 만료 이벤트로 나누는 분산 TTL 설계 도입
- Kafka 기반 재시도 및 이벤트 처리 안정화와 함께 병행 적용