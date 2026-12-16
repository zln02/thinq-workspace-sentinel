# IoT 가전 제어 시제품 — ThinQ Workspace Sentinel

> **요양병원에서 언제 공기청정기를 가동할지 판단하는 IoT 시제품입니다.**
> 지역 감염병 유행 신호와 병실 센서 값을 함께 봅니다. 최종 시연에서는 코웨이 공기청정기 한 종류가 자동으로 작동하고 원래 상태로 돌아가는 과정을 확인했습니다.

<p>
  <img alt="Award" src="https://img.shields.io/badge/🏆_LG전자_DX_SCHOOL_5기-DX_장려상-A50034">
  <img alt="Python" src="https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white">
  <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-0.111-009688?logo=fastapi&logoColor=white">
  <img alt="Next.js" src="https://img.shields.io/badge/Next.js-14-000000?logo=nextdotjs&logoColor=white">
  <img alt="TimescaleDB" src="https://img.shields.io/badge/TimescaleDB-PostgreSQL-336791?logo=postgresql&logoColor=white">
  <img alt="Arduino" src="https://img.shields.io/badge/Arduino-MH--Z19C-00979D?logo=arduino&logoColor=white">
  <img alt="tests" src="https://img.shields.io/badge/tests-74%20passed-success">
  <img alt="License" src="https://img.shields.io/badge/License-MIT-green">
</p>

> 🏆 **LG전자 DX SCHOOL 5기 최종 통합 프로젝트 — DX 장려상 수상.**
> LG전자가 주관하는 K-디지털 트레이닝 부트캠프(고용노동부·한국표준협회 지원 / 약 6개월·1,000시간)의 최종 과제로, **LG전자 현직자가 출제한 실제 과제**를 3단계(BX→CX→DX)로 수행했습니다. 수료증은 LG전자가 발행하며, 우수팀에 상장이 수여됩니다.

<!-- TL;DR (English) -->
**TL;DR** — *Space Sentinel* is a five-person team prototype for nursing hospitals. It combines regional signals (wastewater RNA, search trends and pharmacy sales) with room sensors (CO₂, temperature, humidity, particulate matter and occupancy) to estimate risk across five levels using the Wells–Riley model. A two-stage controller waits for a measured CO₂ rise before activating an appliance. The team demonstrated activation and recovery on **one Coway air purifier model**. LG ThinQ and SmartThings integration was limited to API code. The project won the **Encouragement Prize** at LG Electronics DX SCHOOL (5th cohort). The team used FastAPI, Next.js 14, TimescaleDB and a Raspberry Pi bridge, with 74 backend tests and CI.

---

## 👀 쉽게 말하면

| | |
|:--|:--|
| **문제** | 지역에 감염병이 유행한다는 경보만으로는 어느 병실에서 언제 가전을 켜야 할지 알기 어렵습니다. |
| **설계** | 외부 경보가 오면 일단 대기하고, 병실의 이산화탄소 농도가 기준 이상으로 오르면 가전을 켭니다. 카메라는 영상을 저장하지 않고 사람 수만 셉니다. |
| **박진영 담당** | 5인 팀의 팀장으로서 문제 정의, 기술 설계, 발표를 맡았습니다. |
| **제어 구현** | 백엔드 팀원이 대기와 작동을 구분하는 **두 단계 제어 코드**를 구현했습니다. |
| **시연 범위** | **코웨이 공기청정기 한 종류**의 자동 작동과 원래 상태로의 복귀를 시연했습니다. LG ThinQ와 SmartThings는 연동 코드까지 작성했습니다. |
| **팀 성과** | LG전자 DX SCHOOL 5기 최종 프로젝트 **DX 장려상** · 6주 · 백엔드 테스트 74개 |

---

## 팀이 만든 시제품과 설계 자료

팀은 병동에서 가전이 불필요하게 작동하는 상황을 줄이기 위해 지역 경보와 병실 측정값을 구분했습니다. 아래는 브랜드 기획과 사용자 조사부터 시제품 구현·배포까지 각 단계에서 팀이 만든 자료입니다.

