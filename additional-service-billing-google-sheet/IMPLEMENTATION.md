# 부가서비스 결제 데이터 자동화 — 구현 계획

> 데이터 설계는 [DESIGN.md](./DESIGN.md) 참고

---

## 1. 수집 프로세스 설계

### 전체 흐름

```
[Claude Code 스킬 실행]
    ↓
Slack 채널 메시지 수집 (conversations.history)
    ↓
메시지 필터링 (결제 관련 메시지만)
    - "부가서비스 결제 성공" 포함
    - "부가서비스 결제 실패" 포함
    - "부가서비스 결제 요약" 포함
    ↓
메시지 타입 분류
    ├─ 개별 결제 메시지 → 파싱 → "결제건별" 탭 append
    └─ 요약 메시지 → 파싱 → "월별집계" 탭 append
    ↓
처리 결과 리포트 출력
```

### 중복 방지 전략

Slack 메시지 타임스탬프(`ts`)를 고유 식별자로 활용:
- 구글시트에 `Slack_ts` 컬럼 추가 (숨김 컬럼 또는 별도 관리 시트)
- 수집 전 기존 ts 목록 조회 → 이미 저장된 ts는 스킵
- **대안**: 실행 시 `since` 파라미터로 마지막 처리 시각 이후 메시지만 조회

### 실행 방식

| 방식 | 설명 | 적합한 상황 |
|------|------|------------|
| **수동 실행** | Claude Code 스킬로 필요 시 실행 | 월 1회 정기 실행 |
| **자동화** | 크론 또는 서버 배포 | 실시간 감지 필요 시 |

→ **현재 방향: Claude Code MCP 스킬로 수동 실행 (월 1회 or 필요 시)**

---

## 2. 구현 기술

### API 연동

- **Slack**: `@slack/web-api` → `conversations.history`로 채널 메시지 수집
- **Google Sheets**: `googleapis` → `spreadsheets.values.append`로 데이터 저장

### MCP Tool 인터페이스

```
Tool: sync_billing_to_sheets
  Input:
    - spreadsheetId: 구글시트 ID
    - channelId: Slack 채널 ID
    - since: 수집 시작 시각 (ISO, optional)

  Output:
    - 처리된 개별 결제 건수
    - 처리된 요약 메시지 건수
    - 스킵된 중복 건수
```

### 환경 변수

```
SLACK_BOT_TOKEN         Slack Bot OAuth Token
GOOGLE_CREDENTIALS_JSON Google Service Account JSON
```

---

## 3. 인프라 구성

### 전체 시스템 구성도

```
[백엔드 스케줄러]
    │ 매월 5일 자동 실행
    ↓
[Slack 채널] ← 결제 메시지 수신 (성공/실패/요약)
    │
    │ Slack Bot Token으로 채널 히스토리 조회
    ↓
[MCP 서버 (로컬)]
    │ 메시지 파싱 + 구글시트 API 호출
    ↓
[Google Sheets]
    ├── 탭: 결제건별
    └── 탭: 월별집계
```

---

### Slack 설정

#### Slack App 생성 및 설정

