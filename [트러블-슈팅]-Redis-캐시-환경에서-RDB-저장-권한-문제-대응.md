## ⚠️ 상황 및 문제점

윈도우 환경에서 JMeter를 사용해 1000명의 동시 사용자를 4회에 걸쳐 부하 테스트를 성공적으로 수행했다.

**한 번에 4000명의 사용자를 대상으로 스파이크 테스트를 진행**하는 과정에서 Redis 클라이언트(Redisson)에서 다음과 같은 예외가 발생했다.

```java
org.redisson.client.RedisException: MISCONF Redis is configured to save RDB snapshots, but is currently not able to persist on disk. Commands that may modify the data set are disabled. 
Please check Redis logs for details about the error.. channel: 
```

<br>

또한, Redis 서버 콘솔에서는 다음과 같은 에러 로그가 반복 출력되었으며, **결과적으로 Redis 서버가 다운**되었다.

```java
// Redis 서버

[30412] 19 Jul 06:03:17.042 * Background saving started by pid 7876
[7876] 19 Jul 06:03:17.158 # Failed opening .rdb for saving: Permission denied
[7876] 19 Jul 06:03:17.161 # rdbSave failed in qfork: Permission denied
[30412] 19 Jul 06:03:17.262 # fork operation complete
[30412] 19 Jul 06:03:17.264 # Background saving error
```

<br>

## 🔍 원인 분석 및 탐색

### 1. Netty와 Redisson, Redis 간 통신 이해

- Spring 애플리케이션은 외부 API와 통신할 때 Tomcat과 같은 웹 서버가 네트워크 I/O를 담당하듯,
Redis 클라이언트인 **Redisson은 내부적으로 Netty라는 비동기 네트워크 라이브러리를 사용**해 서버와 데이터를 주고받는다.
- Netty는 내부에서 이벤트 처리용 스레드(Netty Threads)를 사용해 Redis와의 소켓 통신을 처리한다.
- 즉, 애플리케이션 → Redisson → Netty → Redis 서버 간의 네트워크 통신이 이루어지고, 이 과정에서 Netty 스레드가 부족하면 네트워크 I/O 지연 및 오류가 발생할 수 있다.

<br>

### 2. 초기 판단 - 네트워크 I/O 병목과 커넥션 풀 부족

- 이 때문에, 처음엔 **Redisson 커넥션 풀과 Netty 이벤트 처리 스레드가 부족해 네트워크 통신이 원활하지 않아 오류가 발생한 것으로 판단**했다.
- **커넥션 풀과 Netty 스레드 수를 증설하는 설정을 적용**했다.
    
    ```java
    public RedissonClient redissonClient() {
        Config config = new Config();
        config.useSingleServer()
                .setAddress("redis://" + redisHost + ":" + redisPort)
                .setPassword(redisPassword)
                .setConnectionPoolSize(500)
                .setConnectionMinimumIdleSize(100)
                ...
    
        config.setNettyThreads(16);
        return Redisson.create(config);
    }
    ```
    
- 에러율은 다소 감소했으나 Redis 서버 다운 현상은 여전히 해결되지 않았다.

<br>

### 3. 추가 분석 - Redis 서버 자체의 RDB 저장 실패

- Redis 서버 로그를 확인한 결과, **RDB 스냅샷 저장 과정에서 디스크 권한 문제로 저장 실패가 반복**되고 있었다.
- 이로 인해, **Redis는 MISCONF 상태로 진입하여, 데이터 변경 명령을 차단하는 상황이 발생**했다.
- Redis의 RDB 스냅샷 저장은 Redis의 영속성 확보를 위해 메모리 상태를 디스크에 저장하는 기능이지만, 우리 애플리케이션에선 **캐시 용도로만 사용하기에 영속성이 필수적이지 않았다.**

<br>

## 🛠️ 행동 및 결과

### 🧪 행동

Redis의 자동 RDB 스냅샷 저장 기능을 비활성화하기 위해 다음과 같이 조치했다.

1. **Redis 설정 파일(redis.windows.conf) 수정**