| 단계 | 핵심 산출물 | 포트폴리오 문서 |
|---|---|---|
| 🎨 **BX** 브랜드 경험 | 네이밍·슬로건, 5단계 위험 컬러 시스템, 발표덱 디자인 시스템, 부스 홍보영상(v13) | **[01_BX_브랜드경험](docs/portfolio/01_BX_브랜드경험.md)** |
| 💚 **CX** 고객 경험 | 페르소나 4종, 75,633건 LDA 시장검증, 고객여정 맵, 역할별 UX, 감염예방관리료 ROI | **[02_CX_고객경험](docs/portfolio/02_CX_고객경험.md)** |
| ⚙️ **DX** 기술·배포 | Wells-Riley PoI 엔진, 2단계 상태기계, 실제 가전 연동, TimescaleDB, CI/CD, AWS EC2 배포 | **[03_DX_기술과배포](docs/portfolio/03_DX_기술과배포.md)** |

---

## 한눈에 보기

지역 경보와 병실 센서 값은 서로 다른 역할을 합니다.

1. **지역 경보** — 질병관리청 하수 RNA(KOWAS), 네이버 검색 추이(DataLab), 약국 일반의약품 판매 신호를 읽어 제어기가 대기(armed) 상태로 전환할 때 사용합니다.
2. **병실 측정** — 이산화탄소 농도, 온습도, 미세먼지, 실내 인원 수를 측정하고 Wells-Riley 모델로 위험도를 5단계로 나눕니다.
3. **기기 작동과 복귀** — 대기 상태에서 이산화탄소 농도가 기준 이상으로 오르면 공기청정기를 작동시키고, 수치가 회복되면 작동을 멈춥니다.

| 관제 대시보드 | 시연 화면 |
|---|---|
| <img src="docs/설계서/img/screen_admin.png" width="420"> | <img src="docs/설계서/img/screen_demo.png" width="420"> |

> **라이브 데모**: 최종 배포는 AWS EC2(서울, systemd + nginx)였으며 대회 종료 후 비활성화(아카이브)되었습니다. 데모 영상·시연 대본·발표덱은 `docs/발표/` 및 `ad-video/`에 있으며, 재기동은 요청 시 가능합니다.

---

## 문제 (CX)

| 페르소나 | 페인 포인트 |
|---|---|
| **감염관리간호사(ICN)** | 야간 1인 근무, 병동 전체를 눈으로 감시 — 초기 확산을 놓침 |
| **병원장/시설장** | 집단감염 발생 시 영업손실 + 적정성평가 등급 하락 + 행정처분 |
| **보호자(가족)** | 병원 내부 감염 상황을 알 길이 없어 불안 |
| **요양보호사** | 야간 근무 중 "지금 뭘 해야 하는지" 판단 기준 부재 |

팀이 다룬 문제는 **지역 유행 신호를 병실별 환경 관리에 어떻게 활용할지**였습니다.
→ 시장 검증: 네이버 78,087건 크롤 → **75,633건 LDA 토픽모델링**, 감염·안전 토픽 84% 일치 ([CX 문서](docs/portfolio/02_CX_고객경험.md) 참조)

---

## 솔루션 · 핵심 기능

1. **감염병 조기경보** — 하수 RNA, 검색 추이, 일반의약품 판매로 구성된 외부 신호를 읽어 병실 센서 값과 함께 사용
2. **실시간 병동 관제** — 5단계 위험도(MONITOR→CAUTION→ALERT→HIGH_RISK→CRITICAL) 히트맵, 공기질·온습도·재실 인원
3. **가전 자동 제어** — 공기청정기·에어컨·환기·가습·제습·보일러·로봇청소기·스타일러 등 8종을 설계에 포함했습니다. **실제 기기로 확인한 대상은 코웨이 공기청정기(IoCare) 1종**입니다. 삼성 에어컨은 SmartThings API 연동 코드까지 작성했습니다.
4. **스마트 방역 프로토콜** — 8종 병원체별 Wells-Riley 파라미터(quanta·목표 온습도·ACH) 기반 대응 플랜
5. **보호자 안심 앱(PWA)** — 실시간 안전 점수·알림으로 가족 안심
6. **규제 증빙 자동화** — 9개 국내 법령 매핑 + 적정성평가/감염예방관리료 증빙 자동 로깅

