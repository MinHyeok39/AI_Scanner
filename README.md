# REDRED · AI Scanner

**웹 취약점 후보 탐지와 담당자 검토 기반 보고서 자동화 도구**

가상 회사 Cortis의 취약한 사내 포털을 대상으로, HTTP 요청·응답에서 SQL Injection, XSS, File Upload 취약점 후보를 찾고 담당자가 확인한 항목만 최종 보고서로 만드는 진단 보조 도구입니다. 팀 프로젝트 REDRED에서 팀장을 맡았고, AI Scanner 개발과 대시보드 연동을 직접 담당했습니다.

| 항목 | 내용 |
|---|---|
| 과정 | SK쉴더스 루키즈 모듈 프로젝트 2 |
| 기간 | 2026.08 |
| 팀 | 4조 REDRED |
| 역할 | 팀장 |
| 담당 | AI Scanner 설계·개발, 대시보드와 스캐너 연동 |
| 팀 저장소 | [wjdwoghd/redred](https://github.com/wjdwoghd/redred) (취약 포털 구축, 수동 점검, 취약점별 분석 전체) |

<br>

## 프로젝트 개요

팀은 Apache, PHP, MariaDB로 임직원 로그인, 부서 정보, 자료실, 공지사항, 파일 업로드 기능이 있는 사내 포털을 만들고, 학습을 위해 일부 기능에 취약점을 넣었습니다. 이후 Kali Linux와 Burp Suite로 직접 점검해 아래 네 가지를 확인했습니다.

| 취약점 | 발생 위치 | 확인한 영향 |
|---|---|---|
| SQL Injection | 로그인, 부서원·자료·공지 검색 | 인증 우회, 범위 밖 정보 조회 |
| Stored XSS | 공지사항 제목·내용 | 공지를 연 사용자 브라우저에서 스크립트 실행 |
| Reflected XSS | 부서원·자료·공지 검색어 | 조작된 링크로 스크립트 실행 |
| File Upload → WebShell | 공용·부서·공지 첨부파일 | 웹 서버 권한(`www-data`)으로 명령 실행 |

AI Scanner는 이 점검에서 반복되는 요청·응답 비교와 보고서 작성을 줄이려고 만들었습니다. 스캐너가 찾은 결과는 후보로만 다루고, 최종 판정은 담당자가 재현과 증적으로 내립니다.

<br>

## 동작 흐름

```mermaid
flowchart LR
    T[실습 서버<br/>사설 IP만 허용] --> S[능동 스캔<br/>링크·폼·입력<br/>수집]
    S --> P[규칙 지표<br/>정상 응답과<br/>비교]
    B[Burp 원문<br/>JSON 입력] --> P
    P --> A[AI 분석<br/>선택, 실패 시<br/>규칙 결과]
    A --> V[결과 검증<br/>Pydantic]
    V --> G[진단 가이드<br/>MD · PDF]
    G --> R{담당자 검토<br/>review.json}
    R -->|CONFIRMED<br/>NEW_FINDING| F[최종 보고서<br/>시큐어코딩<br/>가이드]
    R -->|FALSE_POSITIVE| X[보고서에서 제외]
```

1. **수집**: 능동 스캔은 같은 출처의 링크와 HTML 폼을 따라가며 입력 칸을 찾고, 식별용 값만 보내 응답을 모읍니다. Burp에서 복사한 요청·응답 원문이나 JSON 캡처도 같은 형식으로 바꿔 넣을 수 있습니다.
2. **규칙 판단**: 정상 요청(baseline)과 시험 요청의 응답을 비교해 상태 코드, 바이트 길이, 본문 유사도, 리다이렉트 변화를 봅니다. 여기에 SQL 오류 문구, 입력값 반사(원문 그대로인지 인코딩됐는지), 업로드 파일의 확장자와 MIME을 함께 확인합니다.
3. **AI 분석(선택)**: 규칙 근거와 요청·응답을 OpenAI API로 보내 판단 근거를 보강합니다. 호출이나 형식 검증에 실패하면 규칙 기반 결과로 자동 대체합니다.
4. **검증과 저장**: 모든 결과는 Pydantic 모델로 검증한 뒤 `analysis.json`에 저장합니다. 상태는 `CONFIRMED`, `POSSIBLE`, `NOT_CONFIRMED` 세 가지입니다.
5. **담당자 검토**: 담당자가 `review.json`에 `CONFIRMED`, `FALSE_POSITIVE`, `NEW_FINDING`(직접 새로 찾은 항목) 같은 판정과 메모, 증적 경로를 남깁니다. 검토하지 않은 항목은 `PENDING`으로 남습니다.
6. **최종 보고서**: 담당자가 확정한 항목만 모아 최종 보고서와 시큐어코딩 가이드를 만들고 PDF로 변환합니다. 보고서는 JSON 결과만 근거로 쓰고, AI 문장 생성이 실패하면 정해진 형식으로 작성합니다.

<br>

## 안전장치

능동 스캔이 실습 서버 밖으로 나가거나 데이터를 망가뜨리지 않도록 코드에서 범위를 막았습니다.

- `localhost`, loopback, 사설 IP(RFC1918)만 대상으로 허용하고, 공인 IP·외부 도메인과 외부로 가는 리다이렉트는 거부합니다.
- logout, delete, remove, destroy 같은 경로는 탐색과 시험에서 뺍니다.
- 기본 한도는 깊이 3, 페이지 50개, 요청 간격 350ms, 입력 시험 100회입니다.
- SQL Injection·XSS는 식별용 값 하나씩만 쓰고, 업로드 시험에는 `.txt`, `.html` 시험 파일만 보냅니다. 웹셸, 리버스셸, DB 삭제, OS 명령은 보내지 않습니다.
- 결과와 증적에 든 비밀번호, 토큰, 세션 값은 `[REDACTED]`로 가리고, TXT 증적은 파일당 20,000자까지만 읽습니다.
- API 키는 `.env`로만 넣고 저장소에 올리지 않습니다.

<br>

## 결과와 미탐 분석

- AI Scanner는 정상 응답과의 차이를 근거로 SQL Injection 등의 후보를 찾았고, 담당자가 Burp Suite로 재현한 뒤 확정했습니다.
- File Upload를 통한 WebShell 실행은 수동 점검에서는 확인됐지만 스캐너는 찾지 못했습니다. 실제 취약점을 놓친 미탐(False Negative)입니다.
- 업로드 취약점은 업로드, 저장 경로 확인, 파일 접근, 서버 실행까지 여러 단계를 거쳐야 확인됩니다. 스캐너는 실행 가능한 파일을 보내지 않기 때문에 업로드가 받아들여졌는지만으로는 실행 여부를 판단할 수 없었습니다.
- 그래서 XSS와 File Upload는 요청 하나로 확정하지 않습니다. 담당자가 확인한 저장·접근 응답(`verification`)을 함께 넣어야 `CONFIRMED`가 됩니다.

| AI Scanner가 줄여 준 일 | 사람이 판단해야 했던 일 |
|---|---|
| 페이지·입력 칸 탐색과 반복 요청 | 실제 공격 성공 여부 확인 |
| 정상 응답과의 차이로 후보 찾기 | 정상 동작과 취약 동작 구분 |
| 증적 정리와 보고서 초안 작성 | 오탐·미탐 판정과 위험도 결정 |

<br>

## 실행 방법

```bash
git clone https://github.com/MinHyeok39/AI_Scanner.git
cd AI_Scanner/ai_scanner
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\Activate.ps1
pip install -r requirements.txt
cp .env.example .env             # AI 모드를 쓸 때만 AI_API_KEY 입력
```

샘플 입력으로 바로 확인할 수 있습니다. `rules` 모드는 API 키 없이 동작합니다.

```bash
python main.py --input samples/sql_injection.json --mode rules
# results/scan-20260827-sqli-001/ 에 analysis.json, report.md 생성
```

실습 서버를 대상으로 한 능동 스캔과 담당자 검토는 다음 순서입니다.

```bash
python main.py --target http://<실습 서버 IP> --scan --mode rules
python main.py --review   results/active-scan-<날짜시각>/review.json
python main.py --finalize results/active-scan-<날짜시각>/review.json
```

대시보드는 기본값이 시연(mock) 모드라 대상 서버나 API를 호출하지 않습니다.

```bash
cd ../ai_scanner_dashboard
pip install -r requirements.txt
streamlit run app.py
```

테스트는 저장소 루트에서 실행합니다. 보고서 테스트 2개는 위 샘플 결과를 읽으므로 샘플을 먼저 한 번 실행해 둡니다.

```bash
python -m pytest ai_scanner/tests -q                     # 44 passed
cd ai_scanner_dashboard && python -m pytest tests -q     # 29 passed
```

<br>

## 저장소 구조

```text
AI_Scanner/
├── ai_scanner/                  # 진단기 (담당)
│   ├── main.py                  # 실행 진입점: 입력 분석, 능동 스캔, 검토, 최종화
│   ├── active_scanner.py        # 능동 스캔과 안전 한도
│   ├── crawler.py               # 같은 출처 링크 탐색, 위험 경로 제외
│   ├── scan_scope.py            # 사설 IP 대상만 허용
│   ├── raw_http_parser.py       # Burp 원문 → 공통 입력 모델
│   ├── response_analyzer.py     # SQL 오류 문구, 입력값 반사 탐지
│   ├── comparator.py            # 정상 응답과 시험 응답 비교
│   ├── vulnerability_analyzer.py  # 규칙·AI 분석, 실패 시 규칙 결과로 대체
│   ├── review_cli.py            # 담당자 검토 기록
│   ├── finalize.py              # 확정 항목으로 최종 보고서·시큐어코딩 가이드 생성
│   ├── pdf_reporter.py          # Markdown → PDF
│   ├── models/                  # Pydantic 결과 모델
│   ├── policies/                # KISA 웹 점검 항목 연결(참고용, 판정에는 영향 없음)
│   ├── prompts/ samples/ tests/
│   └── README.md                # 입력 형식, 옵션 등 상세 설명
├── ai_scanner_dashboard/        # Streamlit 대시보드 (기본 화면: 팀원, 스캐너 연동: 담당)
├── *.php, company_portal_*.sql  # Cortis 취약 사내 포털과 DB (팀원 구현)
└── README.md
```

<br>

## 기술 스택

| 구분 | 사용 기술 |
|---|---|
| 언어 | Python |
| 분석 | requests, Pydantic, difflib |
| AI | OpenAI API (`.env`의 `AI_MODEL`, 기본값 gpt-5-mini) |
| 보고서 | Markdown, ReportLab |
| UI | Streamlit |
| 점검 환경 | Kali Linux, Burp Suite / 대상 서버 Apache, PHP, MariaDB |
| 테스트 | pytest |

<br>

## 팀 구성

| 맡은 일 | 담당 |
|---|---|
| 취약 사내 포털·DB 구축, 대시보드 기본 화면 | 팀원 |
| 팀 README·문서 정리 | 팀원 |
| 팀장, AI Scanner 개발, 대시보드 연동 | **김민혁** |

<br>

## 안내

이 저장소의 PHP 코드는 학습을 위해 일부러 취약하게 만든 것입니다. 외부와 분리된 실습 환경에서만 실행하고, 허가받지 않은 시스템에 스캐너를 쓰지 마세요.
