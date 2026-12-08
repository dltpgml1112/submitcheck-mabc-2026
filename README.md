# SubmitCheck

공모전이나 지원사업의 제출 규정과 제출물 초안을 넣으면, 규정을 요구사항 단위로 나누고 요구사항마다 제출물에 근거가 있는지 표로 보여 주는 웹 서비스다. 마지막에 제출해도 되는지를 판정 값 하나로 낸다. 분석은 Upstage Solar Pro 4(`solar-pro4`)가 하고, 서버는 정해진 10개 절 형식으로 받은 보고서를 JSON 으로 바꿔 화면에 넘긴다.

업스테이지가 주최한 Making AI Beneficial Challenge 2026(MABC) 결선 진출작이다. 결선에 오른 50팀 중 하나로 2026-09-19 최종 발표회에서 발표했고, 입상하지는 못했다.

## 배포 주소

https://submitcheck-mabc-2026.vercel.app

2026-12-08 에 확인했을 때 페이지와 `GET /api/analyze` 가 200 을 돌려줬고, 배포된 `index.html` 은 이 저장소의 `index.html` 과 같았다(줄바꿈 제외). 모델을 부르는 분석 요청은 이때 보내 보지 않았다.

## 화면

![규정 칸과 제출물 초안 칸, 분석하기와 예시 데이터로 시연 버튼이 있는 첫 화면](docs/images/screen.png)

한 페이지에 입력과 결과가 같이 있다. 위쪽에 규정 칸과 제출물 초안 칸이 있고, 텍스트를 붙여 넣거나 파일을 올린다. 파일은 PDF, DOCX, TXT, MD 만 받는다. 규정 파일은 한 번에 하나, 제출물 파일은 여러 개를 고를 수 있다. 파일의 텍스트는 브라우저에서 pdf.js 와 mammoth 로 뽑아 입력 칸에 이어 붙이고, 파일 자체는 서버로 보내지 않는다. "예시 데이터로 시연" 버튼은 9개 항목짜리 예시 규정과, 파일명과 쪽수가 규정과 어긋나는 예시 제출물을 채운다.

분석이 끝나면 판정 배너(GO, REVIEW, NO-GO), 전체·통과·경고·미통과 개수와 통과율, 상태별 필터, 요구사항 표, 먼저 할 조치 3개가 나온다. "상세 보고서 보기"를 누르면 10개 절 보고서가 열린다. "분석 결과 내려받기"는 같은 내용을 `submitcheck-report.txt` 로 저장한다. "내 작업"에는 최근 분석 10건이 이 브라우저의 localStorage 에 남아 다시 불러올 수 있다.

## 실행 방법

Node.js 만 있으면 된다. `package.json` 이 없고 설치할 패키지도 없다. 아래 확인은 Node.js 24.18.0 으로 했다. 화면이 쓰는 글꼴, pdf.js, mammoth 는 CDN 에서 받는다.

```bash
git clone https://github.com/dltpgml1112/submitcheck-mabc-2026.git
cd submitcheck-mabc-2026
node local-server.js
```

`http://localhost:3002` 에서 화면이 열린다. 포트는 `PORT` 환경변수로 바꾼다.

지금 `local-server.js` 로는 분석이 되지 않는다. 이 서버는 핸들러를 인자 하나로 부르고 반환값을 응답으로 쓰는데, `api/analyze.js` 는 Vercel 함수 형식인 `handler(req, res)` 로 바뀌었다. 그래서 `/api/analyze` 가 GET, POST 모두 500 을 돌려준다(2026-12-08 확인). 로컬 서버는 화면을 보는 용도로만 쓸 수 있다.

분석까지 돌리려면 Vercel 에 올리고 아래 환경변수를 넣는다. `api/analyze.js` 는 Vercel 이 `/api/analyze` 함수로 잡는다.

| 환경변수 | 필수 | 내용 |
|---|---|---|
| `UPSTAGE_API_KEY` | 예 | Upstage API 키. 서버 함수 안에서만 읽고 응답에는 넣지 않는다 |
| `UPSTAGE_BASE_URL` | 아니오 | 기본값 `https://api.upstage.ai/v1` |

## 구조

