# 국성티처

강사별 학생/시간표/출석 관리 웹앱. 단일 파일 [index.html](index.html)로 되어 있고, 데이터는 전부 Supabase에 저장됨(로컬 파일이나 별도 백엔드 없음).

## 출석 저장 구조

출석은 `gs_attendance` 표에 한 칸당 한 줄(SQL `../국성티처-로그인/7_출석_한칸씩_분리.sql`, 되돌리기 `8_`). 시간대 박스 자유 메모도 `gs_slot_memo` 표에 하나당 한 줄. Realtime은 바뀐 줄만 보낸다.

- 출석·메모는 화면에서 **보고 있는 주차만** 받는다. 2달 지난 주차 출석은 PC 자동 작업이 지운다(`../국성티처-백업/tools/auto.js`).
- 학생 명단·임시 이동은 실시간으로 통째 보내지 않고 DB 트리거가 바뀐 부분을 `gs_changes`에 적는다(`../국성티처-로그인/9_변경분만_전송.sql`). `studentStore` row는 없앴다(아래의 studentStore 설명은 메모리상의 형식을 뜻함).

## 로그인·권한 (2026-12-17)

- 화면 로그인은 이름 선택 + 비밀번호 = Supabase Auth(`<아이디>@gukseong.teacher`, index.html의 `LOGIN_IDS`). 권한은 `gs_accounts` 표(site_admin/admin/teacher/sync).
- `app_data`는 `gs_accounts`에 등록된 계정만 읽고 쓴다(anon 키만으로는 거부). 아래 curl의 `Authorization`에는 anon 키 대신 로그인 토큰을 넣어야 한다. 토큰은 `../국성티처-백업/tools/auth.js`(미니윤철 `config.json`의 `teacherSite` 계정)로 받는다.
- SQL·비밀번호 파일은 `../국성티처-로그인/`(git 밖, 커밋 금지). 강사 추가: `LOGIN_IDS` + `1_계정만들기.sql`에 한 줄 추가 후 실행.
- 홈페이지 SQL에서 `sp_att_*`·`sp_require_admin`을 다시 정의하는 파일을 재실행하면 권한 검사가 사라지므로, 그 뒤에 `2_데이터잠금.sql`을 다시 실행할 것.
- Supabase에 새 표를 만들고 authenticated 정책을 주면 강사 계정도 접근하므로, `2_데이터잠금.sql`을 다시 실행해 홈페이지 관리자 전용으로 묶을 것.

## Supabase 접속 정보

- URL: `https://haaiwbjdlqwrfrvsurxi.supabase.co`
- anon key: index.html의 `SUPABASE_ANON_KEY` (line 503 부근)에 있음 — 이걸로 REST API 직접 조회/수정 가능
- 테이블: `app_data` (컬럼: `id`, `data`, `updated_at`). row 하나에 큰 JSON 덩어리 하나씩 통째로 들어있음:
  - `id = 'teacherDataStore'` → 강사별 학생/시간표
  - 출석은 `app_data`가 아니라 `gs_attendance` 표(`week_key`, `record_key`, `data`)에 **한 칸당 한 줄**. 전송량 때문에 나눔 — 한 row로 다시 합치지 말 것. 전체 조회는 rpc `gs_attendance_all`
  - `id = 'weeklyOverrides'` → 주차별 임시 시간표 이동
  - `id = 'slotFreeMemos'`, `'globalReservations'`, `'smsTemplates'`, `'classroomAssignments'` 등도 같은 방식

**버전 이력 없음**: 이 REST API로는 과거 스냅샷을 조회할 수 없다. 뭔가 잘못 덮어쓰면 사용자에게 원래 값(전화번호 등)을 직접 물어봐야 함.

## 데이터 조회/수정 절차 (curl)

```bash
APIKEY="<SUPABASE_ANON_KEY>"

# 조회
curl -s "https://haaiwbjdlqwrfrvsurxi.supabase.co/rest/v1/app_data?select=id,data&id=eq.teacherDataStore" \
  -H "apikey: $APIKEY" -H "Authorization: Bearer $APIKEY" -o fresh.json

# (python 등으로 fresh.json 수정 → updated.json)

# 반영 (PATCH, upsert 아님 — 이미 row가 있으므로 PATCH 사용)
curl -s -X PATCH "https://haaiwbjdlqwrfrvsurxi.supabase.co/rest/v1/app_data?id=eq.teacherDataStore" \
  -H "apikey: $APIKEY" -H "Authorization: Bearer $APIKEY" \
  -H "Content-Type: application/json" -H "Prefer: return=minimal" \
  --data-binary @payload.json   # payload.json = {"id": "teacherDataStore", "data": {...}}
```

**반드시 지킬 것**: 수정 직전에 항상 최신본을 다시 fetch해서 그 위에 수정을 적용할 것 (다른 사람이 앱에서 그 사이 저장했을 수 있음). 수정 후에는 다시 조회해서 반영 결과를 검증할 것.

## teacherDataStore 구조

`data[강사이름] = { slots: {...}, students: [...] }`

