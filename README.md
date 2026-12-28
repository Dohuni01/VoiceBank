# VoiceBank

버튼과 메뉴가 어려운 사람도 말로 은행 앱을 쓸 수 있게 하자는 생각으로 만든 웹 데모입니다.

공모전 때 팀원들과 만든 코드에서 화면과 간단한 음성 질문만 따로 정리한 저장소입니다.
핀테크 공모전에서 **우수상**을 받은 팀 버전은 [Team11_VoiceBank](https://github.com/2025-The-Pay-FinTech-Hackathon/Team11_VoiceBank)에 있습니다.
5명이 함께 만들었고, 말로 충전하고 송금하는 기능은 팀 버전에만 있습니다.

## 할 수 있는 것

- 말로 화면 이동: "결제 화면으로 가 줘"
- 말로 잔액 질문: "지금 얼마 있어?" (답을 소리로 읽어 줌)
- 버튼으로 충전과 송금 (잔액은 브라우저에 저장)

실제 은행이나 결제 서비스와는 연결되어 있지 않습니다.

## 실행

Node.js 18 이상과 OpenAI API 키가 필요합니다.

```bash
npm install
cp .env.example .env     # Windows cmd에서는 copy .env.example .env
npm start
```

`.env`에 `OPENAI_API_KEY`를 넣고 http://localhost:3000 을 엽니다.
키가 없어도 화면과 버튼은 쓸 수 있습니다. 음성 인식은 Chrome에서 확인하세요.

## 동작 방식

```mermaid
flowchart LR
  A[브라우저 음성 인식] -->|질문 + 잔액| B[Express 서버]
  B --> C[OpenAI]
  C --> B
  B -->|화면 이름 또는 답변| D[화면 이동 / 소리로 읽기]
```

| 주소 | 내용 |
|---|---|
| `GET /health` | 서버 상태, API 키 설정 여부 |
| `POST /askgpt` | `{ "question": "...", "balance": 10000 }`을 받아 답변 반환 |

## 파일

```
server.js   서버
public/     화면
```