---

## 아키텍처 (DX)

```mermaid
flowchart LR
    subgraph EDGE["🔌 엣지 · IoT"]
        direction TB
        ARD["Arduino<br/>MH-Z19C · DHT11<br/><i>CO₂ · 온습도</i>"]
        CAM["YOLO 카메라<br/>재실 카운팅<br/><i>프레임 미저장</i>"]
        RPI["Raspberry Pi 브리지<br/><i>시리얼 ↔ HTTP</i>"]
        ARD -->|serial| RPI
    end

    subgraph EXT["🌐 외부 역학 신호 · read-only"]
        SIG["KOWAS 하수 RNA<br/>DataLab 검색추이<br/>OTC 약국판매"]
    end

    subgraph CORE["⚙️ 백엔드 · FastAPI"]
        direction TB
        POI["Wells-Riley PoI 엔진<br/>→ 5단계 위험도"]
        FSM["2단계 상태기계<br/>armed → active → recover"]
        DB[("TimescaleDB<br/>하이퍼테이블·보존정책")]
        SSE(["SSE 라이브 푸시"])
        POI --> FSM
        FSM --> DB
        FSM --> SSE
    end

    subgraph ACT["🏠 가전 제어"]
        COWAY["Coway IoCare · 실기기 시연"]
        ST["Samsung SmartThings · API 연동 코드"]
    end

    subgraph UI["🖥️ 프론트 · 관측"]
        direction TB
        DASH["Next.js 대시보드<br/><i>간호사·시설·병원장</i>"]
        PWA["보호자 PWA"]
        GRAF["Grafana"]
    end

    RPI ==> POI
    CAM ==> POI
    SIG -.boost.-> FSM
    FSM ==> ACT
    SSE ==> DASH
    SSE ==> PWA
    DB --> GRAF

    classDef edge fill:#E8F4FD,stroke:#3B82F6,color:#1E3A5F;
    classDef ext fill:#FEF3C7,stroke:#D97706,color:#5C3A00;
    classDef core fill:#DCFCE7,stroke:#16A34A,color:#14532D;
    classDef act fill:#F3E8FF,stroke:#9333EA,color:#4C1D6B;
    classDef ui fill:#FFE4E6,stroke:#E11D48,color:#7A0024;
    class ARD,CAM,RPI edge;
    class SIG ext;
    class POI,FSM,DB,SSE core;
    class COWAY,ST act;
    class DASH,PWA,GRAF ui;
```

> 외부 경보만 들어오면 제어기는 대기(armed)합니다. 대기 중 병실 이산화탄소 농도가 설정한 기준 이상으로 오르면 작동(active) 단계로 넘어갑니다.

<p align="center"><img src="docs/architecture/system_architecture.png" width="720" alt="시스템 아키텍처"></p>

> 📐 상세 아키텍처/ERD (발표용): [시스템 아키텍처](docs/발표/deck_site/시스템%20아키텍처.png) · [ERD](docs/발표/deck_site/ERD2.png)

- **데이터 모델**: TimescaleDB 하이퍼테이블(센서·PoI 결과·가전 액션·알림), 10년 보존 + 자동 다운샘플링, 멀티테넌트(UUID)
- **graceful degradation**: Redis·외부 UIS DB·실제 하드웨어 모두 optional — 센서 단독으로도 완결 동작
- 자세한 내용·ERD: **[DX 기술·배포 문서](docs/portfolio/03_DX_기술과배포.md)** · [ERD](docs/발표/deck_site/ERD2.png)