```java
// redis.windows.conf

# save 900 1
# save 300 10
# save 60 10000

save ""
```

- 기존의 RDB 저장 조건(save 설정)을 모두 주석 처리한다.
- `save “”`를 명시하여 저장 주기를 비활성화 한다.

<br>

2. **수정된 설정 파일을 기반으로 Redis 서버 실행**

```java
redis-server.exe redis.windows.conf
```

- Redis를 수동 실행하여 수정된 conf가 적용되도록 한다.

<br>

3. **적용 확인**

```java
# redis-cli
127.0.0.1:6379> config get save
1) "save"
2) ""
```

<br>

### 결과

- Redis 서버가 과부하로 터지지 않고 안정적으로 작동
- Netty 관련 네트워크 오류도 발생하지 않음

```java
// Redis 서버

[7712] 20 Jul 07:10:39.523 # Server started, Redis version 3.0.504
[7712] 20 Jul 07:10:39.523 * DB loaded from disk: 0.000 seconds
[7712] 20 Jul 07:10:39.523 * The server is now ready to accept connections on port 6379
```

<br>

## 🧩 이유

- Redis는 기본적으로 메모리 데이터를 주기적으로 디스크에 저장하는 RDB(Redis Database) **스냅샷 기능을 통해 영속성을 확보**한다.
- 부하 테스트 중 **Redis 서버는 스냅샷 저장을 위한 백그라운드 프로세스(fork)를 수행**하는데, 이 과정에서 **디스크의 쓰기 권한 문제**로 인해 .rdb 파일 생성 및 저장이 실패하였다.
    - 서버 로그에 `Failed opening .rdb for saving: Permission denied`와 `rdbSave failed in qfork: Permission denied` 오류가 반복 출력됨.
    - 이는 Redis 서버 프로세스가 RDB 저장 대상 디렉터리에 대한 쓰기 권한이 없거나, 운영체제의 파일 권한 설정이 제한적이기 때문이다.
- **RDB 스냅샷 저장 실패가 누적되어 Redis는 MISCONF (misconfiguration) 상태로 전환**되었고, 이 상태에선 **데이터 무결성 보장을 위해 쓰기 명령을 일괄 차단**한다.
    - 데이터 손상 위험을 최소화하기 위한 Redis의 내장 안전 장치다.
    - 애플리케이션 측에선 `RedisException: MISCONF Redis is configured to save RDB snapshots, but is currently not able to persist on disk.` 예외가 발생하며 데이터 변경 요청이 거부되었다.
- 우리 애플리케이션에서는 Redis를 캐시 용도로만 사용하므로 영속성이 필수적이지 않아, RDB 저장 기능을 비활성화해 장애 원인을 제거했다.

<br>

## ✅ 결론

- Redis의 **RDB 스냅샷 저장은 fork() 시스템 콜을 이용해 자식 프로세스를 생성**하고, **이 자식 프로세스가 메모리 상태를 디스크에 기록**하는 방식으로 작동한다.
- Redisson과 Netty에서 발생한 오류는 1차적으로 네트워크/커넥션 풀 문제로 추정했으나, **근본 원인은 Redis 서버의 쓰기 불가 상태(MISCONF)에 따른 부수적 현상**이었다.
- 따라서, Redis 서버의 권한 문제로 인한 RDB 저장 실패를 해결하거나, **캐시 용도라면 RDB 스냅샷 기능을 비활성화하는 것이 안정성 확보에 핵심**임을 알 수 있었다.

<br>

## 💡 회고

- 단순히 스레드 수나 커넥션 풀 설정만으로 동시성 문제를 완전히 해결할 수 없음을 체감했다.
- Redis 내부 설정과 권한 문제 등 다양한 외부 요인이 서비스 안정성에 큰 영향을 준다는 점을 이해했다.
- 동시성 환경에선 인프라, 권한, 설정 등 여러 계층을 통합적으로 고려한 장애 대응이 필수임을 재확인했다.

<br>

## 참고문서

[Redis 영속성 공식 문서](https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/)

[Redis 영속성 비활성화](https://stackoverflow.com/questions/28785383/how-to-disable-persistence-with-redis)