- `slots.{friday|saturday|sunday}` = `[{ id: "slot-<요일>-<타임스탬프>", title: "학교 (시간)" }]`. title에 "청람중3 / 가현중3"처럼 여러 학교가 한 슬롯에 같이 있는 경우가 있음 — 그 슬롯을 공유하는 서로 다른 학교 학생들이 존재한다는 뜻.
- **박스의 주차별 이력**: 박스에 `fromWeek?`(이 주차부터)·`toWeek?`(이 주차까지)·`titles?: [{toWeek, title}]`(옛 이름)를 둔다. 박스를 **데이터에서 지우지 말 것** — 삭제는 `toWeek` 기록이고 학생 `slotIds`는 그대로 둔다. 화면은 `getSlotsForWeek`를 쓴다. 듣던 박스가 모두 종료된 학생은 그 주차 '미배정'에 표시. 미니윤철 `matching-logic.js`의 `currentSlots`도 같은 규칙.
- `students[]` 각 원소:
  - `name`, `phone`, `school`, `parentPhone`
  - `slotId`(단일, 옛날 형식) 또는 `slotIds`(배열, 최신 형식) — 학생이 배정된 시간표 슬롯
  - `firstWeekKey`, `registeredAt` — **이번 주에 신규 등록된 학생에만 있음**. 원래 재원생이던 학생인데 이 필드가 잘못 생기면 "신규 등록"으로 잘못 표시되니 주의. 재원생을 수정할 때 이 필드를 새로 넣거나 건드리면 안 됨.
  - `status: 'deleted'`, `deletedAt`, `deletedWeekKey`, `excludedWeeks` — 퇴원/특정 주차 제외 처리된 학생

- **학생당 레코드는 하나**: 담당 강사 변경·퇴원/복귀 모두 새 레코드를 만들지 않는다 (같은 이름/학교 동시 배정 2명 — 임승현, 황정음 — 만 예외로 강사마다 레코드가 따로 있음).
- 담당 강사 변경(학생 수정 모달의 '담당 강사' 칸, `performTeacherTransfer`): 레코드를 새 강사 목록으로 **옮기고**, 이전 담당 기간을 `prevTeachers: [{teacher, slotIds, fromWeek(없으면 처음부터), toWeek, transferredFrom}]`에 남긴다. 새 담당은 `teacherSince`(적용 주차)부터 출석부에 나타나고 `transferredFrom`/`transferredAt`이 붙는다. 옛 강사 출석부는 `getRosterWithPast`가 `prevTeachers`를 투영(`projectPastAssignment`, 읽기 전용)해서 fromWeek~toWeek 동안만 보여준다. 가시성은 항상 `isVisibleInWeek`. '신규' 빨간 표시는 `isNewInWeek`(firstWeekKey = 최초 등록 주차). 옛 방식(`transferredTo`로 표시된 퇴원 레코드 + 새 레코드)은 2026-10-10에 모두 이 구조로 마이그레이션함.
- 퇴원 → 복귀(`returnDeletedStudent`): 같은 레코드의 `status/deletedAt/deletedWeekKey`를 지우고 `leaves: [{deletedAt, deletedWeekKey, returnWeekKey}]` 이력으로 옮긴다. 퇴원 주차 초과 ~ 복귀 주차 미만은 출석부에서 숨김. 퇴원생 목록은 관리자 모드 전용.

## 동명이인(같은 강사 내 이름 중복) 규칙 — 중요

같은 강사 밑에 이름이 완전히 같은 학생이 둘 이상 있으면 문제가 생길 수 있는 지점들:

1. **출석 체크**: 기록 키가 `이름__슬롯ID` (`getRecordKey`, index.html:1862 부근). **같은 슬롯**을 쓰는 동명이인은 이름이 같으면 키도 같아져서 한 명 체크하면 같이 체크됨. → 이 경우엔 **반드시 이름 자체를 다르게** 해야 함(알파벳 A/B/C 등을 이름 뒤에 붙이는 방식 사용 중).
2. **퇴원 처리 / 완전삭제** (`softDeleteStudent`, `removeStudentPermanently`, `purgeStudentEverywhere`): `overrideKey`(이름+학교, index.html:1221 부근)로 대상을 찾도록 이미 수정해놨음(2026-09-19). 그래서 **학교가 다른 동명이인은 이름이 같아도 이제 안전**함 — 굳이 알파벳 안 붙여도 서로 안 건드림.
3. 그래도 화면에서 헷갈리니, 사용자는 학교가 다른 동명이인도 알파벳(A=먼저 발견된 쪽/원래 있던 쪽, B, C...)을 붙여서 표기하는 걸 선호함. 새로 동명이인을 발견하면 정리 방식을 물어보고 붙여줄 것.

**동명이인 스캔 방법**: `teacherDataStore`의 강사별 `students`에서 `status !== 'deleted'`인 것만 이름으로 그룹핑 → 2개 이상이면 동명이인. 슬롯이 겹치는지(같은 slotId/slotIds) 확인해서 "충돌 위험(같은 슬롯)" vs "안전(다른 슬롯)"으로 구분해서 보고할 것.

## 학생 데이터 잘못 수정됐을 때 대응 순서

1. teacherDataStore를 fetch해서 해당 강사의 students 배열에서 무슨 일이 있었는지 진단 (중복 생성됐는지, 필드가 사라졌는지, 다른 학생 걸 덮어썼는지).
2. 애매하면 추측해서 고치지 말고 사용자에게 구체적으로 물어볼 것 (특히 전화번호처럼 서버에 남아있지 않은 정보는 사용자가 직접 알려줘야만 복구 가능).
3. 수정은 항상 fresh fetch → 수정 → PATCH → 재조회 검증 순서로.
4. `index.html` 코드 자체를 고친 경우엔 git commit + push까지 사용자가 요청하면 진행.
