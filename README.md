# MARS

**투자 원칙을 정하고, 그 원칙이 주문 전에 어떻게 적용되는지 확인하는 모의 자동매매 서비스입니다.** 국내주식과 금 ETF를 대상으로 규칙 기반 신호와 LSTM 예측을 살펴보고, 주문 후보가 한도와 위험 검사를 통과하는지 대시보드에서 확인할 수 있습니다.

[화면 사용법](#화면-사용법) · [바로 실행하기](#바로-실행하기) · [소스 빌드와 테스트](#소스-빌드와-테스트) · [실험 결과](#실험-결과) · [보고서와 문서](#보고서와-문서)

## 프로젝트 목적

자동매매를 평가하려면 후보 종목의 선정 근거, 적용된 투자 원칙, 주문이 보류되거나 차단된 이유를 함께 볼 수 있어야 합니다. MARS는 이 과정을 학습하는 사람과 자신이 세운 규칙을 모의 환경에서 점검하려는 사람을 위해 만들었습니다.

- **신호를 확인합니다.** 가격과 거래량으로 계산한 규칙 기반 신호와 LSTM 예측을 모델 평가에서 비교합니다.
- **주문 전에 원칙을 적용합니다.** 보유 비중, 일 손실, 주문 한도 등을 설정하면 RiskEngine이 주문 후보를 검사합니다.
- **같은 구간에서 조건을 바꿔 비교합니다.** 백테스트에서 비용 반영 수익률, 최대 낙폭, 거래 수와 차단 결과를 확인합니다. 실행 후에는 주문 내역과 학습일지에 판단 근거를 남길 수 있습니다.

```mermaid
flowchart LR
    A["시세 · 거래량"] --> B["규칙 신호 · LSTM 예측"]
    B --> C["투자 원칙 · RiskEngine"]
    C --> D["주문 검토 · KIS 모의투자"]
    D --> E["대사 · 학습일지"]
    B --> F["모델 평가 · 백테스트"]
    G["뉴스 · 공시"] --> H["금융 Agent"]
```

## 화면 사용법

| 화면 | 확인할 내용 |
| --- | --- |
| **내 원칙** | 보유 비중, 손실 한도, 주문 조건을 설정합니다. FULL에서는 자동운용에 적용할 원칙을 활성화합니다. |
| **전략 검증** | 모델 비교에서 규칙 신호와 LSTM의 평가 결과를 봅니다. 백테스트 리포트에서 Baseline, Guide, Strict의 거래 차이를 확인합니다. |
| **주문 검토·자동운용** | 주문 후보와 위험 검사 사유를 봅니다. FULL의 계좌 설정에서는 KIS 모의계좌와 자동운용의 준비 상태를 확인합니다. |
| **금융 Agent·학습일지** | 공시·뉴스 등의 근거를 살펴보고 자신의 판단을 기록합니다. 외부 모델로 답변을 생성하는 기능은 제공자 설정이 필요합니다. |

| 전략 검증 | 자동운용 |
| --- | --- |
| ![백테스트 리포트 화면](docs/readme-media/backtest.png) | ![자동운용 설정 화면](docs/readme-media/automation.png) |

## 바로 실행하기

| 실행 방식 | 필요한 환경 | 확인할 수 있는 것 |
| --- | --- | --- |
| **DEMO** | Docker와 Docker Compose | 계좌·API 키 없이 예시 데이터로 화면을 체험합니다. |
| **FULL 기본 실행** | Docker와 Compose·Buildx, Python 3, OpenSSL | Spring API, 대시보드, PostgreSQL과 Redis를 띄워 전체 흐름을 점검합니다. |
| **FULL KIS 모의투자** | FULL 환경, KIS 모의계좌 및 모의주문 인증 | 계좌 연결, 모의주문과 체결·잔고 대사를 확인합니다. |

아래 명령은 저장소 루트에서 실행합니다. Windows에서 FULL을 소스로 실행할 때는 Docker Desktop의 Ubuntu WSL 통합을 켜고 Ubuntu 홈에 저장소를 복제합니다. `docker version`에서 서버 정보가 표시되는지 먼저 확인합니다.

```bash
git clone https://github.com/robinhood0107/Capstone-AI-Trading-Coach.git
cd Capstone-AI-Trading-Coach
```

### DEMO

```bash
docker compose -f deploy/p1/compose.demo-local.yml up -d --wait
curl -fsS http://localhost:3001/healthz
```

응답 상태가 `ok`이면 `http://localhost:3001`에서 **로그인**을 눌러 방문자 세션을 만듭니다. 3001 포트가 사용 중이면 기동 명령 앞에 `MARS_DEMO_PORT=13001`을 붙이고 브라우저와 헬스 체크의 포트도 바꿉니다.

```bash
docker compose -f deploy/p1/compose.demo-local.yml logs --tail=50 web
docker compose -f deploy/p1/compose.demo-local.yml down
```

수정한 소스로 DEMO 이미지를 빌드해 확인할 때는 다음 명령을 사용합니다.

```bash
docker buildx build --platform linux/amd64 --load -f workspaces/mars-demo/Dockerfile -t mars-demo:local .
MARS_DEMO_IMAGE=mars-demo:local MARS_DEMO_PORT=13001 \
  docker compose -p mars-demo-from-source -f deploy/p1/compose.demo-local.yml up -d --wait --pull never
curl -fsS http://localhost:13001/healthz
```

로컬 빌드는 13001 포트와 별도 Compose 프로젝트를 사용합니다. 종료할 때는 같은 프로젝트를 지정합니다.

```bash
docker compose -p mars-demo-from-source -f deploy/p1/compose.demo-local.yml down
```

### FULL

```bash
./capstone doctor
./capstone up
./capstone smoke
```

| 확인할 곳 | 주소 또는 방법 |
| --- | --- |
| 대시보드 | `CAPSTONE_UP=PASS` 이후 `http://127.0.0.1:3000` |
| 로컬 운영자 로그인 | ID `demo-user`. 기본 비밀번호 파일은 `deploy/p1/.state-app/secrets/demo-user.password`이며 첫 기동의 `P1_LOGIN_PASSWORD_FILES` 첫 경로와 같습니다. |
| API 사용법 | `http://127.0.0.1:18080/swagger-ui.html` |
| 상태, 로그, 종료 | `./capstone status`, `./capstone logs`, `./capstone down` |

`CAPSTONE_SMOKE=PASS`로 로컬 로그인, API 상태, 합성 작업 검사를 확인합니다. `./capstone doctor`는 도구 설치와 Compose 설정을 검사합니다.

기본 실행은 외부 계좌 연결 없이 동작합니다. 로컬 CLI에서 KIS 모의투자를 사용하려면 `./capstone mock configure`로 모의계좌와 키를 등록하고 `./capstone mock doctor`로 연결 준비 상태를 확인합니다. 검증 영수증을 준비한 뒤 거래일 인증 시간에 `./capstone mock certify --symbol 005930 --quantity 1`을 수동 실행합니다. 이 인증은 KIS 모의주문을 전송합니다. 인증이 끝나면 `./capstone up --mock`을 실행합니다. 계좌 연결 확인은 잔고를 조회하는 단계입니다. 자동운용을 시작하기 전에 활성 투자 원칙과 계좌의 준비 상태를 확인합니다.

서버에서 릴리스 이미지를 사용하는 경우 [FULL 릴리스](https://github.com/robinhood0107/Capstone-AI-Trading-Coach/releases)의 Compose 자산을 받습니다. 이미지 고정, 데이터 볼륨, 인증서와 비밀 파일의 설정은 [FULL 운영 안내](deploy/p1/portainer/README.md)를 따릅니다. [DEMO 운영 안내](deploy/p1/portainer/README-demo.md)

## 소스 빌드와 테스트

| 부분 | 도구 | 버전 관리 |
| --- | --- | --- |
| Spring API | JDK 25, Kotlin, Spring Boot 4.1, Gradle Wrapper | Spring Boot와 개별 BOM으로 버전 범위를 맞추고 `gradle.lockfile`에 실제 선택 버전을 기록합니다. Wrapper는 Gradle 배포 파일의 SHA-256을 검사합니다. |
| Python 서비스 | Python 3.12, uv | 루트와 서비스별 `pyproject.toml`·`uv.lock`을 사용합니다. CI와 아래 명령은 잠금 파일을 기준으로 실행합니다. |
| 대시보드·DEMO | 로컬 확인은 Node.js 24, npm, Next.js. 배포 컨테이너는 Node.js 22 | 각 작업공간의 `package-lock.json`에서 `npm ci`로 설치합니다. |
| 컨테이너 | Docker Buildx, Docker Compose | FULL 운영에는 릴리스에서 제공하는 digest 고정 Compose를 사용합니다. DEMO Dockerfile은 `node:22-bookworm-slim`의 이미지 digest를 고정하고 Debian 보안 패키지를 설치합니다. |

기존 PostgreSQL 볼륨에서 Spring API를 단독 실행하려면 [Decision Platform 개발 안내](workspaces/decision-platform/README.md)에 따라 `.env`를 준비합니다. 기존 DB에 애플리케이션 역할을 먼저 만든 뒤 Flyway 마이그레이션을 적용합니다.

```bash
docker compose --env-file .env -f infra/docker-compose.infra.yml run --rm role-bootstrap
cd workspaces/decision-platform/spring-api
./gradlew bootRun
```

KIS 모의 체결 관측을 적재하는 `decision_fill_writer`의 초기 계약은 `V6/V9/V14`에 정의되며 현재 권한은 API 명세서에 정리되어 있습니다.

Spring API를 빌드하고 테스트합니다. 컨테이너 기반 통합 테스트에는 Docker 엔진이 필요합니다. Spring–Python 연동 테스트에 필요한 `uv`를 PATH에서 실행할 수 있는지 확인합니다.

```bash
cd workspaces/decision-platform/spring-api
./gradlew ktlintCheck test bootJar verifySecurityDependencyVersions
```

저장소 루트에서 계약 테스트를 실행하고, Python 서비스 디렉터리에서 해당 서비스의 테스트를 실행합니다.

```bash
uv run --frozen python -m unittest discover -s contracts/tests
cd workspaces/decision-platform/python-services
uv run --frozen pytest -q
```

Return Engine의 모델·산출물 테스트는 저장소 루트에서 아래 경로로 이동해 실행합니다.

```bash
cd workspaces/return-engine
uv run --frozen pytest -q
```

대시보드와 DEMO의 잠금 설치, 타입 검사, 테스트를 확인합니다. 각 블록은 저장소 루트 기준입니다.

```bash
cd workspaces/experience-dashboard
npm ci
npm run typecheck
npm test
npm run build
```

```bash
cd workspaces/mars-demo
npm ci
npm run typecheck
npm test
npm run build
```

[개발 참여와 CI 안내](CONTRIBUTING.md) · [보안 정책](SECURITY.md)

## 실험 결과

| 평가 | 확인한 결과 |
| --- | --- |
| 13거래세션 오프라인 재생 | 31종목, 왕복 거래비용 0.35% 조건입니다. Strict는 원칙을 위반한 주문 후보 2건을 차단했습니다. 최대 낙폭은 Baseline 0.9046%, Guide 0.4023%, Strict 0.3614%였습니다. |
| LSTM 워크포워드 평가 | 모델 RMSE는 0.027346이고 0 예측 기준선의 RMSE는 0.026245입니다. 운용 경로는 규칙과 RiskEngine을 중심으로 구성했습니다. |

13세션 결과는 같은 입력을 사용한 모의 재생에서 측정했습니다. DEMO 화면은 별도의 예시 데이터로 기능을 보여줍니다. [백테스트 조건과 지표](docs/금융공학_공식_및_자동매매_로직_설명서.md) · [장기 모델 평가 방법](workspaces/decision-platform/research/p1-return-profit-verification/reports/profit-verification.md)

## 저장소와 팀

| 경로 | 담당 |
| --- | --- |
| [Return Engine](workspaces/return-engine) | 신호·모델 평가·백테스트 산출물 |
| [Spring API](workspaces/decision-platform/spring-api) | 인증, 투자 원칙, 위험 검사, 주문 상태와 API |
| [Python 서비스](workspaces/decision-platform/python-services) | 시장 데이터, 모델 처리, KIS 모의투자 어댑터 |
| [Experience Dashboard](workspaces/experience-dashboard) · [DEMO](workspaces/mars-demo) | FULL 화면과 독립 체험 환경 |
| [계약](contracts) · [배포](deploy/p1) | OpenAPI, JSON Schema, 서비스 간 규격과 Compose |

| 팀원 | 역할 | 학교 제출본 참여 후기 요약 |
| --- | --- | --- |
| 박종진 | PM, Decision Platform | 투자 원칙을 주문에 반영하는 데 집중했고 핵심 흐름을 먼저 완성하는 법을 배웠습니다. |
| 조민수 | Return Engine | 모듈을 통합하면서 전체 구조와 함께 입력·출력 형식을 미리 정하는 것이 중요하다는 점을 배웠습니다. |
| 박재영 | Experience Dashboard | OpenAPI 계약 덕분에 화면을 먼저 개발했습니다. 통합하면서 실제 상태값과 예외 흐름에 맞춰 인터페이스를 조정했습니다. |

[학교 제출본 참여 후기](https://github.com/pnucse-capstone2026/capstone-2026-team-33#72-팀원-별-참여-후기)

## 보고서와 문서

- 공개용 보고서 PDF — [착수](docs/01.보고서/01.착수보고서.pdf) · [중간](docs/01.보고서/02.중간보고서.pdf) · [최종](docs/01.보고서/03.최종보고서.pdf)
- [발표자료](docs/03.발표자료/발표자료.pptx) · [프로젝트 명세서](docs/최종_프로젝트_명세서.md) · [API 명세서](docs/API_명세서.md)
- [금융공학 및 자동매매 로직](docs/금융공학_공식_및_자동매매_로직_설명서.md) · [GNU AGPL-3.0](LICENSE)
