# 💻 네트워크 계산기 (Network Calculator)
[cite_start]2025-2 컴퓨터 네트워킹 과제 #1: Calculator in the Cloud [cite: 1, 2]

[cite_start]본 프로젝트는 자바(Java) 소켓 API와 스레드 풀을 사용하여 다중 클라이언트의 동시 접속을 처리하는 간단한 사칙연산 계산기 서버 및 클라이언트입니다. ]

---

## 1. 🏛️ 아키텍처 (Architecture)
[cite_start]이 서버는 다중 클라이언트의 동시 접속을 처리하기 위해 **Java 스레드 풀(Thread Pool)**을 사용합니다. [cite: 24, 25]

1.  **`ServerEx (main)`**: "안내 데스크" 역할을 합니다. 1234 포트에서 클라이언트의 접속(`accept()`)만 기다립니다.
2.  **`ThreadPool`**: `main`이 클라이언트 접속을 받으면, `ClientHandler` 작업을 스레드 풀에 즉시 제출(`submit()`)합니다.
3.  **`ClientHandler (Runnable)`**: "전담 직원" 역할을 합니다. 스레드 풀의 개별 스레드에서 실행되며, 한 클라이언트와의 모든 통신(Request/Response)을 "bye"를 칠 때까지 독립적으로 처리합니다.



---

## 2. 📋 프로토콜 정의 (Protocol Definition)
[cite_start]클라이언트와 서버 간의 통신은 ASCII 기반 텍스트 프로토콜을 따릅니다. [cite: 12, 17]

### 2-1. 클라이언트 ➔ 서버 (Request)
요청은 공백으로 구분된 세 개의 토큰(Token)으로 구성됩니다.

* **형식:** `COMMAND NUM1 NUM2\n`
* [cite_start]**`COMMAND`**: `ADD`, `SUB`, `MUL`, `DIV` 중 하나 [cite: 22]
* **`NUM1`**, **`NUM2`**: 계산할 숫자 2개

**요청 예시:**
```text
ADD 10 20