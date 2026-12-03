# S. 집 서버: API, 기록 저장, 로그인

프롬프트 하나 = 세션 하나 = PR 하나. `---` 사이를 통째로 복사해서 붙여 넣는다.

범위는 [../v4/az.md](../v4/az.md)의 E절(집 서버)과 H절(로그인과 기록)이다. 집 서피스 프로(Windows)에서 도는 TypeScript API를 만들고, 폰 앱이 기록을 그 서버에 저장하게 한다. 운동 후 규칙 판단(컨디션, 목표, 내일 훈련)은 이 묶음에 없다. 기록이 서버에 쌓인 다음 묶음에서 한다.

## 돌리기 전에 정한 것

2026-12-03에 사용자가 고른 것:

- **로그인은 애플 로그인과 구글 로그인이다.** 서버에 비밀번호를 두지 않는다. 아이폰은 Sign in with Apple, 안드로이드는 Google 로그인이다.
- **개발용 HTTPS 주소는 Cloudflare Tunnel로 연다.** 공유기 포트를 열지 않는다. 주소 이름은 여전히 `<개발용 API 주소>`로만 적는다.

아래는 제안이다. S1이나 S2를 돌리면 승인하는 것이 된다. 빼고 싶은 줄은 돌리기 전에 고친다.

| 제안 | 이유 |
|---|---|
| 서버는 레포 안 `server/` 폴더 | 웹, `mobile/`과 같은 레포. 폰과 서버가 기록 타입을 같이 본다 |
| Node 24 LTS, TypeScript strict, 빌드 없이 Node의 타입 지우기로 `.ts`를 바로 실행 | 웹처럼 빌드 도구가 없다. `tsc --noEmit`는 검사만 한다 |
| HTTP는 Hono(`@hono/node-server`) | 얇고, 운영 서버로 옮길 때 다른 런타임에서도 같은 코드가 돈다 |
| 저장은 SQLite 파일 하나(Node 내장 `node:sqlite`) | 서피스에 DB 서버를 따로 띄우지 않는다. 네이티브 빌드가 없어 Windows에서 설치가 쉽다 |
| 테스트는 `node --test` | 웹의 `tools/test.mjs`와 같은 방식이다 |
| 기록 타입은 `mobile/src/record/types.ts` 하나만 두고 서버는 타입만 불러온다 | 기록 모양을 두 벌로 두지 않는다 |
| 우리 세션 토큰은 무작위 값, DB에는 해시만 | 애플·구글 토큰은 로그인할 때 한 번만 확인한다 |

## 순서와 동시 진행

S1 → S2 → S3 → S4 → S5 → S6 → S7 → S8 차례대로 한다. 세션마다 막히기 쉬운 곳을 하나씩만 둔다.

| 세션 | 하는 일 | 막히기 쉬운 곳 | 어디를 고치나 |
|---|---|---|---|
| S1 | 서버 뼈대 | 빌드 없이 `.ts` 실행, CI | `server/`, CI |
| S2 | API 형식 정하기 (문서만) | 폰·서버가 같이 볼 형식 | `docs/v4/` |
| S3 | SQLite 저장소 | 표 구조와 같은 기록 한 번만 저장 | `server/` |
| S4 | 기록 API | 입력 검사와 사용자 구분 | `server/` |
| S5 | 로그인 서버 쪽 | 애플·구글 토큰 확인 | `server/` |
| S6 | 서피스에 올리기 | Windows 서비스, Cloudflare Tunnel | `server/`, 문서 |
| S7 | 폰 앱이 서버에 저장 | 연결이 끊겼을 때 | `mobile/` |
| S8 | 폰 로그인 화면 | 개발 빌드, 애플·구글 콘솔 설정 | `mobile/` |

