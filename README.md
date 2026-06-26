# tomcat-hobby

자작 JVM(`jvm-hobby`) 위에서 도는 **자작 서블릿 컨테이너 / 웹 서버**.
최종 목표: **자작 커널 -> 자작 JVM -> 이 톰캣 -> 웹앱 -> 자작 DB** 의 수직 통합.

---

## 1. 이게 뭔가

진짜 Apache Tomcat이 하는 일의 **본질만** Java로 직접 구현한다:

> **톰캣 = 소켓 + HTTP 파서 + 스레드 풀 + 서블릿 추상화.**
> 그 위의 웹앱은 "서블릿"으로 작성되어 컨테이너가 호출해준다.

이 저장소의 코드는 **`.java`로 작성** -> 실제 `javac`로 컴파일 -> **`jvm-hobby`(자작 JVM)가 실행**한다.
즉 톰캣 자체가 우리 JVM의 첫 대형 "실사용 애플리케이션"이자 통합 테스트다.

```
   HTTP 요청 (브라우저 / curl)
        │  TCP
        v
  ┌───────────────────────────────────────┐
  │  tomcat-hobby (.java)                  │
  │   · ServerSocket accept 루프            │
  │   · HTTP/1.1 요청 파서                   │
  │   · 스레드 풀 (요청당 처리)               │
  │   · Servlet 인터페이스 + 라우팅/디스패처    │
  └───────────────┬───────────────────────┘
                  │ 호출
        웹앱 서블릿 (.java)
                  │ 자작 "JDBC"(native)
                  v
            자작 DB (C)
  ─────────────── 전부 ───────────────
         자작 JVM (C) 위에서 실행
         자작 커널 (C) 위에서 부팅
```

---

## 2. 의존 관계 (중요)

이 프로젝트는 **`jvm-hobby`에 강하게 의존**한다. 진행 전제 조건:

| tomcat-hobby 단계 | 필요한 jvm-hobby 단계 |
|---|---|
| HTTP 파서 (순수 로직) | Phase 6 (String/컬렉션) |
| TCP 서버 | **Phase 7 (소켓·스레드)** — 필수 |
| 웹앱 DB 연동 | Phase 7 + 자작 DB 네이티브 브리지 |
| 자작 커널 위 구동 | Phase 8 (PAL 커널 포팅) |

> **권장 순서: `jvm-hobby`가 Phase 7에 도달한 뒤 톰캣 본격 시작.**
> 그 전까지는 HTTP 파서 같은 "순수 로직"만 표준 JVM(실제 java)에서 선개발해도 됨.

---

## 3. 범위 (Scope)

### 만든다

- TCP 수신 루프 (`ServerSocket` accept)
- **HTTP/1.1 요청 파서** (request line, 헤더, body, `Content-Length`)
- **HTTP 응답 빌더** (status line, 헤더, body)
- **스레드 풀** (요청 동시 처리)
- **서블릿 추상화** — `Servlet` 인터페이스(`service(req, res)`), `HttpServletRequest/Response`
- **라우팅/디스패처** (URL 경로 -> 서블릿 매핑)
- 정적 파일 서빙(최소)
- 데모 웹앱: 자작 DB와 연동된 간단한 CRUD (목록/조회/작성/수정/삭제)

### 안 만든다 (초기)

- 표준 Servlet API 완전 호환(`javax/jakarta.servlet` 전체) — 핵심만 자작 서브셋
- JSP / EL / 템플릿 엔진 — 처음엔 문자열로 HTML 생성
- HTTPS/TLS — 평문 HTTP부터
- HTTP/2, keep-alive 최적화, 청크 전송 — 후순위
- 커스텀 ClassLoader 기반 핫 디플로이 — 후순위

---

## 4. 디렉터리 구조 (예정)

```
tomcat-hobby/
├── README.md            <- 이 파일
├── ROADMAP.md
├── build.sh             <- javac로 컴파일 + jvm-hobby로 실행
├── src/
│   ├── server/          <- ServerSocket 루프, 커넥션 핸들러
│   ├── http/            <- HttpRequest, HttpResponse, 파서
│   ├── servlet/         <- Servlet 인터페이스, 컨테이너, 디스패처
│   ├── pool/            <- 스레드 풀
│   └── db/              <- 자작 DB 연동(자작 "JDBC" 래퍼)
└── webapp/
    └── app/             <- 데모 웹앱 서블릿 + HTML
```

---

## 5. 참고 자료

- *HTTP/1.1* — RFC 7230~7235 (요청/응답 문법의 1차 출처)
- 실제 Tomcat 아키텍처 개념: Connector(소켓/HTTP) <-> Container(서블릿) 분리 구조만 차용
- 서블릿 모델: `service(request, response)` 한 메서드가 본질

---

자세한 단계별 계획은 [ROADMAP.md](./ROADMAP.md) 참고.
