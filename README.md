# 병실 공기 관리 시제품 (ThinQ Workspace Sentinel)

지역에 유행 경보가 와도 바로 켜지 않습니다. **병실 이산화탄소가 실제로 오를 때만 공기청정기를 켜고, 회복되면 스스로 끄는** 시제품입니다.

LG전자 DX School 5기에서 5인 팀이 6주 동안 만들어 **DX 장려상**을 받았습니다. (2026년 5월~6월)

[과정을 화면으로 보기](https://zln02.github.io/#sentinel) · [실행하기](#실행하기) · [BX](docs/portfolio/01_BX_브랜드경험.md) · [CX](docs/portfolio/02_CX_고객경험.md) · [DX](docs/portfolio/03_DX_기술과배포.md)

<p>
  <img src="docs/portfolio/poster.webp" height="215" alt="LG전자 DX School 5기">
  <img src="docs/설계서/img/screen_admin.png" height="215" alt="병실마다 이산화탄소, 미세먼지, 온습도와 위험 단계를 보여 주는 관제 화면">
</p>

> 시연 서버는 운영을 마쳤습니다. 실제로 켜고 끈 기기는 코웨이 공기청정기 한 종류입니다. 감염이 줄었는지는 재지 않았습니다.

## 어떻게 만들었나

| 단계 | 한 일 | 정한 것 | 담당 |
| --- | --- | --- | --- |
| **BX** 왜 이 일을 하나 | 스마트 병원과 공기 관리를 다룬 글 14,194건 중 지역 경보와 잇는 이야기는 많아야 4건 | 퍼진 뒤의 격리가 아니라 퍼지기 전을 맡는다 | 문제 정의 박진영, 이름과 디자인 팀원 D |
| **CX** 누가 무엇이 불편한가 | 네이버 글 75,633건을 다섯 주제로 묶음 | 간호사, 시설 관리자, 병원장, 보호자 화면을 따로 만든다 | 팀 |
| **DX** 무엇을 어떻게 만드나 | 센서 → 위험 단계 → 공기청정기 → 원래 상태로 | 경보와 병실 공기, 둘 다 맞을 때만 켠다 | 설계 박진영, [제어 코드](backend/api/sensor.py) 팀원 A |
| **AX** AI를 어떻게 확인하나 | AI는 글 묶기와 사람 수 세기에만 씀 | 위험은 [논문의 공식](pipeline/simulator/rebreathed.py)으로 계산하고, 가장 위험한 단계는 사람이 승인한다 | 팀 |

## 고른 것과 버린 것

| 고른 것 | 버린 것 | 이유 |
| --- | --- | --- |
| 병실 공기까지 보고 켜기 | 경보가 오면 바로 켜기 | 지역 경보만으로는 우리 병실 공기를 알 수 없다 |
| 있던 값을 먼저 쓰고 뒤에서 새로 받기 | 새 값이 올 때까지 기다리기 | 요청이 몰리면 응답이 9.8초까지 늦어졌다 |
| 사람 수만 보내기 | 카메라 영상 저장 | 환자가 찍힌 영상은 남기지 않아야 한다 · [코드](tools/occupancy_cam.py) |

## 달라진 것

| 무엇 | 결과 | 근거 |
| --- | --- | --- |
| 실제 공기청정기 | 센서값에 따라 **스스로 켜지고 꺼짐** | [시연 정리](docs/발표/시연_정리_시각화_작동_근거.md) |
| 요청 50개가 몰렸을 때 응답 | 9.8초 → **1.1초**, 실패 14건 → 0건 | [시험 기록](docs/test/부하테스트_결과.md) |
| 발표에 쓴 효과 문장 14개 | 논문과 맞춰 보고 **5개를 고침** | [확인 기록](docs/발표/임상근거_검증_2026-06-22.md) |
| 자동 시험 | 서버 74개, 화면 15개 | [`tests/`](tests/) |

## 고칠 점

- [ ] **“종사자 글의 84%가 부정적”이라는 발표 숫자는 근거로 쓸 수 없습니다.** 글을 찾은 [검색어](scripts/cx/keywords.py) 9개에 모두 ‘힘들다’, ‘번아웃’ 같은 [부정 낱말](scripts/cx/lexicon.py)이 들어 있어 비율이 높게 나왔습니다. 검색어를 중립적인 말로 바꿔 다시 모아야 합니다.
- [ ] **기기 8종 중 1종만 실물로 시연했습니다.** LG ThinQ와 삼성 SmartThings는 연결 코드까지만 있습니다.
- [ ] **실제 병동에서 시험하지 못했습니다.** 한 곳에서 먼저 써 보고 간호사의 의견을 들어야 합니다.
- [ ] 화면에 쓴 Next.js 14는 새 보안 수정이 나오지 않는 판입니다. 다시 공개하려면 16으로 올려야 합니다.

## 실행하기

Docker, Node 20, Python 3.12가 필요합니다.

```bash
cp .env.example .env
docker compose -f infra/docker-compose.dev.yml up -d
curl http://localhost:8003/health          # {"status":"ok"}

cd frontend && npm install && npm run dev  # http://localhost:3000
```

기기 없이 계산만 해 보려면 아래처럼 합니다. 결과는 공식으로 계산한 값이며 실제 감염률이 아닙니다.

```bash
curl -X POST http://127.0.0.1:8003/api/v1/simulate \
  -H 'Content-Type: application/json' \
  -d '{"scenario":"winter_influenza","minutes":120}'
```

시험은 `python -m pytest tests`와 `cd frontend && npm test`로 돌립니다. 기기를 움직이는 주소는 비밀번호(`SENTINEL_API_KEY`)를 정하지 않으면 거부합니다.

## 어디에 무엇이 있나

| 폴더 | 내용 |
| --- | --- |
| [`backend/`](backend/) | FastAPI 서버, 위험 단계와 기기 제어 |
| [`pipeline/`](pipeline/) | 위험 계산 공식 |
| [`frontend/`](frontend/) | 네 사람의 화면 (Next.js) |
| [`rpi/`](rpi/), [`tools/`](tools/) | 센서와 카메라 연결 |
| [`scripts/cx/`](scripts/cx/) | 글 모으기와 주제 분석 |
| [`docs/README_자세한기록.md`](docs/README_자세한기록.md) | 구성도, 기술 목록, 시뮬레이션 표, 참고 논문 |

## 팀 5분 대기조

| 이름 | 맡은 일 |
| --- | --- |
| **박진영** | **팀장. 문제 정의, 기술 설계, 발표** |
| 팀원 A | 서버, 두 단계 제어 코드 |
| 팀원 B | 화면 |
| 팀원 C | 배포와 시험 환경 |
| 팀원 D | 브랜드와 고객 경험, 발표 자료 |

[MIT](LICENSE)
