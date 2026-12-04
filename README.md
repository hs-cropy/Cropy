# Cropy

**AI 기반 농작물 병해충 진단 및 스마트 방제 지원 플랫폼**

문서 기준일 2026-12-04 · 앱 선언 버전 1.0.0 · Author: 김헌영

## 팀 소개

**크래파스** — 2026학년도 모바일시스템응용프로젝트(산학협력프로젝트) N분반 3팀, 산학협력 기업 마음AI

| 이름 | 역할 | 맡은 일 |
| --- | --- | --- |
| 김헌영 | 팀장 · PM · 모델 | 기획·화면 디자인, CNN 병해 진단 모델, 기능 선택 모델(Qwen·분류기), 백엔드 API, 문서 |
| 고명준 | 카메라 · 음성 | 디자인 시스템·카메라 촬영 화면, TTS 음성 안내, 운영 서버(Lightsail) 배포·자동 배포 |
| 김민서 | 프론트엔드 | 음성 모드 UI, 진단 예외·이력 화면, 스플래시, 휴대폰 시연 영상 |
| 이서하 | 디바이스 · 인프라 | DB·사진 백업·복원, TTS 서버 연동, 휴대폰 음성 낭독 수정 |
| 박성호 | 백엔드 | 음성 답변 핸들러·기능 호출 파서, 진단 안내 API, Orange Pi 5 Plus 단말 탑재·실측 |

## 프로젝트 소개

고추·무·배추는 국내 노지에서 많이 기르는 작물이지만, 병이 생겼을 때 농가가 바로 물어볼 곳이 마땅치 않습니다. 고령 농업인에게는 작은 글씨와 여러 단계의 조작이 어렵고, 밭에서는 모바일 데이터가 잘 터지지 않습니다. Cropy는 **"밭에서 인터넷 없이 찍고, 말로 묻고, 듣는다"** 를 목표로 한 농작물 병해 진단 서비스입니다.

- **사진 진단:** 잎 사진을 찍으면 ResNet50 CNN이 고추·무·배추 병해 6종 + 정상 3종 + 판별 불가(10클래스)를 분류하고, 병 설명·원인·예방법·등록 농약 정보를 보여 줍니다.
- **재촬영 유도:** 사진만으로 헷갈리는 두 병이 접전이면 두 병을 가르는 부위(잎 뒷면 등)를 한 번 더 찍게 해 결과를 다시 확정합니다.
- **음성 질문:** "등록된 농약 알려 줘"처럼 말로 물으면 STT(SenseVoice) → 기능 선택 모델 → 답변 핸들러 → TTS(MeloTTS)로 소리 내어 답합니다.
- **오프라인:** 휴대폰 브라우저 안에서 서버 없이 진단·음성 질문을 처리하는 오프라인 화면(PWA)을 제공합니다.
- **단말:** 같은 기능을 Orange Pi 5 Plus(RK3588) 독립 단말에 올려 호출어 → 촬영 → 진단 → 음성 답변을 보드 단독으로 완주했습니다.

1단계는 휴대폰 웹앱 + 운영 서버(AWS Lightsail), 2단계는 Orange Pi 단말 이전으로 진행했습니다.

## 개발 문서 6종

최종 제출본(2026-12-03 갱신, 기준 코드 `develop` `cc6c910`)입니다.

| # | 문서 | 내용 |
| --- | --- | --- |
| 01 | [요구사항 정의서](docs/deliverables/01_요구사항_정의서.pdf) | 프로젝트 개요, 페르소나, 기능·비기능 요구사항 |
| 02 | [아키텍처 설계서](docs/deliverables/02_아키텍처_설계서.pdf) | 시스템 구성, 웹·서버·단말 구조, 데이터 흐름 |
| 03 | [모델 설계 및 최적화 문서](docs/deliverables/03_모델_설계_및_최적화_문서.pdf) | CNN 진단 모델, 기능 선택 모델(Qwen·분류기), STT, 양자화 |
| 04 | [API 및 인터페이스 정의서](docs/deliverables/04_API_및_인터페이스_정의서.pdf) | REST API, 음성·기능 호출 인터페이스 |
| 05 | [테스트 계획서 및 결과 보고서](docs/deliverables/05_테스트_계획서_및_결과_보고서.pdf) | 테스트 계획, 자동 테스트·현장 테스트 결과, 결함 |
| 06 | [배포 및 통합 가이드](docs/deliverables/06_배포_및_통합_가이드.pdf) | 운영 서버·시연용 노트북·Orange Pi 단말 배포 |

