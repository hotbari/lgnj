# Empowerment Progress Tracker
> 목표: 30일 내 엘리스 백엔드 엔지니어 지원 (적합도 4.5 → 7.0)
> 시작일: 2026-03-22 | 목표일: 2026-04-21

---

## Phase 1: 기반 구축 (Day 1-10)

### 1.1 Redis 핵심 (Day 1-6)

#### Day 1-2: Redis 자료구조 기초
- [ ] **학습**: Redis란? (In-memory DB, 왜 빠른가, 어디에 쓰는가)
- [ ] **학습**: 핵심 자료구조 5가지 (String, Hash, List, Set, Sorted Set)
- [ ] **실습**: Docker로 Redis 컨테이너 실행
- [ ] **실습**: redis-cli로 각 자료구조 CRUD 직접 조작
- [ ] **실습**: TTL/만료 정책 설정 및 확인
- [ ] **확인**: 자료구조별 사용 시나리오를 말로 설명할 수 있는가?
- 기록란: (응답 시간, 메모 등)

#### Day 3-4: Redis 캐싱 패턴
- [ ] **학습**: 캐싱 전략 (Cache-Aside, Write-Through, Write-Behind)
- [ ] **학습**: 캐시 무효화 전략 (TTL, Event-based)
- [ ] **실습**: 기존 FastAPI 프로젝트에 redis-py 연동
- [ ] **실습**: API 응답에 Cache-Aside 패턴 구현
- [ ] **실습**: 캐시 hit/miss 로깅 추가
- [ ] **측정**: 캐싱 전 응답 시간: ___ms → 캐싱 후: ___ms
- [ ] **확인**: localhost:8765에서 캐시 동작 GUI로 확인

#### Day 5: Redis 세션 + Pub/Sub
- [ ] **학습**: 세션 관리 방식 (쿠키 vs 서버 세션 vs Redis 세션)
- [ ] **학습**: Pub/Sub 패턴 (언제, 왜 쓰는가)
- [ ] **실습**: FastAPI에서 Redis 기반 세션 스토어 구현
- [ ] **실습**: 간단한 Pub/Sub 이벤트 발행/구독 구현
- [ ] **확인**: 브라우저에서 세션 생성/조회/만료 직접 확인

#### Day 6: Redis 메시지 큐
- [ ] **학습**: 메시지 큐 개념 (동기 vs 비동기, 큐가 필요한 이유)
- [ ] **학습**: Redis List 기반 큐 vs 전문 MQ(RabbitMQ, Kafka) 비교
- [ ] **실습**: 기존 프로젝트에 Redis 큐 기반 비동기 작업 처리 구현
- [ ] **확인**: 큐 추가 → 워커 처리 → 결과 반환 흐름 완성
- [ ] **스크린샷**: Redis Monitor 화면 캡처 (포트폴리오용)

#### Redis 마일스톤 체크
- [ ] 기존 FastAPI에 Redis 캐싱 + 세션 + 큐 동작 확인
- [ ] 성능 수치 기록 완료
- [ ] 포트폴리오 소재 (스크린샷 + 수치) 확보

---

### 1.2 PostgreSQL 심화 (Day 7-10)

#### Day 7: EXPLAIN ANALYZE
- [ ] **학습**: 쿼리 실행 계획이란? (Seq Scan vs Index Scan)
- [ ] **학습**: EXPLAIN ANALYZE 출력 읽는 법 (cost, rows, actual time)
- [ ] **실습**: 기존 프로젝트 쿼리를 EXPLAIN ANALYZE로 분석
- [ ] **측정**: 느린 쿼리 식별 → 실행 시간: ___ms

#### Day 8: 인덱스 전략 (B-Tree)
- [ ] **학습**: 인덱스 원리 (B-Tree 구조, 왜 빨라지는가)
- [ ] **학습**: 인덱스를 걸어야 할 때 vs 안 걸어야 할 때
- [ ] **실습**: 기존 테이블에 B-Tree 인덱스 추가
- [ ] **측정**: 인덱스 전: ___ms → 인덱스 후: ___ms

#### Day 9: GIN 인덱스 + Full-text Search
- [ ] **학습**: GIN 인덱스란? (JSONB, 배열, Full-text에 적합)
- [ ] **학습**: PostgreSQL Full-text Search (tsvector, tsquery)
- [ ] **실습**: 텍스트 검색 쿼리에 GIN 인덱스 적용
- [ ] **측정**: 검색 쿼리 최적화 전: ___ms → 후: ___ms