---

## 기술 스택

| 영역 | 기술 |
|---|---|
| **백엔드** | Python 3.12, FastAPI, asyncpg, Pydantic v2, SSE |
| **데이터** | PostgreSQL + TimescaleDB (하이퍼테이블·압축·보존정책) |
| **프론트엔드** | Next.js 14 (App Router), React 18, TypeScript, Tailwind CSS |
| **엣지/IoT** | Arduino(MH-Z19C·DHT11), Raspberry Pi 시리얼 브리지, YOLOv8n 재실 카운팅 |
| **가전 연동** | Coway IoCare(`cowayaio`), Samsung SmartThings REST API |
| **인프라** | Docker Compose(7 서비스), Prometheus + Grafana, GitHub Actions CI, AWS EC2(서울, systemd + nginx, 아카이브) |
| **모델** | Wells-Riley(Rudnick-Milton) PoI, Edwards 2024 비정상상태 확장 |

---

## 핵심 엔지니어링 하이라이트

### 1. Wells-Riley 감염확률(PoI) 모델 — 실제 물리 계산
재호흡 분율 `f = (CO₂_in − CO₂_outdoor) / 38000` 으로 감염확률 `P = 1 − exp(−f·(I/n)·q·t)` 를 산정.
병원체별 quanta(best/typical/worst) 테이블과 Kim et al. 2025 임계값으로 5단계 분류. 정상·비정상(transient) 상태 모두 지원.
👉 [`pipeline/simulator/rebreathed.py`](pipeline/simulator/rebreathed.py)

### 2. 2단계 제어 상태기계 — 오작동 방지 설계
- **Stage 1 (armed)**: 외부경보 또는 센서 tier≥ALERT 시 무장 + **베이스라인 CO₂ 재고정**(이미 높은 CO₂의 오발화 방지)
- **Stage 2 (active)**: armed 상태에서 **실제 CO₂ 서지**(베이스라인 +300ppm & 700ppm 지속) 확인 시에만 가전 작동
- **recover**: CO₂ 회복 3초 지속 시 OFF + 15초 재무장 억제(잔류 신호 고스트 방지)
👉 [`backend/api/sensor.py`](backend/api/sensor.py)

### 3. 실제 하드웨어 통합 (mock 아님)
**Coway IoCare 실기기 제어**(시연에서 TURBO 자동 가동 확인)와 Samsung SmartThings 에어컨 REST API 연동, Arduino MH-Z19C NDIR(체크섬 검증)·DHT11, USB 핫플러그 안전 재연결, YOLO 재실 카운팅(프레임 미저장·정수 카운트만 전송 — 프라이버시 우선).
> **시연 범위** — 코웨이 공기청정기 한 종류에서 외부 경보 수신, 병실 센서 값 확인, 기기 작동과 자동 복귀를 시연했습니다. 다른 가전의 실제 작동은 검증하지 않았습니다.

### 4. 시계열 데이터 설계
TimescaleDB 하이퍼테이블 + BRIN 인덱스 + 압축/보존 정책, 멀티테넌트 UUID, soft-delete, JSONB 확장 메타데이터.

---

## 데이터 · 검증

| 항목 | 내용 |
|---|---|
| **시장 검증** | 네이버 78,087건 직접 크롤 → **75,633건 LDA 토픽모델링**, 감염·안전 토픽 84% 일치 |
| **임상 근거** | 핵심 주장 14개 피어리뷰 대조 팩트체크 — **검증 9 / 정정 5 / 허위 0** (과장 방지) |
| **비즈니스 ROI** | 감염예방관리료 등급제(2024 개정) 연계 — 200병상 기준 연 5~8억 매출 가산, **회수 12개월 이내** |
| **법규 준수** | 의료법·감염병예방법·산업안전보건법 등 **9개 법령 매핑** + 증빙 자동화 |
| **부하 검증** | 캐시 스탬피드 수정으로 p95 9757ms → 1113ms 개선 (상세: [DX 문서](docs/portfolio/03_DX_기술과배포.md)) |

