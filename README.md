## 박윤후 · Park Yunhu <sub><img src="./cat-v2.svg?v=2" width="67" /></sub>

**AI Engineer (신입)** — 불확실한 AI 결과를 검증 가능한 시스템으로 바꿉니다  
[Portfolio](https://park-yunhu-portfolio.vercel.app) · [byunhu35@gmail.com](mailto:byunhu35@gmail.com)

LLM Agent·RAG부터 실제 서비스 배포까지 직접 만듭니다. 모델이 그럴듯하게 답하는 데서 멈추지 않고, 틀릴 수 있는 조건을 먼저 찾아 제품 규칙으로 고정합니다.

`LLM Agent` `MCP` `RAG` `근거 검증` `평가·측정` `Python` `FastAPI` `TypeScript` `Next.js`

---

## 대표 프로젝트

| 프로젝트 | 무엇을 하나요 | 핵심 근거 | 스택 |
|---|---|---|---|
| [**여행더치**](https://github.com/YunhuPark/smart-travel-calc) | 메모와 영수증 사진을 AI가 읽어 해외여행 지출을 정산하는 앱 | 개인 개발 · [Google Play 출시](https://play.google.com/store/apps/details?id=com.yunhu.traveldutch) · 환율 자동 변환 | Next.js · TypeScript · Gemini |
| [**회부심**](https://busan-hoe-reports.busan-hoe-worker.workers.dev/) | 부산 횟집의 회 값에 상차림비·주차비까지 더한 예상 총액을 보여주는 서비스 | 팀 프로젝트 · 라이브 운영 중 · 모르는 금액은 0원으로 치지 않고 "미확인"으로 표시 | Cloudflare Workers · D1 · PWA |
| [**Topic AI**](https://github.com/YunhuPark/topic-ai) | Notion·Slack·Drive·GitHub·GitLab을 한 번에 찾는 사내 검색 도우미 | 이스트소프트 OJT 팀 최종 결과물 · 사용자별 원본 권한 확인 · OpenAI↔Ollama 전환 | FastAPI · LangChain · SQLite · React |
| [**DevOrch**](https://github.com/YunhuPark/devorch) | AI가 고친 코드를 리뷰·테스트·사람 승인 뒤에만 반영하는 MCP 서버 | 개인 개발 · 실제 결함 12개 중 5개 탐지, 한계까지 공개 | Python · MCP · Docker |
| [**Tactile UI**](https://github.com/YunhuPark/tactile-ui) | AI가 만든 밋밋한 모바일 화면에 움직임과 손맛을 더하는 오픈소스 | 개인 개발 · [npm 배포](https://www.npmjs.com/package/tactile-ui) · 모션 49종 · [라이브 데모](https://tactile-ui-gules.vercel.app) | Flutter · React Native · Next.js |

## 더 만든 것

| 프로젝트 | 무엇을 하나요 | 핵심 근거 |
|---|---|---|
| [**Shorts Studio**](https://github.com/YunhuPark/shorts-studio) | 이야기 한 편을 그림·목소리·자막이 있는 세로 영상으로 만드는 제작 도구 | 장면마다 사람이 확인하고 고치는 대시보드 |
| [**Algo Pipeline**](https://github.com/YunhuPark/algo-pipeline) | 출처와 이어진 주장만 카드뉴스로 만드는 자동화 도구 | 규칙 검증 → AI 검토 → 게시 · 자동 게시 기본 OFF |
| [**Medi-Matrix**](https://github.com/YunhuPark/Medi-Matrix) | 의료영상과 생체신호로 필요한 자원을 정리해 병원 후보를 찾는 비임상 연구 프로토타입 | PhysioNet 2019 GRU, Test AUROC 0.7946 · [공개 데모](https://medi-matrix.vercel.app) |
| [**Golden-Time**](https://github.com/YunhuPark/golden-time) | 지금 갈 수 있는 응급실을 가용 병상과 이동시간으로 찾는 웹앱 | E-Gen 실시간 병상 · [라이브](https://golden-time.vercel.app) |
| [**K-OSS Directory**](https://github.com/YunhuPark/k-oss-directory) | 실무에 쓸 오픈소스를 라이선스·한국어 문서 기준으로 고르는 목록 | 저장소 1,300개 이상 · 매일 자동 갱신 · [라이브](https://k-oss-directory.pages.dev) |
| [**ClipLab**](https://github.com/YunhuPark/yt-growth-coach) | 긴 영상에서 쇼츠 구간을 고르고 무음·군말을 자르는 편집 도우미 | 영상 자르기와 음성 인식은 내 컴퓨터에서 처리 · Whisper · FFmpeg |

**데이터 분석·연구**

- [**Medical Insight Lab**](https://github.com/YunhuPark/Medical_Insight_Lab) — 의료 유튜브 3,713개 영상으로 "공포 제목이 조회수를 높이는가"를 검증. 단순 비교 → PSM(약 0.65배) → 고정효과 → DiD
- [**IMST-Mamba**](https://github.com/YunhuPark/IMST-Mamba) — 측정하지 않은 시간을 정보로 쓰는 패혈증 예측 모델. 전체에서는 Transformer보다 낮고, 오래 입원한 환자에서는 더 높았던 결과까지 공개
- [**TOUR-GAP**](https://github.com/YunhuPark/tour-gap) — 강원 18개 시군의 숙박 수요와 실제 체류를 비교한 관광 진단. 2026 한국관광 데이터랩 활용 경진대회 출품

<details>
<summary><b>프로젝트 동작 구조 보기</b></summary>

### DevOrch — 승인 없이는 반영되지 않는 흐름

```mermaid
flowchart LR
    A["작업 분석<br>위험도"] --> B["구현<br>(커밋 금지)"]
    B --> C["독립 리뷰"]
    C -->|NOT_READY| B
    C -->|READY| D["테스트<br>(임시 worktree)"]
    D --> E{"사람 승인<br>필요?"}
    E -->|LOW·MEDIUM| G["새 브랜치<br>커밋"]
    E -->|HIGH·CRITICAL| F["devorch<br>approve"]
    F --> G
    G --> H["서명된<br>감사 로그"]
```

### Algo Pipeline — 근거에 연결된 주장만 게시

```mermaid
flowchart LR
    A["뉴스 수집"] --> B["대기열<br>출처 검증"]
    B --> C["주장<br>나누기"]
    C --> D["규칙<br>검증"]
    D --> E["AI<br>검토"]
    E --> F["카드<br>제작"]
    F --> G["게시 시도<br>기록"]
    G --> H["Instagram<br>게시"]
    D -.->|근거 없음| X["차단"]
    E -.->|검토 실패| X
```

### Topic AI — 사내 지식 통합 검색

```mermaid
flowchart LR
    UI["React (Vite)"] -->|fetch| API["FastAPI"]
    API --> DB[("SQLite<br>로컬 벡터 저장소")]
    API --> LLM["llm_backend<br>OpenAI 또는 Ollama"]
    subgraph 오프라인 배치 적재
        C["커넥터<br>Notion·Slack·Drive·GitHub·GitLab"] --> R["rag_pipeline.py"] --> DB
    end
```

</details>

---

## 기술

- **AI** — LLM Agent · MCP · RAG(LangChain) · 프롬프트·평가 설계 · Anthropic / OpenAI / Gemini / Ollama
- **Backend** — Python · FastAPI · SQLite · Cloudflare Workers · OAuth · Docker · GitHub Actions
- **Frontend** — TypeScript · React · Next.js · Three.js / WebGL · Flutter · React Native
- **Data** — PyTorch · scikit-learn · statsmodels · PSM · DiD

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?logo=react&logoColor=black)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?logo=langchain&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?logo=githubactions&logoColor=white)

## GitHub 활동

<p align="center">
  <img width="49%" src="./profile-summary-card-output/tokyonight/0-profile-details.svg" />
  <img width="24.5%" src="./profile-summary-card-output/tokyonight/3-stats.svg" />
  <img width="24.5%" src="./profile-summary-card-output/tokyonight/1-repos-per-language.svg" />
</p>

### Activity overview

![Activity Overview](./assets/activity-overview.svg)

### 기여한 프로젝트

다른 분이 연 저장소에 커밋하거나 PR을 보낸 기록이다. 숫자는 2026-12-30 GitHub 기준이다.

| 저장소 | 무엇을 하나요 | 나의 기여 | 언어 |
|---|---|---|---|
| [**LLM-Academy/llm-03-p2-team05**](https://github.com/LLM-Academy/llm-03-p2-team05) | 부산취업짝꿍 — 유학생이 모국어로 경험을 말하면 맞는 부산 공고를 찾고, 그 공고에 맞는 한국어 지원 서류를 근거와 함께 만들어 주는 AI 에이전트 | 저장소 최다 커밋 35건 · 머지된 PR 30건 | JavaScript |
| [**20240807-YR/Amore-Crm-Explainable-Agent**](https://github.com/20240807-YR/Amore-Crm-Explainable-Agent) | 아모레퍼시픽 CRM 추천 결과를 결정적 파이프라인으로 계산하고, LLM은 그 결과를 해석·설명만 하는 에이전트 | 커밋 3건 | Python |
| [**Callijisu/youth-policy-recommender**](https://github.com/Callijisu/youth-policy-recommender) | 나이·지역·소득·고용 상태에 맞는 청년 정책자금을 5개 에이전트가 협업해 추천하고 GPT-4가 설명하는 시스템 | 저장소 최다 커밋 5건 · 데이터 자동 갱신·마감 정책 필터·17개 지역 추가 | Python |
| [**ayj9665-wq/EST_Mareungil_21**](https://github.com/ayj9665-wq/EST_Mareungil_21) | 침수 상황에서 지금 위험한지, 지금 무엇을 해야 하는지 한 화면에 보여 주는 모바일 웹 MVP | 커밋 9건 · 머지된 PR 2건 (대피 경로·우회 판정) | Python |
| [**fugus14-droid/LeafLogStudio**](https://github.com/fugus14-droid/LeafLogStudio) | 잎 병해를 사진으로 기록하고 시간순으로 비교하는 Flutter 웹 앱과 FastAPI 백엔드 | 저장소 최다 커밋 9건 · 머지된 PR 2건 (화면 개편·모델 교체) | JavaScript |

언어는 GitHub이 집계한 저장소 대표 언어 기준이다(LeafLogStudio는 Flutter 웹 빌드 결과물이 잡혀 JavaScript로 집계된다).

## 원칙

근거 없는 출력은 통과시키지 않는다 · 불확실하면 결론 대신 보류한다 · 수치와 한계를 함께 공개한다