- S1~S6은 `server/`와 문서만, S7~S8은 `mobile/`만 고친다. 웹(루트의 html, `src/`, `sw.js`)은 어느 세션도 고치지 않는다. 그래서 `sw.js`의 `CACHE` 번호도 올리지 않는다.
- S1~S6은 `mobile/`을 고치지 않으니, 폰 화면 작업(V 묶음 뒤의 일)과 같이 돌려도 된다. S7, S8은 폰 화면 작업과 같이 돌리지 않는다.
- **S6은 이 클라우드 환경에서 끝나지 않는다.** 스크립트와 설명서까지만 PR로 내고, 실제 설치는 사용자가 서피스에서 한다.
- **S8은 개발 빌드가 깔린 폰과, Apple 개발자 계정과 Google Cloud 프로젝트가 있어야 끝난다.** [../v4/az.md](../v4/az.md) P절은 개발자 계정을 스토어 단계에서 정한다고 적었지만, 애플 로그인은 그 계정이 있어야 시험할 수 있다. S8을 돌리기 전에 계정을 언제 만들지 정한다. 그 전에는 S7까지 개발용 사용자로 돈다.

---

## S1. 서버 뼈대 만들기

```
hoohaa(레포 BeomhyunPark/hoohaa)는 빌드 없는 정적 웹앱(hoohaa.run)과 mobile/의 v4 폰 앱(Expo, React Native, TypeScript)이 있는 레포야. 이번에는 v4의 API 서버를 시작해. 먼저 docs/v4/index.md, docs/v4/platforms.md, docs/v4/az.md의 E절과 H절, docs/tasks/server.md 맨 위의 "돌리기 전에 정한 것"을 읽어.

할 일: 레포 안 server/ 폴더에 서버 뼈대만 만들어 줘. GET /v1/health 하나만 있으면 돼.
1. Node 24 LTS, TypeScript strict, Hono(@hono/node-server)로 만들어.
   - 빌드 도구를 쓰지 마. Node의 타입 지우기로 .ts를 바로 실행해(node src/main.ts). 그래서 enum, 생성자 매개변수 속성처럼 지울 수 없는 문법은 쓰지 않아. tsconfig에 erasableSyntaxOnly, noEmit, verbatimModuleSyntax, allowImportingTsExtensions를 켜고 import에는 .ts 확장자를 적어.
   - package.json의 engines에 node >=24를 적고 .nvmrc 같은 버전 파일도 둬.
   - 앱을 만드는 함수(createApp)와 포트를 여는 main.ts를 나눠. 테스트는 포트를 열지 않고 app.request()로 부른다.
2. GET /v1/health는 {"ok":true,"version":"<package.json의 version>"}를 돌려줘. 요청 기록(로그)은 방법, 경로, 상태, 걸린 시간만 남기고 본문은 남기지 마(나중에 건강 기록이 오가니까).
3. 설정은 환경 변수로만 받아: PORT(기본 8787), HOST(기본 127.0.0.1), DATA_DIR(기본 server/data, .gitignore). 값 읽기는 config.ts 한 곳에서.
4. 테스트는 node --test로. health 응답과, 모르는 경로가 {"error":{"code":"not_found"}} 모양으로 404인지 봐. server/에서 npm test와 npx tsc --noEmit가 통과해야 해.
5. .github/workflows/test.yml에 server job을 따로 추가해(node 24, npm ci, tsc, test). 웹 job과 mobile job은 그대로 둬. 푸시한 뒤 세 job이 모두 초록인지 확인해.
6. server/README.md에 설치, 실행, 테스트 방법을 짧게 적어. Windows PowerShell 명령도 같이 적어(서피스에서 돌릴 거야).

하지 말 것: DB, 기록 API, 로그인, 배포 스크립트, 폰 앱 고치기(뒤 세션에서 해).

규칙:
- 웹(루트의 html, src/, sw.js)과 mobile/은 고치지 마. 레포 루트에 package.json을 만들지 마. node_modules는 server/ 안에만 두고 커밋하지 않아.
- 웹 쪽 테스트(node tools/test.mjs, node tools/check-sw.mjs)와 mobile 테스트도 그대로 통과해야 해.
- 막힌 설정이 있으면 무엇을 시도했고 왜 안 됐는지 PR 본문에 적어. 커밋 전에 trail check를 돌려.
```

---

## S2. API 형식 정하기 (문서만)