> 정직성 원칙: "환경 개입은 **기전(mechanism) 수준**에서 피어리뷰 근거가 있으나 요양병원 **결과 RCT는 부재**" — 감염률 X% 감소 같은 과대주장을 배제하고 *근거 기반 환경 + 증빙 생성*으로 포지셔닝.

---

## 빠른 시작

전제: Docker Desktop · Node 20 · Python 3.12

```bash
# 1. 클론
git clone https://github.com/zln02/thinq-workspace-sentinel.git
cd thinq-workspace-sentinel

# 2. 환경 변수 (예시값 그대로 로컬 docker용)
cp .env.example .env

# 3. 백엔드 스택 부팅 (DB + Redis + API)
docker compose -f infra/docker-compose.dev.yml up -d
curl http://localhost:8003/health      # → {"status":"ok"}

# 4. 프론트엔드 (별도 터미널)
cd frontend && npm install && npm run dev
# → http://localhost:3000
```

### API 둘러보기

```bash
curl http://127.0.0.1:8003/api/v1/pathogens          # 병원체 8종(사망률 가중)
curl http://127.0.0.1:8003/api/v1/devices            # 가전 8종(요양 우선순위)
curl http://127.0.0.1:8003/api/v1/legal              # 법령 9개
curl -X POST http://127.0.0.1:8003/api/v1/simulate \
  -H 'Content-Type: application/json' \
  -d '{"scenario":"winter_influenza","minutes":120}' # 시뮬레이션(CRITICAL→MONITOR 자동전환)
```

FastAPI 자동 문서: `http://127.0.0.1:8003/docs`

> **보안 참고**: 상태 변경(가전 제어·관리자) 엔드포인트는 기본 **fail-closed** — `SENTINEL_API_KEY`/`ADMIN_CONTROL_PW` 미설정 시 거부됩니다. 데모는 `SENTINEL_DEMO=1`로 명시 활성화. (읽기 전용 엔드포인트는 공개)

---

## 테스트 & CI

```bash
python -m pytest tests/ -v        # 백엔드 단위/통합 테스트 — 74 passed
```

- **CI** (`.github/workflows/ci.yml`): Ruff 린트 + pytest + 5종 시나리오 스모크 + `.env` 커밋 차단(secret-scan)
- 백엔드 핵심 로직(PoI·tier·quanta·auth·control·external boost) 단위 테스트 + 보안 fail-closed 테스트 포함.
- 정직 고지: 프론트엔드 자동 테스트는 아직 미비(로드맵에 명시).

---

## 시뮬레이션 시나리오

아래 초기·최종 감염 확률(PoI)은 시나리오별로 모델이 계산한 값입니다. 실제 병동의 감염률 변화는 측정하지 않았습니다.

| 시나리오 | 계절 | 병원체 | 초기 PoI | 최종 PoI | 적용 액션 |
|---|---|---|---|---|---|
| winter_influenza | 겨울 | 인플루엔자 | 30.2% | 0.5% | 4 |
| spring_tb | 봄 | 결핵 | 30.2% | 0.1% | 2 |
| summer_norovirus | 여름 | 노로 | 30.2% | 0.01% | 5 |
| autumn_covid | 가을 | COVID-19 | 30.2% | 0.2% | 3 |
| heatwave_norovirus_double | 여름 | 폭염×노로 | 30.2% | 0.02% | 5 |

---

## UIS 연계 (외부 역학 신호)

Sentinel은 별도 프로젝트 **urban-immune-system(UIS)** 의 데이터베이스에서 지역 경보 신호를 읽습니다. 이 신호와 병실 센서 값을 함께 사용해 가전을 작동할 시점을 정합니다.

