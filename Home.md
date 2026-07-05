# 프로젝트 Wiki 소개
본 Wiki는 단순한 기능 명세를 넘어, **대규모 트래픽, 동시성 제어, 장애 대응, 성능 병목 등 실제 이커머스 환경에서 마주할 수 있는 현실적인 기술적 과제를 해결한 과정과 그에 따른 인사이트를 중심으로 구성**되었습니다.<br>
실제 운영 환경을 가정한 문제 해결 경험과 판단 기준을 기록함으로써, 단순한 기능 구현을 넘어 지속 가능한 서비스 설계와 운영 안정성 확보에 초점을 맞췄습니다.

## 쿠폰
### 성능 개선
- [[성능 개선] 쿠폰 발급 개선 ‐ 1. Lock 기반 제어 도입](https://github.com/team-2percent/Athena_Backend/wiki/%5B%EC%84%B1%EB%8A%A5%EA%B0%9C%EC%84%A0%5D-%EC%BF%A0%ED%8F%B0-%EB%B0%9C%EA%B8%89-%EA%B0%9C%EC%84%A0-%E2%80%90-1.-Lock-%EA%B8%B0%EB%B0%98-%EC%A0%9C%EC%96%B4-%EB%8F%84%EC%9E%85)

- [[성능 개선] 쿠폰 발급 개선 ‐ 2. Lock 제거를 통한 Redis 원자적 처리](https://github.com/team-2percent/Athena_Backend/wiki/%5B%EC%84%B1%EB%8A%A5%EA%B0%9C%EC%84%A0%5D-%EC%BF%A0%ED%8F%B0-%EB%B0%9C%EA%B8%89-%EA%B0%9C%EC%84%A0-%E2%80%90-2.-Lock-%EC%A0%9C%EA%B1%B0%EB%A5%BC-%ED%86%B5%ED%95%9C-Redis-%EC%9B%90%EC%9E%90%EC%A0%81-%EC%B2%98%EB%A6%AC)

- [[성능 개선] 쿠폰 발급 개선 ‐ 3. 이벤트 기반 비동기 처리로 성능 개선](https://github.com/team-2percent/Athena_Backend/wiki/%5B%EC%84%B1%EB%8A%A5-%EA%B0%9C%EC%84%A0%5D-%EC%BF%A0%ED%8F%B0-%EB%B0%9C%EA%B8%89-%EA%B0%9C%EC%84%A0-%E2%80%90-3.-%EC%9D%B4%EB%B2%A4%ED%8A%B8-%EA%B8%B0%EB%B0%98-%EB%B9%84%EB%8F%99%EA%B8%B0-%EC%B2%98%EB%A6%AC%EB%A1%9C-%EC%84%B1%EB%8A%A5-%EA%B0%9C%EC%84%A0)

- [[성능 개선] 쿠폰 발급 개선 ‐ 4. 이벤트 구조 개선 및 보상 트랜잭션 설계](https://github.com/team-2percent/Athena_Backend/wiki/%5B%EC%84%B1%EB%8A%A5-%EA%B0%9C%EC%84%A0%5D-%EC%BF%A0%ED%8F%B0-%EB%B0%9C%EA%B8%89-%EA%B0%9C%EC%84%A0-%E2%80%90-4.-%EC%9D%B4%EB%B2%A4%ED%8A%B8-%EA%B5%AC%EC%A1%B0-%EA%B0%9C%EC%84%A0-%EB%B0%8F-%EB%B3%B4%EC%83%81-%ED%8A%B8%EB%9E%9C%EC%9E%AD%EC%85%98-%EC%84%A4%EA%B3%84)

- [[성능 개선] 쿠폰 발급 개선 ‐ 5. 쿠폰 재고 관리 전략](https://github.com/team-2percent/Athena_Backend/wiki/%5B%EC%84%B1%EB%8A%A5-%EA%B0%9C%EC%84%A0%5D-%EC%BF%A0%ED%8F%B0-%EB%B0%9C%EA%B8%89-%EA%B0%9C%EC%84%A0-%E2%80%90-5.-%EC%BF%A0%ED%8F%B0-%EC%9E%AC%EA%B3%A0-%EA%B4%80%EB%A6%AC-%EC%A0%84%EB%9E%B5)

- [[성능 개선] 쿠폰 발급 개선 ‐ 6. 쿠폰 재고 동기화 실패 재시도 전략](https://github.com/team-2percent/Athena_Backend/wiki/%5B%EC%84%B1%EB%8A%A5-%EA%B0%9C%EC%84%A0%5D-%EC%BF%A0%ED%8F%B0-%EB%B0%9C%EA%B8%89-%EA%B0%9C%EC%84%A0-%E2%80%90-6.-%EC%BF%A0%ED%8F%B0-%EC%9E%AC%EA%B3%A0-%EB%8F%99%EA%B8%B0%ED%99%94-%EC%8B%A4%ED%8C%A8-%EC%9E%AC%EC%8B%9C%EB%8F%84-%EC%A0%84%EB%9E%B5)

- [[성능 개선] 쿠폰 발급 개선 ‐ 7. Kafka 기반 이벤트 구조 전환 및 스파이크 테스트](https://github.com/team-2percent/Athena_Backend/wiki/%5B%EC%84%B1%EB%8A%A5-%EA%B0%9C%EC%84%A0%5D-%EC%BF%A0%ED%8F%B0-%EB%B0%9C%EA%B8%89-%EA%B0%9C%EC%84%A0-%E2%80%90-7.-Kafka-%EA%B8%B0%EB%B0%98-%EC%9D%B4%EB%B2%A4%ED%8A%B8-%EA%B5%AC%EC%A1%B0-%EC%A0%84%ED%99%98-%EB%B0%8F-%EC%8A%A4%ED%8C%8C%EC%9D%B4%ED%81%AC-%ED%85%8C%EC%8A%A4%ED%8A%B8)

<br>

- [[성능 개선] 쿠폰 Redis 사용 전략](https://github.com/team-2percent/Athena_Backend/wiki/%5B%EC%84%B1%EB%8A%A5-%EA%B0%9C%EC%84%A0%5D-%EC%BF%A0%ED%8F%B0-Redis-%EC%82%AC%EC%9A%A9-%EC%A0%84%EB%9E%B5)

### 트러블 슈팅
- [[트러블 슈팅] 쿠폰 발급 비동기 리스너 예외 누락 문제](https://github.com/team-2percent/Athena_Backend/wiki/%5B%ED%8A%B8%EB%9F%AC%EB%B8%94-%EC%8A%88%ED%8C%85%5D-%EC%BF%A0%ED%8F%B0-%EB%B0%9C%EA%B8%89-%EB%B9%84%EB%8F%99%EA%B8%B0-%EB%A6%AC%EC%8A%A4%EB%84%88-%EC%98%88%EC%99%B8-%EB%88%84%EB%9D%BD-%EB%AC%B8%EC%A0%9C)

- [[트러블 슈팅] Redis 캐시 환경에서 RDB 저장 권한 문제 대응](https://github.com/team-2percent/Athena_Backend/wiki/%5B%ED%8A%B8%EB%9F%AC%EB%B8%94-%EC%8A%88%ED%8C%85%5D-Redis-%EC%BA%90%EC%8B%9C-%ED%99%98%EA%B2%BD%EC%97%90%EC%84%9C-RDB-%EC%A0%80%EC%9E%A5-%EA%B6%8C%ED%95%9C-%EB%AC%B8%EC%A0%9C-%EB%8C%80%EC%9D%91)



## 결제
### 성능 개선
- [[성능 개선] 주문,결제 시나리오 개선 ‐ 1. 동기 처리 방식‐ 이벤트 기반 비동기 구조 개선](https://github.com/team-2percent/Athena_Backend/wiki/%5B%EC%84%B1%EB%8A%A5%EA%B0%9C%EC%84%A0%5D-%EC%A3%BC%EB%AC%B8,%EA%B2%B0%EC%A0%9C-%EC%8B%9C%EB%82%98%EB%A6%AC%EC%98%A4-%EA%B0%9C%EC%84%A0-%E2%80%90-1.-%EB%8F%99%EA%B8%B0-%EC%B2%98%EB%A6%AC-%EB%B0%A9%EC%8B%9D%E2%80%90---%EC%9D%B4%EB%B2%A4%ED%8A%B8-%EA%B8%B0%EB%B0%98-%EB%B9%84%EB%8F%99%EA%B8%B0-%EA%B5%AC%EC%A1%B0-%EA%B0%9C%EC%84%A0)

### 트러블 슈팅
- [[트러블 슈팅 1] 결제 재고차감 로직 ‐ 2. 데드락 문제 해결 과정](https://github.com/team-2percent/Athena_Backend/wiki/%5B%ED%8A%B8%EB%9F%AC%EB%B8%94-%EC%8A%88%ED%8C%85-1%5D-%EA%B2%B0%EC%A0%9C-%EC%9E%AC%EA%B3%A0%EC%B0%A8%EA%B0%90-%EB%A1%9C%EC%A7%81-%E2%80%90-2.-%EB%8D%B0%EB%93%9C%EB%9D%BD-%EB%AC%B8%EC%A0%9C-%ED%95%B4%EA%B2%B0-%EA%B3%BC%EC%A0%95(lock-%EA%B8%B0%EB%B0%98))


- [[트러블 슈팅 2] 결제 재고차감 로직 ‐ 3. 데드락 문제 해결 과정](https://github.com/team-2percent/Athena_Backend/wiki/%5B%ED%8A%B8%EB%9F%AC%EB%B8%94-%EC%8A%88%ED%8C%85-2%5D-%EA%B2%B0%EC%A0%9C-%EC%9E%AC%EA%B3%A0%EC%B0%A8%EA%B0%90-%EB%A1%9C%EC%A7%81-%E2%80%90-2.-%EB%8D%B0%EB%93%9C%EB%9D%BD-%EB%AC%B8%EC%A0%9C-%ED%95%B4%EA%B2%B0-%EA%B3%BC%EC%A0%95)

## 알림
### 성능 개선
- [[성능 개선] 알림 ‐ 1. 이벤트 기반 구조 개선](https://github.com/team-2percent/Athena_Backend/wiki/%5B성능-개선%5D-알림-‐-1.-이벤트-기반-구조-개선)

- [[성능 개선] 알림 ‐ 2. 동기 발송 부하 테스트와 FCM 429 한계](https://github.com/team-2percent/Athena_Backend/wiki/%5B성능-개선%5D-알림-‐-2.-동기-발송-부하-테스트와-FCM-429-한계)

- [[성능 개선] 알림 ‐ 3. sendAsync 기반 논블로킹 전환](https://github.com/team-2percent/Athena_Backend/wiki/%5B성능-개선%5D-알림-‐-3.-sendAsync-기반-논블로킹-전환)

- [[성능 개선] 알림 ‐ 4. @Async 도입과 스레드 풀 병목 분석](https://github.com/team-2percent/Athena_Backend/wiki/%5B성능-개선%5D-알림-‐-4.-@Async-도입과-스레드-풀-병목-분석)

- [[성능 개선] 알림 ‐ 5. 커스텀 TaskExecutor 튜닝](https://github.com/team-2percent/Athena_Backend/wiki/%5B성능-개선%5D-알림-‐-5.-커스텀-TaskExecutor-튜닝)

- [[성능 개선] 알림 ‐ 6. 서버 환경 검증과 남은 과제](https://github.com/team-2percent/Athena_Backend/wiki/%5B성능-개선%5D-알림-‐-6.-서버-환경-검증과-남은-과제)

### 트러블 슈팅
- [[트러블 슈팅] 알림 ‐ 스레드 과잉 생성으로 인한 서버 다운](https://github.com/team-2percent/Athena_Backend/wiki/%5B트러블-슈팅%5D-알림-‐-스레드-과잉-생성으로-인한-서버-다운)

- [[트러블 슈팅] 알림 ‐ 로컬은 통과하는데 서버에서만 터지는 부하 테스트](https://github.com/team-2percent/Athena_Backend/wiki/%5B트러블-슈팅%5D-알림-‐-로컬은-통과하는데-서버에서만-터지는-부하-테스트)