```
hoohaa(레포 BeomhyunPark/hoohaa)의 server/는 v4 API 서버 뼈대야(Hono, TypeScript). 이번에는 코드를 쓰기 전에 폰과 서버가 주고받을 형식을 문서로 정해. 먼저 읽을 것:
- docs/v4/platforms.md, docs/v4/center.md, docs/v4/az.md의 E·H·N절, docs/v4/features/health-import.md, docs/v4/features/goal.md
- mobile/src/record/types.ts(WorkoutRecord, RecordOrigin), mobile/src/record/store.ts(RecordStore, SavedUserInput), mobile/src/record/manual-store.ts
- server/README.md, docs/tasks/server.md 맨 위

할 일: docs/v4/api.md를 새로 만들고 docs/v4/index.md의 중심 표에 한 줄 더해. 코드는 바꾸지 마.
1. 공통: 주소는 <개발용 API 주소>/v1/…. JSON만. 오류는 {"error":{"code":"…","message":"…"}} 하나의 모양이고, code 목록을 표로 적어(bad_request, unauthorized, not_found, conflict, too_large, internal). 시각은 ISO 8601 UTC 문자열. 인증은 Authorization: Bearer <우리 세션 토큰>.
2. 기록: 폰의 RecordStore가 하는 일(찾기, 저장, 체감 피로·메모 지우기)과 직접 입력 기록의 고치기·지우기, 지난 기록 목록을 다 할 수 있게 엔드포인트를 정해. 기록은 (source, sourceRecordId)로 찾는다. 같은 키로 다시 저장하면 덮어쓴다(같은 운동을 두 번 저장하지 않는다). 목록은 끝난 시각이 늦은 순이고 cursor로 나눠 받는다. 각 엔드포인트마다 요청과 응답 예시 JSON을 적어.
   - 본문의 기록 모양은 mobile/src/record/types.ts의 WorkoutRecord 그대로야. 다른 이름을 새로 만들지 마. 서버가 붙이는 값(서버가 받은 시각 등)은 따로 둬.
   - 요청 하나의 크기 상한을 정해(심박 샘플이 많은 긴 운동 하나가 들어가야 해). 숫자와 그렇게 정한 계산을 적어.
3. 로그인: POST /v1/auth/apple, POST /v1/auth/google은 각 플랫폼의 ID 토큰(과 nonce)을 받아 우리 세션 토큰과 사용자 정보를 돌려준다. POST /v1/auth/logout. DELETE /v1/me는 계정과 모든 기록을 지운다(애플은 앱 안 계정 삭제를 요구해). 같은 사람이 애플과 구글로 둘 다 들어오면 계정 둘이야. 합치기는 이번에 하지 않는다고 적어.
4. 개발용 사용자: 로그인 화면이 생기기 전(S8 전) 폰과 테스트가 쓸 방법을 정해. 서버 설정 HOOHAA_DEV_AUTH=1일 때만 켜지고, 켜져 있으면 시작할 때 경고를 남기고, 운영에서는 켜지지 않는다는 규칙을 적어.
5. 아직 이 묶음에 없는 것(목표, 운동 후 판단, "어제 추천한 훈련을 했나요?")은 엔드포인트 이름만 "나중"으로 적어 두고 형식은 정하지 마.
6. 문서 맨 아래 "아직 정할 내용"에, 이 문서를 쓰다 정하지 못한 것을 적어.

규칙:
- 문서 말투는 docs/v4/의 다른 문서처럼 짧은 평서문이고, 결정·제안·말한 것을 구분해. 이 PR로 정하는 것은 "제안"이라 적고, 사용자가 머지하면 결정이 된다고 PR 본문에 적어.
- 문서만 바뀌어야 해. trail check를 돌리고, 정한 것은 trail note로 남겨.
```

---

## S3. SQLite 저장소