#### Day 10: Alembic 마이그레이션
- [ ] **학습**: DB 마이그레이션이란? (왜 필요한가, 버전 관리 개념)
- [ ] **학습**: Alembic 구조 (alembic.ini, env.py, versions/)
- [ ] **실습**: 기존 프로젝트에 Alembic 도입
- [ ] **실습**: 스키마 변경 → revision 생성 → upgrade/downgrade 실행
- [ ] **확인**: 마이그레이션 이력이 정상 관리되는가?

#### PostgreSQL 마일스톤 체크
- [ ] EXPLAIN ANALYZE로 쿼리 분석 + 인덱스 최적화 완료
- [ ] 최적화 전후 수치 기록 완료
- [ ] Alembic 마이그레이션 이력 관리 동작 확인

---

## Phase 2: 인프라 역량 (Day 11-20)

### 2.1 CI/CD (Day 11-14)

#### Day 11: CI/CD 개념 + GitLab 설정
- [ ] **학습**: CI/CD란? (Continuous Integration / Delivery / Deployment 차이)
- [ ] **학습**: GitLab CI 구조 (stage, job, runner, .gitlab-ci.yml)
- [ ] **실습**: GitLab 무료 계정 생성
- [ ] **실습**: 기존 프로젝트를 GitLab에 push

#### Day 12: 기본 파이프라인
- [ ] **학습**: .gitlab-ci.yml 문법 (stages, script, artifacts, cache)
- [ ] **실습**: lint stage 작성 (ruff 또는 flake8)
- [ ] **실습**: test stage 추가 (pytest)
- [ ] **확인**: push 시 파이프라인 자동 실행 확인 (GitLab UI)

#### Day 13: Docker 빌드 자동화
- [ ] **학습**: 멀티 스테이지 Docker 빌드
- [ ] **실습**: 파이프라인에 Docker 이미지 빌드 stage 추가
- [ ] **실습**: GitLab Container Registry에 이미지 push
- [ ] **확인**: 빌드된 이미지를 pull 후 로컬 실행

#### Day 14: Argo CD + GitOps
- [ ] **학습**: GitOps란? (선언적 배포, Git = Single Source of Truth)
- [ ] **학습**: Argo CD 아키텍처 (Application, Sync, Health)
- [ ] **실습**: Argo CD Getting Started (Minikube 위에서)
- [ ] **확인**: Git push → Argo CD 변경 감지 → 배포 반영 흐름 이해
- [ ] **스크린샷**: GitLab 파이프라인 UI 캡처 (포트폴리오용)

#### CI/CD 마일스톤 체크
- [ ] lint → test → build → push 4단계 파이프라인 동작
- [ ] .gitlab-ci.yml 내용을 면접에서 설명할 수 있는가?

---

### 2.2 부하 테스트 + 고가용성 (Day 15-20)

#### Day 15: Locust 기초
- [ ] **학습**: 부하 테스트란? (왜 하는가, 주요 지표: RPS, Latency, Error Rate)
- [ ] **학습**: Locust 기본 구조 (User, task, wait_time)
- [ ] **실습**: Locust 설치 + 기본 테스트 스크립트 작성
- [ ] **실습**: 동시접속 100명 테스트 실행
- [ ] **측정**: RPS: ___ | 평균 응답: ___ms | 에러율: ___%

#### Day 16: 대규모 부하 테스트
- [ ] **실습**: 동시접속 500명 시나리오 테스트
- [ ] **실습**: 동시접속 1000명 시나리오 테스트
- [ ] **분석**: 병목 지점 식별 (DB? 네트워크? CPU?)
- [ ] **측정**: 500명 - RPS: ___ | 응답: ___ms | 에러: ___%
- [ ] **측정**: 1000명 - RPS: ___ | 응답: ___ms | 에러: ___%

#### Day 17: 캐싱 전후 비교
- [ ] **실습**: Redis 캐싱 적용 상태에서 부하 테스트 재실행
- [ ] **실습**: DB 커넥션 풀 최적화 + 재테스트
- [ ] **측정**: 캐싱 전 RPS: ___ → 캐싱 후 RPS: ___
- [ ] **스크린샷**: Locust 대시보드 비교 그래프 (포트폴리오용)

#### Day 18-19: Nginx 로드밸런싱
- [ ] **학습**: 로드밸런싱이란? (Round Robin, Least Connections, IP Hash)
- [ ] **실습**: Docker Compose로 FastAPI 3 인스턴스 + Nginx 구성
- [ ] **실습**: 로드밸런싱 상태에서 부하 테스트
- [ ] **측정**: 단일 인스턴스 RPS: ___ → 3 인스턴스 RPS: ___
- [ ] **확인**: 로그에서 요청 분산 확인