```mermaid
flowchart TB
    subgraph WEB1["브라우저 index.html: 입력"]
        IN["규정 칸, 제출물 칸<br/>파일은 pdf.js, mammoth 로<br/>텍스트만 뽑음"]
    end
    subgraph FN["Vercel 함수: api/analyze.js"]
        H["handler<br/>메서드와 입력 확인"]
        P["buildSubmitCheckPrompt<br/>판정 규칙, 규정, 제출물"]
        C["callSolar<br/>temperature 0.2<br/>max_tokens 3000"]
        PS["parseSubmitCheckOutput<br/>10개 절을 필드로"]
        V["validateSubmitCheckOutput<br/>판정 값, 1절, 10절 확인"]
    end
    API["Upstage API<br/>POST /chat/completions<br/>model solar-pro4"]
    subgraph WEB2["브라우저 index.html: 결과"]
        VIEW["판정 배너, 요구사항 표<br/>10개 절 상세 보고서"]
        TXT["보고서 내려받기<br/>submitcheck-report.txt"]
        LS[("localStorage<br/>최근 분석 10건")]
    end
    IN -->|"POST /api/analyze"| H
    H --> P
    P --> C
    C <-->|"호출"| API
    C --> PS
    PS --> V
    V -->|"JSON"| VIEW
    VIEW --> TXT
    VIEW --> LS
```

판정 규칙은 `buildSubmitCheckPrompt` 가 프롬프트 앞에 붙이는 규칙 텍스트에 있다. 서버는 판정을 다시 계산하지 않는다. 모델이 쓴 보고서를 절 단위로 잘라 필드에 담고, 형식이 맞는지만 확인한다. 데이터베이스는 없다.

## 요청 흐름

```mermaid
sequenceDiagram
    actor U as 사용자
    participant B as 브라우저 index.html
    participant F as api/analyze.js
    participant S as Upstage API
    U->>B: 규정과 제출물 입력, 분석하기
    alt 입력 칸 하나가 비어 있음
        B-->>U: 요청을 보내지 않고 결과 영역을 숨김
    else 둘 다 있음
        B->>F: POST /api/analyze
        alt 본문을 읽지 못함
            F-->>B: 400 유효하지 않은 JSON 본문
        else regulation 이나 submission 이 비어 있음
            F-->>B: 400 INSUFFICIENT_INPUT
        else 입력 정상
            F->>S: POST chat/completions, solar-pro4
            alt 키 없음, HTTP 오류, 빈 응답
                F-->>B: 502 REVIEW_REQUIRED, 경고 LLM_CALL
            else 보고서 수신
                S-->>F: 보고서 텍스트
                F->>F: 10개 절 파싱, 형식 확인
                alt SUBMITCHECK REPORT 가 없음
                    F-->>B: 200 REVIEW_REQUIRED, 경고 PARSE
                else 판정 값이나 1절, 10절이 빠짐
                    F-->>B: 200 파싱 결과에 경고 VALIDATE 추가
                else 형식 통과
                    F-->>B: 200 10개 절 JSON
                end
            end
        end
        B-->>U: 200 이면 결과 화면, 400과 502 는 ERROR 배너
    end
```

키가 없으면 모델 요청을 보내기 전에 실패한다. 응답 코드별로 정리하면 아래와 같다.

| 경우 | HTTP | 응답 |
|---|---|---|
| `GET` | 200 | `{"ok":true,"name":"submitcheck-api","model":"solar-pro4"}` |
| GET, POST 외 메서드 | 405 | `{"error":"Method not allowed"}` |
| 본문을 읽지 못함 | 400 | `{"error":"유효하지 않은 JSON 본문"}` |
| `regulation` 이나 `submission` 이 비어 있음 | 400 | `overallGate: INSUFFICIENT_INPUT` |
| 모델 호출 실패 | 502 | `overallGate: REVIEW_REQUIRED`, 경고 `LLM_CALL` |
| 보고서에 `SUBMITCHECK REPORT` 가 없음 | 200 | `overallGate: REVIEW_REQUIRED`, 경고 `PARSE` |
| 형식 확인 실패 | 200 | 파싱 결과 그대로에 경고 `VALIDATE` |
| 정상 | 200 | 10개 절을 담은 JSON, 모델 원문 `raw` 포함 |

화면은 400 과 502 를 받으면 상태 코드와 응답 앞부분 300자를 ERROR 배너에 보여 준다.

## 판정 값

종합 판정은 네 값 중 하나다. 조건은 프롬프트에 넣은 규칙 그대로다.