```
hoohaa(레포 BeomhyunPark/hoohaa)의 server/는 v4 API 서버(Hono, TypeScript, 빌드 없이 node로 .ts 실행)야. 형식은 docs/v4/api.md에 정했어. 이번에는 저장소만 만들어. HTTP 엔드포인트는 S4에서 해.

먼저 읽을 것: server/README.md, docs/v4/api.md, mobile/src/record/types.ts, mobile/src/record/store.ts, docs/v4/features/health-import.md의 "결정"들.

할 일:
1. Node 내장 node:sqlite로 DATA_DIR 안에 hoohaa.sqlite 파일 하나를 연다. WAL을 켜고 외래 키를 켜.
2. 마이그레이션: server/src/db/migrations/에 번호 붙은 .sql 파일을 두고, 시작할 때 아직 안 돌린 것만 차례로 돌려. 이미 돌린 번호는 표에 남겨. 한 번 머지된 마이그레이션 파일은 고치지 않고 새 번호를 더한다고 README에 적어.
3. 표:
   - users: id, 만든 시각.
   - identities: 사용자, provider(apple|google|dev), provider 쪽 사용자 번호(sub), 만든 시각. (provider, sub)는 하나만.
   - sessions: 토큰 해시(SHA-256), 사용자, 만든 시각, 끝나는 시각. 토큰 원문은 저장하지 않아.
   - records: 사용자, source, source_record_id, 끝난 시각(목록 정렬용), 기록 JSON 원문, 서버가 받은 시각, 고친 시각. (사용자, source, source_record_id)는 하나만.
   - user_inputs: 기록 하나에 체감 피로(1~10, CHECK)와 메모(없으면 NULL). 기록이 지워지면 같이 지워져.
4. 저장소 함수(server/src/db/): 기록 저장(같은 키면 덮어쓰기), 키로 찾기, 목록(끝난 시각 늦은 순, cursor), 체감 피로·메모 저장과 지우기, 기록 지우기, 사용자 지우기(모든 것이 같이 지워져), 세션 만들기·찾기·지우기. 모든 함수는 사용자 id를 받고 다른 사용자의 기록에 닿지 않아.
   - 기록 JSON은 WorkoutRecord를 그대로 문자열로 넣어. 서버가 해석해서 칸을 나누는 것은 정렬과 찾기에 필요한 칸만이야.
   - 타입은 mobile/src/record/types.ts에서 import type으로만 가져와. 파일을 복사하지 마. server/tsconfig.json에서 그 파일이 검사되게 하고, mobile 쪽 설정은 고치지 마.
5. 테스트(node --test, 파일 대신 메모리 DB): 같은 키로 두 번 저장하면 하나, 다른 사용자끼리는 같은 키라도 따로, 목록 순서와 cursor, 체감 피로 범위 밖은 거절, 기록을 지우면 체감 피로도 지워짐, 사용자를 지우면 전부 지워짐, 세션은 해시로만 찾음, 마이그레이션을 두 번 돌려도 같음.
6. DB 파일을 그대로 복사하면 깨질 수 있어. 안전하게 한 파일로 떠 두는 백업 함수(VACUUM INTO)와 npm run backup 명령을 만들고 README에 적어.

하지 말 것: HTTP 엔드포인트, 로그인 확인, 폰 앱 고치기, 웹 고치기.

규칙: server/에서 tsc와 npm test, 웹과 mobile 테스트가 통과해야 해. node:sqlite가 실험 기능 경고를 내면 그 상태와 버전을 README에 적어. trail check를 돌려.
```

---

## S4. 기록 API

