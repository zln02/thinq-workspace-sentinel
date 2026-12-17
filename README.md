# IoT 가전 제어 시제품 — ThinQ Workspace Sentinel

요양병원에 지역 유행 경보가 들어왔을 때, **어느 병실에서 언제 가전을 켜야 할까요?** 팀은 경보가 오면 일단 대기하고, 병실의 이산화탄소 농도가 기준 이상으로 오를 때만 기기를 작동시키는 시제품을 만들었습니다.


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

**5인 팀 · LG전자 DX SCHOOL 5기 DX 장려상**　팀장은 문제 정의와 기술 설계, 발표를 맡았습니다. 두 단계로 가전을 제어하는 코드는 백엔드 팀원이 구현했습니다.

[관제 화면](#한눈에-보기) · [센서와 제어 코드](backend/api/sensor.py) · [로컬 실행](#빠른-시작) · [시뮬레이션 결과](#시뮬레이션-시나리오)

> 실제 시연에서는 코웨이 공기청정기 한 종류가 자동으로 작동하고 원래 상태로 돌아가는 것을 확인했습니다. 대회용 서버는 종료했습니다. 아래 감염 확률은 시뮬레이션 값이며 병동에서 관찰한 효과는 측정하지 않았습니다.

---

## 👀 쉽게 말하면

| 확인할 내용 | 범위 |
|:--|:--|
| **대기** | 외부 경보가 들어오면 당시 병실의 이산화탄소 농도를 기준값으로 기록합니다. |
| **작동** | 외부 경보 중 기준 대비 농도 상승폭과 실내 위험 단계가 조건을 충족하고 재가동 제한이 풀리면 작동합니다. |
| **복귀** | 농도가 회복되면 작동을 멈추고 잠시 재작동을 막습니다. |
| **실내 인원 수** | 카메라로 사람 수를 집계하고 영상은 저장하지 않습니다. |
| **가전 연동 범위** | 코웨이 공기청정기는 실기기로 시연했습니다. LG ThinQ와 SmartThings는 API 연동 코드까지 작성했습니다. |
| **개발 범위** | 6주간 시제품을 만들었고 백엔드 테스트 74개를 기록했습니다. |

---

## 팀이 만든 시제품과 설계 자료

LG전자가 주관한 K-디지털 트레이닝 과정에서 현직자가 제시한 과제를 브랜드 경험(BX), 고객 경험(CX), 기술 구현(DX) 세 단계로 진행했습니다. 아래 자료는 팀의 공동 산출물입니다.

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
3. **기기 작동과 복귀** — 외부 경보와 실내 측정값을 함께 확인해 작동합니다. 센서값이 회복되면 멈춥니다.

| 관제 대시보드 | 시연 화면 |
|---|---|
| <img src="docs/설계서/img/screen_admin.png" width="420"> | <img src="docs/설계서/img/screen_demo.png" width="420"> |

> **시연 자료**　서울 리전의 AWS EC2에 systemd와 nginx로 배포했습니다. 현재는 시연 당시의 영상·대본·발표 자료를 `docs/발표/`와 `ad-video/`에서 볼 수 있습니다.

---

## 문제 (CX)

| 사용자 유형 | 기획 과정에서 가정한 어려움 |
|---|---|
| **감염관리간호사(ICN)** | 야간 1인 근무, 병동 전체를 눈으로 감시 — 초기 확산을 놓침 |
| **병원장/시설장** | 집단감염 발생 시 영업손실 + 적정성평가 등급 하락 + 행정처분 |
| **보호자(가족)** | 병원 내부 감염 상황을 알 길이 없어 불안 |
| **요양보호사** | 야간 근무 중 "지금 뭘 해야 하는지" 판단 기준 부재 |

팀은 병실마다 측정값이 다를 때 관리자가 무엇을 먼저 점검해야 하는지에 초점을 맞췄습니다.
네이버에서 수집한 글 78,087건 중 75,633건을 주제별로 분석했습니다. 감염·안전 주제의 일치율은 [CX 문서](docs/portfolio/02_CX_고객경험.md)에 정리했습니다.

---

## 솔루션 · 핵심 기능

1. **감염병 조기경보** — 하수 RNA, 검색 추이, 일반의약품 판매로 구성된 외부 신호를 읽어 병실 센서 값과 함께 사용
2. **실시간 병동 관제** — 5단계 위험도(MONITOR→CAUTION→ALERT→HIGH_RISK→CRITICAL) 히트맵, 공기질·온습도·재실 인원
3. **가전 자동 제어** — 공기청정기·에어컨·환기·가습·제습·보일러·로봇청소기·스타일러 등 8종을 설계에 포함했습니다. **실제 기기로 확인한 대상은 코웨이 공기청정기(IoCare) 1종**입니다. 삼성 에어컨은 SmartThings API 연동 코드까지 작성했습니다.
4. **스마트 방역 프로토콜** — 8종 병원체별 Wells-Riley 파라미터(quanta·목표 온습도·ACH) 기반 대응 플랜
5. **보호자용 앱(PWA)** — 위험 점수와 알림을 표시하는 화면
6. **증빙 자료 기록** — 국내 법령 9개와 관련된 항목을 정리하고 적정성 평가·감염예방관리료 검토용 기록을 생성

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

> 자동 제어 시 외부 경보가 오면 대기합니다. 농도 변화량과 실내 위험 단계를 확인해 작동하며, 복귀 여부는 센서 측정값으로 판단합니다. 시연에서는 공기청정기가 이산화탄소를 낮추는 효과를 측정하지 않았습니다.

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
- **대기(armed)** · 외부 경보가 시작되면 해당 병실의 이산화탄소 농도를 기준값으로 잡습니다.
- **작동(active)** · 외부 경보 중 이산화탄소 농도가 기준보다 300ppm 이상 높고, 실내 위험 단계가 ALERT 이상이며, 재가동 제한이 풀린 경우에 작동합니다.
- **복귀** · 센서값이 회복 조건을 3초간 유지하면 멈추고 15초 동안 재가동을 제한합니다.
[기기 작동과 복귀를 판단하는 팀원의 구현](backend/api/sensor.py#L426-L487)

### 3. 실제 하드웨어 통합 (mock 아님)
**Coway IoCare 실기기 제어**(시연에서 TURBO 자동 가동 확인)와 Samsung SmartThings 에어컨 REST API 연동, Arduino MH-Z19C NDIR(체크섬 검증)·DHT11, USB 핫플러그 안전 재연결, YOLO 재실 카운팅(프레임 미저장·정수 카운트만 전송 — 프라이버시 우선).
> **시연 범위** — 코웨이 공기청정기 한 종류에서 외부 경보 수신, 병실 센서 값 확인, 기기 작동과 자동 복귀를 시연했습니다. 다른 가전의 실제 작동은 검증하지 않았습니다.

### 4. 시계열 데이터 설계
TimescaleDB 하이퍼테이블 + BRIN 인덱스 + 압축/보존 정책, 멀티테넌트 UUID, soft-delete, JSONB 확장 메타데이터.

---

## 데이터 · 검증

| 항목 | 내용 |
|---|---|
| **시장 조사** | 네이버 글 78,087건 중 75,633건을 LDA로 분석했습니다. 감염·안전 주제의 일치율은 팀 분석 기준 84%입니다. |
| **문헌 검토** | 핵심 주장 14개를 논문과 대조해 9개를 확인하고 5개를 정정했습니다. |
| **사업성 추정** | 2024년 개정 감염예방관리료 등급제와 200병상을 가정한 팀의 시나리오에서 연간 가산액은 5~8억 원, 투자비 회수 기간은 12개월 이내로 추정했습니다. 실제 매출은 측정하지 않았습니다. |
| **법령 검토** | 의료법·감염병예방법·산업안전보건법 등 법령 9개와 증빙 항목을 연결했습니다. 법규 준수 여부에 대한 별도 인증은 제시하지 않습니다. |
| **부하 검증** | 캐시 스탬피드 수정으로 p95 9757ms → 1113ms 개선 (상세: [DX 문서](docs/portfolio/03_DX_기술과배포.md)) |

> 문헌 검토는 환경을 조절하는 원리를 살펴본 것입니다. 요양병원에서 환자의 감염률이 바뀌었는지 확인하는 무작위 대조시험은 진행하지 않았습니다.

---

## 빠른 시작

Docker Desktop, Node 20, Python 3.12를 준비합니다. 먼저 API 상태를 확인한 뒤 아래 예제로 시뮬레이션을 실행할 수 있습니다.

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
- 프론트엔드 테스트 15개를 CI에 추가했습니다. 전체 사용자 흐름을 점검하는 테스트와 범위 확대는 남은 과제입니다.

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
- [ ] **병원 현장 검증** — 요양병원 한 곳과 무상 시범 운영을 협의해 실제 데이터와 감염관리간호사 의견을 확인하는 것이 목표입니다.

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

**In English** · This five-person prototype combines regional signals with room sensors. We demonstrated activation and recovery on one Coway air purifier. LG ThinQ and SmartThings integration stopped at the API layer. The simulation results do not establish an effect on infection rates.

## 학술 · 법적 근거

Rudnick & Milton (2003) 재호흡 CO₂ 모델 · Edwards (2024) 비정상상태 확장 · Kim et al. (2025) 5단계 임계값 · REHVA COVID-19 가이드 · Escombe (2007) UVGI · Lowen (2007) 습도-인플루엔자 · 질병관리청 지침.
보안/개인정보: 시크릿은 `.env`(git ignored), 카메라는 영상 미저장·정수 카운트만 전송, 입소자 PII는 `anonymized_id`(SHA-256) — ISMS-P 지향.

## 라이선스

MIT License. 폰트(NotoSansKR, OFL) 외 일부 대용량 산출물(영상 원본·중간 프레임)은 저장소에서 제외되어 있습니다.
