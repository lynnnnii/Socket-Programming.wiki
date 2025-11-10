# 💻 네트워크 계산기 (Network Calculator)
- 자바(Java) 소켓 API와 스레드 풀을 사용하여 다중 클라이언트의 동시 접속을 처리하는 간단한 사칙연산 계산기 서버 및 클라이언트입니다.

---

## 1. 🏛️ 아키텍처 (Architecture)
- 이 서버는 다중 클라이언트의 동시 접속을 처리하기 위해 **Java 스레드 풀(Thread Pool)**을 사용합니다.

1.  **`ServerEx (main)`**: 1234 포트에서 클라이언트의 접속(`accept()`)만 기다립니다.
2.  **`ThreadPool`**: `main`이 클라이언트 접속을 받으면, `ClientHandler` 작업을 스레드 풀에 즉시 제출(`submit()`)합니다.
3.  **`ClientHandler (Runnable)`**: 스레드 풀의 개별 스레드에서 실행되며, 한 클라이언트와의 모든 통신(Request/Response)을 "bye"를 칠 때까지 독립적으로 처리합니다.

### 구조도 (Architecture Diagram)
<img width="821" height="476" alt="image" src="https://github.com/user-attachments/assets/2e3ebed4-2dd7-451a-a69b-839d6fcadf1f" />

---

## 2. 📋 프로토콜 정의 (Protocol Definition)
클라이언트와 서버 간의 통신은 ASCII 기반 텍스트 프로토콜을 따릅니다.

### 2-1. 클라이언트 -> 서버 (Request)
요청은 공백으로 구분된 세 개의 토큰(Token)으로 구성됩니다.

* **형식:** `COMMAND NUM1 NUM2\n`
* **`COMMAND`**: `ADD`, `SUB`, `MUL`, `DIV` 중 하나
* **`NUM1`**, **`NUM2`**: 계산할 숫자 2개

**요청 예시:**
>text
ADD 10 20

### 2-2. 📨 서버 → 클라이언트 (Response)

- **형식:** `STATUS_CODE RESULT\n`  
- **`STATUS_CODE RESULT`**: 응답의 의미를 나타내는 3자리 숫자 코드 (HTTP 200, 404와 유사)

| 상태 코드 | 의미 | 설명 |
|------------|---------------------------|----------------|
| **200** | OK(응답 성공) | `200 30`요청이 성공적으로 처리됨. RESULT 필드에 계산 결과가 포함됨. |
| **400** | Bad Request (분모가 0일때) | `클라이언트의 요청 구문이 잘못됨 (0으로 나누기 시도).` |
| **401** | Bad Request (형식 잘못됨) | `클라이언트가 보낸 인자의 개수나 형식이 잘못됨` |

---