```
hoohaa(레포 BeomhyunPark/hoohaa)의 server/는 v4 API 서버(Hono, TypeScript, SQLite)야. 형식은 docs/v4/api.md, 저장소는 server/src/db/에 있어. 이번에는 기록 엔드포인트를 만들어. 로그인은 S5에서 해. 이번에는 docs/v4/api.md의 개발용 사용자 방식만 써.

먼저 읽을 것: server/README.md, docs/v4/api.md 전체, server/src/db/, mobile/src/record/types.ts, mobile/src/record/manual.ts(직접 입력 기록의 검사 규칙).

할 일:
1. 인증 미들웨어: Authorization: Bearer 토큰을 해시해서 sessions에서 찾고, 요청에 사용자 id를 붙여. 없거나 끝났으면 401 unauthorized. 개발용 사용자는 HOOHAA_DEV_AUTH=1일 때만 api.md대로 켜고, 켜져 있으면 시작할 때 경고를 한 줄 남겨. 개발용 사용자 토큰을 만드는 npm run dev-token 명령을 둬.
2. api.md의 기록 엔드포인트를 전부 만들어. 응답 모양과 상태 코드는 api.md와 한 글자도 다르지 않게.
3. 입력 검사: 본문이 WorkoutRecord 모양인지 서버에서 다시 본다. 폰을 믿지 않아. 필수 칸, 타입, 체감 피로 1~10 정수, 시각 형식, 요청 크기 상한(api.md의 숫자). 직접 입력 기록(source manual)은 mobile/src/record/manual.ts와 같은 규칙으로 본다. 검사 코드를 폰과 나눠 쓸 수 있으면 그렇게 하고, 못 하면 이유를 PR 본문에 적어. 틀리면 400 bad_request에 어느 칸이 왜 틀렸는지.
   - 메모 글자 수는 제한하지 않는다(health-import.md 결정). 요청 크기 상한만 적용돼.
4. 건강 앱 기록(source apple_health, health_connect)은 측정값을 고치는 요청을 거절해(health-import.md: 건강 앱 기록은 이 앱에서 고치거나 지우지 않는다). 체감 피로와 메모는 고칠 수 있어.
5. 로그에 기록 본문, 메모, 토큰이 남지 않는지 테스트로 봐.
6. 테스트(app.request로): 저장→찾기→목록→고치기→지우기 흐름, 같은 키 두 번 저장, 다른 사용자의 기록은 404(있다는 것도 알리지 않음), 토큰 없음과 끝난 토큰은 401, 개발용 사용자 꺼짐, 틀린 본문마다 400, 상한 넘는 본문은 413 too_large. mobile/src/record/fixtures/의 샘플 두 개를 그대로 보내 저장되는지도 봐.
7. server/README.md에 curl로 기록 하나를 저장하고 읽는 예시를 적어.

하지 말 것: 애플·구글 로그인, 폰 앱 고치기, 운동 후 판단, 웹 고치기.

규칙: api.md와 다르게 만들어야 하는 곳이 있으면 api.md를 같이 고치고 PR 본문에 무엇을 왜 바꿨는지 적어. server/에서 tsc와 npm test, 웹과 mobile 테스트가 통과해야 해. trail check를 돌려.
```

---

## S5. 로그인 서버 쪽 (애플, 구글)

```
hoohaa(레포 BeomhyunPark/hoohaa)의 server/는 v4 API 서버(Hono, TypeScript, SQLite)이고 기록 API가 있어. 로그인은 애플 로그인과 구글 로그인으로 정했어(docs/tasks/server.md 맨 위). 이번에는 서버 쪽만 만들어. 폰 화면은 S8에서 해.

먼저 읽을 것: server/README.md, docs/v4/api.md의 로그인 부분, server/src/db/의 users·identities·sessions, server/src의 인증 미들웨어.

할 일:
1. POST /v1/auth/apple: 폰이 받은 애플 ID 토큰(JWT)과 nonce를 받아 확인해. 애플 공개키(https://appleid.apple.com/auth/keys)로 서명, iss(https://appleid.apple.com), aud(설정의 APPLE_BUNDLE_ID), exp, nonce 해시를 본다. 맞으면 sub로 identities를 찾고 없으면 사용자를 만든다.
2. POST /v1/auth/google: 구글 ID 토큰을 받아 구글 공개키로 서명, iss(accounts.google.com 둘 다), aud(설정의 GOOGLE_CLIENT_IDS, iOS·Android·웹 클라이언트 id 여러 개), exp를 본다. 나머지는 1과 같아.
   - JWT 확인은 직접 짜지 말고 검증된 라이브러리(jose 등)를 써. 공개키는 캐시하고, 모르는 kid가 오면 한 번 다시 받아.
   - 이메일과 이름은 저장하지 마. sub만 쓴다. 꼭 필요하면 이유를 PR 본문에 적고 묻기.
3. 맞으면 우리 세션 토큰(32바이트 무작위, base64url)을 만들어 해시만 저장하고 원문을 한 번 돌려줘. 유효 기간은 api.md대로(정해져 있지 않으면 30일로 하고 api.md에 적어).
4. POST /v1/auth/logout은 그 세션만 지운다. DELETE /v1/me는 사용자와 모든 기록, 세션을 지운다.
5. 같은 IP에서 로그인 요청이 몰리면 막는 간단한 제한을 둬(메모리로 충분해. 숫자와 이유를 적어).
6. 설정: APPLE_BUNDLE_ID, GOOGLE_CLIENT_IDS는 환경 변수로만 받고, 없으면 그 로그인만 꺼진 채로 시작해(시작할 때 한 줄 알림). 실제 값은 아직 없어(Apple 개발자 계정과 Google Cloud 프로젝트가 생기면 넣는다). README에 각 값을 어디서 받는지 적어.
7. 테스트: 실제 애플·구글을 부르지 마. 테스트 안에서 키 쌍을 만들고 공개키 받는 부분을 바꿔 끼워. 맞는 토큰, 서명 틀림, aud 틀림, iss 틀림, 끝난 토큰, nonce 틀림, 모르는 kid, 처음 로그인은 사용자 생성, 두 번째는 같은 사용자, 로그아웃 뒤 401, 계정 삭제 뒤 기록도 없음.

하지 말 것: 폰 로그인 화면, 이메일·비밀번호 로그인, 계정 합치기, 웹 고치기.

규칙: 비밀 값(키, 토큰 원문)을 로그나 커밋에 남기지 마. server/에서 tsc와 npm test, 웹과 mobile 테스트가 통과해야 해. trail check를 돌려.
```