| 단계 | 내용 |
|------|------|
| 1 | [api.slack.com/apps](https://api.slack.com/apps) → "Create New App" |
| 2 | "From scratch" 선택 → App 이름 지정, 워크스페이스 선택 |
| 3 | "OAuth & Permissions" → Bot Token Scopes 추가 |
| 4 | "Install to Workspace" 클릭 → Bot Token(`xoxb-...`) 발급 |
| 5 | 결제 알림이 오는 Slack 채널에 봇 초대 (`/invite @봇이름`) |

#### 필요한 Bot Token Scopes

| Scope | 용도 |
|-------|------|
| `channels:history` | 공개 채널 메시지 읽기 |
| `groups:history` | 비공개 채널 메시지 읽기 (채널이 비공개인 경우) |
| `channels:read` | 채널 정보 조회 |

#### 채널 ID 확인 방법

Slack 채널 ID (`C0123ABCDEF` 형태)는 세 가지 방법으로 확인 가능:
1. 채널명 우클릭 → "채널 세부 정보 보기" → 하단에 채널 ID 표시
2. 채널 URL: `slack.com/app_redirect?channel=C0123ABCDEF`
3. Slack API: `conversations.list` 호출 후 채널명으로 검색

#### 채널 ID 설정 위치

MCP 서버 실행 시 파라미터로 전달 (환경변수 아님):
```
sync_billing_to_sheets 실행 시
  → channelId: "C0123ABCDEF"  ← Claude Code 스킬 실행 시 입력
  → spreadsheetId: "1BxiM..."  ← 마찬가지로 실행 시 입력
```

---

### Google Sheets 설정

#### Google Cloud 설정 순서

| 단계 | 내용 |
|------|------|
| 1 | Google Cloud Console → 프로젝트 생성 (또는 기존 프로젝트 사용) |
| 2 | "API 및 서비스" → "라이브러리" → **Google Sheets API** 활성화 |
| 3 | "API 및 서비스" → "사용자 인증 정보" → "서비스 계정" 생성 |
| 4 | 서비스 계정 → "키" 탭 → "키 추가" → JSON 다운로드 |
| 5 | 다운로드한 JSON → 환경변수 `GOOGLE_CREDENTIALS_JSON`에 설정 |

#### Google Sheets 스프레드시트 준비

| 단계 | 내용 |
|------|------|
| 1 | Google Sheets에서 새 스프레드시트 생성 |
| 2 | 탭 이름 설정: `결제건별`, `월별집계` |
| 3 | 스프레드시트 공유 → 서비스 계정 이메일(`xxx@project.iam.gserviceaccount.com`)에 **편집자** 권한 부여 |
| 4 | 스프레드시트 ID 확인: URL의 `/d/` 뒤 문자열 → `spreadsheetId` 파라미터로 사용 |

```
https://docs.google.com/spreadsheets/d/[SPREADSHEET_ID]/edit
                                        ↑ 이 부분
```

---

### MCP 서버 설정

#### 로컬 설치

```bash
cd additional-service-billing-google-sheet
npm install
npm run build   # tsc → dist/server.js 생성
```

#### Claude Code MCP 등록

`~/.claude.json`에 추가:

```json
{
  "mcpServers": {
    "billing-automation": {
      "command": "node",
      "args": ["/절대경로/additional-service-billing-google-sheet/dist/server.js"],
      "env": {
        "SLACK_BOT_TOKEN": "xoxb-...",
        "GOOGLE_CREDENTIALS_JSON": "{...서비스계정JSON...}"
      }
    }
  }
}
```

---

### 환경 변수 관리

| 변수명 | 값 | 보관 위치 |
|--------|-----|----------|
| `SLACK_BOT_TOKEN` | `xoxb-...` | `~/.claude.json` env |
| `GOOGLE_CREDENTIALS_JSON` | Service Account JSON 전체 | `~/.claude.json` env |

> 보안 주의: `GOOGLE_CREDENTIALS_JSON`은 JSON을 한 줄 문자열로 변환해서 입력
> ```bash
> cat credentials.json | tr -d '\n'  # 개행 제거 후 복사
> ```

---

### 기존 Slack 워크플로우와의 관계

백엔드 스케줄러가 이미 Slack 채널로 결제 메시지를 보내고 있음.
**MCP 서버는 그 채널을 읽는 역할**만 하므로 Slack 쪽 기존 워크플로우 변경 불필요.

```
기존 흐름 (변경 없음):
백엔드 스케줄러 → Slack 채널 메시지 발송

새로 추가되는 흐름:
Claude Code 스킬 실행 → Slack 채널 읽기 → Google Sheets 저장
```

---

## 4. 미결 사항

| # | 사항 | 옵션 | 결정 필요 |
|---|------|------|----------|
| 1 | 중복 방지 방식 | (A) Slack ts 컬럼 저장 vs (B) since 파라미터 방식 | |
| 2 | 실행 주기 | (A) 수동 실행 vs (B) 크론 자동화 | |
| 3 | 서비스 없는 경우 처리 | 캠페인만 있고 일회성메시지 없는 메시지가 올 수 있는지 | 확인 필요 |

---

## 5. 진행 상태

1. ✅ 메시지 포맷 분석
2. ✅ 파싱 전략 설계
3. ✅ 구글시트 탭/컬럼 설계 확정
4. ✅ 인프라 구성 설계
5. ⬜ 미결 사항 결정
6. ⬜ TypeScript 구현 (`src/server.ts`)
7. ⬜ 실제 메시지로 파싱 테스트
8. ⬜ 구글시트 연동 테스트