#### Day 20: 고가용성 패턴 정리
- [ ] **학습**: 서킷 브레이커 패턴 (왜 필요한가, 동작 원리)
- [ ] **학습**: Rate Limiting (Token Bucket, Sliding Window)
- [ ] **실습**: FastAPI에 Rate Limiting 미들웨어 추가
- [ ] **확인**: 제한 초과 시 429 응답 확인

#### 부하 테스트 마일스톤 체크
- [ ] Locust 테스트 결과로 캐싱 전후 수치 비교 가능
- [ ] 로드밸런싱 전후 수치 비교 가능
- [ ] 포트폴리오 소재 (그래프 + 수치) 확보

---

## Phase 3: 통합 + 면접 준비 (Day 21-30)

### 3.1 Kubernetes 기초 (Day 21-23)

#### Day 21-22: K8s 핵심 개념 + 실습
- [ ] **학습**: K8s 핵심 (Pod, Service, Deployment, ConfigMap, Namespace)
- [ ] **학습**: K8s vs Docker Compose 차이
- [ ] **실습**: Minikube 설치 + 기존 Docker 이미지를 Pod으로 실행
- [ ] **실습**: deployment.yaml, service.yaml 작성
- [ ] **확인**: kubectl get pods/services로 상태 확인

#### Day 23: MSA 패턴 복습
- [ ] **학습**: MSA 패턴 (서비스 간 통신, 이벤트 기반 아키텍처)
- [ ] **실습**: 기존 프로젝트를 MSA 관점에서 재설계 (문서화)
- [ ] **산출물**: 아키텍처 다이어그램 작성

---

### 3.2 포트폴리오 정리 (Day 24-26)

#### Day 24: 문서 1 - Redis 도입기
- [ ] 작성: 문제 인식 → 원인 분석 → 해결 전략 → 구현 → 결과 수치
- [ ] 스크린샷 첨부: Redis Monitor, 응답 시간 비교
- [ ] 코드 스니펫 + 아키텍처 다이어그램 포함

#### Day 25: 문서 2 - 부하 테스트 + 성능 개선
- [ ] 작성: 목표 → 측정 → 병목 식별 → 개선 → 결과 수치
- [ ] 스크린샷 첨부: Locust 대시보드 비교 그래프
- [ ] Docker Compose 아키텍처 다이어그램 포함

#### Day 26: 문서 3 - CI/CD 파이프라인 구축기
- [ ] 작성: 동기 → 설계 → 구현 → 결과 → 확장 계획
- [ ] 스크린샷 첨부: GitLab 파이프라인 UI
- [ ] .gitlab-ci.yml 핵심 코드 설명 포함

#### 포트폴리오 마일스톤 체크
- [ ] 문서 3편 완성 (노션 또는 블로그 업로드)
- [ ] 모든 문서에 수치 + 스크린샷 포함

---

### 3.3 면접 준비 (Day 27-30)

#### Day 27-28: 면접 스토리 준비
- [ ] 스토리 1: "측정하고 개선하는 엔지니어" (LangSmith 120s→40s)
- [ ] 스토리 2: "30일간 Redis/인프라 습득" (빠른 학습 증명)
- [ ] 스토리 3: "AI 교육 도메인 시너지" (온톨로지 + 지식 그래프)
- [ ] 예상 질문 5개 답변 준비 완료

#### Day 29: 기술 면접 대비
- [ ] 시스템 디자인 모의 연습 ("엘리스 실시간 코딩 환경 설계")
- [ ] 코딩 테스트 기본 복습

#### Day 30: 최종 점검 + 지원
- [ ] 포트폴리오 최종 검수
- [ ] 자기소개서 최종 점검
- [ ] 이키가이 선언문 숙지
- [ ] **지원서 제출**

---

## 수치 기록표

| 항목 | 개선 전 | 개선 후 | 배수 |
|------|--------|--------|------|
| API 응답 시간 (캐싱) | ___ms | ___ms | x___ |
| 동시접속 RPS (캐싱) | ___ | ___ | x___ |
| 동시접속 RPS (로드밸런싱) | ___ | ___ | x___ |
| DB 쿼리 시간 (인덱스) | ___ms | ___ms | x___ |
| 검색 쿼리 시간 (GIN) | ___ms | ___ms | x___ |

---

## 세션 로그

> 새 세션을 시작할 때 이 파일을 보여주면 이어서 진행할 수 있습니다.

| 날짜 | 진행 내용 | 다음 할 일 |
|------|----------|-----------|
| 2026-03-22 | fit-report + empowerment-plan 생성 | Phase 1 Day 1 시작 |
| | | |
