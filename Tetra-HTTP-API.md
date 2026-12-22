# 테트라 HTTP API

디스코드 봇 **테트라**가 볼 수 있는 "마랜디" 디스코드 서버의 데이터를 다른 내부 서비스(마랜디위키 등)가 조회하는 API입니다. 지금은 **멤버 정보**를 제공합니다.

- [REST API](#rest-api)
- [GraphQL API](#graphql-api)

## 개요

### 접속 주소

```
http://mrdash-discord-bot:3100
```

- 운영 서버의 Docker 네트워크(`ddeltas-net`, `mrd-net`) 안에서만 접근할 수 있습니다. 공용 nginx에 연결돼 있지 않아 인터넷에서는 닿지 않습니다.
- 포트는 봇의 환경변수 `BOT_HTTP_API_PORT`로 바꿀 수 있습니다 (기본 `3100`).
- 봇에 `READONLY_API_SECRET`이 설정돼 있지 않으면 API가 열리지 않습니다.

### 인증

`/health`를 빼고 모든 요청에 `Authorization` 헤더가 필요합니다.

```
Authorization: Bearer <READONLY_API_SECRET>
```

MRDash backend의 `/internal` API를 조회할 때 쓰는 **조회 전용 시크릿과 같은 값**입니다. 시크릿 값은 운영 서버의 `.env`에서 관리하며, 이 문서에는 적지 않습니다.

### 데이터 기준

- 모든 값은 **"마랜디" 디스코드 서버 기준**입니다. 그 서버의 멤버가 아니면 조회되지 않습니다.
- 봇이 디스코드에서 받아 두는 멤버 정보를 읽으므로, 디스코드에서 바뀐 내용이 거의 바로 반영됩니다.

## Member 객체

REST와 GraphQL이 같은 필드를 돌려줍니다.

| 필드 | 타입 | 설명 |
|---|---|---|
| `id` | string | 디스코드 사용자 ID |
| `username` | string | 디스코드 사용자명 |
| `globalName` | string \| null | 디스코드 전역 표시 이름 |
| `nickname` | string \| null | 마랜디 서버에서 정한 별명 |
| `displayName` | string | 마랜디 서버에서 화면에 보이는 이름 (별명 → 전역 표시 이름 → 사용자명 순) |
| `displayHexColor` | string \| null | 화면에 보이는 이름 색 `#rrggbb` (색이 있는 가장 높은 역할의 색). 색 있는 역할이 없으면 `null` — 디스코드는 이때 기본 글자색으로 보여줍니다 |
| `avatarUrl` | string | 아바타 PNG(256px) URL. 서버 전용 프로필 사진이 있으면 그것 |
| `roles` | Role[] | 가진 역할. 높은 역할부터, `@everyone` 제외 |
| `joinedAt` | string \| null | 마랜디 서버에 들어온 때 (ISO 8601) |
| `bot` | boolean | 봇 계정 여부 |

**Role**

| 필드 | 타입 | 설명 |
|---|---|---|
| `id` | string | 역할 ID |
| `name` | string | 역할 이름 |
| `hexColor` | string \| null | 역할 색 `#rrggbb`. 색이 없으면 `null` |

> `displayHexColor`가 `null`일 때 검은색(`#000000`)으로 칠하지 마세요. 디스코드에서는 테마의 기본 글자색으로 보입니다.

---

## REST API

모든 엔드포인트는 `GET`이고, 응답은 JSON입니다.

```jsonc
// 성공
{ "success": true, "data": … }
// 실패
{ "success": false, "error": "오류 메시지" }
```

### `GET /health`

봇의 디스코드 연결 상태. **인증 없이** 부를 수 있습니다.

```json
{ "success": true, "data": { "ready": true } }
```

### `GET /members/:discordId`

멤버 한 명을 조회합니다.

```bash
curl -H "Authorization: Bearer $READONLY_API_SECRET" \
  http://mrdash-discord-bot:3100/members/123456789012345678
```

```json
{
  "success": true,
  "data": {
    "id": "123456789012345678",
    "username": "example_user",
    "globalName": "예시",
    "nickname": "예시 별명",
    "displayName": "예시 별명",
    "displayHexColor": "#e91e63",
    "avatarUrl": "https://cdn.discordapp.com/avatars/123456789012345678/…png?size=256",
    "roles": [
      { "id": "234567890123456789", "name": "관리자", "hexColor": "#e91e63" },
      { "id": "345678901234567890", "name": "멤버", "hexColor": null }
    ],
    "joinedAt": "2025-01-02T03:04:05.000Z",
    "bot": false
  }
}
```

마랜디 서버 멤버가 아니면 `404`.

### `GET /members`

전체 멤버를 조회합니다. `data`는 [Member 객체](#member-객체)의 **배열**이고, 서버에 들어온 순서입니다.

```bash
curl -H "Authorization: Bearer $READONLY_API_SECRET" \
  http://mrdash-discord-bot:3100/members
```

```json
{
  "success": true,
  "data": [
    { "id": "123456789012345678", "displayName": "예시 별명", "bot": false, "…": "…" },
    { "id": "876543210987654321", "displayName": "예시 봇", "bot": true, "…": "…" }
  ]
}
```

- 봇 계정도 포함합니다. 사람만 필요하면 `bot`이 `false`인 것만 쓰세요.
- 목록을 다 받지 못하면 일부만 주지 않고 `503`으로 답합니다. 잠시 후 다시 요청하세요.

### `GET /members?ids=<id>,<id>,…`

여러 명을 한 번에 조회합니다. 쉼표로 구분한 ID를 **최대 100개**까지 보낼 수 있고, 중복은 한 번만 조회합니다.

```bash
curl -H "Authorization: Bearer $READONLY_API_SECRET" \
  "http://mrdash-discord-bot:3100/members?ids=123456789012345678,876543210987654321"
```

`data`는 전체 목록과 달리 ID를 키로 하는 객체이고, 멤버가 아닌 ID는 `null`입니다.

```json
{
  "success": true,
  "data": {
    "123456789012345678": { "id": "123456789012345678", "displayName": "예시 별명", "…": "…" },
    "876543210987654321": null
  }
}
```

### 오류 코드

| 상태 | 뜻 |
|---|---|
| `400` | 잘못된 디스코드 ID, `ids`가 비었거나 100개 초과 |
| `401` | `Authorization` 헤더가 없거나 시크릿이 틀림 |
| `404` | 멤버가 아님, 또는 없는 경로 |
| `405` | `GET`이 아닌 요청 |
| `503` | 봇이 아직 디스코드에 연결되지 않음 (시작 직후·재연결 중), 또는 전체 멤버 목록을 받지 못함 |

---

## GraphQL API

### `POST /graphql`

REST와 같은 데이터를 GraphQL로 조회합니다. 필요한 필드만 골라 받을 수 있습니다.

- 헤더: `Authorization: Bearer <READONLY_API_SECRET>`, `Content-Type: application/json`
- 본문: `{ "query": "…", "variables": { … }, "operationName": "…" }` (`variables`, `operationName`은 선택). 최대 100KB
- 조회(Query)만 있고 데이터를 바꾸는 Mutation은 없습니다.

### 스키마

```graphql
type Query {
  "멤버 한 명. 멤버가 아니면 null"
  member(id: ID!): Member
  "여러 명 (최대 100명). ids와 같은 순서, 멤버가 아니면 null"
  members(ids: [ID!]!): [Member]!
  "전체 멤버 (봇 계정 포함, 서버에 들어온 순서)"
  allMembers: [Member!]!
}

type Member {
  id: ID!
  username: String!
  globalName: String
  nickname: String
  displayName: String!
  displayHexColor: String
  avatarUrl: String!
  roles: [Role!]!
  joinedAt: String
  bot: Boolean!
}

type Role {
  id: ID!
  name: String!
  hexColor: String
}
```

필드의 뜻은 [Member 객체](#member-객체)와 같습니다. 스키마 조회(introspection)를 지원하므로 GraphQL 도구에서 스키마와 설명을 불러올 수 있습니다.

### 예시

이름과 이름 색만 조회:

```bash
curl -X POST http://mrdash-discord-bot:3100/graphql \
  -H "Authorization: Bearer $READONLY_API_SECRET" \
  -H "Content-Type: application/json" \
  -d '{"query":"{ member(id: \"123456789012345678\") { displayName displayHexColor } }"}'
```

```json
{ "data": { "member": { "displayName": "예시 별명", "displayHexColor": "#e91e63" } } }
```

여러 명을 변수로 조회:

```graphql
query Members($ids: [ID!]!) {
  members(ids: $ids) {
    id
    displayName
    displayHexColor
    roles { name hexColor }
  }
}
```

```json
{ "variables": { "ids": ["123456789012345678", "876543210987654321"] } }
```

`members`는 보낸 순서대로 돌려주고, 멤버가 아닌 자리는 `null`입니다.

전체 멤버 조회:

```graphql
{ allMembers { id displayName displayHexColor bot } }
```

### 응답과 오류

응답은 GraphQL 표준 형식 `{ "data": …, "errors": [ … ] }`입니다.

| 상태 | 뜻 |
|---|---|
| `200` | 실행함. 잘못된 ID, 100명 초과, 전체 목록 조회 실패처럼 실행 중 오류가 있으면 `errors`에 담기고, 해당 필드나 `data` 전체가 `null` |
| `400` | 쿼리 문법 오류, 없는 필드, `query` 없음, JSON이 아님, `Content-Type`이 `application/json`이 아님, 본문 100KB 초과 |
| `401` | 인증 실패 (`{ "errors": [{ "message": "Unauthorized" }] }`) |
| `405` | `POST`가 아닌 요청 |
| `503` | 봇이 아직 디스코드에 연결되지 않음 |
