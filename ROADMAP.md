# tomcat-hobby ROADMAP

자작 JVM 위에서 도는 서블릿 컨테이너. 각 Phase 끝에 확인 가능한 산출물(DoD)을 둔다.

**전제:** `jvm-hobby`가 최소 Phase 6(String/컬렉션), 본격 서버는 Phase 7(소켓·스레드)에 도달해 있어야 함.
초기 순수 로직(HTTP 파서)은 실제 java로 선개발 후, 우리 JVM이 준비되면 이식해도 된다.

각 Phase 표기:  목표 / 구현 / 완료기준 / 학습포인트 / 의존

---

## Phase 0 — HTTP / 소켓 기초 학습

- 목표: HTTP 요청/응답 한 건의 바이트 흐름을 완전히 이해.
- 구현: `curl -v`로 실제 요청/응답 관찰, RFC 7230 request line·헤더·body 구조 정리.
- 완료기준: GET/POST 요청 한 건을 손으로 종이에 적을 수 있다.
- 학습포인트: HTTP는 텍스트 프로토콜. "소켓에서 읽은 바이트 -> 구조체"가 전부다.

---

## Phase 1 — TCP 에코 서버

- 목표: 우리 JVM 위에서 소켓 서버가 뜬다.
- 구현: `ServerSocket.accept()` 루프, 받은 바이트 그대로 응답.
- 의존: jvm-hobby Phase 7 필요.
- 완료기준: `nc localhost 8080`로 접속·에코 확인.
- 학습포인트: 모든 웹 서버의 심장 = accept 루프. 톰캣도 여기서 출발한다.

---

## Phase 2 — HTTP 요청 파서 / 응답 빌더

- 목표: raw 바이트 <-> 구조화된 요청/응답 객체.
- 구현: `HttpRequest`(method, path, query, headers, body) 파서. `Content-Length` 처리.
- 구현: `HttpResponse`(status, headers, body) -> 바이트 직렬화.
- 완료기준: 브라우저로 접속 시 `200 OK` + "Hello" HTML이 렌더링.
- 학습포인트: 파싱은 상태 기계. 헤더 종료(`\r\n\r\n`), body 길이 경계 처리가 핵심 함정.

---

## Phase 3 — 서블릿 추상화 + 디스패처

- 목표: "웹앱 코드"와 "서버 코드" 분리.
- 구현: `Servlet` 인터페이스(`service(HttpServletRequest, HttpServletResponse)`), `HttpServlet` 베이스(doGet/doPost).
- 구현: 라우팅 테이블(경로 -> 서블릿), 디스패처가 요청을 해당 서블릿으로 위임.
- 구현: 정적 파일 서블릿(최소).
- 완료기준: `/hello`, `/time` 등 경로별로 다른 서블릿이 응답. 404 처리.
- 학습포인트: 톰캣의 본질 = `service(req, res)` 한 메서드. 프레임워크가 호출해주는 **역전된 제어(IoC)** 의 원형.

---

## Phase 4 — 스레드 풀 (동시 요청)

- 목표: 여러 클라이언트 동시 처리.
- 구현: 고정 크기 워커 풀 + 작업 큐. accept한 커넥션을 워커에 분배.
- 의존: jvm-hobby의 Thread/synchronized.
- 완료기준: 동시 요청 여러 개가 블로킹 없이 처리됨(부하 간이 테스트).
- 학습포인트: 요청당 스레드 vs 풀의 트레이드오프. 자작 JVM의 동시성 구현을 실전 검증하는 단계.

---

## Phase 5 — 데모 웹앱(CRUD) + 자작 DB 연동

- 목표: **최종 데모 완성.**
- 구현: 자작 "JDBC" 래퍼 — `native` 메서드 -> 자작 DB의 C 함수 직접 호출(쿼리/삽입/삭제).
- 구현: CRUD 서블릿 — 목록(GET `/items`), 조회(GET `/items/{id}`), 작성(POST), 수정, 삭제.
- 구현: 폼 파싱(`application/x-www-form-urlencoded`), HTML 문자열 렌더링.
- 완료기준: 브라우저에서 글 작성->목록->조회->수정->삭제 전 과정 동작. 데이터가 자작 DB에 영속.
- 학습포인트: 네트워크 프로토콜 없는 in-process DB 연동 = 자작 스택만의 특권. 통합의 정점.

---

## Phase 6 — 자작 커널 위 통합 구동 [최종 보스]

- 목표: 전 스택을 자작 커널 부팅 위에서.
- 구현: jvm-hobby Phase 8(PAL 커널 포팅) 완료 후, 톰캣을 그 위에서 기동.
- 의존: jvm-hobby Phase 8 필요.
- 완료기준: **자작 커널 부팅 -> 자작 JVM -> 이 톰캣 -> 웹앱 -> 자작 DB** 가 한 흐름으로 동작.
- 학습포인트: "내가 만든 것만으로 웹 앱이 돈다" — 프로젝트 전체의 결승선.

---

## 마일스톤 요약

| Phase | 한 줄 | 산출물 | jvm-hobby 의존 |
|---|---|---|---|
| 0 | HTTP 이해 | 요청 판독 | — |
| 1 | TCP 서버 | nc 에코 | Phase 7 |
| 2 | HTTP 파서 | 브라우저 Hello | Phase 6~7 |
| 3 | 서블릿/라우팅 | 경로별 응답 | Phase 7 |
| 4 | 스레드 풀 | 동시 요청 | Phase 7 |
| 5 | **데모 웹앱(CRUD)** | 자작 DB 영속 | Phase 7 + DB 브리지 |
| 6 | **커널 통합** | 자작 스택 부팅 | Phase 8 |
