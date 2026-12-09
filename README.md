# 틈튼(TMTN)

> 틈틈이 탄탄해지는 오늘의 리듬 — 하루 한 장의 카드로 작은 행동 하나를 고르고 완료하는 Android 앱.

틈튼은 만성질환 예방과 생활습관 개선에 관심 있는 국내 성인을 위한 앱입니다. 사용자가 부담 없는 행동을 선택·실행하고, 활동 기록과 국내 조사 기반 건강 참고 정보를 확인할 수 있도록 돕습니다.

## 프로젝트 정보

| 항목 | 내용 |
|---|---|
| 구분 | AI 헬스케어 부트캠프 **팀 프로젝트** (5명) |
| 기간 | 2026.08 ~ 2026.09 |
| 상태 | **프로젝트 기간 내 범위 완료** (EC2 팀 내부 시연 배포까지) |
| 원본 팀 저장소 | [AI-HealthCare-05/AH_05_01](https://github.com/AI-HealthCare-05/AH_05_01) |

이 저장소는 팀 프로젝트의 개인 보관용 저장소입니다. 실사용자 대상 서비스로 출시하지 않았고, 건강 점수는 진단이 아닌 **참고용**입니다.

## 주요 기능

- **오늘의 카드·챌린지**: 하루 카드 중 하나를 골라 타이머로 시작·이어하기·완료. 미션 222개를 CSV로 관리
- **틈새 운동**: 걸음·계단 등 휴대폰 센서로 짧은 운동을 측정하고 기록 (카탈로그 48개)
- **튼튼지수**: 신체·당뇨·고혈압·생활습관 영역별 참고 점수와 또래 100명 기준 순위, 종합 점수
- **허리둘레 추정**: 입력값으로 허리둘레(cm)를 자동 계산해 지수에 반영
- **개인 XAI (SHAP)**: 질환별 참고 점수에 어떤 입력이 영향을 줬는지 설명
- **기록·틈튼일보**: 비버·댐 아트워크로 쌓이는 활동 기록과 주간 기록 기사
- **회원·동의**: 이메일 / 구글 로그인, 필수·선택 동의 관리와 재동의
- **알림**: AlarmManager 기반 리마인더

## 아키텍처

```text
[Android 앱]  Kotlin · Jetpack Compose
     │  HTTPS
     ▼
[Nginx] → [FastAPI] ─┬─→ [MySQL 8.0]   회원·기록·챌린지·지수 스냅샷
                     ├─→ [Redis 7.2]   캐시 · Stream
                     ├─→ [AI Worker]   모델 추론
                     └─→ [튼튼지수 브릿지 / XAI 서비스]
```

| 모델 | 실행 위치 | 이유 |
|---|---|---|
| 허리둘레 추정 | 서버 | 모델 버전 관리와 교체가 쉬움 |
| 행동 인식 (걸음·계단·활동시간) | 기기 (온디바이스) | 센서 데이터가 기기에 있고, 서버로 보내지 않아 개인정보 측면에서 유리 |
| 튼튼지수 | 서버 | 규칙이 바뀌어도 앱 배포 없이 수정 가능 |

설계 원칙과 기준은 [SYSTEM_DESIGN.md](SYSTEM_DESIGN.md)에 정리되어 있습니다.

## 기술 스택

| 영역 | 기술 |
|---|---|
| Android | Kotlin 2.0, Jetpack Compose, Room, WorkManager, AlarmManager |
| Backend | Python 3.13, FastAPI, Tortoise ORM, MySQL 8.0, Redis 7.2 |
| AI | scikit-learn, SHAP |
| Infra | Docker Compose, Nginx, AWS EC2, GitHub Actions |
| 품질 | Ruff, Mypy, Pytest, pre-commit |

## 내 역할 (jrohan93)

팀에서 가장 많은 커밋(55개)을 맡아 **백엔드·Android·모델 연동·배포**를 전반적으로 담당했습니다.

- **백엔드 API**: 카드·챌린지 핵심 기능, 미션 실천 점수·튼튼지수 종합 API, 틈튼일보 기록 기사 API, 틈새 운동 API, 동의 관리, 구글 로그인
- **Android 클라이언트**: 최초 앱 구조 구현(Kotlin·Compose), 토큰 저장·리프레시, 타이머 이어하기, 온보딩, 센서 연동 틈새 운동, AlarmManager 알림, UI 디자인 핸드오프 반영
- **모델 연동**: 튼튼지수 Mock → v2 → 실모델 → 또래 백분위(vNext) 브릿지 연결, 허리둘레 자동 계산 파이프라인, 개인 XAI(SHAP) 결과 화면 연결
- **배포**: EC2 팀 내부 시연 배포, 운영용 Docker Compose와 배포 스크립트 정비
- **품질**: QA 리포트 1~3차 대응, 코드 리뷰 반영 (이메일 열거 방지, 레이스 컨디션, 타임존 버그 등)

## 저장소 구조

```text
.
├── android/              # Kotlin · Compose Android 앱
├── app/                  # FastAPI 백엔드 (apis/v1 라우터, services, models)
├── ai_worker/            # 모델 추론 워커
├── model_service/        # 개인 XAI(SHAP) 서비스
├── tuntun_peer_bridge/   # 튼튼지수 또래 백분위 모델 연결
├── model_assets/         # 배포용 모델 자산
├── tmtn_ai/              # 모델 개발
├── infra/                # Nginx · MySQL 초기화 설정
├── scripts/ tools/       # 배포 · 데이터 · APK 빌드 스크립트
├── docs/                 # 기획 · 모델 리포트 · PR 통합 기록
├── docker-compose.yml        # 로컬 실행
└── docker-compose.prod.yml   # 서버 배포
```

## 로컬 실행

필요 도구: Python `3.13.15`, [uv](https://docs.astral.sh/uv/), Docker, (앱) Android Studio + JDK 17

```bash
git clone https://github.com/jrohan93/TMTN-health-care.git
cd TMTN-health-care
cp envs/example.local.env .env      # 예시 비밀번호·secret을 로컬 값으로 변경
docker compose up -d --build
```

- Swagger UI: `http://localhost/api/docs`
- 백엔드만 실행: `uv sync --frozen --group app` 후 `uv run uvicorn app.main:app --reload`
- Android 앱: Android Studio에서 `android/` 폴더를 엽니다.

자세한 버전 기준은 [공동 개발 환경·버전 기준](docs/DEVELOPMENT_ENVIRONMENT.md)을 참고하세요.

## 제품 원칙

- 비진단·비예측: 건강 결과를 진단·예측하거나 치료를 권고하지 않습니다.
- 검증되지 않은 종합 공식은 숫자로 보여주지 않습니다.
- 미달성에 벌점·차감·비난 표현을 사용하지 않습니다.
- 카드 선택·시작·완료 상태의 최종 판단은 서버가 합니다.
- 주민등록번호, 전체 생년월일, 정밀 위치처럼 불필요한 데이터는 수집하지 않습니다.

## 문서

- [시스템 설계 기준](SYSTEM_DESIGN.md)
- [모델 마감 리뷰](docs/MODEL_CLOSEOUT_REVIEW_20260917.md)
- [PR 통합 기록](docs/PR_INTEGRATION_20260916.md)
- [Git 브랜치 전략](docs/GIT_BRANCH_STRATEGY.md)