## 관련 저장소

| 저장소 | 내용 |
| --- | --- |
| [hs-cropy/Cropy](https://github.com/hs-cropy/Cropy) | 서비스 전체 코드(웹앱·백엔드·모델·음성·단말)와 개발 문서 6종 — 이 저장소 |
| [hs-cropy/qwen_cnn](https://github.com/hs-cropy/qwen_cnn) | [기능 선택 LLM 학습 보고서](https://hs-cropy.github.io/qwen_cnn/) · [CNN 병해 진단 모델 연구 보고서](https://hs-cropy.github.io/qwen_cnn/cnn-report.html) (GitHub Pages) |
| [hs-cropy/locallife-api-docs](https://github.com/hs-cropy/locallife-api-docs) | [백엔드 API 문서](https://hs-cropy.github.io/locallife-api-docs/api-docs.html) · [Swagger UI](https://hs-cropy.github.io/locallife-api-docs/swagger.html) (GitHub Pages) |

## 팀원별 기여

<!-- contributions:start -->

| 이름 | 역할 | 커밋 | 비율 | 머지된 PR | 추가 줄 | 삭제 줄 |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| 김헌영 | PM · 모델 | 268 | 55.5% | 73 | +63,179 | -6,945 |
| 고명준 | 카메라 · 음성 | 119 | 24.6% | 12 | +24,141 | -2,965 |
| 김민서 | 프론트엔드 | 45 | 9.3% | 4 | +11,047 | -4,167 |
| 이서하 | 디바이스 · 인프라 | 29 | 6.0% | 25 | +5,592 | -166 |
| 박성호 | 백엔드 | 22 | 4.6% | 18 | +5,117 | -1,536 |

> 2026-11-20 기준 `develop` 브랜치 집계, 매일 자동 갱신. 커밋은 머지 커밋을 제외하고, 변경 줄은 데이터·산출물·잠금 파일을 제외합니다.
> 회의·노션 문서·하드웨어 작업처럼 저장소 밖에서 한 일은 반영되지 않습니다.

<!-- contributions:end -->

## 기능

- 📷 사진 업로드 → CNN 기반 병해충 진단
- 📊 신뢰도 및 Top-N 예측 제공
- 🔍 혼동되는 두 병해가 접전이면 판별부위(예: 잎 뒷면) 재촬영을 유도하고 결과를 재확정
- 📋 병 설명, 발병 원인, 예방 방법
- 💊 농약 정보와 검증 상태 조회 (미검증 사용 조건은 숨김)
- 📁 진단 이력 저장 및 조회

## 프로젝트 구조

```
cropy/
├── docs/          # PRD, Architecture, API, DB, Model 스펙
├── backend/       # FastAPI REST API
├── frontend/      # Next.js 웹 앱
├── ml/            # PyTorch 학습·추론
└── data/          # 데이터셋 (학습용)
```

## 빠른 시작

### 1. Backend

```bash
cd backend
python -m venv .venv
.venv\Scripts\activate        # Windows
pip install -r requirements.txt
copy .env.example .env
uvicorn app.main:app --reload --port 8000
```

API 문서: http://localhost:8000/docs

전체 12개 API 목록과 Swagger 실행·입력·오류 안내: [백엔드 API / Swagger](docs/operations/API_SWAGGER.md)

### 2. Frontend

```bash
cd frontend
npm install
copy .env.local.example .env.local
npm run dev
npm run storybook   # (별도 터미널) 공통 컴포넌트 모음 http://localhost:6006
```

웹 앱: http://localhost:3000

### 3. ML 모델 학습 (선택)

```bash
cd ml
pip install -r requirements.txt
python train.py --data-dir ../data/dataset --epochs 20 --arch resnet50
```

학습된 모델은 `ml/checkpoints/best_model.pth`에 저장됩니다.
개발 모드에서 `ALLOW_MOCK_PREDICTIONS=true`이면 모델이 없을 때 예시 진단을 반환합니다. 운영 모드는 실제 모델 없이는 진단을 503으로 차단합니다. [운영·복구 안내](docs/BACKEND_OPERATIONS.md)를 참고하세요.

- `--arch resnet18|resnet50`: 백본 선택 (체크포인트에 기록되어 백엔드/평가 스크립트가 자동 인식)
- `--resume <checkpoint>`: 기존 체크포인트에서 이어 학습 (현재 val 정확도보다 좋아질 때만 저장)
- `python evaluate.py`: test 분할로 전체/클래스별 정확도와 혼동행렬 출력
- GPU 학습(Colab): `python pack_for_colab.py`로 `colab_bundle.zip` 생성 → `train_colab.ipynb`를 Colab에서 실행

## API 엔드포인트

| Method | Path | 설명 |
|--------|------|------|
| POST | `/api/v1/diagnose` | 이미지 진단 |
| POST | `/api/v1/diagnose/{id}/refine` | 판별부위 2차 촬영으로 재확정 |
| GET | `/api/v1/history` | 진단 이력 |
| GET | `/api/v1/history/{id}` | 진단 상세 |
| GET | `/api/v1/diseases` | 병해충 목록 |
| GET | `/api/v1/diseases/{id}` | 병해 상세 |
| GET | `/api/v1/health` | 프로세스 생존 확인 |
| GET | `/api/v1/ready` | 실제 모델·DB 클래스 준비 확인 |

자세한 스펙은 [docs/API_SPEC.md](docs/API_SPEC.md) 참고.

## 문서

- **[개발 문서 6종 (최종 제출본)](#개발-문서-6종)**
- [7주차 문서 최신화 현황·제출 준비](docs/DOCUMENT_STATUS.md) - 구현 기준, 관련 이슈, 남은 제출 작업

- [PRD](docs/PRD.md) - 제품 요구사항
- [Architecture](docs/ARCHITECTURE.md) - 시스템 구조
- [API Spec](docs/API_SPEC.md) - REST API
- [Database](docs/DATABASE.md) - DB 스키마
- [Model Spec](docs/MODEL_SPEC.md) - 현재 기본 모델·최신 후보·검증 한계
- [배포 가이드](docs/ORANGEPI5_DEPLOY.md) · [운영·복구](docs/BACKEND_OPERATIONS.md)
- [LLM 계획](docs/LLM_FINETUNING_PLAN.md) · [양자화 계획](docs/QUANTIZATION.md)

### 인큐박스 (잠복감염 검사기, 기획 단계 · 비공개)

- [기획안](docs/INCUBOX_PLAN.md) - 왜·무엇·로드맵 (시작점)
- [검정 절차서](docs/INCUBOX_PROTOCOL.md) - 채취·소독·배양·판독 SOP, [기록지](docs/templates/incubox_record_sheet.md)
- [하드웨어](docs/INCUBOX_HARDWARE.md) - 챔버·트레이·카메라·전기·BOM
- [펌웨어](docs/INCUBOX_FIRMWARE.md) - 장치 상태기계·촬영·온습도·업로드 큐
- [API](docs/INCUBOX_API_SPEC.md) · [DB](docs/INCUBOX_DATABASE.md) · [파이프라인](docs/INCUBOX_PIPELINE.md) - 백엔드 확장
- [UI](docs/INCUBOX_UI_SPEC.md) - 앱 화면
- [검증 계획](docs/INCUBOX_VALIDATION.md) - Phase 0~3 지표·통과 기준·일정
- [발명신고서](docs/INCUBOX_INVENTION.md) - 청구항 초안·선행기술·출원 체크리스트

## 기술 스택

- **Frontend:** Next.js 15, TypeScript, Tailwind CSS
- **Backend:** FastAPI, SQLAlchemy, SQLite
- **ML:** PyTorch, ResNet50 (AI Hub 노지 작물 질병 진단 데이터셋)

고추·무·배추 병해 6종 + 정상 3종 + 기타(판별 불가)의 10클래스를 분류합니다. 서버는 2026-11-06부터 ResNet50 10클래스·입력 448px 모델(`full512_resnet50_448_other10_v1`)을 씁니다. 백엔드는 기타 클래스가 없는 9클래스 체크포인트도 읽을 수 있고, 저장소 기본 경로 `ml/checkpoints/best_model.pth`의 파일은 예전 ResNet50/9클래스/224입니다(SHA256은 [MODEL_SPEC](docs/MODEL_SPEC.md)). 기존 원본 평가의 val 94.7% / test 93.1%는 분할 중복이 확인된 과거 결과입니다.

촬영 작업자 단위로 나눈 시험셋(11,434장, 학습에 쓰지 않은 작업자)에서 448px 모델은 정확도 98.7% / Macro F1 0.917입니다(256px 기준선 98.0% / 0.899). 가장 약한 무검은무늬병은 재현율 54.2%로, 라벨 품질 문제로 분석했습니다. 자세한 내용은 [CNN 보고서](https://hs-cropy.github.io/qwen_cnn/cnn-report.html)와 [10월 보고서](report/AI_모델_개선_보고서_20261006.md)를 참고하세요. 브라우저 오프라인 진단(ONNX)은 아직 256px 모델입니다.

목표 단말은 Orange Pi 5 Plus/RK3588/RAM 16GB입니다. Qwen/RKLLM·STT/TTS·CNN 양자화·보드 실측은 개발·검증 예정이며 현재 스마트폰은 웹 클라이언트입니다.

## 배포 (Docker)

```bash
docker compose up -d --build   # → http://localhost:3000
```

브라우저는 프론트엔드 오리진 하나만 호출합니다. `/api`와 `/uploads`는 Next.js
rewrite가 backend 컨테이너로 프록시하므로 백엔드 포트를 외부에 열 필요도,
CORS를 설정할 필요도 없습니다.

**체크포인트는 별도로 준비해야 합니다.** `ml/checkpoints/`가 `/models`로 마운트되며,
Compose는 운영 모드이며 `best_model.pth`가 없으면 준비 상태가 실패합니다. 확인:

```bash
curl http://localhost:3000/api/v1/ready   # HTTP 200이어야 실제 진단 준비 완료
```

진단 이력(SQLite)과 업로드 이미지는 `cropcare-data` 볼륨에 남아 컨테이너를
다시 만들어도 보존됩니다.

서버 한 대에 HTTPS로 올리는 절차(Caddy, `docker-compose.prod.yml`)는
[AWS Lightsail 배포 가이드](docs/AWS_LIGHTSAIL_DEPLOY.md)를 참고하세요.

### 다른 도메인에 배포할 때

`BACKEND_ORIGIN`은 **빌드 시점**에 주입됩니다. Next.js standalone 산출물은
rewrite 목적지를 빌드 때 굳혀 넣으므로 런타임 환경변수로는 바뀌지 않습니다.
값을 바꾸려면 다시 빌드하세요.

```bash
docker compose build --build-arg BACKEND_ORIGIN=https://api.example.com frontend
```

프론트와 백엔드를 서로 다른 도메인에 올려 브라우저가 백엔드를 직접 호출하게 하려면,
백엔드의 `CORS_ORIGINS`를 프론트 도메인으로 바꾸고 프론트는 HTTPS/HTTP가 섞이지
않도록 맞춰야 합니다.

## 테스트

```bash
cd backend
.venv\Scripts\python -m pytest tests
```

체크포인트는 Git에서 제외합니다. 모델 없는 시연은 개발 환경에서 명시적으로 허용해야 하며 운영 모드는 진단 503입니다. 테스트는 개별 fixture로 모델/시연/오류 상태를 검증합니다. 테스트 통과 여부는 해당 실행 결과로 확인하며 보드·실제 모델 정확도 검증과 구분합니다.

## 농약 데이터 동기화 (PSIS)

PSIS 동기화 코드는 작물·병해별 카탈로그를 갱신합니다. 현재 데이터가 최신 등록정보인지와 실제 동기화 성공 여부는 별도로 확인해야 합니다. 기존 미검증 시드의 사용 조건은 제공하지 않습니다.

```bash
cd backend
.venv\Scripts\python scripts/sync_pesticides.py  # PSIS_API_KEY 환경변수 설정 후 실행
```

API 키는 [PSIS OpenAPI 신청](https://psis.rda.go.kr/psis/share/api/apiReqstAddForm.ps?menuId=PS00383)에서 발급받습니다. 실행 후 백엔드를 재시작하면 DB에 반영됩니다.

## 다음 단계

1. 단말 기능 선택 지연(중앙값 12.5초)·첫 답 음성 지연 단축
2. 보드·실제 휴대폰 반복 측정 보충
3. 사용자 인증 및 농장별 이력 관리