---

## S6. 서피스 프로에 올리기 (스크립트와 설명서)

```
hoohaa(레포 BeomhyunPark/hoohaa)의 server/는 v4 API 서버(Hono, TypeScript, SQLite, 로그인과 기록 API)야. 개발 서버는 집의 서피스 프로(Windows)이고, 개발용 HTTPS 주소는 Cloudflare Tunnel로 연다(docs/tasks/server.md 맨 위). 이 클라우드 세션에는 서피스가 없어. 그래서 이번에는 사용자가 서피스에서 따라 할 스크립트와 설명서까지만 만들어.

먼저 읽을 것: server/README.md, docs/v4/platforms.md, docs/v4/az.md의 E절과 O절.

할 일: server/deploy/windows/와 server/deploy/README.md를 만들어.
1. 설치 순서를 처음부터 끝까지 적어: Node 24 LTS 설치, 레포 받기, server/에서 npm ci --omit=dev, 환경 변수 파일 만들기(예시 파일만 커밋, 실제 파일은 .gitignore), 처음 실행해서 /v1/health 확인.
2. 서버를 Windows 서비스로 등록해 부팅 때 저절로 켜지게 하는 PowerShell 스크립트(install-service.ps1, uninstall-service.ps1). 도구(NSSM, WinSW, 작업 스케줄러 등)를 하나 골라 이유를 적어. 서버는 127.0.0.1에만 열어 둔다.
3. Cloudflare Tunnel: cloudflared 설치, 터널 만들기, 설정 파일 예시(호스트 이름은 <개발용 API 주소>로만 적어), cloudflared도 서비스로 등록. 공유기 포트는 열지 않는다고 적어.
4. 절전: 전원 설정에서 꺼야 할 것(전원 연결 시 절전 안 함, 덮개를 닫아도 아무것도 안 함)을 적고, 그래도 끊길 수 있는 경우(재부팅, 업데이트, 네트워크)를 az.md E절대로 적어.
5. 업데이트 스크립트(update.ps1): 백업(npm run backup) → git pull → npm ci → 서비스 다시 시작 → /v1/health 확인. 실패하면 멈추고 알려.
6. 백업: 매일 한 번 백업을 돌리는 작업 스케줄러 등록 방법과, 백업 파일을 몇 개 남길지. 건강 기록이 들어 있으니 백업 폴더를 어디에 둘지(클라우드 동기화 폴더에 그냥 두지 않기) 적어.
7. 확인 목록: 폰(또는 다른 기기)에서 https://<개발용 API 주소>/v1/health가 열린다, 서피스를 재부팅해도 다시 열린다, 덮개를 닫아도 열린다, 서버를 멈추면 Cloudflare가 오류 페이지를 준다(폰은 이것을 "연결 안 됨"으로 봐야 해. S7에서 쓴다).
8. 스크립트는 PowerShell 문법 검사만이라도 이 환경에서 돌려(pwsh가 있으면). 못 돌린 것은 PR 본문에 "서피스에서 확인 필요"로 적어.

하지 말 것: 실제 주소 이름 적기, 운영 서버, 폰 앱 고치기, 웹 고치기.

규칙: 비밀 값을 커밋하지 마. server/의 tsc와 npm test가 그대로 통과해야 해. trail check를 돌려.
```