| 구분 | UIS (지역 경보) | **Sentinel (병실 제어)** |
|---|---|---|
| 데이터 | KOWAS 하수 RNA · DataLab 검색 · OTC 판매 | 병실 CO₂·온습도·PM·YOLO 재실 **실측** |
| 출력 | 지역 유행 조기경보 신호 | Wells-Riley PoI 5단계 위험도 + **실제 가전 제어** |
| 처리 방식 | 규칙에 따라 지역 경보 점수 산출 | 병실 센서 값에 따라 기기 작동과 복귀 제어 |

> UIS에서는 규칙으로 계산한 경보 점수를 대체 기준과 비교했습니다. 그 결과는 Sentinel의 예측 성능을 나타내지 않습니다. UIS에서 비교용으로 시험한 XGBoost 모델도 Sentinel에는 연결하지 않았습니다.

---

## 로드맵 (PoC → 제품)

- [x] **보안 1차 하드닝** — admin 기본비번 제거(fail-closed), 제어 엔드포인트 인증 강제, 데모 탈출구(`SENTINEL_DEMO`)
- [x] **테스트 확충** — 프론트 Jest/RTL 15개 추가(CI 반영) · 백엔드 74개 (e2e·커버리지 확대는 후속)
- [x] **배포 자동화** — `deploy.yml` AWS EC2 SSH 배포 워크플로(workflow_dispatch) 구현
- [ ] **지역 경보 예측 모델 연동 검토** — 향후 모델을 연결할 경우 실제 관측 자료를 기준으로 예측 성능을 별도 평가
- [ ] **파일럿 MOU** — 요양병원 1곳 무상 파일럿으로 실데이터·ICN 검증 확보

---

## 팀 & 프로젝트 정보

**LG전자 DX SCHOOL 5기 최종 통합 프로젝트** · 팀 **5분 대기조 (5기 DX 5팀)** · **🏆 DX 장려상 수상**

| 역할 | 담당 |
|---|---|
| 팀장 (문제 정의·기술 설계·발표) | 박진영 [@zln02](https://github.com/zln02) |
| Backend (FastAPI·SSE·스마트 프로토콜·두 단계 가전 제어 구현) | 박진 [@Parkjin0821](https://github.com/Parkjin0821) |
| Frontend (Next.js PWA·대시보드) | 윤재영 |
| DevOps / QA (인프라·CI·마이그레이션) | 정욱현 |
| Strategy / Design (CX·BX·발표) | 조근범 |

**포트폴리오 문서**: [팀원 가이드](docs/portfolio/00_팀원_포트폴리오_가이드.md) · [BX 브랜드경험](docs/portfolio/01_BX_브랜드경험.md) · [CX 고객경험](docs/portfolio/02_CX_고객경험.md) · [DX 기술과배포](docs/portfolio/03_DX_기술과배포.md)
**기타 문서**: 설계서·ERD([`docs/설계서/`](docs/설계서/)) · 법규 매트릭스([`docs/legal/`](docs/legal/)) · 비즈니스 모델([`docs/business/`](docs/business/)) · 검증 리포트([`docs/test/`](docs/test/)) · 발표/시연([`docs/발표/`](docs/발표/)) · 팀 온보딩([`docs/dev/팀_온보딩_README.md`](docs/dev/팀_온보딩_README.md))

---

## 학술 · 법적 근거

Rudnick & Milton (2003) 재호흡 CO₂ 모델 · Edwards (2024) 비정상상태 확장 · Kim et al. (2025) 5단계 임계값 · REHVA COVID-19 가이드 · Escombe (2007) UVGI · Lowen (2007) 습도-인플루엔자 · 질병관리청 지침.
보안/개인정보: 시크릿은 `.env`(git ignored), 카메라는 영상 미저장·정수 카운트만 전송, 입소자 PII는 `anonymized_id`(SHA-256) — ISMS-P 지향.

## 라이선스

MIT License. 폰트(NotoSansKR, OFL) 외 일부 대용량 산출물(영상 원본·중간 프레임)은 저장소에서 제외되어 있습니다.
