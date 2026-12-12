<div align=left>

#### 백엔드 개발자가 되기 위해 노력 중 · 요즘은 AI 코딩 에이전트 툴링을 만들고 있습니다

2024–2025년에는 Java/Spring 백엔드 팀 프로젝트에서 인증, 동시성 제어, WebSocket 실시간 통신, 배포 인프라(Docker·NGINX·Jenkins)를 맡았습니다.

2026년에는 Claude Code·Codex·OpenCode 같은 AI 코딩 에이전트를 위한 템플릿, 플러그인, 모니터링 도구를 만들고 있습니다.

최근 프로젝트에서는 구현 전에 의도와 설계(INTENT, ADR, 요구사항 문서)를 먼저 정리하고, 작업을 PR 단위로 쌓습니다.

- [Portfolio](https://five-pendulum-ae2.notion.site/11176a96a9d7807c8cd6e19207d02322?pvs=25)
- [Blog](https://velog.io/@rudeh1253/posts)

## Name
- Korean: 박경도
- English: Gyoungdo Park

## Tech stack
- **Languages**: Java, SQL, TypeScript, JavaScript, Python
- **Backend**: Spring Boot, Spring Security (JWT, OAuth2 Resource Server), Spring Data JPA, QueryDSL, MyBatis, Spring WebSocket (STOMP)
- **DB / Cache**: MySQL, Oracle, PostgreSQL, MongoDB, SQLite, Redis
- **Infra / CI**: Docker, Docker Compose, NGINX, Jenkins, GitHub Actions, AWS S3
- **Frontend**: React, Redux Toolkit, Vue 3, Preact
- **Others**: Node.js, Bun, Hono / JUnit 5, Mockito, Vitest

## 주요 프로젝트

### AI 코딩 에이전트 툴링 (2026, 개인)
개인 org [library-gdp](https://github.com/library-gdp)에서 단독으로 개발했습니다.

아래 네 프로젝트는 AI 에이전트(Claude)와 함께 개발했고, 모두 커밋의 과반에 `Co-Authored-By: Claude` trailer가 남아 있습니다.

#### [agentoscope](https://github.com/library-gdp/agentoscope) · 2026.10 ~ 2026.11
AI 코딩 에이전트의 에이전틱 루프(LLM Call·Tool Call)를 세션 로그에서 수집해, 토큰 사용량과 작업 시간을 Turn/Loop 단위로 시각화하는 로컬 모니터링 도구입니다. 현재는 OpenCode를 지원하고, Claude Code·Codex 플러그인은 설계 문서 단계입니다.
- Stack: TypeScript, Bun, Hono, Preact, SQLite, Valibot, GitHub Actions
- INTENT, 도메인 모델, ADR 13건으로 설계를 먼저 정리. 메모리 사용량을 기술 선택의 1순위 기준으로 삼아 ORM 없이 SQL을 직접 작성
- Main Server(Ingest/Query API, SQLite 저장), Client Adapter Daemon(Ack 확인과 지수 백오프 재시도 전송 큐), OpenCode Plugin(OpenCode DB event 테이블을 seq 기준으로 증분 수집), Preact 시각화, CI·릴리스 워크플로 구현 (PR 38개 머지)

#### [gdp-project-agent-template](https://github.com/library-gdp/gdp-project-agent-template) · 2026.10 ~ 2026.11
`.agent/`와 `AGENTS.md`를 원본으로 두고 Claude Code·Codex·OpenCode 설정 경로에 symlink를 만드는 에이전트 중립 프로젝트 템플릿입니다.
- Bash/PowerShell setup 스크립트: 대상 에이전트를 고르는 멀티 선택 TUI, 여러 번 실행해도 결과가 같은 링크 생성
- 보호 브랜치 목록에서 에이전트별 deny 규칙을 만들어 보호 브랜치 직접 push와 PR merge를 막는 guardrail
- Explore → Plan → Architecture → Implementation → Test → Review → Verification Gate → Report 8단계 Spec Driven Development(SDD) skill 묶음

#### [opencode-pattern-rule-plugin](https://github.com/library-gdp/opencode-pattern-rule-plugin) · 2026.11
Claude Code `.claude/rules`의 paths glob처럼, 에이전트가 특정 경로의 파일에 접근할 때만 해당 지침을 context에 넣는 OpenCode 플러그인입니다.
- Stack: TypeScript, Node.js, picomatch, Vitest
- read/edit/write/patch 도구와 bash `cat`/`head`에서 파일 경로를 뽑아 glob과 매칭하고, 같은 지침은 세션당 한 번만 주입
- Windows·Linux 절대 경로와 `~` 확장 매칭 지원, 모듈별 BDD 스타일 단위 테스트

#### [loop-using-paseo](https://github.com/library-gdp/loop-using-paseo) · 2026.09 ~ 2026.10
GitHub Issue를 주기적으로 폴링하고, Paseo SDK로 이슈별 worktree를 만들어 Claude Code·Codex 에이전트에게 작업을 맡기는 무인 이슈 처리 데몬입니다.
- Stack: TypeScript, Node.js, Octokit, TypeORM, PostgreSQL, Docker Compose
- Issue 소스 추상화와 폴링, AgentRunner 인터페이스(권한 요청이 오면 중단하고 실패로 기록, SIGTERM 시 이슈를 pending으로 복구), DB 기반 프롬프트 버전 관리
- 기능마다 직접 설계한 SDD 워크플로를 적용하고 산출물(PLAN, ARCHITECTURE, TEST_REPORT, REVIEW 등)을 남김

그 밖에 [call-my-name](https://github.com/library-gdp/call-my-name)(지원자 자료와 공개 채용공고로 한국어 자기소개서를 쓰는 Codex 플러그인, Skill 6개)과 [rdbms-helper-mcp](https://github.com/library-gdp/rdbms-helper-mcp)(ERD를 DB 그래프 JSON으로 바꾸는 OpenCode skill, 초기 단계)가 있습니다.

### 백엔드 프로젝트 (2023 ~ 2025)

#### [Air Intelligence 백엔드](https://github.com/Air-Intelligence/AIR_BE) · 2025.10 (2일) · 팀
NASA NO2 데이터를 바탕으로 대기질 위험 지역을 시각화하고 웹 푸시로 알리는 서비스의 백엔드입니다.
- Stack: Java 21, Spring Boot 3.5, MongoDB, Web Push(VAPID)
- 백엔드 애플리케이션 코드를 사실상 혼자 작성 (src 경로 커밋 68개 중 67개)
- 1시간 주기 스케줄러: NO2 값을 경고 단계별로 묶어 Convex Hull로 위험 지역 폴리곤을 만들고 MongoDB에 미리 계산해 저장, point-in-polygon으로 사용자 위치의 경고 단계를 판정해 웹 푸시 발송

#### [Metaspace](https://github.com/meta-metamong/meta-space) · 2025.01 ~ 2025.02 · 메타넷 교육과정 4인 팀, PM
스포츠·레크리에이션 시설 예약 서비스(Spring Boot + Vue)입니다.
- Stack: Java 17, Spring Boot 3.4, JPA + MyBatis, Oracle, Redis, WebSocket, Vue 3, Jenkins, NGINX
- 시설 도메인 백엔드·화면 주도(Kakao API로 주소→좌표 변환), WebSocket 실시간 알림, Redis로 안 읽은 알림 수 캐싱, Redis 기반 이메일 인증
- Jenkins 테스트 파이프라인(테스트용 Oracle·Redis 컨테이너), NGINX + Let's Encrypt HTTPS, Jacoco 커버리지 도입

#### [Health Friend 백엔드](https://github.com/team-HF/HF_backend) · 2024.09 ~ 2025.04 · 팀
운동 파트너 매칭 커뮤니티 서비스의 Spring Boot 백엔드입니다.
- Stack: Java 17, Spring Boot 3.3, Spring Security OAuth2 Resource Server, JPA, QueryDSL, MySQL, STOMP WebSocket, AWS S3, Docker, NGINX, Jenkins
- 레포 최다 기여(커밋 440개, PR 102개). 카카오·구글 로그인을 OAuth2 Resource Server 기반으로 재설계하고 리프레시 토큰 쿠키 발급·재발급 구현
- 매칭·리뷰·쿠폰·댓글 구현. AOP 어노테이션과 SERIALIZABLE 격리 수준으로 매칭 요청 동시성 문제를 해결하고 동시성 테스트 작성
- STOMP 채팅, Jenkins + Docker CI/CD 초기 구축, NGINX HTTPS와 요청 제한(10r/s)

#### [Project Noon](https://github.com/kuberMAPtes/noon-main-api-server) · 2024.05 ~ 2024.07 · 네이버 클라우드 캠프 데브옵스 7기 5인 팀
건물 단위로 소통하는 위치 기반 SNS입니다. ([API 서버](https://github.com/kuberMAPtes/noon-main-api-server) · [React 클라이언트](https://github.com/kuberMAPtes/noon-main-client-server))
- Stack: Java 17, Spring Boot 3.2, Spring Security, JWT, JPA, QueryDSL, MyBatis, MySQL, React 18, Redux Toolkit
- 팀 내 최다 커밋(API 서버 251개, 클라이언트 237개). Spring Security + JWT 인증, 카카오·구글 로그인, 어노테이션 기반 리소스 접근 제어 필터, AOP 검증·로깅 공통 모듈
- 장소(네이버 지도 지오코딩·지역 검색), 알림(SMS), 건물 위키 모듈, Swagger 도입. 클라이언트에서는 지도 화면, 통합 검색(무한 스크롤), 403 응답 시 토큰 재발급 로직 담당. 팀원용 [Git/GitHub 교육 자료](https://github.com/kuberMAPtes/study-docs) 작성

#### [ncamp-miniproject](https://github.com/ncamp-miniproject/ncamp-miniproject-backend) · 2024.02 ~ 2024.05 · 네이버 클라우드 캠프 개인 미니프로젝트
Servlet/JSP로 만든 레거시 쇼핑몰을 Spring Boot REST API 서버로 단계별 리팩토링했습니다.
- JSTL → MyBatis/Spring → AOP 트랜잭션 → Spring MVC → RESTful API → jQuery/Ajax·Bootstrap → Spring Boot 2.7, 단계마다 브랜치로 기록
- Spring Security + JWT(access/refresh), Oracle → PostgreSQL 이전, [React + TypeScript 프런트엔드](https://github.com/ncamp-miniproject/ncamp-miniproject-frontend)도 단독 작성

#### [webmapia](https://github.com/rudeh1253/webmapia) · 2023.06 ~ 2023.10, 2024.07 ~ 2024.10 리팩토링 · 개인
채팅으로 진행하는 웹 마피아 게임입니다. 서버와 클라이언트를 혼자 만들었습니다(커밋 484개).
- Stack: Java 17, Spring Boot, Spring WebSocket(STOMP), JPA, MySQL, Spring Security, React, TypeScript, Redux Toolkit
- v1: STOMP 게임 서버(직업 15종, 밤 스킬, 투표, 타이머)와 React+TS 클라이언트 구현, 동시성 테스트 작성
- v2: 이슈 19개·PR 29개로 리팩토링. 모듈 분리, 인메모리 저장소 → JPA/MySQL 전환, Spring Security 인증, Swagger 문서화

### 그 밖의 작업
- [zto-onboarding](https://github.com/code-zero-to-one/zto-onboarding) (2025.07): 코딩 스터디 플랫폼 팀의 신규 백엔드 합류자용 리팩토링 과제 레포를 구성해 공개
- [iHangbot](https://github.com/gyueunnim/iHangbot-front-proto) (2023.05 ~ 06): 아이 대상 음성 챗봇 앱의 React Native 프론트엔드. 프론트엔드 2인 중 1인으로 녹음·STT/TTS를 채팅에 적용하고, 리포트 화면에 감정·관심사 분석 데이터 연동
- 우아한테크코스 6기 프리코스 4개 미션 수행 (2023.10 ~ 11, 예: [크리스마스 프로모션](https://github.com/rudeh1253/java-christmas-6-rudeh1253))
- [java-crawler-web](https://github.com/rudeh1253/java-crawler-web) (2022.12 ~ 2023.01): 추상 클래스를 상속해 확장하는 멀티스레드 Java 웹 크롤러 라이브러리

## 관심사
- AI 코딩 에이전트 하네스: 규칙·skill·guardrail을 에이전트에 상관없이 한곳에서 관리하기, 에이전트의 토큰·시간 사용 관측하기
- Spec Driven Development: 에이전트와 일할 때 계획·설계·테스트·리뷰 산출물을 남기는 워크플로
- 관심 주제: Apache Kafka, Domain Driven Design, Computer Networking ([강의·교재 노트](https://github.com/rudeh1253/learning-computer-science))

## Self-study
### [CS Study](https://github.com/rudeh1253/cs-study)<br>
This repo contains homeworks, codes, etc. from my study for computer science.
과목별 결과물은 브랜치에 있습니다: MIT [6.005 Software Construction](https://github.com/rudeh1253/cs-study/tree/6.005) · [6.006 Introduction to Algorithms](https://github.com/rudeh1253/cs-study/tree/6.006) · [6.01 Intro to EECS I](https://github.com/rudeh1253/cs-study/tree/6.01) · [18.02 다변수 미적분학](https://github.com/rudeh1253/cs-study/tree/18.02), CMU [15-445 Database Systems](https://github.com/rudeh1253/cs-study/tree/cmu-15445-database), [Modern C++ for Computer Vision](https://github.com/rudeh1253/cs-study/tree/moderncpp)

### 그 밖의 학습 기록
- [learning-computer-science](https://github.com/rudeh1253/learning-computer-science): Northwestern CS-340 컴퓨터 네트워킹 강의와 Kurose 교재 노트
- [boj-alg](https://github.com/rudeh1253/boj-alg): 백준·프로그래머스 풀이 (BaekjoonHub 자동 업로드)
- [data-structure-prac](https://github.com/rudeh1253/data-structure-prac): C로 직접 구현한 기본 자료구조

## Main sources for study
- [MIT OCW](https://ocw.mit.edu/)
- [OSSU](https://github.com/ossu/computer-science)
- [Udemy](https://www.udemy.com/)
- [Coursera](https://www.coursera.org/)
- [Inflearn](https://www.inflearn.com/)

</div>