---

## S7. 폰 앱이 기록을 서버에 저장하기

```
hoohaa(레포 BeomhyunPark/hoohaa)의 mobile/은 v4 폰 앱(Expo, React Native, TypeScript)이야. 지금은 기록과 체감 피로·메모를 기기에 저장해. server/에는 API 서버가 있고 형식은 docs/v4/api.md야. 이번에는 폰이 그 서버에 저장하게 해. 로그인 화면은 아직 없으니 개발용 사용자로만 해(S8에서 바꿔).

먼저 읽을 것: mobile/README.md, mobile/App.tsx, mobile/src/record/(store.ts, device-store.ts, manual-store.ts, health-reader.ts), mobile/src/screens/, mobile/src/copy/, docs/v4/api.md, docs/v4/features/copy.md, docs/v4/az.md의 O절, server/README.md.

할 일:
1. API 주소는 EXPO_PUBLIC_API_URL로 받아(실제 값은 커밋하지 않아. 예시 .env.example만). 값이 없으면 지금처럼 기기 저장으로 돈다.
2. mobile/src/api/에 API 클라이언트를 둬. 시간 제한(숫자와 이유를 적어), 오류 모양(api.md)을 폰의 오류 종류로 바꾸기, 토큰 붙이기. 토큰은 expo-secure-store에 둬(새 네이티브 의존성이라 개발 빌드를 다시 만들어야 해. PR 본문에 적어).
3. RecordStore와 직접 입력 기록 저장소를 서버로 구현한 것을 하나씩 더 만들어(store.ts 주석대로). 화면 코드는 고치지 않는 것이 목표야. App.tsx에서 주소가 있으면 서버 쪽을 넣어.
4. 연결이 안 될 때: 서피스가 꺼져 있거나 Cloudflare가 오류 페이지를 주는 경우야(az.md O절: 사용자에게 보여야 해). 저장은 실패로 보여 주고 입력한 값은 지우지 않아. 오프라인에 모아 뒀다가 나중에 보내는 일은 이번에 하지 마.
   - 새 문장이 필요해. 문장을 copy.md 표에 "제안"으로 더하고 PR 본문에 승인을 받을 문장 목록을 적어. 화면 문장은 한국어 해요체.
5. 기기에 이미 저장된 기록(직접 입력 기록, 체감 피로·메모)을 서버로 옮길지, 어떻게 옮길지는 정하지 않았어. 이번에는 옮기지 말고, 옮기는 방법 두세 가지를 장단점과 함께 PR 본문에 적어 물어봐.
6. 테스트: 서버 저장소를 가짜 fetch로 시험해(저장, 찾기, 목록, 고치기, 지우기, 401, 시간 초과, Cloudflare 오류 페이지(HTML 응답), 깨진 JSON). 기존 화면 테스트는 그대로 통과해야 해. 연결 실패 화면의 스크린샷을 mobile/tools/ 스크립트로 iPhone·Android 크기에 찍어 docs/screenshots/v4/에 넣고 PR 본문에 붙여.
7. mobile/README.md에 서버에 붙여 실행하는 방법(server/를 로컬에서 띄우고 dev-token 받기)을 적어.

하지 말 것: 로그인 화면, 오프라인 대기열, 기기 기록 옮기기, 운동 후 판단, 실제 건강 앱 읽기, server/와 웹 고치기.

규칙: mobile/에서 npx tsc --noEmit와 npm test, server/와 웹 테스트가 통과해야 해. 커밋 전에 trail check를 돌려.
```

