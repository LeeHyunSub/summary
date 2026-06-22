# summary 플러그인

삼성전자와 SK하이닉스의 최신 주식 뉴스를 검색·요약하여 단기투자자용 일일 브리핑 레포트를 생성하는 Claude Code 플러그인.

---

## 기능

| 구성 요소 | 이름 | 설명 |
|-----------|------|------|
| 스킬 | `summary` | 뉴스 수집→요약→검토→통합 파이프라인 실행 |
| 에이전트 | `news-researcher` | 종목별 뉴스 5건 수집 및 원문 확인 (아나) |
| 에이전트 | `summary-writer` | 수집 원자료를 초보자 친화적 500자 요약으로 변환 (써니) |
| 에이전트 | `quality-reviewer` | 환각·사실오류·포맷누락·투자권유 표현 검증·교정 (마루) |
| 슬래시 커맨드 | `/summary:summary` | 브리핑 레포트 즉시 생성 |

### 처리 파이프라인

```
/summary:summary
      │
      ▼
[1단계] news-researcher × 2 (병렬)
  삼성전자 뉴스 5건 수집    SK하이닉스 뉴스 5건 수집
  → .temp/raw_samsung.md   → .temp/raw_hynix.md
      │
      ▼
[2단계] summary-writer × 2 (병렬)
  삼성전자 요약 작성         SK하이닉스 요약 작성
  → .temp/draft_samsung.md → .temp/draft_hynix.md
      │
      ▼
[3단계] quality-reviewer × 1 (순차)
  환각·오류 검증·교정
  → .temp/review_verdict.md
      │
      ▼
[4단계] 오케스트레이터 통합·저장
  → reports/news_{YYYYMMDD}_{HHMM}.md
```

### 출력 파일

- 경로: `reports/news_{YYYYMMDD}_{HHMM}.md`
- 내용: 삼성전자 TOP 5 + SK하이닉스 TOP 5 + 투자 유의사항

---

## 설치 방법

### 방법 1 — 로컬 설치 (개발·테스트용)

프로젝트의 `settings.json`에 플러그인 경로를 추가함:

```json
{
  "plugins": [
    {
      "name": "summary",
      "source": "/절대경로/summary-plugin"
    }
  ]
}
```

> **참고**: `settings.json` 위치는 프로젝트 루트의 `.claude/settings.json` 또는 전역 `~/.claude/settings.json`.

### 방법 2 — 마켓플레이스 설치 (사내 배포용)

> **사전 준비**: `marketplace.json`의 `plugins[0].source.repo`를 실제 GitHub 저장소 주소로 수정 후  
> 마켓플레이스 JSON을 사내 접근 가능한 URL에 호스팅해야 함.

```bash
# Claude Code 채팅창에서 실행
/plugin install summary@https://your-internal-host/marketplace.json
```

---

## 조회 방법

```bash
# 설치된 플러그인 목록 확인
/plugin list

# 특정 플러그인 상세 정보 확인
/plugin info summary
```

---

## 업그레이드 방법

```bash
# 플러그인 최신 버전으로 업그레이드
/plugin update summary
```

로컬 설치 시에는 소스 파일을 직접 수정 후 Claude Code를 재시작함.

---

## 삭제 방법

```bash
# 플러그인 제거
/plugin remove summary
```

`settings.json`에 수동 추가한 경우 해당 항목을 직접 삭제함.

---

## 사용 방법

### 슬래시 커맨드

```bash
# 오늘 날짜 기준 브리핑 생성
/summary:summary

# 특정 날짜 기준 브리핑 생성
/summary:summary 2025-06-20
```

### 자연어 트리거

다음 표현을 입력하면 스킬이 자동 실행됨:

- "삼성전자 뉴스 요약해줘"
- "하이닉스 오늘 뉴스 브리핑"
- "오늘 주식 현황 알려줘"
- "반도체 뉴스 레포트 만들어"

---

## 디렉토리 구조

```
summary-plugin/
├── .claude-plugin/
│   ├── plugin.json        # 플러그인 매니페스트
│   └── marketplace.json   # 마켓플레이스 매니페스트
├── skills/
│   └── summary/
│       └── SKILL.md       # 메인 스킬 정의
├── agents/
│   ├── news-researcher.md # 뉴스 수집 에이전트
│   ├── summary-writer.md  # 요약 작가 에이전트
│   └── quality-reviewer.md# 품질 검토 에이전트
├── commands/
│   └── summary.md         # /summary:summary 슬래시 커맨드
└── README.md
```

---

## 마켓플레이스 배포 설정

`marketplace.json`의 아래 항목을 실제 값으로 수정 후 배포함:

```json
{
  "plugins": [{
    "source": {
      "source": "github",
      "repo": "YOUR_ORG/summary-plugin",  ← 실제 GitHub org/repo로 변경
      "ref": "main"
    }
  }]
}
```

---

## 제약사항

- 7일 이내 뉴스만 수집 (오래된 기사 자동 제외)
- 원문에 없는 내용 생성(환각) 금지
- 매수·매도 직접 권유 금지
- 본 레포트는 정보 제공 목적이며 투자 권유가 아님

---

> 문의: 문서요약 팀 hyunsub910508@gmail.com
