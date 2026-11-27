# 🧾 No More Receipts — Backend

> 영수증 OCR · AI 카테고리 추천 · 지출 분석을 제공하는 No More Receipts의 API 서버

![.NET](https://img.shields.io/badge/.NET-10-512BD4?logo=dotnet&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?logo=postgresql&logoColor=white)
![Semantic Kernel](https://img.shields.io/badge/Semantic_Kernel-1.74-0078D4)
![Gemini](https://img.shields.io/badge/Gemini-2.5_Flash_Lite-8E75B2?logo=googlegemini&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-green)

ASP.NET Core Minimal API로 만든 단일 호스트 백엔드입니다. 기능별로 `Features/` 아래에 **Auth · Receipt · AI · Analysis · Gateway · Health** 모듈을 나눴습니다. 모듈 사이는 gRPC와 YARP 게이트웨이로 연결해, 나중에 마이크로서비스로 분리하기 쉬운 구조로 설계했습니다.

> 클라이언트: [FrontEnd (WinForms)](https://github.com/ApplicationSoftware-Project/FrontEnd) · 프로젝트 소개: [ApplicationSoftware-Project](https://github.com/ApplicationSoftware-Project)

<br>

## 🛠️ Tech Stack

| 분류 | 사용 기술 |
| --- | --- |
| Runtime / Framework | .NET 10 (SDK 10.0.201), ASP.NET Core Minimal API, C# 14 |
| Database | PostgreSQL 16, EF Core 10 (Code-First, Npgsql) |
| AI | Microsoft Semantic Kernel 1.74, Google Gemini `gemini-2.5-flash-lite` |
| Auth | JWT Bearer (HS256), Access / Refresh Token, PBKDF2 비밀번호 해싱 |
| Gateway | YARP Reverse Proxy 2.3 |
| 서비스 간 통신 | gRPC (`Protos/user.proto`) |
| Observability | OpenTelemetry (Tracing + Metrics, Console Exporter) |
| API 문서 | Swagger / Swashbuckle |
| CI | GitHub Actions (restore → build → publish 검증) |
| Infra | Docker Compose (PostgreSQL) |

<br>

## 🤖 AI 파이프라인

영수증 하나가 업로드되면 아래 순서로 처리됩니다.

```mermaid
sequenceDiagram
    participant C as Client
    participant R as Receipt
    participant O as OcrService
    participant P as AiReceiptPipeline
    participant G as Gemini
    participant DB as PostgreSQL

    C->>R: POST /api/receipts/upload (image)
    R->>O: 이미지 전달
    O->>G: 비전 모델로 상호명·금액·날짜·원문 추출
    G-->>O: JSON
    O-->>R: OcrResult (영수증 아니면 422)
    R->>P: OCR 텍스트
    P->>G: ① normalize_ocr_text
    P->>G: ② parse_receipt
    P->>G: ③ classify_category
    P->>DB: AiInferenceLog 저장
    R-->>C: 201 Created (추천 카테고리 · 신뢰도)
    C->>R: POST /api/receipts/{id}/confirm
    R->>DB: 최종 카테고리 & 정답 여부 기록
```

- **OCR**: 별도 OCR 서비스 없이 Gemini 비전 모델이 이미지 인식과 필드 추출을 한 번에 수행합니다. 금액 범위와 날짜를 검증하고, 영수증이 아닌 이미지는 걸러냅니다.
- **3단계 분류**: `ReceiptAnalysisPlugin`의 Kernel Function 3개(정규화 → 구조 파싱 → 분류)를 차례로 호출합니다. 결과 카테고리는 `식비 · 카페 · 교통 · 쇼핑 · 생활 · 기타` 중 하나로 제한하고, 신뢰도는 0~1 범위로 보정합니다.
- **추적**: 각 단계는 OpenTelemetry span(`ai.step.normalize` / `parse` / `classify`)으로 기록됩니다.
- **정확도**: 사용자가 확정한 카테고리와 AI 추천을 비교해 일·주·월 정확도를 계산합니다.

<br>

## 📁 프로젝트 구조

```
AppDevelop/
├── Features/
│   ├── AI/            # Semantic Kernel 파이프라인, 정확도·대시보드, DbContext, 마이그레이션
│   │   ├── Pipeline/  # AiReceiptPipelineService, ReceiptAnalysisPlugin
│   │   ├── Services/  # 추천·확정·정확도·로그·대시보드 서비스
│   │   ├── Data/      # AppDbContext
│   │   └── Migrations/
│   ├── Analysis/      # 카테고리별 집계, 월별 추이
│   ├── Auth/          # 회원가입·로그인·토큰·관리자 API, gRPC UserService
│   ├── Bootstrap/     # DI 등록 (DB, JWT, SK, YARP, gRPC, OTel)
│   ├── Gateway/       # YARP 상태 API, JWT → X-User-* 헤더 변환
│   ├── Health/        # 헬스 체크
│   └── Receipt/       # 업로드, OCR(Gemini Vision), CRUD, 카테고리 확정
├── Protos/user.proto  # Auth gRPC 계약
├── docs/              # 중간 발표 현황, Mock 데이터 SQL
├── compose.yaml       # PostgreSQL 16
├── appsettings.json
└── Program.cs
```

<br>

## 🚀 Getting Started

### 사전 준비
- [.NET SDK 10.0.201](https://dotnet.microsoft.com/download) 이상
- Docker (PostgreSQL 실행용)
- [Google AI Studio](https://aistudio.google.com/) Gemini API Key

### 1. 클론 & DB 실행
```bash
git clone https://github.com/ApplicationSoftware-Project/AppDevelop.git
cd AppDevelop
docker compose up -d
```

### 2. 시크릿 설정
API 키는 `appsettings.json`에 직접 쓰지 말고 User Secrets로 넣어 주세요.
```bash
dotnet user-secrets set "AI:GeminiKey" "<YOUR_GEMINI_API_KEY>"

# (선택) 관리자 계정 가입 코드. 회원가입 시 이 값을 AdminCode로 보내면 Admin 계정이 생성됩니다.
dotnet user-secrets set "Seed:AdminCode" "<YOUR_ADMIN_CODE>"

# (권장) 운영 환경에서는 JWT 시크릿도 반드시 교체하세요.
dotnet user-secrets set "Jwt:Secret" "<32자 이상 랜덤 문자열>"
```

### 3. 실행
```bash
dotnet run
```
- 앱이 시작될 때 EF Core 마이그레이션이 자동으로 적용됩니다.
- API: `https://localhost:65289` (HTTP: `65290`)
- Swagger UI: `https://localhost:65289/swagger` (Development 환경)

### (선택) Mock 데이터
`docs/seed_mock_data.sql`을 DBeaver 등에서 `ReceiptManager` DB에 실행하면 샘플 사용자·영수증·AI 로그가 들어갑니다.
API로 넣고 싶다면 `POST /api/ai/demo/seed`, `POST /api/ai/demo/seed/bulk`를 사용하세요.

<br>

## 📡 API 개요

> 전체 요청·응답 스키마는 Swagger에서 확인할 수 있습니다.

<details>
<summary><b>Auth</b> — <code>/api/auth</code></summary>

| Method | Endpoint | 설명 |
| --- | --- | --- |
| POST | `/register` | 회원가입 (AdminCode 입력 시 Admin) |
| POST | `/login` | 로그인, Access/Refresh 토큰 발급 |
| POST | `/refresh` | 토큰 갱신 |
| POST | `/revoke` | 로그아웃 (Refresh 토큰 폐기) |
| GET | `/me` | 내 정보 조회 |
| PUT | `/me/profile` | 프로필 수정 |
| PUT | `/me/password` | 비밀번호 변경 |
| GET / PUT | `/me/notifications` | 알림 설정 조회 / 변경 |
</details>

<details>
<summary><b>Admin</b> — <code>/api/admin</code> (Admin 전용)</summary>

| Method | Endpoint | 설명 |
| --- | --- | --- |
| GET | `/users` | 사용자 목록 |
| GET | `/users/{userId}` | 사용자 상세 |
| DELETE | `/users/{userId}` | 사용자 삭제 |
| POST | `/users/role` | 역할 부여 |
| GET | `/stats` | 서비스 통계 |
</details>

<details>
<summary><b>Receipt</b> — <code>/api/receipts</code> (인증 필요)</summary>

| Method | Endpoint | 설명 |
| --- | --- | --- |
| POST | `/upload` | 영수증 이미지 업로드 → OCR → AI 추천 (`multipart/form-data`) |
| GET | `/` | 목록 조회 (페이지네이션) |
| GET | `/{receiptId}` | 단건 조회 |
| GET | `/{receiptId}/image` | 원본 이미지 다운로드 |
| PUT | `/{receiptId}` | 상호명·금액·날짜·카테고리 부분 수정 |
| DELETE | `/{receiptId}` | 삭제 (이미지 포함) |
| POST | `/{receiptId}/confirm` | 카테고리 확정 |
</details>

<details>
<summary><b>AI</b> — <code>/api/ai</code></summary>

| Method | Endpoint | 설명 |
| --- | --- | --- |
| POST | `/analyze-receipt` | OCR 텍스트로 3단계 파이프라인 실행 |
| POST | `/suggest-category` | 카테고리 추천 |
| POST | `/confirm-category` | 추천 결과 확정 |
| GET | `/accuracy` · `/accuracy/daily` · `/weekly` · `/monthly` | 추천 정확도 |
| GET | `/logs/recent` | 최근 추론 로그 |
| GET | `/dashboard/summary` | AI 대시보드 요약 |
| GET | `/demo/checklist` | 시연 체크리스트 |
| POST | `/demo/seed` · `/demo/seed/bulk` · `/demo/reset` | 데모 데이터 생성 / 초기화 |
</details>

<details>
<summary><b>Analysis</b> — <code>/api/analysis</code></summary>

| Method | Endpoint | 설명 |
| --- | --- | --- |
| GET | `/summary` | 지출 요약 |
| GET | `/category-total` | 카테고리별 합계 (`top`, `minCount`) |
| GET | `/monthly-trend` | 월별 지출 추이 |
| GET | `/demo/checklist` | 시연 체크리스트 |
</details>

<details>
<summary><b>Gateway · Health · Internal</b></summary>

| Method | Endpoint | 설명 |
| --- | --- | --- |
| ANY | `/api/proxy/{auth\|receipts\|ai\|analysis}/**` | YARP 프록시 경로 |
| GET | `/api/gateway/status` · `/api/gateway/health` | 게이트웨이 상태 |
| GET | `/api/health` · `/api/health/ai` · `/api/health/analysis` | 헬스 체크 |
| GET | `/api/internal/users/{userId}` | 내부 사용자 조회 |
| gRPC | `auth.UserService/GetUser`, `CheckUserExists` | 서비스 간 사용자 조회 |
</details>

<br>

## 🗄️ 데이터 모델

| 테이블 | 주요 컬럼 |
| --- | --- |
| `Users` | Email, PasswordHash, DisplayName, Role, RefreshToken, 알림 설정 |
| `Receipts` | UserId, StoreName, Amount, PurchasedAt, ImagePath, RawOcrText, Category, AiSuggestedCategory, Status |
| `AiInferenceLogs` | ReceiptId, SuggestedCategory, Confidence, FinalCategory, IsCorrect |

영수증 상태: `Pending → OcrProcessed → AiCategorized → Confirmed`

<br>

## ⚙️ CI

`master`와 `feat/**` 브랜치에 push하거나 `master`로 PR을 올리면 GitHub Actions가 `restore → build(Release) → publish`를 실행해 빌드와 배포 가능 여부를 검증합니다.

<br>

## 👥 Contributors

| 이름 | 담당 |
| --- | --- |
| **강현서** | AI 오케스트레이터, Gateway, 인프라(EF Core 마이그레이션 · CI/CD · Health Check) |
| **권건우** | Analysis |
| **남건희** | Auth / JWT |
| **선현진** | Receipt / OCR |

<br>

## 📄 License

[MIT](./LICENSE)