---

## S8. 폰 로그인 화면 (애플, 구글)

돌리기 전에 준비할 것: 개발 빌드가 깔린 아이폰과 안드로이드 폰, Apple 개발자 계정(Sign in with Apple을 켠 앱 id), Google Cloud 프로젝트(iOS·Android OAuth 클라이언트), 그 값으로 정한 `ios.bundleIdentifier`와 `android.package`. 서피스의 서버에는 S5의 `APPLE_BUNDLE_ID`, `GOOGLE_CLIENT_IDS`를 넣어 둔다.

```
hoohaa(레포 BeomhyunPark/hoohaa)의 mobile/은 v4 폰 앱이고, 지금은 개발용 사용자로 server/의 API에 기록을 저장해. 서버의 애플·구글 로그인(POST /v1/auth/apple, /v1/auth/google)은 이미 있어. 이번에는 폰의 로그인 화면을 만들고 개발용 사용자를 걷어 내.

먼저 읽을 것: mobile/README.md, mobile/App.tsx, mobile/src/api/, docs/v4/api.md의 로그인 부분, docs/v4/features/copy.md, docs/v4/center.md, server/README.md의 로그인 설정.

할 일:
1. 아이폰은 expo-apple-authentication으로 Sign in with Apple, 안드로이드는 구글 로그인(지금 Expo SDK에 맞는 방식을 골라 이유를 적어). 아이폰에도 구글 로그인을 넣을지는 묻고, 넣는다면 애플 로그인을 같이 보여 줘(애플 심사 규칙).
2. nonce를 만들어 서버에 같이 보내. 받은 우리 세션 토큰은 expo-secure-store에 둬.
3. 앱을 열 때 토큰이 없거나 401을 받으면 로그인 화면을 보여 줘. 로그인 화면은 테마(mobile/src/theme/)를 쓰고, 애플 버튼은 애플이 정한 모양 그대로야.
4. 설정 화면이나 테마 화면 근처에 로그아웃과 계정 삭제를 둬. 계정 삭제는 한 번 묻고, 지우면 서버의 기록도 모두 지워진다고 알려 줘.
5. 개발용 사용자 경로는 개발 빌드에서만 남기고 스토어 빌드에서는 빠지게 해.
6. 새 문장은 copy.md 표에 "제안"으로 더하고 PR 본문에 승인 목록을 적어. 진단처럼 보이는 말은 쓰지 마.
7. 테스트: 로그인 모듈을 가짜로 바꿔서 성공, 취소, 서버 거절, 401 뒤 다시 로그인, 로그아웃, 계정 삭제 흐름. 실제 폰에서 두 로그인을 해 본 결과(된 것, 안 된 것)를 PR 본문에 적어. 폰 크기 스크린샷도 붙여.

하지 말 것: 이메일·비밀번호 로그인, 계정 합치기, 기기 기록 옮기기(S7에서 물어본 답이 정해지면 따로 해), 운동 후 판단, server/와 웹 고치기(서버 쪽 고칠 것이 보이면 PR 본문에 적어).

규칙: 키와 클라이언트 비밀 값을 커밋하지 마(공개해도 되는 클라이언트 id는 예외지만 그래도 환경 설정으로 받아). mobile/에서 tsc와 npm test, server/와 웹 테스트가 통과해야 해. trail check를 돌려.
```

---

## 이 묶음 다음

기록이 서버에 쌓이면 운동 후 판단 묶음을 쓴다. [../v4/rules.md](../v4/rules.md)의 규칙을 서버의 순수 함수로 만들고(컨디션 → 목표 → 내일 훈련), 목표 입력, 판단 이력 저장, "어제 추천한 훈련을 했나요?"를 차례로 붙인다. 그 전에 [../v4/features/goal.md](../v4/features/goal.md)의 "주간 평균 km를 몇 주로 평균 낼지"와 [../v4/features/tomorrow.md](../v4/features/tomorrow.md)의 "판단 보류의 기준 숫자"를 정한다.