| 값 | 조건 | 화면 표시 |
|---|---|---|
| `INSUFFICIENT_INPUT` | 규정이나 제출물 중 한쪽이 없음. 서버도 모델을 부르기 전에 이 값으로 400 을 돌려준다 | 입력부족 |
| `BLOCKED` | MUST 요구사항에 FAIL 이 하나 이상 | NO-GO |
| `REVIEW_REQUIRED` | BLOCKED 는 아니지만 필수 요구사항에 PARTIAL, NOT_FOUND, AMBIGUOUS, EXTERNAL_CHECK 가 있거나, 자료가 일부뿐이거나, 규정 충돌, 외부 확인, 평가기준 공백이 있음. 모델 호출이나 파싱이 실패했을 때도 서버가 이 값을 쓴다 | REVIEW |
| `PROVISIONALLY_READY` | 양쪽 자료가 완전하고, 적용되는 MUST 가 모두 PASS 이며, 필수 항목에 모호성과 외부 확인이 없음. 이 경우도 잠정 판정이다 | GO |

요구사항(R-001 부터) 하나의 상태는 아래 순서로 처음 맞는 것을 고른다.

| 순서 | 상태 | 조건 |
|---|---|---|
| 1 | `AMBIGUOUS` | 규정끼리 충돌하거나 해석이 실제로 불분명함. 충돌하면 관련된 요구사항 모두 이 상태 |
| 2 | `EXTERNAL_CHECK` | 업로드, 링크, 계정, 현재 시각처럼 외부 상태를 직접 봐야 함 |
| 3 | `N/A` | 적용 조건이 맞지 않는 것이 제공된 사실로 분명함 |
| 4 | `FAIL` | 직접 근거가 요구사항과 명백히 모순 |
| 5 | `PASS` | 모든 원자 조건에 직접 근거가 있음 |
| 6 | `PARTIAL` | 일부만 충족하거나 간접 근거만 있음 |
| 7 | `FAIL` | 자료가 완전본인데 MUST 근거가 없음 |
| 8 | `NOT_FOUND` | 그 밖에 근거를 찾지 못함 |

평가기준(C-001 부터)은 PASS, FAIL 대신 `COVERED`, `PARTIAL`, `NOT_FOUND`, `AMBIGUOUS` 를 쓴다. 요구사항의 의무 수준은 `MUST`, `SHOULD`, `MAY`, `UNKNOWN`, 검증 유형은 `CONTENT_CHECKABLE`, `EXTERNAL_CHECK`, `INSUFFICIENT` 중 하나다. 규정 자료는 S1, 제출물은 A1 부터 번호를 붙인다.

## 출력 형식

모델은 `SUBMITCHECK REPORT` 로 시작해 아래 10개 절을 이 순서로 한 번씩 쓰고, 마지막 줄을 `최종 상태: <판정 값>` 으로 끝내야 한다. 항목이 없는 절은 NONE, 값이 없으면 UNKNOWN 을 쓴다. 서버는 각 절을 아래 필드로 옮긴다.

| 절 | 제목 | 응답 필드 | 내용 |
|---|---|---|---|
| 1 | Review Scope / 검토 범위 | `scope` | 검토한 자료 범위 |
| 2 | Input Inventory / 입력 자료 | `inventories` | 입력 자료 목록 |
| 3 | Overall Gate / 종합 판정 | `overallGate` | 판정 값 하나 |
| 4 | Requirement–Evidence–Status Matrix / 요구사항 대응표 | `matrixRows` | 요구사항 표 |
| 5 | Rubric Coverage / 평가기준 대응 | `rubricRows` | 평가기준 표 |
| 6 | Blocking Issues / 제출 차단 항목 | `blockingIssues` | MUST 이면서 FAIL 인 항목만 |
| 7 | Warnings & Ambiguities / 경고·모호성 | `warnings` | 실제 충돌과 모호성만 |
| 8 | External Checks / 외부 확인 항목 | `externalChecks` | 외부 상태를 봐야 하는 항목 |
| 9 | Prioritized Action Checklist / 수정 우선순위 | `prioritizedActions` | 조치 목록, 순서는 NOW 또는 NEXT |
| 10 | Submission Handoff / 최종 전달문 | `handoff` | 범위, 판정, MUST 실패 수, 미확인 수, 외부 확인 수와 면책 문장 |

4절 표의 열은 ID, 원자 요구사항과 출처, 의무 수준, 적용 조건, 검증 유형, 근거와 위치, 상태, 판정 이유다. 5절 표의 열은 ID, 평가기준과 출처, 배점, 근거와 위치, 상태, 판정 이유다. 파서는 마크다운 표를 먼저 읽고, 표가 없으면 `- 키: 값` 목록 형식도 읽는다.

판정 값은 3절의 `종합 판정: 값` 이나 `Overall Gate: 값` 에서 먼저 찾는다. 없으면 마지막 줄의 `최종 상태: 값`, 그래도 없으면 본문 전체에서 찾고, 끝내 못 찾으면 `UNKNOWN` 이 된다.

## 시험

```bash
node final-verify.js
```

저장소 루트에서 돌린다. API 키와 네트워크 없이 돈다. 2026-12-08 에 Node.js 24.18.0 으로 돌린 결과다.

| 부분 | 확인하는 것 | 결과 |
|---|---|---|
| 1부 파싱 | BLOCKED 예시 보고서 1건을 `parseSubmitCheckOutput` 으로 읽고 단언 15개 확인(판정 값, 요구사항 3행의 상태, 차단 2건, 조치 2건, 전달문) | 통과 |
| 2부 핸들러 | 정상 입력, 빈 입력, 규정만, GET, 이상한 입력, PUT, 잘못된 JSON 7건과 응답에 키 문자열이 없는지 | 첫 건에서 `TypeError` 로 멈춤, 종료 코드 1 |

2부가 멈추는 이유는 실행 방법 절의 로컬 서버와 같다. 스크립트는 `handler(req)` 가 `{status, body}` 를 돌려주던 이전 형식을 가정하고, 지금 핸들러는 `res` 에 직접 쓴다. 출력에서 핸들러 로그 줄을 빼면 이렇다.

```
=== 파트 1: 파싱 테스트 ===
PASS: BLOCKED 시나리오 파싱
=== 파트 2: API 핸들러 테스트 ===
TypeError: Cannot set properties of undefined (setting 'statusCode')
```

2부 항목 가운데 모델을 부르지 않는 다섯 경우는 같은 날 배포본에 curl 로 확인했다.

| 요청 | 응답 |
|---|---|
| `GET /api/analyze` | 200, `{"ok":true,"name":"submitcheck-api","model":"solar-pro4"}` |
| `POST /api/analyze`, 두 칸 모두 빈 문자열 | 400, `INSUFFICIENT_INPUT` |
| `POST /api/analyze`, 규정만 있음 | 400, `INSUFFICIENT_INPUT` |
| `POST /api/analyze`, JSON 이 아닌 본문 | 400, `유효하지 않은 JSON 본문` |
| `PUT /api/analyze` | 405 |

## 폴더 구조

```
api/analyze.js         Vercel 함수. 프롬프트 조립, Solar 호출, 보고서 파싱과 형식 확인
index.html             서비스 화면 전체. 입력, 파일 텍스트 추출, 결과, 내려받기, 내 작업
index-landing-v3.html  랜딩 페이지 시안. API 를 부르지 않는 정적 페이지
index-landing-v5.html  랜딩 페이지 시안. 정적 페이지
local-server.js        로컬 정적 서버, 기본 포트 3002
final-verify.js        파싱과 핸들러 확인 스크립트
```

## 한계

- 결과는 제공한 자료 범위의 잠정 점검이다. 공식 접수나 심사 결과를 보장하지 않는다. `PROVISIONALLY_READY` 도 마찬가지다.
- 실제 업로드, 링크, 계정, 현재 시각처럼 외부 상태를 봐야 하는 항목은 서비스가 확인하지 않고 `EXTERNAL_CHECK` 로 남긴다.
- 판정은 모델이 프롬프트 규칙을 따라 내린다. 서버는 상태 결정 순서나 판정 조건을 다시 계산하지 않는다. 같은 입력에 같은 판정이 나오는지는 재 보지 않았다(temperature 0.2).
- 형식 확인이 느슨하다. 판정 값과 1절, 10절만 보고, 2~9절은 빠져도 빈 목록으로 통과한다.
- 모델 응답 상한이 `max_tokens` 3000 이다. 요구사항이 많은 규정에서 보고서가 잘리는지는 확인하지 않았다.
- PDF 는 글자 층만 읽는다. OCR 이 없어서 스캔한 PDF 에서는 텍스트가 나오지 않는다.
- `local-server.js` 와 `final-verify.js` 2부는 핸들러 형식이 바뀐 뒤 고치지 않아 지금 코드와 맞지 않는다.

## 라이선스

All rights reserved.
