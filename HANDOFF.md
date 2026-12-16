# 만나방 — 인수인계서 (HANDOFF)

> **대상**: 이 저장소를 이어서 수정·배포할 사람 또는 AI
> **기준 커밋**: `5a5612f` (2026-11-17, "나이 표기를 한국나이로 전체 통일")
> **기준 파일**: `index.html` — **약 4,220줄 / 235,393 bytes**, 단일 파일
> **라이브**: <https://jy-yi.github.io/manna-bang/> (GitHub Pages, `main` 루트, 빌드 방식 legacy)

이 문서만 읽고도 ① 화면 문구 수정 ② 필드 추가 ③ 매칭 단계 변경 ④ 권한/주선자 관리 ⑤ Supabase 실전 전환까지 이어갈 수 있게 정리했습니다. 줄 번호는 위 기준 커밋의 `index.html` 기준입니다 — **코드를 고치면 줄 번호는 밀리므로, 먼저 아래 "앵커"로 찾고 줄 번호는 참고용으로만 쓰세요.**

---

## 0. 30초 요약

- **무엇**: 지인 소개 기반 프라이빗 소개팅 중매 웹앱. 소개팅 대상 = **매물**(번호로 관리), 프로필을 올린 사람 = **주선자**.
- **어떻게**: 빌드 없는 Vanilla HTML/CSS/JS. 화면·로직은 `index.html` 한 파일, 서버 연결은 `cloud.js` 한 층. **실전 데이터는 Supabase(Postgres + Storage + Auth)**, 사진은 비공개 버킷 + 서명 URL.
- **누가**: 주선자 모드(이름 + 개인 비번, 1시간 유지) / 손님 모드(입장코드, 탭 닫으면 해제, 읽기 전용). 방장(종윤, `is_owner`)은 ⚙️ 방장 관리에서 주선자 추가·비번 초기화·비활성.
- **핵심 흐름**: 매물 등록(사진 필수) → 목록·검색 → 상세에서 **💌 매칭 제안** → **현황판**에서 단계 진행(제안중→일정 조율→만남 완료→애프터→성사/패스) → 매칭 단위 **마담 리뷰** → 랭킹(성사×10 + 진행×3 + 보유×1).
- **모드**: 기본은 **실전(Supabase)**. 게이트 아래 **샘플 모드로 둘러보기**는 예전 `localStorage` 방식 그대로 남아 있어 인터넷·서버 없이도 발표·검증이 된다.

---

## 1. 절대 규칙 (확정된 것 — 바꾸기 전에 반드시 확인)

이 규칙들은 실제 사용 과정에서 겪은 문제를 고쳐 정한 것입니다. 새 기능을 넣다가 이걸 깨면 회귀입니다.

| # | 규칙 | 이유 / 근거 |
| --- | --- | --- |
| 1 | **`index.html`이 앱 본체.** 화면·로직은 `index.html` 안에서 고치고, 서버 호출은 `cloud.js` 층에서만 한다. 빌드 도구는 여전히 쓰지 않으며, 외부 라이브러리는 supabase-js 하나만(`vendor/`에 고정). | GitHub Pages에 정적 파일로 배포하는 구조. VS Code·npm 빌드 없이 바로 고쳐 올린다. |
| 2 | **개인정보 비노출.** 실명 대신 `매물 #07` 번호를 쓴다. 실명·연락처·상세 주소·실제 사진·비밀번호 실제 값을 코드·문서·커밋 메시지에 넣지 않는다. | 공개 저장소. 지인 정보가 곧 유출이다. |
| 3 | **나이는 전부 한국나이** — `koreanAge()`(1524) = `올해 - 출생연도 + 1`. 만나이 표기 금지. 목록·상세·현황판·공유 문구·검색·폼 힌트가 모두 이 함수를 거친다. | "만나이 같다?"는 지적을 받고 전면 통일했다. 새 화면을 만들어도 `koreanAge()`만 쓴다. |
| 4 | **용어는 '주선자'로 통일.** '중개사·중매인' 금지. 후기 기능 이름은 **'마담 리뷰'** 고정. | 탭·헤더·카톡 문구까지 전부 바꾼 상태다. |
| 5 | **모바일 뒤로가기 스택 유지.** 모달은 `history.pushState`/`popstate`로 엔트리를 **하나만** 쌓고, X·딤 닫기는 `history.back()`으로 함께 정리한다(§7.10). | 뒤로가기 한 번에 사이트가 닫히던 문제, 두 번 눌러야 닫히던 문제를 둘 다 고친 상태다. |
| 6 | **카톡 문구 포맷 유지**: `#` 금지 → `07번 매물`, `navigator.share`에 **title 넘기지 않기**, 빈 줄로 문단 구분, `· ` 항목 줄. | `#31`은 카톡에서 해시태그로 파랗게 링크되고, title을 같이 넘기면 "제목 - 본문"으로 제목이 두 번 보인다. |
| 7 | **손님 모드는 철저히 읽기 전용.** 현황판 탭·등록/수정/삭제·메모·리뷰·사진 저장/공유 전부 비노출. | 지인 외 사람이 링크로 들어오는 경로라 쓰기 권한이 새면 안 된다. |
| 8 | **사진은 필수 1~5장**, 긴 변 **900px / JPEG 0.78** 압축, **첫 장이 대표**. | 용량(localStorage 약 5MB) 보호 + 카드 로딩 속도. |
| 9 | **상태·매칭 단계 변경은 담당 주선자만**(`canManage`, `actAllowed`). | 남의 매물 상태를 바꾸면 현황판 전체가 어긋난다. |
| 10 | **저장 실패 시 롤백.** `save()`가 false면 화면 상태를 되돌리고 "사진 용량이 커서 저장하지 못했어요" 안내. | quota 초과로 화면과 저장본이 갈라지던 문제. `restoreAsset()`(3283) 참고. |
| 11 | **375px 모바일 우선.** 카드·현황판·모달은 375px에서 깨지지 않아야 하고, 340px 이하 구간은 별도 규칙이 있다(840–849행). | 주선자들이 전부 휴대폰으로 쓴다. |

---

## 2. 현재 상태

| 항목 | 값 |
| --- | --- |
| 저장소 | `jy-yi/manna-bang` (Public, 기본 브랜치 `main`) |
| Pages | `status: built`, `source: main /`, `https_enforced: true`, 라이브 200 |
| 파일 | `index.html`, `cloud.js`, `vendor/supabase-js-2.119.1.min.js`, `og-image.png`(1200×630), `icon-512.png`, `apple-touch-icon.png`(180), `README.md`, `HANDOFF.md` · 서버 정의(`schema.sql`, `functions/manna-admin/index.ts`, `config.toml`)는 공개 저장소에 두지 않고 별도 보관 |
| 외부 의존 | Pretendard Variable CDN (`cdn.jsdelivr.net`) 1개 + Supabase(`pzvlgehxokxpsinlshua`) |
| 저장 키 | 실전: `mannabang.auth.v2`(주선자 세션+토큰), `mannabang.guest.v2`(손님) · 샘플: `mannabang.prototype.v3`, `mannabang.emoji.v1` |
| 공개 공유 링크 | `?share=TOKEN`(매물 1건, 7일) · `?match=TOKEN`(매칭 1쌍, 7일) · `?match=TOKEN&only=from\|to`(매칭 링크의 1인 열람) · `?invite=TOKEN`(본인 등록, 7일) |
| 디버그 훅 | `window.__mannabang` — 콘솔에서 `state`, `demo`, `openAdmin()`, `filtered()` 등 확인 가능 |

### 저장 키 상세

| 키 | 저장소 | 내용 | 수명 |
| --- | --- | --- | --- |
| `STORAGE_KEY = 'mannabang.prototype.v3'` (1270) | localStorage | `{session, assets[], matches[], seq{}}` 전체 | 직접 초기화 전까지 |
| `AUTH_KEY = 'mannabang.auth.v1'` (1271) | localStorage | `{mode:'agent', session:'agN', expiresAt}` | `AUTH_TTL` = 1시간 (1273) |
| `GUEST_AUTH_KEY = 'mannabang.guest.v1'` (1272) | sessionStorage | `{mode:'guest', session:'guest'}` | 탭을 닫으면 해제 |
| `EMOJI_KEY = 'mannabang.emoji.v1'` (1388) | localStorage | `{ag1:'🌿', ag2:'🧭', ...}` | 영구 |

> 스키마를 바꿀 때는 **키 이름의 `.v3`를 올리고 `migrate()`(1701)에 이전 데이터 보정을 추가**하세요. 기존 사용자(주선자들)의 브라우저에 데이터가 남아 있습니다.

### 최근 변경 (2026-12-17, 초대 링크 유효기간 3일 → 7일)

- **등록 요청 링크(`?invite=`)의 유효기간을 3일 → 7일로 늘렸습니다.** 매물 1건 공유(`?share=`)·매칭 1쌍 공유(`?match=`)는 원래 7일이라 **손대지 않았습니다**.
  - 서버: `asset_invites.expires_at` 기본값 `interval '7 days'`, `manna_create_invite`가 insert 시 `now() + interval '7 days'`를 직접 계산해 넣습니다(`downloads/manna-bang-supabase-backup/patch_invite_pending.sql`). **기존 운영 DB는 `alter table public.asset_invites alter column expires_at set default (now() + interval '7 days');` 만 실행하면 되고**, 함수 본문까지 바꿀 때는 파일의 `manna_create_invite` 정의를 다시 실행합니다(`create or replace`라 안전).
  - 프론트: 링크 모달 fallback `7일 뒤 만료`, 카톡 멘트 fallback(`expiresAt`이 없을 때만) `· 링크는 7일 동안 쓸 수 있어요.`, 초대 페이지 fallback `7일 동안 등록 가능해요!`, 만료 안내(`invBad`) `초대 링크는 7일 동안만 쓸 수 있어요.` — **실제 만료 일시는 여전히 서버 `expires_at`을 그대로 표시**하므로 평소 화면에는 날짜만 보입니다.
  - 이미 발급된 링크는 원래 만료 시각(3일 기준)을 그대로 유지합니다. **새로 만드는 링크부터 7일**입니다.
  - 검증: `manna-bang-verify/verify-invite.py` **111/111**(2026-12-14 게시→상세 닫힘→신규 등록 알림 팝업 흐름에 맞춰 스크립트를 고쳤고, 이번 변경 검사 5개를 더했습니다 — `'3일'` 잔여 0·fallback 4종). `verify-share.py` 84/84 · `verify-matchshare.py` 227/227 · `verify-modaltop.py` 76/76 · `verify-dynwm.py` 167/167 도 그대로 통과. 운영 DB 적용 뒤 확인: `column_default = (now() + '7 days'::interval)`, 함수 본문 `interval '7 days'` true / `'3 days'` false, 기존 초대 15건은 모두 원래 3일 만료 그대로(소급 변경 없음), 트랜잭션 안에서 기본값 insert 시 `ttl = 7 days`.

### 최근 변경 (2026-12-14, 현황판 필터 컴팩트화 — 관계 1줄 + 단계 드롭다운)

- **매칭 현황판 상단 필터를 6줄 → 2줄로 줄였습니다.** 사용자가 필터 화면을 캡처로 보내며 "여기 너무 과하다 다른 레이아웃 없어?"라고 했고, 선택 카드에서 **"2️⃣ 관계 1줄 + 단계 드롭다운(전체 ▾)"**를 골랐습니다.
  - 이전: 관계 칩 4개가 2×2(≤430px는 `.bchips`가 `grid-template-columns:1fr 1fr`), 단계 칩 8개가 4×2 — 필터만 6줄·약 370px를 차지해 첫 매칭 카드가 첫 화면에서 밀려났습니다.
  - 지금: **관계 칩 1줄**(`.bchips` `flex-wrap:nowrap` + `overflow-x:auto`, 스크롤바 숨김) + **헤더(`.board-head`) 오른쪽 단계 `<select id="boardStageSel">`**(`appearance:none` + `▼` 캐럿, 걸리면 코랄 그라데이션). 필터 영역 실측 **75px**(360/390/430px) — 이전의 1/5.
  - 좁은 화면(≤430px)은 칩 라벨을 `받은 제안`·`보낸 제안`으로 짧게(`.cs`/`.cl` 두 벌 + CSS로 교체), 이모지는 숨기고, 340px 이하는 간격·패딩을 한 번 더 조여 **320px에서도 1줄**. 관계 칩 폭 360px 310/328px → 넘침 0.
  - 단계 옵션: `전체 (N)` … `만남 후 종료 (N)`, 관계 필터를 바꾸면 옵션 숫자를 그 관계 기준으로 다시 계산(`stageDefs`), 고른 단계가 사라졌을 때(옛 `패스`)는 `전체`로 복귀. 옛 `패스` 잔여 건이 있으면 `패스(옛)` 옵션을 추가.
  - 기능은 그대로: `boardRelationMatch()` AND 교차, `boardLive`/`boardPast`, 0건 빈 상태 + `필터 초기화`(`boardFilter`·`boardStageFilter` 모두 `all`), `제안 거절`/`만남 후 종료` 분리, 손님 모드(관계 칩 1개·드롭다운 동작). 브라우저가 `<select>` 값만 되살리는 경우를 위해 `pageshow`에서 `boardStageSel`↔`boardStageFilter`를 맞춥니다(12-10 필터 폼복원 이슈와 같은 대응).
  - 제거: `#boardStageChips` 블록과 `[data-bstage]` 클릭 분기. `window.__mannabang.setBoardStageFilter()`는 그대로 남아 검증 스크립트가 씁니다.
  - 검증: `manna-bang-verify/verify-boardfilter.py` **349/349**(360·390·430·1280 — 옵션 8개·건수·선택·교차·빈 상태·초기화·손님 모드·관계 칩 1줄·필터 높이 ≤100px·가로 넘침/칩 잘림 0·첫 카드가 첫 화면에 보임·콘솔 오류 0). 기존 `verify-filterform.py` 65/65 · `verify-heartcenter.py` 132/132 · `verify-proposedir.py` 27/27 도 그대로 통과.
  - 스크린샷: `downloads/만나방_필터컴팩트_20261214.png`(390×900 첫 화면, `만남 후 종료` 선택 상태).

### 최근 변경 (2026-12-08, `?match=` 카드별 `📤 내 매물에게 공유` · 1인 열람 `&only=`)

- **매칭 페이지(`?match=TOKEN`)의 두 카드에 `📤 내 매물에게 공유` 버튼을 넣었습니다.** 사용자가 캡처를 보내며 "이 화면에서도 공유 버튼 노출되게 해줘 / 이 공유하기 버튼 말고 내 매물에게 공유하기 버튼 말이야"라고 요청한 것.
  - 위치: 각 카드의 **이름·요약 바로 아래(스펙 표 위)** — 사진 아래로 내려가지 않아도 390×844 첫 화면에서 두 버튼이 다 보입니다(스크롤 없이). 카드 폭 172px에서 버튼 154px, `white-space:nowrap`·`font-size:10px`(≤859px)로 한 줄, 줄바꿈·가로 넘침 없음.
  - 동작(`msOnlyShare(side)`): 새 토큰을 만들지 않고 **`?match=TOKEN&only=from|to`** 주소를 만들어 공유합니다. 서버 `match_share_view`가 이미 양쪽 프로필을 내려주므로 **로그인·DB 수정·추가 함수가 필요 없습니다**(현황판의 `?share=` 링크 발급과 달리 `createShare` 를 부르지 않음).
  - 공유 시트: `{ title:'💘 소개팅 상대를 소개해 드려요', text:본문, url:only링크 }` — 본문은 `matchOwnerShareText`(현황판과 같은 1인 소개 멘트: 헤더 → `📌 07번 매물 (여성)` → 상대 스펙 → `👉 마음에 들면 편하게 알려 주세요. 사진은 아래 링크에서 볼 수 있어요.`)에서 **맨 아래 링크·`· 사진 포함…` 두 줄만 뺀 것**(링크는 url 칸으로 가므로 카톡에서 링크가 두 번 찍히지 않음). 미지원·실패(AbortError 제외)면 **링크까지 들어 있는 전문**을 클립보드로 복사하고 `내 매물에게 보낼 멘트를 복사했어요 📤` 토스트.
  - 매칭 링크의 프로필은 `id` 없이 번호(`no`)만 내려오므로 `msOnlyAsset()`이 `no`에서 `id='p7'`을 만들어 **`00번 매물`이 되지 않게** 했습니다(`shareAssetNo` → `assetNo`가 `id`를 읽음).
  - 만료·중지·삭제·공개 전 화면에서는 `#msContent`가 숨겨지므로 두 버튼도 함께 사라집니다.
- **1인 열람 (`?match=TOKEN&only=from|to`)** — `initMatchOnly()`가 `#matchShareScreen` 대신 **기존 1인 공유 화면(`#shareScreen`)** 에 그 사람 카드 1장만 그립니다.
  - 같은 `fetchMatchShare(TOKEN)` 한 번으로 받은 `r.from`/`r.to` 중 고른 쪽만 `shareData = {no, asset, reviews}` · `sharePhotos` 로 옮겨 `renderShare()`를 그대로 재사용 — 사진 슬라이드·스와이프·도트·라이트박스·동적 워터마크(그 사람 번호)·스펙 5칸·코멘트·공개 마담 리뷰가 1인 공유 페이지와 똑같이 나옵니다.
  - **비노출**: 상대편 프로필, `💌`, `보내는 분`/`받는 분` 태그, 상대 매물 번호, 매칭 만료 일시, 담당 주선자·비고·진행 기록 — 화면 텍스트에도 DOM에도 없습니다(검증: `data-side` 문자열 부재, `#msContent` 비어 있음).
  - `only`가 `from`/`to`가 아니면 기존 2인 매칭 화면 그대로. 만료·중지·없음은 1인 공유 페이지와 같은 안내(`링크를 보내준 분에게 …`)로 끝냅니다.
  - boot: `else if(MATCH_TOKEN && MATCH_ONLY) initMatchOnly();` 를 `initMatchShare` 앞에 둡니다.
- **검증**: `manna-bang-verify/verify-matchshare.py` **227/227** — A4(두 카드 버튼 노출·라벨·172px 카드 안 한 줄·미잘림, from→`only=from` / to→`only=to` 공유 시트 payload, 본문에 상대편·매칭 맥락·비고·담당 없음, 링크는 url 칸만, 새 링크 생성 없음, AbortError 조용히, 실패·무지원 시 전문 복사+토스트), A5(`only=from`·`only=to` 1인 화면·1장·워터마크·비노출·360px, `only=both` → 2인 화면, 만료·중지·없음 안내). 기존 `verify-pairshare.py` 54/54 · `verify-share.py` 84/84 · `verify-invite.py` 106/106 · `verify-modaltop.py` 76/76 · `verify-dynwm.py` 167/167 도 그대로 통과.
- **스크린샷**: `downloads/만나방_매칭공유_내매물공유버튼_20261208.png`(390×844 첫 화면, 두 카드 버튼) · `downloads/만나방_매칭공유_1인뷰_20261208.png`(390×844, `only=from` 1인 화면).

### 최근 변경 (2026-12-08, `?match=` 모바일 좌우 2열 · 현황판 `📤 내 매물에게 공유`)

- **`?match=` 페이지를 모바일에서도 좌우 2열(양옆)로 바꿨습니다.** 두 사람을 한 번에 보려고 만든 페이지인데 375px 이하에서는 위아래로 쌓여 한 화면에 한 명밖에 안 들어왔습니다.
  - `.msp-pair` 기본값 = `minmax(0,1fr) 18px minmax(0,1fr)` (보내는 분 카드 ↔ 💌 ↔ 받는 분 카드). 좁은 카드에 맞춘 타이포는 **≤859px** 구간에만 — 스펙 1열·카드 패딩 8px·카드 제목 14px·스펙 값 11px·태그/칩 9.5px·화살표 24px·도트 5px. **560~859px**는 한 단계 키운 중간값(스펙 값 12px 등).
  - 잘림·가로 스크롤 방지: `.sh-sum`·`.spec dd`·`.opt-row .v`에 `overflow-wrap:anywhere`, 태그·칩은 `white-space:normal`, `.opt-row`는 좁은 카드에서 라벨/값 세로 배치. 사진은 3:4 비율 그대로 `object-fit:cover`(찌그러짐 없음).
  - 카드 폭: 360px 화면 157px · 390px 172px · 430px 192px. ≥860px는 기존 그대로(카드 폭 ~476px @1280, 💌 44px). 슬라이드·스와이프·라이트박스 핀치·동적 워터마크 모두 그대로 동작.
- **현황판 카드에 `📤 내 매물에게 공유`를 추가했습니다.** `📤 제안 공유`가 *상대 주선자*에게 두 사람 제안서(`?match=`)를 보내는 것이라면, 이 버튼은 **이 매칭의 상대 매물 1건만** `?share=TOKEN`(7일)으로 만들어 **내 매물 본인(지인)에게** 보냅니다. 지인은 자기 프로필 없이 상대 한 사람만 보고 마음을 정할 수 있습니다.
  - 노출: 내 매물이 낀 진행 중 매칭 전부(보냄·받음 양방향). 둘 다 내 매물이거나 둘 다 남의 매물이면 보낼 지인이 없어 그리지 않습니다(`boardShareMinePair(m)`).
  - 동작: `doBoardShareMine(mid)` → `openAssetShareLink(상대매물.id, {mid, mineId, otherId})` — 기존 🔗 정보 공유 모달(`#shareOverlay`)을 그대로 재사용하고 `assetShareData.context`로 매칭 맥락만 얹습니다. 모달 제목 `📤 내 매물에게 공유`, 안내 `… 매물 #03 1건만 … 매물 #01 본인에게 그대로 전달하면 돼요`, meta `매물 #01 님께 보내는 매물 #03 소개 · …까지 · 새로 만들었어요`, `👀 받는 사람 화면 미리 보기`.
  - 멘트(`matchOwnerShareText`): `💘 소개팅 상대를 소개해 드려요` → `📌 03번 매물 (남성)` → 상대 스펙(`shareSpecCore` + `shareSpecExtra(a, {noMemo:true})`) → `👉 마음에 들면 편하게 알려 주세요. 사진은 아래 링크에서 볼 수 있어요.` → `?share=` 링크 → `· 사진 포함 상세 프로필 (7일 동안 열람 가능)`. **내 매물 스펙·비고·담당 주선자·`#`는 넣지 않습니다.**
  - 회귀 방지: `assetShareText(d, a)`가 `d.context`가 없으면 예전 `assetShareKakaoText` 문구를 그대로 씁니다 — 상세 `🔗 정보 공유`와 `📤 제안 공유`(`?match=`)는 변화 없음.
  - CSS: `.mshrow` `gap:6px;flex-wrap:wrap`, `.msh.mine`(연녹색 pill)로 두 버튼을 구분.
- **검증**: `manna-bang-verify/verify-matchshare.py` **143/143** — 390/360/430 좌우 2열·가로 넘침 0·사진 3:4·스펙 1열, PC 1280 회귀, `📤 내 매물에게 공유`(상대 매물만 `createShare`, 양방향, 멘트·비노출, 기존 정보 공유 멘트 회귀), 손님 모드 가드. 기존 `verify-pairshare.py` 54/54 · `verify-share.py` 84/84 · `verify-invite.py` 106/106 도 재실행 통과.

### 최근 변경 (2026-12-08, 매칭 1쌍 전용 공유 페이지 `?match=`)

- **매칭 1쌍을 한 페이지에서 보여 주는 공개 공유 링크(`?match=TOKEN`, 기본 7일)를 넣었습니다.** 지금까지는 매물 1건짜리 `?share=` 링크만 있어서, 제안을 받은 주선자가 두 사람 프로필을 따로 열어 봐야 했습니다.
  - **현황판 카드의 `📤 제안 공유`** → 실전 모드에서 `manna_create_match_share` 로 링크를 만들고 **`🔗 매칭 공유 링크` 모달**(링크 복사·💬 카톡으로 보내기·📋 멘트 복사·🔒 공유 중지·👀 받는 사람 화면 미리 보기)을 엽니다. 샘플 모드·서버 미적용(함수 없음)·생성 실패면 **에러 없이 기존 양쪽 요약 문구 `shareOrCopy` 로 폴백**합니다(`doBoardShare` → `openMatchShareLink` → `boardShareFallback`).
  - 카톡 멘트(`matchShareKakaoText`)는 기존 양쪽 요약 본문(`shareProposalLines` — 헤더·`01번 매물(…) → 03번 매물(…)`·`[보내는 분]`·`[받는 분]`)을 그대로 두고 맨 아래를 `👉 두 분 소개팅 제안서 보기` + 링크 + `· 사진 포함 두 분 프로필 (7일 동안 열람 가능)` 으로 바꿉니다. `#`·title 금지 규칙 그대로.
  - **`?match=` 페이지**(`initMatchShare`·`renderMatchShare`, `#matchShareScreen`): `MODE='guest'` 로 시작해 워터마크·저장/공유 버튼 없음·우클릭/끌기 차단을 손님 모드와 같이 씁니다. 상단 `💘 소개팅 매칭 제안` + `…까지 볼 수 있어요`, 본문은 `[보내는 분] 카드 ↔ 💌 ↔ [받는 분] 카드` — **모든 폭에서 좌우 2열**(≤859px는 좁은 카드용 축소 타이포·스펙 1열, ≥860px는 스펙 2열·카드 폭 ~476px @1280). 카드마다 사진 슬라이드(화살표·스와이프·도트)·동적 워터마크(각자 매물 번호)·라이트박스(핀치 확대) + 스펙 5칸·흡연/음주/MBTI·바라는 조건·추가 정보·매력 태그·주선자 코멘트·공개 마담 리뷰.
  - **비노출**: 담당 주선자(스펙의 `담당` 칸·코멘트/리뷰 서명 모두), 비고(`memo`), 진행 히스토리. 서버 `match_share_view` 가 쿼리에서 아예 선택하지 않습니다.
  - 안내: 만료·중지·삭제·없는 토큰은 모두 **「링크를 보내준 분에게 다시 요청해 주세요」** 로 끝냅니다(가등록 매물이 낀 매칭은 `not_ready`).
  - 서버: `match_shares`(token·match_id cascade·created_by·expires_at 기본 7일·revoked_at, RLS + 권한 회수) + **`manna_create_match_share`**(로그인한 주선자면 누구든 — 방장·양쪽 담당 포함, 살아 있는 링크는 재사용) + **`manna_revoke_match_share`**(만든 주선자·방장·양쪽 담당). 두 함수 모두 `drop function if exists` 후 재생성(42P13 방지). Edge Function `manna-admin` 에 `action:'match_share_view'` 추가(사진 2시간 서명 URL, 공개 리뷰만).
  - 프론트: `cloud.js` 의 `createMatchShare` · `revokeMatchShare` · `fetchMatchShare`. 새 모달은 `#matchShareOverlay` — `SHEET_OVERLAYS`·`popstate`·Escape 세 곳에 등록했습니다.
  - **Supabase 반영 순서**: ① SQL Editor에서 `downloads/manna-bang-supabase-backup/patch_match_share.sql` 실행 → ② `manna-admin` 재배포(`match_share_view` 추가, `--no-verify-jwt`) → ③ GitHub Pages 배포 확인.
  - 검증: `manna-bang-verify/verify-matchshare.py` **102/102**(375·1280 배치, 두 카드 슬라이드·스와이프·도트·라이트박스/핀치·워터마크 번호, 담당/비고/히스토리 비노출, 만료·중지·삭제·공개 전 안내, 현황판→모달→복사/카톡/중지/Escape/뒤로가기, 폴백 2종, 손님 가드, 회귀). 기존 `verify-pairshare.py` 54/54 · `verify-share.py` 84/84 · `verify-invite.py` 106/106 · `verify-modaltop.py` 76/76 · `verify-dynwm.py` 167/167 도 그대로 통과. SQL은 `pglast` 로 문장·PL/pgSQL 본문 파싱 통과(`patch_match_share.sql` 14문, `schema.sql` 135문).

### 최근 변경 (2026-12-08, 제안 문구 양쪽 요약 · 현황판 📤 제안 공유)

- **제안 카톡 문구를 `보내는 분 → 받는 분` 양쪽 요약형으로 바꿨습니다.** 예전에는 받는 쪽 스펙만 풀로 나오고 내 매물은 맨 아래 `우리 쪽 07번 매물(…)과 잘 어울릴 것 같아 여쭤봐요 😊` 한 줄로만 붙어 "누구에게 누구를 보내는지"가 한눈에 안 들어왔습니다.
  - 새 구조: `💘 {받는 쪽 주선자} 주선자님, 매칭 제안드려요!` → 빈 줄 → **`07번 매물(여성 · 34세 · 서울 송파구) → 12번 매물(남성 · 35세 · 서울 마포구)`** 헤드라인 → 빈 줄 → **`[보내는 분]`** 블록 → 빈 줄 → **`[받는 분]`** 블록 → 빈 줄 → `서로 잘 어울릴 것 같아 여쭤봐요 😊` → `👉 상세 보기` → 받는 분 매물 링크.
  - 블록 머리: `📌 07번 매물 (여성) · 🌿 종윤 주선자`(번호·성별·담당 주선자), 그 아래 `shareSpecCore` + `shareSpecExtra(a, {noMemo:true})` — **비고(`memo`)는 빼고 미입력 항목은 줄째로 생략**합니다(정보 공유 멘트와 같은 규칙). **`[보내는 분]`이 항상 위**입니다.
  - 함수: `shareSideSummary(a)`(헤드라인 한 줄)·`shareSideBlock(label, a)`(블록)·`shareMessage(target, mine)`. **`mine`이 없으면(상세에서 내 매물 미선택) 예전 문구 그대로** — `💘 … 소개팅 제안드려요!` + 상대 스펙 + `우리 쪽 매물과 잘 어울릴 것 같아 여쭤봐요 😊`.
  - `guestMessage`·`newAssetNotice`·`assetProfileText`는 그대로입니다.
- **현황판 매칭 카드 맨 아래에 `📤 제안 공유` 버튼을 붙였습니다.** 상세로 들어가 내 매물을 다시 고를 필요 없이, 카드의 보내는 분 → 받는 분 그대로 양쪽 요약 문구를 만들어 공유합니다.
  - 노출 규칙: **`isOutgoingProposal(m)` + 진행 중(`성사`·`패스` 아님)** 카드에만. → 내가 보낸 진행 중 제안에만 보이고, *내게 온 제안*(받는 쪽이 내 매물)·*제3자 카드*·*지난 매칭*에는 없습니다(상대에게 보낼 대상이 없거나 이미 끝난 제안).
  - 동작: `doBoardShare()` → `boardShareText(m)` = `shareMessage(받는 분, 보내는 분)` → `shareOrCopy()`(`navigator.share({text})`, **title 금지**). 미지원·실패면 `copyText`로 복사 후 토스트, `AbortError`(공유창 닫음)는 조용히 끝냅니다.
  - 클릭 충돌: `#panel-board` 위임 리스너에서 `[data-action^="rev-"]` 다음, `.sbtn`·`.person` **앞에서** `closest('[data-action="board-share"]')`로 먼저 처리하고 `return` 합니다. 버튼은 `.person` 밖(`.mshrow`)이라 상세 모달이 열리지 않습니다.
  - CSS: `.mshrow`(오른쪽 정렬) · `.msh`(피치 아웃라인 pill, 375px에서 85×30px).
- **손님 모드**: 카드에 버튼을 **그리지 않고**(`isGuest()` 조건), 위임 리스너의 `doBoardShare()`도 `isGuest()`로 한 번 더 막습니다(UI 숨김 + 핸들러 가드).
- **검증**: `manna-bang-verify/verify-pairshare.py` **54/54** — 노출 규칙(4장 중 2장), 공유 시트·복사 폴백 두 경로, 문구 구조·비고 제외·`#` 없음·받는 분 링크, 상세 미리보기·내 매물 미선택(mine=null) 회귀, 탭·현황판 필터·모달·추천 탭 회귀, 손님 모드 렌더/핸들러 가드, 375px·1024px 스크린샷. 기존 `verify-share.py` 84/84 · `verify-invite.py` 106/106 · `verify-modaltop.py` 76/76 · `verify-dynwm.py` 167/167 은 변화 전과 동일합니다.

### 최근 변경 (2026-12-04, 타 주선자 정보 공유 · 가등록 임시 번호 · 등록 요청 버튼 · 초대 링크 다회용)

- **🔗 정보 공유를 모든 주선자의 정식 매물로 열었습니다.** 상세 `.dacts`의 조건을 `owner && !pending` → `!guest && !pending`으로, `actAllowed('share-link')`와 `openAssetShareLink`의 `canManage` 차단도 제거했습니다. 손님 모드와 가등록(`pending`)은 그대로 막힙니다.
  - **🔒 공유 중지**는 담당 주선자·방장·그 링크를 만든 주선자만 보입니다(`canRevokeAssetShare`). 서버 `manna_create_share`는 링크를 돌려줄 때 `created_by`도 함께 주고, 화면은 `created_by === state.session`으로 판단합니다(옛 서버 판은 `reused:false`면 내가 만든 것으로 봅니다). 서버 `manna_revoke_share`도 담당 주선자·방장·`created_by` 셋만 허용하도록 `assets.agent_id` 검사를 더했습니다.
- **가등록은 임시 번호(`d1`, `d2`…), 정식 번호는 게시할 때 발급합니다.** `public.pending_asset_seq` + `manna_next_pending_asset_id()`(service_role 전용)로 번호를 만들고, `invite_submit`이 `assets(id='dN', status='pending')`으로 저장합니다. `manna_publish_asset`은 `d%`일 때 `p || nextval('asset_seq')`로 **id를 바꾸고** `{id: 새 번호}`를 돌려줍니다 → 프론트는 상세 제목·토스트를 `매물 #34`·`34번 매물로 게시됐어요`로 바꾸고 `detailId`도 새 번호로 옮깁니다. 가등록을 지워도 정식 번호가 비지 않습니다.
  - `assets.id`를 참조하는 FK(`matches.a_id/b_id`·`reviews.asset_id`·`asset_invites.asset_id`·`asset_shares.asset_id`·`asset_history.asset_id`)에 **`on update cascade`**를 걸어(패치 7번 DO 블록) 히스토리·초대·공유가 번호를 따라갑니다. `on delete` 동작은 그대로입니다. Storage 사진 경로(`d1/…`)는 그대로 두고 서명 URL로 읽습니다.
  - 화면 표기: `assetTitle()`이 `pending` + `d`번호면 **`임시 #01`** 로 보여 줍니다(가등록 섬·상세 제목).
- **`🔗 등록 요청` 버튼을 `＋ 매물 등록` 왼쪽으로 옮겼습니다.** `.panel-head` 안 `.ph-btns`(`display:contents`)에 넣어 두 버튼이 같은 줄·같은 높이(`btn sm`)로 서고, 등록 요청만 **피치 아웃라인**(`.btn.subtle`)으로 구분합니다. 430px 이하에서는 헤더의 `30건` 숫자를 숨겨 375px에서도 한 줄에 들어갑니다.
  - 주의: 클래스명 `.invite`는 초대 페이지 전체(`.invite{position:fixed;inset:0}`)와 겹칩니다 — 서브 버튼에는 `.btn.subtle`을 쓰세요.
- **초대 링크(`?invite=`)를 다회용으로 바꿨습니다 — 3일 동안 최대 20명.**
  - DB: `asset_invites`에 `max_uses`(기본 20, 1~100)·`use_count`·`revoked_at` 추가(기존 행에는 `add column if not exists`, 예전 `used_at`만 있던 링크는 `use_count=1`로 올려 닫힙니다). `assets.invite_token`으로 어느 링크에서 들어온 가등록인지 추적합니다.
  - 함수: `manna_create_invite(p_note, p_max_uses)`(기본 20으로 클램프), `manna_revoke_invite(p_token)`(발급 주선자·방장), **`manna_claim_invite(p_token, p_delta)`** — `revoked_at is null and expires_at > now() and use_count < max_uses` 조건부 UPDATE 한 번으로 +1(동시 제출에도 정원 초과 없음), 실패 시 `-1`로 되돌림. service_role 전용입니다.
  - Edge Function: `invite_info`가 `expired | revoked | full | not_found` 사유와 `maxUses·useCount·remaining·expiresAt`을 돌려주고, `invite_submit`은 `manna_claim_invite`로 선점한 뒤 가등록을 만듭니다(실패하면 `release()`가 `-1`).
  - 프론트: 모달에 `2026.12.07 15:20까지 · 최대 20명 등록 가능 (지금 N명)` + **🔒 링크 중지**, 카톡 멘트에 `· {만료 일시}까지 등록 가능해요!` + `· 이 링크로는 최대 20명까지 등록할 수 있어요.`, 초대 페이지 상단에 만료 일시·남은 자리 안내. 같은 브라우저에서 새로고침하면 `localStorage('manna.inviteDone.<token>')`로 **이미 보냈다는 안내 화면**을 유지합니다(중복 제출 방지).
- **검증**: `verify-share.py` 74/74(타 주선자 공유·남의 링크 재사용 시 중지 숨김 포함), `verify-invite.py` 106/106(임시 번호 `임시 #01`→`매물 #93`·링크 모달 만료/20명/중지·초대 페이지 만료 안내·새로고침 중복 방지·버튼 한 줄 배치), `verify-modaltop.py` 76/76, `verify-dynwm.py` 167/167. SQL은 `pglast`로 문장·PL/pgSQL 본문 파싱 통과(`patch_invite_pending.sql` 49문, `schema.sql` 122문).
- **Supabase 반영 순서**: ① SQL Editor에서 `downloads/manna-bang-supabase-backup/patch_invite_pending.sql` 실행 → ② `manna-admin` Edge Function 재배포(`invite_info`·`invite_submit` 변경, `--no-verify-jwt`) → ③ GitHub Pages 배포 확인.

### 최근 변경 (2026-12-04, 정보 공유 멘트에 매물 요약)

- **🔗 정보 공유 멘트(`assetShareKakaoText`)에 매물 요약을 넣었습니다.** 받는 사람이 링크를 열기 전에 대략적인 정보를 먼저 봅니다. 담당 주선자와 비고(`memo`)는 빼고, **매물에 실제로 입력된 항목만** `· ` 줄로 넣습니다(나이·키·MBTI / 거주·근무 / 직업·직장 / 흡연·음주 / 매력 태그 / 바라는 조건 / 추가 정보 / 주선자 코멘트 — 미입력 항목은 줄째로 생략).
  - 함수: `assetShareSpecLines(a)` = `shareSpecCore(a) + shareSpecExtra(a, {noMemo:true})`. `shareSpecExtra`에 `opt.noMemo`를 추가했고, 기존 호출부(📋 정보 복사·제안·문의·신규 알림)는 인자를 안 넘기므로 동작이 그대로입니다(`담당 주선자` 줄은 `opt.full`일 때만).
  - 멘트는 `헤드 → 빈 줄 → 스펙 줄들 → 빈 줄 → 링크 → · 사진 포함 상세 프로필 (7일 동안 열람 가능)` 구조이고, **스펙이 하나도 없으면 빈 줄을 만들지 않습니다**.
  - 검증: `manna-bang-verify/verify-share.py` 64항목(멘트 스펙 줄·담당 주선자/비고 제외·옛 안내 문구 없음·요청 예시 문자열 일치 포함).

### 최근 변경 (2026-12-04, 정보 공유 페이지에서 담당 주선자 표시 제거)

- **`?share=` 공유 페이지에서 담당 주선자를 드러내지 않습니다.** 스펙 표의 **`담당` 칸을 없앴고**(나이·키·거주지·근무지·직업/직장 5칸), **주선자 코멘트·마담 리뷰의 서명에서도 이름을 뺐습니다**(리뷰는 날짜만). 하단·만료/중지/미공개/없음 안내 문구도 `담당 주선자에게` → **`링크를 보내준 분에게`** 로 바꿨습니다.
  - 이유: 정보 공유는 **다른 주선자의 매물도** 할 수 있게 되어(2026-12-04), 링크를 받은 사람이 담당 주선자를 알 필요가 없고 알아서도 안 됩니다. 카톡 멘트에서 이미 담당 주선자를 뺀 것과 같은 규칙입니다.
  - 스펙 표는 칸 수가 **홀수**가 되어도 깨지지 않습니다 — `.sh-body .spec-grid .spec:last-child:nth-child(odd){grid-column:1 / -1}` 로 마지막 칸이 한 줄을 다 씁니다(짝수면 그대로 2열).
  - 서버(`share_view`)는 여전히 `agent`(이름·이모지)를 내려주지만 **화면에서 그리지 않으므로 Edge Function 재배포는 필요 없습니다.** 다시 넣지 마세요.
  - 검증: `manna-bang-verify/verify-share.py` **84/84**(담당 칸·이름 미노출, 홀수 칸 마지막 줄 전체 폭, 코멘트/리뷰 서명 없음, 안내 문구 신규 항목 포함).

### 최근 변경 (2026-12-04, 링크 유효기간 3일 · 7일)

- **유효기간을 줄였습니다.** 등록 요청 링크(`?invite=`)는 **7일 → 3일**, 정보 공유 링크(`?share=`)는 **30일 → 7일**. 판단은 서버가 하므로 실제 만료는 DB의 `expires_at`이 결정합니다.
  - 서버: `asset_invites.expires_at` 기본값 `interval '3 days'`, `asset_shares.expires_at` 기본값 `interval '7 days'`로 변경하고, `manna_create_invite`/`manna_create_share`가 insert 시 `now() + interval '…'`를 **직접 계산해 넣도록** 했습니다. 기존 운영 DB에는 `patch_invite_pending.sql`을 SQL Editor에서 다시 실행하면 됩니다(파일 안에 `alter table … alter column expires_at set default …`가 들어 있어 이미 만들어진 테이블에도 적용됩니다).
  - 프론트: 링크 모달의 `3일 뒤 만료`/`7일` fallback, 카톡 멘트의 `· 링크는 3일 동안 한 번만 쓸 수 있어요.`(초대) / `· 사진 포함 상세 프로필 (7일 동안 열람 가능)`(정보 공유), 만료 안내 문구(`invBad`/`shareBad`)를 함께 고쳤습니다. 화면 문구 기본값(`fallback`)만 기간을 말하고, 실제 만료 시각은 서버 `expires_at`을 그대로 표시합니다.
  - 이미 발급된 링크는 원래 만료 시각을 그대로 유지합니다(소급 단축 없음). 새로 만드는 링크부터 3일·7일입니다.
- 검증: `manna-bang-verify/verify-invite.py` · `verify-share.py` 통과(문구는 `까지` 표시만 확인하므로 기간 변경에 영향 없음).

### 최근 변경 (2026-12-04, 초대 링크 · 가등록 · 공유)

- **매물 본인이 직접 등록하는 초대 링크**를 넣었습니다. 주선자는 매물 리스트 위 **🔗 등록 요청 링크**로 1회용 링크(`?invite=TOKEN`, 3일 만료)를 만들어 링크·카톡 멘트를 복사해 보냅니다. 받은 사람은 로그인 없이 링크에서 사진 1~5장(900px·JPEG 0.78 그대로)과 기본 정보를 올리고, 그 매물은 **📥 가등록(`status:'pending'`)** 으로 담당 주선자의 매물 리스트 위에만 나타납니다.
  - 프론트: `?invite=`이 있으면 게이트 대신 `#inviteScreen`을 띄웁니다(`initInvite`). 토큰 확인·제출은 `MannaCloud.inviteInfo` / `inviteSubmit`(Edge Function 호출, 로그인 불필요), 게시는 `MannaCloud.publishAsset`(`manna_publish_asset`). 링크 생성 모달은 `#inviteOverlay`(`openInviteLink`) — 히스토리·Escape 등록됨(§7.10 세 곳).
  - 가등록 매물은 `pendingAssets()`/`renderPending()`이 `#pendingBox`에 그리고, 목록(`filteredAssets`)·매칭 후보(`candidatesFor`)·카운트(`counts`)·랭킹 점수·현황판에서는 빠집니다. 상세에서는 제안·공유·리뷰·상태 변경을 숨기고 **✅ 확인 후 게시 / ✏️ 수정 / 🗑** 만 노출합니다.
  - 서버: `asset_invites` 테이블(RLS 켜고 클라이언트 권한 회수) + `manna_create_invite` + `manna_publish_asset`, `assets.status` CHECK에 `'pending'`, `manna_state()`가 pending을 담당 주선자에게만 내려 주도록 수정. **기존 운영 DB에는 `downloads/manna-bang-supabase-backup/patch_invite_pending.sql`을 SQL Editor에서 실행**하고, `manna-admin`을 다시 배포해야 합니다(`invite_info`·`invite_submit` 추가).
  - Edge Function은 사진을 `service_role`로 비공개 버킷에 올리고 `assets(agent_id=초대 주선자, status='pending')` + `asset_history`를 남깁니다. 토큰은 제출 시작 시 `used_at`으로 잠그고, 실패하면 되돌립니다.
  - 검증: `manna-bang-verify/verify-invite.py` 73항목(모의 클라우드로 초대 폼·유효성·전송 payload·만료/사용/없음 링크·링크 모달·실전 게시 경로·가등록 노출 범위·손님 모드), 기존 `verify-modaltop.py` 76/76 · `verify-dynwm.py` 167/167 · `verify-keyboard.py` 53/53.
- **매물 1건 공개 열람 링크(`?share=TOKEN`)** 를 추가했습니다. 상세의 **🔗 정보 공유** → `manna_create_share`가 1회용 열람 링크(기본 7일, 살아 있는 링크는 재사용)를 만들고, 받은 사람은 로그인 없이 **그 매물 1건만** 봅니다.
  - 프론트: `?share=`이면 게이트·앱을 숨기고 `#shareScreen`만 띄웁니다(`initShare`, `renderShare`). **`MODE='guest'`로 시작**해 손님 모드와 같은 규칙(동적 워터마크·사진 저장/공유 버튼 없음·우클릭/끌기 차단·라이트박스 도구 숨김)을 그대로 씁니다. 갤러리는 좌우 화살표·스와이프·인디케이터, 사진 탭 → 라이트박스(핀치 확대) — `openLightbox`가 이제 `lightAsset`에 연 매물을 기억해 상세 모달 없이도 넘길 수 있습니다.
  - 공개 범위: Edge Function `share_view`가 **공개 항목만 골라서** 내려보냅니다(성별·출생연도·키·거주/근무·직업/직장·MBTI·흡연/음주·태그·바라는 조건·추가정보·주선자 코멘트·공개 마담 리뷰·담당 주선자 이름/이모지·사진 2시간 서명 URL). **비고(memo)·진행 히스토리·비공개 리뷰는 쿼리에서도 선택하지 않습니다.** `status='pending'`·만료·중지·삭제된 링크는 사유와 함께 안내 화면만 보여 줍니다.
  - `#shareOverlay`(정보 공유 모달)는 상세 시트 위에 겹쳐 열리므로 `#inviteOverlay,#shareOverlay{z-index:72}`로 올렸습니다. 히스토리(`histEnter('assetlink')`)·popstate·Escape 세 곳에 등록됨. 모달에서 **🔒 공유 중지**(`manna_revoke_share`, confirm 후)도 가능합니다.
  - 서버: `asset_shares`(token·asset_id·created_by·expires_at·revoked_at, RLS + 권한 회수, 매물 삭제 시 cascade) + `manna_create_share`/`manna_revoke_share`. 링크는 **담당 주선자(또는 방장)만** 만들 수 있습니다.
  - 검증: `manna-bang-verify/verify-share.py` 64항목(공유 페이지 렌더·워터마크·저장 버튼 없음·화살표/스와이프/라이트박스·우클릭/끌기 차단·비고/히스토리 미노출·만료/중지/미공개/없음 안내·상세 공유 버튼·모달·중지·가등록/손님 비노출·정보 공유 멘트 스펙 줄).

### 최근 변경 (2026-11-23, 키보드·기본값)

- **소프트 키보드가 올라오면 등록/수정 시트가 깨지던 문제** (매력 태그 입력 때 화면이 어긋나 보이던 현상): 안드로이드 크롬·삼성인터넷은 키보드가 올라오면 ① 레이아웃 뷰포트는 그대로 두고 보이는 영역(`visualViewport`)만 줄이거나 ② 포커스된 칸을 드러내려고 그 영역을 위로 민다(`offsetTop > 0`). `position:fixed` 였던 `.overlay` 는 레이아웃 뷰포트에 붙어 있어서, 시트 위쪽이 화면 밖으로 잘리고 · 시트 아래로 앱 화면이 드러나고 · 하단 버튼이 본문(`매력 태그` 라벨) 위에 떠 보였다.
  - `<meta name="viewport">` 에 **`interactive-widget=resizes-content`** 추가 — 크로미움에서 키보드가 레이아웃 뷰포트 자체를 줄여 팬이 생기지 않는다.
  - `fitSheet()` 가 `visibleViewport()`(`visualViewport.height`·`offsetTop`)를 읽어 overlay 의 **`top`·`height` 를 보이는 영역값으로** 맞춘다(이전엔 `height` 만). `visualViewport` 의 `resize`·`scroll` 에서 재보정(rAF 로 묶고 160ms 뒤 한 번 더).
  - `revealSheetFocus()` — 키보드가 올라온 뒤·입력칸을 누른 뒤(280ms) 포커스된 칸이 **하단 버튼 위 띠**에 오도록 시트 안에서만 스크롤한다(포커스된 칸이 키보드·버튼에 가리지 않음).
  - `.form-foot` 을 반투명 그라데이션 → **불투명 배경 + 상단 경계선 + 그림자**(상세 시트 `.dfooter` 와 같은 방식)로. 스크롤된 본문 글자가 버튼 줄에 비쳐 보이지 않는다.
  - 휴대폰(터치 기기, `pointer: coarse`)에서는 폼을 열 때 `f-birth` 로 **자동 포커스하지 않는다** — 열자마자 키보드가 올라와 맨 위 사진 칸을 가리던 원인. 데스크톱은 그대로 첫 칸에 커서.
- **`바라는 조건` 의 `결혼 생각 있는 분` 기본 선택 해제**: `openForm()` 의 `formWants = a ? wantsOf(a) : []`(이전엔 신규 등록 시 `['결혼 생각 있는 분']`). 칩은 `WANT_PRESETS` 첫 항목으로 남아 있어 필요할 때 눌러 고를 수 있다. 기존 매물 수정은 저장된 조건 그대로.
- 검증: `verify-keyboard.py`(저장소 밖) — 360×800 키보드 300/팬 130 · 키보드 260/팬 60 · 412×915/320/150(시트가 보이는 영역을 덮는지·상단 잘림·하단 버튼 위치·버튼 아래 앱 화면 노출·탭한 칸 가림), 레이아웃 뷰포트가 줄어든 360×430·375×400, 기본값(미선택→눌렀을 때 선택→해제), 데스크톱·모바일 회귀 53항목. 기존 `verify-modaltop.py` 76/76 · `verify-dynwm.py` 167/167 도 통과.

### 최근 변경 (2026-11-20, `35fee36`)

- **모바일 주소창에 상세 모달 상단이 잘리던 문제**: 페이지 맨 위(1·2번 매물)에서만 발생. 안드로이드 삼성인터넷·크롬은 주소창·툴바가 펼쳐진 상태에서 `vh`(레이아웃 뷰포트)가 실제 보이는 높이보다 커서 `92vh` 시트가 화면 위로 넘쳤다. `.modal` 에 `max-height:calc(100dvh - 16px)` 를 추가하고, 모달을 열 때마다 `fitSheet()`(`SHEET_OVERLAYS` = 상세·등록·방장·신규알림)가 `visualViewport.height` 의 92%로 overlay 높이·모달 `max-height` 를 px 로 다시 잡는다(`resize`·`orientationchange`·`visualViewport.resize` 에서 재보정). 열 때 `scrollTop = 0`(+`requestAnimationFrame`).
- **× 닫기 버튼**: `.modal-x` 를 `position:absolute` → `position:sticky` 로 바꿔 모달을 스크롤해도 화면 위쪽에 남는다(음수 마진으로 자리는 차지하지 않음).
- **라이트박스 확대**: `.lightbox`/`.lightbox img` 의 `touch-action:none` 이 두 손가락 핀치까지 막고 있었다 → `touch-action:pinch-zoom` 으로 완화. `bindSwipe()` 는 손가락이 2개 이상이거나 `visualViewport.scale > 1` 이면 스와이프로 처리하지 않는다.
- **손님 모드 사진 워터마크**: `.wm-layer`(SVG data URI 타일, `pointer-events:none`)를 상세 갤러리(`guest` 일 때만 렌더, `#detailWm`)와 라이트박스(`#lightboxWm`, `.lb-stage` 안)에 얹는다. 주선자 모드에는 렌더되지 않으며 탭·스와이프·핀치를 막지 않는다.
- 검증: `verify-modaltop.py` — 모달 상단 4개 뷰포트 + 라이트박스 핀치(대조군 포함)·스와이프 + 워터마크 73항목. `python3 verify-modaltop.py local|deploy` (Playwright, `LD_LIBRARY_PATH=/workspace/.libs/root/usr/lib/x86_64-linux-gnu`).

### 최근 변경 (2026-11-20, 식별 워터마크)

- **워터마크 문구를 고정 문구 → 동적 식별로**: `만나방 · 외부 공유 금지` → **`만나방 · YYYY.MM.DD HH:MM · {기기} {브라우저} · #매물번호`** (예: `만나방 · 2026.11.20 09:46 · iPhone 카톡 · #03`). 랜덤 브라우저 ID는 넣지 않는다(사용자 결정).
  - `wmStamp()` 열람 시각(0패딩), `wmDevice()` UA 판별 — 기기 `iPhone/iPad/Android/Mac/PC`, 브라우저 `카톡(KAKAOTALK) > 인스타 > 네이버 > 삼성인터넷 > 웨일 > Edge(EdgA/EdgiOS/Edg) > Chrome(CriOS/Chrome) > Safari > 브라우저` 순으로 검사(카톡·인스타 UA에도 Safari/Chrome 토큰이 있어 순서가 중요). iPadOS 13+ 사파리는 자신을 Macintosh 로 알리므로 `maxTouchPoints > 0` 이면 iPad 로 본다.
  - `paintWm()` 이 매물 상세를 그릴 때(`renderDetail` 끝)와 라이트박스를 열 때(`openLightbox`) 시각·기기·번호를 새로 찍어 `.wm-layer` 의 `background-image`(인라인)로 넣는다. 손님 모드에서만 호출되고, 주선자 모드에서는 `#detailWm` 요소 자체가 없다.
  - **타일 크기 자동 계산**: 문구가 길어져 고정 300×180 타일로는 대각선 글자가 경계에서 잘린다. `wmMeasure()` 가 canvas `measureText` 로 그 기기 폰트(`Apple SD Gothic Neo`→`Malgun Gothic`→`Noto Sans KR`)의 실제 폭을 재고, `wmSvg()` 가 -27° 기울인 글자의 외곽 상자 + 여백으로 `width`/`height` 를 잡는다. 흰색 0.62 + 그림자 0.16 은 그대로.
  - SVG 는 `wmXml()` 로 `& < > " '` 를 이스케이프한 뒤 `encodeURIComponent` 로 data URI 를 만든다.
  - **줄 간격(타일 높이) 조정 — 2026-11-20 촘촘히**: 사진 한 장에 2줄만 보이던 것을 3~4줄로. 타일 세로 높이가 곧 줄 간격이라 기울기·글자·여백을 `WM_CFG` 한 곳에 모았다(`{font:12, ls:0.3, rot:15, padX:14, padY:4, lineH:1.35}`). 27°·13px·여백 18px = 타일 168px → 15°·12px·여백 4px = 타일 84~96px(휴대폰 375×300 갤러리에서 3.1~3.6줄, PC 720×360 에서 3.7~4.3줄). 기기명이 긴 UA(`Android 삼성인터넷`)는 문구가 길어 타일이 ~14% 높다. 줄 사이 여백은 2×`padY` 라 겹치지 않고, 글자가 타일 경계에서 잘리지 않는 조건(타일 ≥ 기울인 글자 외곽)은 그대로다. `window.__mannabang.wmCfg` 로 값을 바꿔 바로 확인할 수 있다.
- 검증: `verify-dynwm.py` — UA 14종 판별, 문구 포맷·현재 시각, 다시 열 때 시각 갱신(시계 고정), 타일 ≥ 기울인 글자 외곽(잘림 없음) + 줄 사이 ≥6px + 갤러리 안 3~4줄(PC 포함), 라이트박스, 주선자 모드 미노출, 이스케이프 등 167항목. `python3 verify-dynwm.py local|deploy`.

---

## 3. 파일 지도

### 3.1 머리말 · 메타 (1–34)

| 행 | 내용 |
| --- | --- |
| 1–4 | `<!DOCTYPE html>` / `<html lang="ko">` / `<head>` / charset |
| 5–7 | viewport(`viewport-fit=cover`), `<title>` |
| 8–21 | theme-color `#FCF9F5`, description, OG 태그(og:url·og:image = Pages 주소) |
| 22–25 | Twitter card (`summary_large_image`) |
| 26–28 | apple-touch-icon, icon-512, 인라인 SVG 파비콘 |
| 29–34 | jsDelivr 사전 연결 + Pretendard Variable CSS |

### 3.2 CSS — `<style>` 35–864

| 행 | 블록 |
| --- | --- |
| 36–54 | `:root` 토큰(색·그림자·반경) + 기본 리셋 + 폰트 + 스크롤바 |
| **56–127** | **GATE** — 입장 화면, 주선자 칩(`.gchip`), 비밀번호 입력, 손님 폼, `.shake` 애니메이션 |
| 128–155 | 내 이모지 팝업(`.emoji-pop`) |
| 156–177 | APP SHELL — `.topbar`, `.who`, 손님 모드 헤더 |
| 178–204 | 대시보드(`.dash`, `.stat-grid`) |
| 205–219 | 탭(`.tabs`, `.tab`, `.nbadge` 배지) |
| 220–332 | 목록 패널 — 필터(`.filters`), 검색, 범위 입력, 카드(`.card`, `.thumb`), 상태 뱃지 |
| 333–342 | 바라는 조건(`.wish`, `.wish-chip`) |
| 343–379 | 마담 리뷰(`.rev-*`) |
| 380–392 | 현황판 안 리뷰 진입(`.brev-*`) |
| 400–456 | 현황판 — `.match`, `.mhead`, `.pair`, `.person`, `.steps`, `.mstage`, `.sbtn`, `.mquick` |
| 457–482 | 랭킹(`.lb`, `.bar`) |
| 483–498 | 오버레이·모달 기본(`.overlay`, `.modal`, `.modal-x`) |
| 499–524 | 갤러리·슬라이드·라이트박스 도구(`.gallery`, `.slide`, `.g-tools`, `.shot-btn`) |
| 525–610 | 상세 모달(`.detail-body`, `.spec-grid`, `.block`, `.tl`, `.proposal`, `.cand`, `.dfooter`, `.danger-bar`) |
| 611–627 | 공유 박스·카톡 버튼(`.share-box`, `.spick`, `.btn.kakao`) |
| 628–693 | 등록/수정 폼(`.form-*`, `.field`, `.seg`, `.extras`, `.wchip`) |
| 694–729 | 사진 등록(`.photo-pick`, `.photo-grid`, `.ph-item`, `.photo-secure`) |
| 730–746 | 라이트박스(`.lightbox`) |
| 747–756 | 토스트(`.toast`), 앱 푸터(`.appfoot`) |
| 757–764 | 권한 모드 — `.mode-guest`일 때 `#dashNew #btnNew #fMine #btnReset` 숨김, `.guest-note` |
| 765–788 | 신규 매물 완료 팝업(`.modal.na`, `.na-*`) |
| 790–863 | 반응형: ≥760 PC / ≤520 / ≤430 / ≤340 / 760–900 / ≤380 / `prefers-reduced-motion` |

### 3.3 HTML 본문 (866–1263)

| 행 | 블록 | 주요 id |
| --- | --- | --- |
| 868–916 | **GATE** | `gate`, `gateForm`, `gateChips`, `pwInput`, `gateErr`, `guestBtn`, `guestForm`, `guestPw`, `guestErr`, `guestEnter`, `guestCancel`, `pwWho` |
| 919–944 | APP 헤더 + 이모지 팝업 | `app`, `whoBox`, `whoName`, `whoAva`, `whoExit`, `emojiPop`, `epGrid`, `epInput`, `epApply`, `epCur` |
| 946–962 | 대시보드 | `dTotal`, `dPairs`, `dSub`, `sAvail`, `sProg`, `sDone`, `sRate`, `dashNew` |
| 964–969 | 탭 | `tabCntList`, `tabBadgeBoard`, `tabCntBoard` |
| 971–1032 | **TAB 1 매물 리스트** | `panel-list`, `btnNew`, `chips`, `q`, `qClear`, `fGender`, `fAge`, `fHeight`, `fAgent`, `fSort`, `fMine`, `ageRange`, `ageMin`, `ageMax`, `heightRange`, `hMin`, `hMax`, `resultLine`, `cards` |
| 1034–1044 | **TAB 2 현황판** | `panel-board`, `boardChips`, `boardLiveT/LiveN`, `boardPastT/PastN`, `boardLive`, `boardPast` |
| 1046–1059 | **TAB 3 주선자 랭킹** | `panel-agents`, `lbFormula`, `lb` |
| 1061 | 앱 푸터 | `btnReset` |
| 1064–1069 | 상세 모달 | `detailOverlay`, `detailContent` |
| 1072–1235 | 등록/수정 모달 | `formOverlay`, `assetForm`, `formTitle`, `formErr`, `f-photos`, `photoPick`, `photoGrid`, `photoHint`, `segGender`, `f-birth`, `birthHint`, `f-height`, `f-region`, `f-work`, `f-job`, `f-company`, `segSmoke`, `segDrink`, `f-mbti`, `wantsChips`, `f-wantInput`, `wantsAdd`, `f-tags`, `f-ideal`, `extras`, `addExtra`, `f-comment`, `f-agent`, `fAgentEmoji`, `fAgentName`, `f-status`, `formDanger`, form-foot |
| 1238–1248 | 신규 등록 완료 팝업 | `newAssetOverlay`, `naBody`, `naTitle` |
| 1251–1261 | 라이트박스 | `lightbox`, `lightboxImg`, `lightboxNo`, `lightboxClose`, `lbTools`, `lbSave`, `lbShare` |
| 1263 | 토스트 래퍼 | `toastWrap` |

### 3.4 JavaScript — `<script>` 1265–4216 (`(function(){ 'use strict'; … })()`)

| 행 | 블록 | 앵커 주석 |
| --- | --- | --- |
| 1269–1296 | 상수·AGENTS·STATUS·STAGES | `constants` |
| 1297–1320 | 바라는 조건 유틸(`WANT_PRESETS`, `cleanWants`, `wishLineHTML`) + 키 조건 헬퍼(`wantHeightOf`·`setWantHeight`·`renderWantHeight`·`wireWantHeight`) | `바라는 조건` |
| 1321–1386 | 마담 리뷰 정의(`REV_VIS`, `SEED_REVIEWS`, `visibleReviews`, `reviewableMatches`) | `마담 리뷰` |
| 1387–1413 | 이모지 환경설정(`EMOJI_KEY`, `loadEmojiPrefs`, `saveEmojiPref`) | `내 이모지` |
| 1414–1460 | **샘플 데이터**(`RAW` 매물 30건, `SEED_MATCHES` 6건) | `sample data` |
| 1461–1548 | 유틸·권한·인증(`isGuest`, `actAllowed`, `koreanAge`, `loadAuth`, `saveAgentAuth` …) | `utils`, `auth` |
| 1549–1615 | 일러스트(`PALETTES`, `avatarSVG`) — 사진 없을 때 프로필 그림 | `illustrations` |
| 1616–1724 | 상태(`store`, `seed`, `load`, `migrate`, `state`, `save`, `getAsset`, `getMatch`) | `state` |
| 1725–1819 | 필터(`F`, `AGE_BANDS`, `filteredAssets`) | `filters` |
| 1820–1828 | `toast` | `toast` |
| 1829–1859 | 헤더·대시보드 렌더(`counts`, `renderHeader`) | `render: header + dashboard` |
| 1860–1925 | 이모지 팝업(`renderEmojiGrid`, `openEmojiPop`, `applyAgentEmoji`) | `이모지 선택 팝업` |
| 1926–1955 | `renderDash` | |
| 1956–2035 | 목록(`renderChips`, `cardHTML`, `renderList`) | `render: list` |
| 2036–2196 | 현황판(`boardFilter`, `stepsHTML`, `personHTML`, `isIncomingProposal`, `matchHTML`, `renderBoard`) | `render: board` |
| 2197–2233 | 랭킹(`renderLeaderboard`) | `render: leaderboard` |
| 2234–2427 | 상세 모달 상태·리뷰(`detailId`, `reviewItemHTML`, `reviewBlockHTML`, `reviewAction`, `candidatesFor`) | `detail modal` |
| 2428–2617 | 공유(`shareLink` … `shareBlockHTML`, `doShare`, `doCopy`) | `kakao share`, `공유 문구` |
| 2618–2790 | `renderDetail` — 상세 화면 전체 조립 | |
| 2791–2852 | 뒤로가기/히스토리(`histEnter`, `histLeave`, `popstate`) | `popstate·히스토리 연동` |
| 2853–2952 | 액션(`setAssetStatus`, `setMatchStage`, `propose`, `addMemo`, `deleteAsset`) | `actions` |
| 2953–2973 | 사진 기본(`MAX_PHOTOS`, `photosOf`, `thumbHTML`) | `사진 (등록·대표·라이트박스)` |
| 2974–3222 | 사진 저장·공유·압축·업로드(`savePhoto`, `sharePhoto`, `compressImage`, `addPhotoFiles`) | `사진 저장·공유` |
| 3223–3289 | 스와이프(`bindSwipe`, `setSlide`) | `손가락 스와이프` |
| 3290–3469 | 폼(`openForm`, `wireFormFoot`, `closeForm`, `renderWantsChips`) | `form modal` |
| 3470–3568 | 신규 등록 완료 팝업(`renderNewAssetPop`, `naShare`, `naCopy`) | |
| 3569–4215 | **wiring** — 이벤트 연결 + 부팅 | `wiring` |
| 4057–4157 | 등록/수정 폼 submit (검증·저장·팝업/상세 전환) | |
| 4200–4215 | 부팅: `renderAll()` → 저장된 로그인 복원 → 딥링크 처리 | `boot` |

**wiring 내부 앵커**: 이모지 3581 / gate+`pwOf` 3607–3612 / `DEEP_ITEM` 3645 / `enterApp` 3651 / `tryLogin` 3670 / `exitToGate` 3698 / `GUEST_PW` 3723 / `submitGuest` 3737 / `switchTab` 3769 / 상태 칩 3787 / 검색·필터 3795 / 카드 클릭 3839 / 현황판 클릭 3845 / 상세 모달 클릭 3861 / 폼 오버레이 3937 / 사진 입력 3943 / 라이트박스 3977 / 성별·흄연·음주 seg 3994–4011 / 바라는 조건 4013 / 폼 submit 4057 / 초기화 버튼 4163 / 키보드 4180.

---

## 4. 데이터 구조

### 4.1 주선자 — `AGENTS` (1276–1286)

```js
{id:'ag1', name:'…', emoji:'🌿', role:'중개소 대표'}   // ag2~ag9는 role:'주선자'
```

- **9명 고정**, id는 `ag1`~`ag9`. 이름·이모지·직책은 이 배열이 유일한 출처.
- 이모지는 사용자가 바꿀 수 있고(`mannabang.emoji.v1`), 로드 시 `AGENTS[i].emoji`를 덮어쓴다.
- ⚠️ `AGENTS[0]`(ag1)이 **방장 역할**이며 `role`이 `중개소 대표`다. 지금은 표시용일 뿐 권한 차이는 없다.
- ⚠️ 이 저장소는 공개다. **실명을 문서·README·새 파일로 옮겨 적지 말 것.** 이름을 바꿔야 하면 이 배열만 고친다.
- 주선자를 추가하려면: `AGENTS`에 항목 추가 → `pwOf()`(3613)가 index 기반이므로 **비밀번호 발급 규칙도 함께 손봐야 한다**(§8.4).

### 4.2 매물 — `state.assets[]`

| 필드 | 타입 | 필수 | 설명 |
| --- | --- | --- | --- |
| `id` | string | ✔ | `p{seq}` — `p1`~`p30` 샘플, 신규는 `p31`부터. **번호 = 등록 순서** |
| `gender` | `'M' \| 'F'` | ✔ | 성별 |
| `birth` | number | ✔ | 출생연도(1980–2004). 나이는 저장하지 않고 `koreanAge()`로 계산 |
| `height` | number | ✔ | cm (140–210) |
| `region` | string | ✔ | 거주지 (예: `서울 마포구`) |
| `workArea` | string | ✔ | 근무지 |
| `job` | string | ✔ | 직업 |
| `company` | string | | 직장 |
| `mbti` | string | | 대문자 4자 또는 `''` |
| `smoke` / `drink` | `'O' \| 'X' \| ''` | | 미입력은 `''` |
| `tags` | string[] | | `['#러닝','#연봉상위']` — 저장 시 `#` 자동 부착 |
| `wants` | string[] | | 바라는 조건. `cleanWants()`가 공백 정리·중복 제거·앞 `#` 제거 |
| `extras` | `{label, value}[]` | | 학력·종교·취미 등 자유 항목. 빈 라벨/값은 저장 시 제거 |
| `memo` | string | | **비고** — 손님에게 비노출 |
| `comment` | string | | 주선자 코멘트 — 상세에 인용 박스로 표시 |
| `agent` | `'agN'` | ✔ | 담당 주선자. **등록 시 로그인한 주선자로 고정**(폼에서 변경 불가) |
| `status` | `available\|progress\|matched\|hold` | ✔ | §5.1 |
| `photos` | string[] | ✔ | Data URL(`data:image/jpeg;base64,…`) 1~5장. **[0]이 대표** |
| `reviews` | Review[] | | §4.3 |
| `history` | `{at, by, text}[]` | | 최신이 앞(`unshift`). `by`는 **이름 문자열**(id 아님) |

### 4.3 마담 리뷰 — `asset.reviews[]`

```js
{id:'rv101', by:'ag3', m:'mt1', at:'2026-11-18', vis:'public'|'private', text:'…'}
```

- `m` = 리뷰 기준 매칭 id. **매칭 단위로 1건**(같은 매칭에 재작성 불가).
- `vis:'public'` → 주선자 전원 공개, `'private'` → 작성자 본인만.
- 작성 권한: **매칭 상대 매물의 담당 주선자일 때만**(`reviewableMatches`, 1374).
  예: 매물 A(내 담당) ↔ 매물 B(다른 주선자 담당) 이면, 나는 **B에 대한 리뷰**를 쓸 수 있다.
- 손님 모드에서는 `visibleReviews()`가 빈 배열을 돌려주고 작성 UI도 렌더되지 않는다.

### 4.4 매칭 — `state.matches[]`

```js
{id:'mt7', aId:'p3', bId:'p17', from:'a', stage:'제안중', at:'2026-11-18'}
```

| 필드 | 설명 |
| --- | --- |
| `id` | `mt{n}` — **기존 최대 번호 + 1**로 발급(중복 방지, `propose` 참고) |
| `aId` / `bId` | 두 매물. **성별이 같은 매물끼리는 제안 불가**(`candidatesFor`가 이성만 반환) |
| `from` | `'a'`(기본) 또는 `'b'` — **보낸 쪽**. 없으면 `'a'`로 간주(`matchFromSide`, 2076) |
| `stage` | `STAGES` 중 하나 |
| `at` | 제안일 `YYYY-MM-DD` |

> `from`은 나중에 추가된 필드다. 구 샘플(`mt1`~`mt6`)에는 없어서 `aId`가 보낸 쪽으로 해석된다. 마이그레이션 없이도 동작하지만, "보낸 쪽/받은 쪽" 표시가 필요한 새 데이터는 반드시 `from`을 넣는다.

### 4.5 전체 상태 — `state`

```js
{ session:'ag1', assets:[…], matches:[…], seq:{asset:31, match:6, review:100} }
```

- `session`: 현재 주선자 id. **손님 모드에서도 값은 남아 있지만 `MODE='guest'`가 모든 권한을 막는다.**
- `seq.asset`: 다음 매물 번호. `seq.match`: 다음 매칭 번호(안전장치로 `propose`에서 재계산). `seq.review`: 리뷰 id.

---

## 5. 상태 머신

### 5.1 매물 상태 — `STATUS` (1288–1293)

| 키 | 표시 | 배지 클래스 | 정렬 order |
| --- | --- | --- | --- |
| `available` | 🟢 매칭가능 | `.st-available` | 1 |
| `progress` | 🟡 진행중 | `.st-progress` | 2 |
| `matched` | 💘 성사 | `.st-matched` | 3 |
| `hold` | ⏸️ 보류 | `.st-hold` | 4 |

변경: `setAssetStatus(id, status, silent)` (2854) — **담당 주선자만**, 히스토리에 `상태 변경: 🟢 매칭가능 → ⏸️ 보류` 기록.

### 5.2 매칭 단계 — `STAGES`

`제안중 → 일정 조율 → 만남 완료 → 애프터 → 성사` 와, 끝난 두 갈래 `제안 거절`(제안 단계에서 거절) · `만남 후 종료`(만남까지 갔지만 성사되지 않음).
`LIVE_STAGES` = 앞의 4개 → **"진행 중인 매칭"**으로 집계되는 구간. `PASS_STAGES`(=`제안 거절`·`만남 후 종료`·옛 `패스`)는 `isPassStage()`로 판정한다 — 2026-12-14 이전 데이터의 `패스`는 호환값으로 남겨 두고 둘 다 비활성·종료로 본다.

`setMatchStage(mid, stage)` (2868)의 부수효과:

| 선택한 단계 | 두 매물의 `status` |
| --- | --- |
| `성사` | 둘 다 `matched` |
| `제안 거절` · `만남 후 종료` · `패스` | 둘 다 `available` |
| 그 외 | 둘 다 `progress` |

→ 양쪽 `history`에 `매칭 #7 단계 변경: 제안중 → 일정 조율 (매물 #12)` 형태로 unshift, `save()` 후 전체 렌더, 토스트.

> **주의**: 매물의 `status`는 매칭 단계가 덮어쓴다. 한 매물이 두 매칭에 걸리면 마지막 조작이 이긴다(현재 모델의 한계, §11 참고).

### 5.3 제안 만들기 — `propose(aId, bId)` (2886)

1. `nextNo` = 기존 매칭 최대 번호 + 1 → `mt{n}` 발급, `seq.match` 보정
2. `{id, aId, bId, from:'a', stage:'제안중', at:today()}` push
3. 두 매물 `status = 'progress'`, 양쪽 history에 제안/도착 기록
4. `save()` → `proposalOpen=false`, `boardFilter='all'`, `highlightMid=mid`
5. `renderAll()` → 상세 모달 닫기 → `switchTab('board')` → `renderBoard()`
6. 120ms 뒤 해당 카드로 `scrollIntoView`, 6초 뒤 강조 해제

### 5.4 삭제 — `deleteAsset(id)` (2932)

- 연결된 매칭 전부 제거, 상대 매물이 `progress`/`matched`였으면 `available`로 복구 + 히스토리 기록
- `state.assets`에서 제거, 열려 있던 상세/폼 닫기, 토스트에 `(매칭 N건 정리)` 표시

---

## 6. 핵심 함수 레퍼런스

### 6.1 유틸·포맷

| 함수 | 행 | 역할 |
| --- | --- | --- |
| `esc(s)` | 1540 | HTML 이스케이프. **모든 사용자 입력을 innerHTML에 넣을 때 반드시 통과** |
| `assetNo(a)` | 1528 | id 숫자 2자리 패딩 → `'07'` |
| `assetTitle(a)` | 1532 | `'매물 #07'` |
| `koreanAge(y)` | 1524 | `올해 - y + 1` |
| `birthLabel(a)` / `ageLabel(a)` | 1526 / 1527 | `'93년생'` / `'93년생 / 34세'` |
| `today()` / `fmtDate(s)` | 1533 / 1539 | `2026-11-18` / `2026.11.18` |
| `hash(s)` | 1543 | 일러스트 팔레트 결정용(모듈로 99991) |
| `oneLine(v)` | 2437 | 공유 문구용 공백 압축 |

### 6.2 렌더 계층

| 함수 | 행 | 비고 |
| --- | --- | --- |
| `renderAll()` | 3570 | 헤더→대시→칩→목록→현황판→랭킹 |
| `renderHeader()` | 1836 | 손님/주선자 헤더 분기, `#whoBox` innerHTML 재작성 → **이벤트는 여기서 다시 연결** |
| `renderDash()` | 1926 | 통계 4칸, 탭 카운트, 제안 배지, 서브 문구 |
| `renderChips()` / `renderList()` | 1957 / 1999 | 목록 |
| `cardHTML(a)` | 1977 | 카드 한 장 |
| `renderBoard()` | 2139 | 필터 칩 → 진행/지난 매칭 |
| `matchHTML(m)` | 2101 | 매칭 카드(단계 스텝·버튼·리뷰 진입) |
| `renderLeaderboard()` | 2200 | 점수 계산 + 정렬 + 바 그래프 |
| `renderDetail()` | 2618 | 상세 모달 전체 조립(갤러리·스펙·리뷰·상태·히스토리·공유·푸터) |
| `renderFormPhotos()` | 3087 | 사진 그리드·대표 배지·힌트 문구 |
| `renderNewAssetPop()` | 3474 | 등록 완료 팝업(미리보기 + 버튼) |

> 렌더 함수는 **전부 문자열 조합 → `innerHTML`** 방식이다. 상태를 바꾼 뒤에는 해당 렌더 함수를 다시 부르는 것이 원칙(부분 갱신은 `setSlide`만).

### 6.3 이벤트 위임 구조

| 컨테이너 | 행 | 처리 |
| --- | --- | --- |
| `#detailOverlay` | 3861 | `data-action` 값으로 분기(슬라이드·확대·저장·상태·제안·공유·수정·삭제) + `reviewAction()` 우선 |
| `#panel-board` | 3845 | 필터 칩 / `.sbtn` 단계 변경 / `.person` 상세 열기 / `rev-` 액션 |
| `#cards` | 3839 | 카드 클릭 → `openDetail` |
| `#formOverlay` | 3937 | 딤·`[data-close]` 닫기 |
| `#photoGrid` | 3954 | `[data-photo-del]`, `[data-photo-rep]` |
| `#lightbox` | 3979 | 닫기·저장·공유·좌우 이동·딤 클릭 |
| `document` | 4180 | Escape 계층 닫기, Arrow 키(라이트박스), `.person` Enter/Space |

---

## 7. 기능별 동작 상세

### 7.1 입장·인증·딥링크

- `tryLogin()`(3670): 이름 칩 미선택 → "먼저 본인 이름을 선택해 주세요." / 비번 불일치 → `.shake` 애니메이션.
- 성공 시 `state.session = gateAgent`, `save()`, `saveAgentAuth()` → `localStorage`에 `{expiresAt: now + 1h}`.
- 새로고침: `loadAuth()`(1492)가 `expiresAt`를 보고 복원. 만료면 `authExpired=true` → 게이트에 "보안을 위해 1시간이 지나 자동으로 로그아웃됐어요" 표시.
- `exitToGate()`(3698): 인증 삭제, 필터/입력 초기화, `history.replaceState(null,'',pathname)`로 URL의 `?item=` 제거.
- 딥링크: `?item=p12`(3645) → `enterApp(deepId, mode, restored)`(3651)가 상세를 연다. 저장된 로그인이 없으면 **손님 모드로 자동 입장**(4210).
- 손님 입장: `GUEST_PW`(3723) 비교 → `saveGuestAuth()`(sessionStorage).

> ⚠️ **보안상 가장 중요한 사실**: 비밀번호 검증이 **브라우저 안에서** 이뤄지고(`pwOf` 3613, `GUEST_PW` 3723), 소스가 공개되어 있다. 즉 **이 프로토타입은 실제 접근 제어가 아니다.** 실제 지인 개인정보를 넣으면 안 되고, 실서비스 전 반드시 서버 인증으로 바꿔야 한다(§9). 비밀번호 실제 값은 이 문서를 포함해 어디에도 적지 않는다.

### 7.2 권한 (주선자 vs 손님)

| 항목 | 판정 | 위치 |
| --- | --- | --- |
| 손님 여부 | `isGuest()` = `MODE === 'guest'` | 1462 |
| 매물 관리(상태·메모·수정·삭제) | `canManage(a)` = 손님 아님 **그리고** `a.agent === state.session` | 1463 |
| 액션 허용표 | `actAllowed(act, a)` — 손님은 `slide/share/copy/zoom`만 | 1464 |
| 현황판 탭 | 손님에게 `hidden`, `switchTab('board')` 요청은 `list`로 치환 | 3769–3772 |
| CSS 숨김 | `.mode-guest #dashNew, #btnNew, #fMine, #btnReset` | 758 |
| 상세에서 숨김 | 비고(`memo`), 진행 히스토리, 상태 변경, 리뷰 블록, 사진 저장/공유 도구 | 2618 이하 |
| 라이트박스 도구 | `#lbTools.hidden = isGuest()` | 3178 |

> 손님 모드는 **UI 숨김 + 핸들러 가드**를 함께 쓴다. 새 버튼을 추가하면 ① `actAllowed` ② 손님 CSS ③ 핸들러 가드 **세 곳**을 다 확인할 것.

### 7.3 목록·검색·필터·정렬

- `F` 객체(1726)가 유일한 필터 상태. `filteredAssets()`(1778)가 필터 + 검색 + 정렬을 한 번에 처리.
- **검색 haystack에 들어가는 것**: 매물 번호(`매물 #07`, `07`, `#07`), 직업, 직장, 거주지, 근무지, MBTI, 비고, extras(라벨+값), 태그, 담당 주선자 이름, 흡연/음주, `93년생`, `1993`, `34`, `34세`, 바라는 조건, `남성/여성`.
- **나이 필터는 전부 출생연도 구간**으로 계산한다(`AGE_BANDS` 1729): `y2000`=[2000,∞), `y96-99`=[1996,1999], `y92-95`=[1992,1995], `y1991`=[0,1991], `custom`=입력 범위(작은 값~큰 값 자동 정렬).
- 키 필터: `'160'`~`'180'` → `[n, Infinity]`, `custom` → 범위.
- 정렬: `created-desc`(기본) / `created-asc` / `age-asc` / `age-desc`. 동률이면 `assetNo` → 상태 order.
- 필터가 하나라도 걸리면 `resultLine`에 `필터 초기화` 버튼이 생기고, 클릭 시 `F`를 초기값으로 되돌린다(3795 이하 위임).

### 7.4 매물 상세·매칭 제안

- `openDetail(id)`(2831): `detailId` 설정, 슬라이드/제안/삭제 상태 초기화, `body.style.overflow='hidden'`, `histEnter('detail')`.
- 갤러리: 사진이 있으면 슬라이드 이미지 + 좌상단 `📥 일괄 저장 (N장)`(＋`📤 일괄 공유 (N장)`, 여러 장 공유 지원 브라우저), 없으면 `avatarSVG` 3종.
- 제목 아래 액션 줄 `.dacts`: **`📋 정보 복사` 하나만** 남는다(2026-11-20 정리). 사진 저장·공유는 갤러리 좌상단 한 곳으로 모아 위아래 중복을 없앴다.
- **제안 패널**: 푸터 `💌 매칭 제안` → `proposalOpen=true`. 후보는 `candidatesFor(a)`(2414) = **나와 다른 성별**, `available` 우선 → 나이순. `matched`는 선택 불가(`disabled`).
- 후보를 고르면 푸터가 **제안 전용 바**로 바뀐다: `닫기 / 💬 카톡 문구 / 제안 보내기 💌`. 후보 미선택 시 뒤 두 개 `disabled`.
- `💬 카톡 문구`는 `shareMine`에 후보를 넣고 공유 박스로 스크롤 — 제안 문구를 먼저 보여 주고 보내게 하는 흐름.

### 7.5 현황판

- `boardFilter`(2037): `all | mine | incoming | outgoing`. 손님이면 강제 `all`.
- `matchInvolvesMe`(2079) / `isIncomingProposal`(2085) / `isOutgoingProposal`(2091).
  - **내게 온 제안** = `stage==='제안중'` + 받는 쪽이 내 담당 + 보낸 쪽이 내가 아님.
- 칩 숫자는 **각 필터가 보여 줄 카드 수**와 일치해야 한다(과거 불일치 버그 수정 이력).
- `제안중` 카드는 `quick` 블록으로 `✅ 수락 · 일정 조율` / `✕ 패스`를 크게 노출하고, 단계 버튼 줄은 숨긴다.
- **내가 보낸 진행 중 제안 카드**에는 맨 아래 오른쪽에 `📤 제안 공유` 버튼(`.mshrow > .msh`, `data-action="board-share"`)이 붙는다. `doBoardShare(mid)`가 `boardShareText(m)` = `shareMessage(받는 분, 보내는 분)`을 만들어 `shareOrCopy`로 넘긴다(2026-12-08).
  - 내게 온 제안·제3자 카드·지난 매칭(성사·패스)에는 렌더하지 않고, 손님 모드는 렌더도 핸들러도 막는다.
- **내 매물이 낀 진행 중 매칭 카드**에는 `📤 내 매물에게 공유`(`.msh.mine`, `data-action="board-share-mine"`)가 함께 붙는다 — 이 매칭의 상대 매물 1건만 `?share=` 링크로 내 매물 본인에게 보낸다(`doBoardShareMine` → `openAssetShareLink(상대, {mid, mineId, otherId})`). 둘 다 내 매물이면 그리지 않는다(2026-12-08).
- 필터가 `all`이 아니면 "지난 매칭" 섹션은 숨긴다.

### 7.6 마담 리뷰

- 작성 진입 3곳: ① 상세 `reviewBlockHTML`(2295) ② 현황판 카드의 `brev-pick`(2313) ③ 현황판 인라인 패널 `brev-panel`(2325).
- 작성 상태 변수: `revOpenKey`(`'매물id@매칭id'`), `revVis`, `revDraft`, `revDelArmed`. 재렌더에도 입력이 날아가지 않도록 `revDraft`가 `document` input 이벤트로 동기화된다(4016).
- `addReview()`(2342): 권한 재검증 → 중복 방지 → `unshift` → `save()` → `refreshReviewUI()`(2337 = 상세+현황판 재렌더) → 토스트.
- `reviewAction(btn)`(2355)이 `rev-`로 시작하는 액션을 전담. 처리했으면 `true`를 돌려 상세 핸들러가 중복 처리하지 않게 한다.
- 공개 범위 토글(`rev-vis`)과 삭제(`rev-del` → `rev-del-ok`, 확인 단계 있음)은 작성자만.

### 7.7 주선자 랭킹

```js
score = 성사(matched) * 10 + 진행(progress) * 3 + 보유(총 매물) * 1
```

- 정렬: score ↓ → 성사 ↓ → 진행 ↓ → 보유 ↓ (`renderLeaderboard`, 2200)
- 바 너비 = `score / maxScore * 100%`, 1~3위 🥇🥈🥉, 내 줄 `.me`
- 안내 문구(1049·1051)의 공식을 **바꾸면 코드·화면 문구·README를 함께** 고친다.

### 7.8 사진 파이프라인

```
파일 선택 → addPhotoFiles(3139)
  ├ 이미지 필터, 남은 자리(5 - 현재)만큼만
  ├ 파일별 순차 compressImage(3055)
  │   objectURL → Image → canvas(긴 변 900px, 흰 배경) → toDataURL('image/jpeg', 0.78)
  ├ formPhotos.push(Data URL) → renderFormPhotos()
  └ 완료 토스트(초과/실패 건수 안내, 처리 중엔 .photo-pick.busy)
저장(submit) → asset.photos = formPhotos.slice(0,5) → save()
```

- `MAX_PHOTOS=5` (2956), `PHOTO_MAX_EDGE=900` (2957), `PHOTO_QUALITY=0.78` (2958).
- 대표 = `photos[0]`. "대표" 버튼은 해당 사진을 `splice` → `unshift`.
- 카드 썸네일: `thumbHTML`(2966) — 첫 장 + `📷 n` 배지.
- 저장: `savePhoto(idx)`(2999) — Data URL → Blob → `<a download="만나방_매물07_1.jpg">` (4초 뒤 정리). 실패 시 "길게 눌러 저장" 안내.
- 공유: `sharePhoto(idx)`(3023) — `File` + `navigator.canShare({files})` 통과 시 `navigator.share`, 아니면 저장으로 대체.
- 파일명: `photoFileName(a, idx, mime)` — `만나방_매물07_1.jpg` 형식이고 확장자는 Blob MIME을 따른다(`photoExtOf`): jpg/png/webp/gif/heic/bmp.
- **사진 일괄 저장**: `saveAllPhotos()` — 상세 갤러리 **좌상단** `📥 일괄 저장 (N장)` 버튼(`data-action="save-all-photos"`, 라이트박스 하단에도 같은 버튼). 사진이 0장이면 버튼 자체를 그리지 않는다. 진행 라벨은 `bulkSaveBtns()`로 화면의 모든 일괄 저장 버튼에 동시에 반영된다. `photoBlobCache`(prewarm) → 없으면 `photoBlobOf` fetch. **1장이면** Blob을 그대로 `triggerDownload`(a.download) 1회, **2장 이상이면 전부 받아 `zipPhotoBlobs()`로 Store-only ZIP 하나로 묶어 다운로드 1회**(2026-11-20). 브라우저가 라벨을 `사진 받는 중 2/5…` → `ZIP으로 묶는 중… (5장)`로 바꾸며 `disabled` 처리, 끝나면 `5장 묶음(.zip)을 저장했어요 📥` 토스트(일부 실패면 `N장은 받지 못해 빼고 담았어요` 덧붙임, 전부 실패면 "길게 눌러 저장" 안내). `bulkBusy`로 중복 실행 차단.
  - ⚠️ **모바일 다중 다운로드 차단**: 안드로이드 크롬·삼성인터넷·인앱 브라우저는 `a.click()` 다운로드를 연달아 부르면 1번째만 저장하고 나머지를 조용히 버린다(2026-11-20 제보: 3장 저장 후 `3장을 저장했어요` 토스트만 뜨고 파일은 1개). 그래서 2장 이상은 **절대 개별 다운로드를 반복하지 않고 ZIP 1회**로 내려받는다 — 이 규칙을 되돌리면 회귀다.
  - **ZIP 빌더**: `zipPhotoBlobs(items)` — 외부 라이브러리 없이 `crc32Of()`(표준 CRC32 테이블) + Local File Header(`PK\x03\x04`, method 0 store, flag `0x0800` UTF-8 파일명) + Central Directory(`PK\x01\x02`) + EOCD(`PK\x05\x06`)를 `DataView`로 직접 쓰고 `new Blob(parts, {type:'application/zip'})`로 돌려준다. 엔트리 이름은 `photoFileName()` 그대로(`만나방_매물07_1.jpg`), ZIP 파일명은 `만나방_07번매물_사진5장.zip`. 전체 4GB(ZIP32 한계)를 넘으면 `zip-too-big` 예외 → 실패 안내로 떨어진다.
  - 검증: `downloads/` 스크립트로 375px 실제 클릭 → 다운로드 이벤트 1회, Python `zipfile`로 `testzip()`·엔트리명·`file_size`·`CRC`·원본 바이트 일치 확인(2026-11-20, 3·5장/1장/일부 실패/전부 실패/라이트박스 케이스).
- **사진 공유**: `shareAllPhotos()` + `canShareAny()` = `canShareMany()`(두 장짜리 더미 File로 `navigator.canShare({files})` 실지원 확인) `|| canSharePhoto()`. 1장짜리 매물도 같은 `📤 일괄 공유 (1장)` 버튼으로 공유되고, 이미 받아 둔 Blob으로 File[]을 만들어 `navigator.share({files})`. `AbortError`(사용자가 공유창을 닫음)는 토스트 없이 조용히 끝내고, 그 외 실패는 일괄 저장으로 대체한다.
- ⚠️ Supabase 서명 URL은 CORS(`access-control-allow-origin: *`)가 열려 있어 `fetch → Blob` 다운로드가 그대로 동작한다(2026-11-20 실측). 서명 유효시간(2시간)이 지난 URL은 fetch가 400이 되므로 실패 토스트 + "길게 눌러 저장" 안내로 떨어진다.
- 라이트박스: `openLightbox`(3178) `mb:'lightbox'` 엔트리를 따로 push, `closeLightbox`(3201)에서 `histSkipPop`으로 정리.
- ⚠️ 사진은 **localStorage에 base64로** 들어간다. 5장 × 900px면 대략 1~3MB. 큰 사진을 여러 장 올리면 quota(약 5MB)에 걸린다 → 저장 실패 시 롤백 + 안내 로직이 이미 있지만, 장수를 늘리려면 반드시 저장 위치를 바꿔야 한다(IndexedDB 또는 Supabase Storage).

### 7.9 공유 문구 포맷 (카톡·문자)

- `shareLink(id)`(2429) = 현재 경로 + `?item=p12` (해시·쿼리 제거).
- `shareSpecLines(a, opt)` → `📌 07번 매물 (여성)` + `shareSpecCore` + `shareSpecExtra`
  - `shareSpecCore(a)`: `· 93년생 (34세) · 162cm · ISTJ` / `· 거주: … / 근무: …` / `· 직업: … · …`
  - `shareSpecExtra(a)`: 작성된 항목만 — `· 흡연 X · 음주 O` / `· 매력 태그: …` / `· 바라는 조건: …` / `· 학력: …`(추가 정보 각 줄) / `· 비고: …` / `· 주선자 코멘트: …`. 빈 값은 줄 자체를 만들지 않는다.
  - `opt.full`(정보 복사)이면 `· 담당 주선자: 🌿 종윤`까지 붙인다.
- `assetProfileText(a)`(📋 정보 복사) = `shareSpecLines(a, {full:true})` + 빈 줄 + `👉 상세 보기` + 링크. 버튼은 상세 제목 아래 `.dacts`의 `data-action="copy-profile"`이며 손님 모드에서도 쓸 수 있다.
- `shareTpl(head, a, tail)`(2469): `제목 → 빈 줄 → 스펙 줄들 → 빈 줄 → 맺음말 → 👉 상세 보기 → 링크`
- `shareMessage(target, mine)`(2478): 주선자→주선자 제안. `mine`이 있으면 `💘 {받는 쪽} 주선자님, 매칭 제안드려요!` + `07번 매물(여성 · 34세 · 서울 송파구) → 12번 매물(…)` 헤드라인 + `[보내는 분]`·`[받는 분]` 블록(비고 제외) + `👉 상세 보기` + 받는 분 링크의 **양쪽 요약형**(2026-12-08). `mine`이 없으면 예전처럼 상대 스펙 + `우리 쪽 매물과 잘 어울릴 것 같아 여쭤봐요 😊`, 전송은 `shareOrCopy()`가 `navigator.share({text})` → 실패 시 복사. 본문은 `shareProposalLines(target, mine)`(2026-12-08 분리)이 만든다.
- `matchShareKakaoText(m, url)`(2026-12-08): 현황판 📤 제안 공유의 `?match=` 링크 멘트. `shareProposalLines` 본문 + `👉 두 분 소개팅 제안서 보기` + 링크 + `· 사진 포함 두 분 프로필 (7일 동안 열람 가능)`.
- `matchOwnerShareText(a, url)`(2026-12-08): 현황판 📤 내 매물에게 공유의 `?share=` 멘트 — `💘 소개팅 상대를 소개해 드려요` + `📌 03번 매물 (남성)` + 상대 스펙(`assetShareSpecLines`, 비고·담당 주선자 제외) + `👉 마음에 들면 편하게 알려 주세요…` + 링크 + `· 사진 포함 상세 프로필 (7일 동안 열람 가능)`. 내 매물 스펙은 넣지 않는다.
- `guestMessage(target)`(2486): 손님→주선자 문의 문구.
- `newAssetNotice(a)`(2495): `🆕 새로운 매물이 등록됐어요!` + 주선자 표기 + `shareSpecCore`/`shareSpecExtra` 스펙 줄 + `👉 만나방에서 바로 보기` + 링크.
- 전송: `doShare()`(2596) `navigator.share({text})` — **title 금지**. 미지원·실패 시 클립보드로 대체(`doCopy` 2589, `copyText` 2570은 `document.execCommand` 폴백 포함).
- `shareAssetNo(a)`(2440) = `'07번 매물'`. **`#07`로 쓰지 말 것**(카톡 해시태그로 링크화).

### 7.10 모달 뒤로가기 스택

```
열기 : histEnter(kind)  → histOwned가 false면 pushState({mb:kind}), true면 replaceState
닫기 : histLeave()      → histOwned=false, histSkipPop++, history.back()
popstate             → lightbox > emoji > newAsset > form > detail 순으로 하나만 닫음
```

- `histOwned`(2795)는 **앱이 쌓은 엔트리는 항상 최대 1개**임을 보장한다. 상세→수정 전환(`edit`)처럼 모달이 이어질 때는 `closeDetail(true)`(히스토리 건드리지 않음) 후 `openForm()`이 `replaceState`로 엔트리를 **교체**한다.
- `histSkipPop`(2796)은 화면에서 닫아 스스로 `back()`을 부른 경우, 그 `popstate`를 세지 않기 위한 카운터. 1.2초 뒤 자동 리셋.
- 로드 시 `history.state.mb`가 남아 있으면 `replaceState(null,'')`로 청소한다(새로고침 후 뒤로가기 오작동 방지).
- ⚠️ 새 모달을 추가하면 ① `histState`/`histEnter` 호출 ② `popstate` 분기 ③ Escape 분기(4180) **세 곳**에 넣어야 한다.

### 7.11 신규 매물 등록 완료 팝업

- 저장 성공 경로(신규만): `renderAll()` → `closeForm(true)` → `openNewAssetPop(id)`(3536).
- `openNewAssetPop`은 `histEnter('newasset')`으로 **등록 모달의 엔트리를 이어받고**(replace), 남아 있던 토스트를 지운다(문구 가림 방지). `💬 카톡 단톡방에 알리기`에 포커스.
- 버튼: `naShare`(3510) 공유 / `naCopy`(3529) 복사 / `data-close` 닫기. **수정 저장 경로에서는 팝업을 띄우지 않는다.**

### 7.12 내 이모지

- `EMOJI_SUGGEST`(1389) 20종 + 직접 입력(`firstGrapheme` 1861로 첫 글자만).
- `applyAgentEmoji`(1910): `AGENTS[i].emoji` 변경 → `saveEmojiPref` → `renderAll()` + `fillAgentSelects()` + `renderGateChips()` + (상세 열려 있으면 `renderDetail()`).
- 팝업은 `#whoBox` 위치 기준으로 계산해 띄우고, 바깥 클릭·스크롤·리사이즈·Escape·뒤로가기에서 닫힌다.

### 7.13 ✨ 추천 매칭 (2026-12-04)

사용자가 보낸 시안을 그대로 옮긴 네 번째 탭. **로그인한 주선자에게만 보이고 손님 모드에서는 탭 자체가 숨는다**(`switchTab`).

- **계산은 전부 브라우저에서** — DB 스키마 변경 없음. `recMine()`(내 `available` 매물) → `recCandidates(a)` → `recScore(a,b)` → `recTop(a)`가 TOP 3을 만든다.
- **필수 제외**: 동성 · `status !== 'available'`(가등록·진행중·성사·보류) · `matches`에 이미 이력이 있는 쌍(단계 무관) · 가등록 임시번호(`d1`).
- **점수**: 나이차 · 거주지/근무지 생활권 · 흡연·음주 · `바라는 조건`(키·나이 범위·종교·서울/수도권 파싱) · 매력 태그/취미 겹침. `recRoll` 해시 난수를 더해 **🎲 다시 추천**마다 상위 후보가 살짝 바뀐다. `recPct()`가 65~98%로 매핑.
- **선택**: `recSel`은 `'aId|bId'` 키의 메모리 객체. 같은 상대를 다른 내 매물에서 다시 고르면 이전 선택을 옮겨 **같은 쌍 중복 제안을 막는다**. 후보 프로필(`.rc-open`)을 누르면 기존 상세 모달, 체크박스(`.rc-check`)는 선택만 토글.
- **하단 고정 바**: 1건 이상일 때만 표시(`#recBar`, `body.rec-bar-on`으로 토스트 위치도 올림). `#recSend` = 📤 지인에게 발송, `#recGo` = 💌 제안 등록. 안드로이드 `env(safe-area-inset-bottom)` 확보.
- **💌 제안 등록**: 인앱 확인 모달(`#recConfirmOverlay`, `window.confirm` 금지) → 선택 쌍을 `propose`와 같은 규칙으로 일괄 `제안중` 등록(샘플은 상태 직접 갱신, 실전은 `CLOUD.propose` 순차 호출 후 `reloadState`). 실패한 쌍은 선택에 남겨 다시 시도할 수 있다. 완료 후 현황판 `📤 내가 보낸 제안`으로 이동.
- **📤 지인에게 발송**: 선택한 후보마다 `CLOUD.createShare(id)`로 **비로그인 `?share=` 링크**를 발급하고 카톡 묶음 멘트를 만든다(`recGroupMessage`). 내 매물이 여러 개면 매물별 섹션 + `────────────` 구분선, 섹션별 `📋 복사`·푸터 `📋 전체 멘트 복사`. 멘트에는 **나이(한국나이)·키·동네·직업만** 넣고 담당 주선자·비고·코멘트·회사는 넣지 않는다. 샘플 모드에서는 서버 토큰이 없어 막고 안내한다(정보 공유와 같은 규칙).
- 검증: `manna-bang-verify/verify-recommend.py` (83항목 — 계산·선택·확인창·등록·레이아웃·손님·공유 멘트·`propose` 호출).

---

## 8. 요청 유형별 수정 가이드

### 8.1 UI·테마 바꾸기

| 하고 싶은 것 | 고칠 곳 |
| --- | --- |
| 색 전체 톤 | `:root` 토큰(37–50). `--coral`/`--mint` 계열 값만 바꿔도 대부분 따라온다. 그라데이션에 하드코딩된 `#E09383,#BC6354`(탭·버튼·브랜드)도 함께 검색 |
| 모서리·그림자 | `--r-lg/-md/-sm`, `--shadow-s/-m` |
| 폰트 | 33행 CDN 링크 + `body`의 `font-family`(44행) |
| 문구 | HTML 본문(866–1263) + 렌더 함수 안의 문자열. **`renderHeader`는 innerHTML을 다시 쓰므로 문구도 여기 있다** |
| 로고·아이콘 | `icon-512.png`, `apple-touch-icon.png`, 인라인 SVG 파비콘(28행), `.brand-mark`(164행) |
| 카드 레이아웃 | `.card`(291), `.thumb`(299), `.card .l1/.ln/.tags/.wish/.l4`(306–338) |
| 반응형 | 790–863의 미디어 쿼리 |

**색을 바꿀 때 체크**: ① 상태 뱃지 4색(`.st-*`) ② 손님 모드 보라(`.who.guest`, `.share-box.guest`, `.photo-secure`) ③ 카톡 버튼 `#FEE500`은 카카오 브랜드색이라 그대로 두는 편 ④ OG 이미지(`og-image.png`)는 별도 이미지라 함께 교체해야 톤이 맞는다.

### 8.2 매물 필드 추가하기 (예: "차량 소유" 추가)

1. **폼 HTML**: 필드 블록 추가(1072–1235 사이, 예: 선택 항목 구역). `id="f-car"`.
2. **`openForm()`**(3373): 기존 값 채우기 — `set('f-car', a ? a.car : '')`.
3. **submit 핸들러**(4057): `data` 객체에 `car: val('f-car')` 추가.
4. **저장 경로 2곳**: 수정 경로는 `data`를 그대로 복사하므로 자동, **신규 경로는 `state.assets.push({...})`에 `car`를 명시적으로 추가**해야 한다(이 부분이 가장 자주 빠뜨리는 곳).
5. **카드**: `cardHTML`(1977)에 원하는 줄 추가(공간이 좁으니 `.ln` 안에).
6. **상세**: `renderDetail`(2618)의 `.spec-grid`(6칸 고정) 또는 `.block`으로 추가.
7. **검색**을 원하면 `filteredAssets`의 `hay` 배열(1801 부근)에 `a.car` 추가.
8. **마이그레이션**: `migrate()`(1701)에 `if(a.car === undefined) a.car = ''` 같은 보정 추가(기존 localStorage 데이터 대응).
9. **검증**: 375px 카드에서 한 줄이 넘치지 않는지, 폼이 2열 그리드(`.form-body`)에서 `wide`가 필요한지 확인.

### 8.3 매칭 단계 바꾸기

- `STAGES`(1294)와 `LIVE_STAGES`(1295)를 **함께** 수정. 스텝 UI는 `STAGES.slice(0,5)`까지만 그린다(`stepsHTML`, 2045) — 단계를 늘리면 이 상수도 조정.
- `setMatchStage`(2868)의 `성사`/`패스` 분기를 새 단계에 맞게 보완.
- 기존 데이터의 `stage` 문자열이 새 목록에 없으면 `stepsHTML`이 `idx=-1`이 되어 스텝이 비어 보인다 → `migrate()`에서 매핑 필요.
- **보류 중인 결정**: `제안중` 다음에 `검토중`을 둘지(§11). 넣는다면 `STAGES`에 삽입하고 `LIVE_STAGES`에도 넣은 뒤, 샘플 매칭(`SEED_MATCHES`)과 `mquick` 문구를 확인.

### 8.4 주선자·권한 관리 (방장 기능)

- 현재 상태: `AGENTS` 9명 **하드코딩**, 비밀번호는 `pwOf(agentId)`(3613)가 **배열 index 기반으로 계산**, 방장(ag1)도 다른 주선자와 권한 차이가 없다.
- 방장 기능을 넣을 때 필요한 것:
  1. `AGENTS`를 `state.agents`로 옮기고 `migrate()`에서 기존 배열을 seed로 주입 (id `ag10`부터 발급)
  2. `state.session === 'ag1'` 같은 방장 판정 + `isOwner()` 헬퍼
  3. 주선자 추가/비활성화/비밀번호 초기화 화면(별도 탭 또는 설정 모달) — 새 모달이면 §7.10의 세 곳에 히스토리 등록
  4. 비활성 주선자의 매물 처리 정책 결정(담당 유지 vs 이관). `AGENTS`에서 지우면 `agentById()`가 `AGENTS[0]`을 반환해 **이름이 엉뚱하게 표시**되므로, 삭제 대신 `active:false` 플래그를 권장
- ⚠️ 비밀번호를 계속 클라이언트에서 계산하면 방장 기능도 의미가 없다. **방장 기능은 서버 인증(§9)과 함께 가야 한다.**

### 8.5 사진 관련 조정

| 요청 | 방법 | 주의 |
| --- | --- | --- |
| 장수 늘리기(예: 8장) | `MAX_PHOTOS`(2956) + 폼 문구(1091, "최대 5장") + `photoHint` 문구 | localStorage quota. 8장 × 900px는 위험 |
| 압축 품질/크기 | `PHOTO_MAX_EDGE`(2957), `PHOTO_QUALITY`(2958) | 낮추면 화질, 높이면 용량 |
| 사진 없이 등록 허용 | submit의 `if(!formPhotos.length)` 블록(4074) 제거 + 문구/`req-note`(1077) 수정 | 사용자가 "사진 필수"로 확정한 규칙 — 바꾸려면 확인 필요 |
| 비공개 보관 안내 문구 | `.photo-secure`(1103) | 사용자가 직접 요청한 문구다 |

### 8.6 Supabase 연동 포인트 (프론트)

연동은 **`data` 계층 3곳만** 갈아끼우면 되도록 짜여 있다.

| 계층 | 현재 | 교체 지점 |
| --- | --- | --- |
| 읽기(부팅) | `state = load()` (1713) | 비동기 `await fetchState()`로. 부팅을 async IIFE로 바꾸고 `renderAll()` 전에 await |
| 쓰기 | `save()` (1715) | 변경분을 서버로. 낙관적 렌더 + 실패 시 롤백(`restoreAsset` 패턴 재사용) |
| 사진 | `asset.photos` Data URL | Storage 업로드 후 **경로/서명 URL**만 저장. `photosOf()`(2962)가 `data:image/`만 통과시키므로 **URL 허용으로 수정 필요** |

> `photosOf()`는 `p.indexOf('data:image/') === 0`으로 필터한다. Supabase URL을 쓰려면 이 조건을 `p.startsWith('http') || p.startsWith('data:image/')`로 바꾸고, `savePhoto`/`sharePhoto`의 `dataUrlToBlob` 경로에 `fetch(url).then(r=>r.blob())` 분기를 추가해야 한다.

---

## 9. Supabase 실전 연동 (구현 완료 · 2026-11-19)

> **프로젝트**: `https://pzvlgehxokxpsinlshua.supabase.co` · publishable(anon) 키는 `cloud.js` 안에 있습니다(공개되어도 되는 키).
> **service_role 키는 어디에도 넣지 않습니다.** 그 키가 필요한 작업(계정 생성·비번 초기화)은 Edge Function `manna-admin` 안에서만 씁니다.

### 9.0 파일

| 파일 | 역할 |
| --- | --- |
| `schema.sql` · `functions/manna-admin/index.ts` · `config.toml` | 서버 정의(SQL·Edge Function·함수 설정). **공개 저장소에는 두지 않고 별도 보관** — 2026-11-19 저장소 트리에서 제거(로컬 백업: `downloads/manna-bang-supabase-backup/`, 초대 링크·공유 링크 패치: `patch_invite_pending.sql`, 매칭 1쌍 공유 패치: `patch_match_share.sql`) |
| `cloud.js` | 브라우저 쪽 Supabase 계층(`window.MannaCloud`). 로그인·조회·쓰기·사진·방장 호출 |
| `vendor/supabase-js-2.119.1.min.js` | supabase-js v2 UMD 빌드 고정본 (CDN 장애 대비) |
| `index.html` | `DEMO` 플래그로 샘플/실전 모드를 가름. 실전 모드에서는 모든 변경이 `MannaCloud`를 거친다 |

### 9.1 테이블

```
agents(id 'ag1', name, emoji, role, active, is_owner, auth_uid→auth.users, created_at)
assets(id 'p31' ← asset_seq, agent_id→agents, gender, birth, height, region, work_area,
       job, company, mbti, smoke, drink, tags[], wants[], extras jsonb, memo, comment,
       status(available|progress|matched|hold), photos jsonb[경로], created_at, updated_at)
matches(id 'mt7' ← match_seq, a_id→assets cascade, b_id→assets cascade,
        sent_from('a'|'b'), stage(6단계), created_at)
reviews(id 'rv101' ← review_seq, asset_id→assets cascade, match_id→matches cascade,
        by_agent→agents, vis(public|private), body, created_at,
        unique(asset_id, match_id, by_agent))
asset_history(id bigint identity, asset_id→assets cascade, at date, by_name, body, created_at)
```

### 9.2 읽기 — `rpc('manna_state')` 하나

앱은 테이블을 직접 `select`하지 않고 `manna_state()` 한 번으로 `{agents, assets, matches, reviews, history}`를 받습니다.

- **손님**(로그인은 했지만 `agents.auth_uid`에 없는 계정 = `guest@manna.local`): `memo`는 빈 문자열, `history`는 `[]`, 리뷰는 `vis='public'`만.
- **주선자**: 전부 + 자기 비공개 리뷰.
- 사진은 `photos`에 **Storage 경로**만 있고, `cloud.js`가 `createSignedUrls(paths, 7200)`로 서명 URL을 붙여 `a.photos`(표시용) / `a.photoPaths`(삭제·보존용)로 나눠 들고 있습니다.

### 9.3 쓰기 — 권한은 DB에서 다시 검사

| 동작 | 경로 |
| --- | --- |
| 매물 등록/수정 | `manna_save_asset(p_id, p_data, p_history)` — 담당(또는 방장)만, 히스토리 한 줄까지 함께 |
| 상태 변경 | `manna_set_status(p_id, p_status, p_history)` |
| 메모 | `manna_add_history(p_id, p_text)` |
| 이모지 | `manna_set_emoji(p_emoji)` (본인만) |
| 매칭 제안 | `manna_propose(p_a, p_b)` → `mt7`, 양쪽 🟡 진행중 + 양쪽 히스토리 |
| 단계 변경 | `manna_set_stage(p_mid, p_stage)` — 성사/패스면 양쪽 상태도 변경 |
| 매물 삭제 | `manna_delete_asset(p_id)` — 연결 매칭 삭제 + 상대 상태 복구 + 히스토리 |
| 마담 리뷰 | `reviews` 테이블 직접 (RLS가 `by_agent = me`만 허용) |
| 사진 | `storage.from('manna-photos')` 업로드/삭제 (주선자만) |

모든 함수는 `security definer`이고, 함수 첫머리에서 `manna_agent_id()`·`is_owner()`로 호출자를 확인합니다. 클라이언트는 `assets`·`matches`·`asset_history`에 대한 **select/insert/update/delete 권한 자체가 없습니다**(revoke).

### 9.4 RLS · Storage

- `agents`: anon에게 `id, name, emoji, role, active` 컬럼만 select 허용(입장 화면의 이름 목록). 그 외 권한 없음.
- `assets`·`matches`·`asset_history`: 정책은 주선자 select만 두고, 클라이언트 grant는 회수(앱은 RPC로만 읽음). 손님에게 `memo`·`history`가 API로도 새지 않게 하기 위한 의도적 강화.
- `reviews`: 손님은 `vis='public'`만 select, insert/update/delete는 `by_agent = 나`.
- Storage: 버킷 `manna-photos` **public = false**, 파일 5MB·jpeg/png/webp. read = 로그인 전원, write/delete = 활동 중인 주선자.

### 9.5 계정 · 세션

- UI는 그대로 **이름 선택 + 개인 비번**(손님은 `손님 입장` + 입장코드)이고, 내부는 `{id}@manna.local` / `guest@manna.local` + `signInWithPassword`. 비번 규칙은 **숫자 6~8자리**(Supabase Auth 최소 길이 6). 단, 기존 4~5자리 비번도 로그인은 그대로 되고 새로 정할 때만 6자리 이상을 요구한다.
- 비번 생성 입력은 세 곳 모두 `^\d{6,8}$`로 검증한다: 게이트의 `doSetup()`(초기 계정), 방장 관리의 주선자 추가·비번 초기화(`data-adm` / `admPinInline`), 내 비번 변경(`pinGo`). Edge Function `manna-admin`의 `PIN_RE`도 같다.
- **주선자 1시간**(localStorage `mannabang.auth.v2` + `expiresAt`), **손님 탭 닫기 전까지**(sessionStorage `mannabang.guest.v2`). supabase-js 자체 저장은 끄고(`persistSession:false`) 우리가 만료·토큰만 관리합니다.
- ⚠️ **토큰 회전(refresh)의 주인은 `cloud.js` 하나뿐입니다.** supabase-js 는 세션이 90초 이하로 남으면 `getSession()` 안에서 스스로 `refresh_token` 을 회전시킵니다. 그러면 우리가 localStorage 에 들고 있는 refresh 사본이 죽은 토큰이 되고, **다음 새로고침에서 `refreshSession(죽은 토큰)` 이 실패해 로그인이 통째로 날아갑니다**(2026-11-19 실제 발생). 그래서:
  - 회전은 `cloud.js` 의 `refreshTokens()`(직접 fetch) 로만 하고, **만료 150초 전**(`AUTH_MARGIN`, 라이브러리 90초보다 이르게) 미리 갱신합니다.
  - 받은 새 토큰은 **즉시 레코드에 저장**하고, supabase-js 에는 방금 받은 신선한 토큰만 넣습니다(`importSession`). `refreshSession()` 은 쓰지 않습니다.
  - 동시 회전 금지(`refreshInFlight`) — 두 번 회전하면 먼저 받은 토큰이 죽습니다.
- `restore()` 결과는 4가지로 구분합니다: `{mode}` 복원 성공 / `{expired:true}` 1시간 지남 / `{dead:true}` 서버가 토큰을 거부(폐기) / `{retry:true}` **네트워크·5xx 일시 오류 → 기록 보존, 몇 번 자동 재시도**. 일시 오류에서 절대 `signOut()` 하지 않습니다.
- 부팅은 **세션 복원이 먼저**, 그다음 이름 목록입니다. 저장된 세션이 있으면 `#bootSplash` 가 게이트를 가린 채 복원하고 바로 앱으로 들어갑니다(게이트 깜빡임 없음). `CLOUD.restoreCandidate()` 가 네트워크 없이 그 판단만 합니다.

### 9.6 방장 관리 (⚙️ / 🔑)

헤더의 아이콘 버튼이 `#adminOverlay`를 엽니다. 방장(`is_owner`)에게는 주선자 목록(비번 초기화·비활성)과 새 주선자 추가가, 모두에게 **내 비밀번호 변경**이 보입니다. 모든 동작은 `manna-admin` Edge Function이 서버에서 권한을 확인합니다(`verify_jwt=false` + 함수 안 `getUser()` 검증).

### 9.7 최초 배포 순서

1. SQL Editor에서 `schema.sql`(별도 보관) 실행 → `agents` 9명 시드 생성, `manna-photos` 비공개 버킷 생성
2. `supabase functions deploy manna-admin --no-verify-jwt`
3. 사이트 주소에 `?setup=1`을 붙여 접속(`https://jy-yi.github.io/manna-bang/?setup=1`) → 게이트 아래 **🛠 처음 계정 만들기 (방장)** → 주선자 초기 비번·손님 입장코드(숫자 6~8자리) 입력 → bootstrap
4. 종윤(ag1) 선택 + 초기 비번으로 입장 → `⚙️ 방장 관리`에서 각자 비번 초기화 후 개별 전달

> `#setupOpen`(🛠 처음 계정 만들기)은 `bootGate()`가 기본으로 숨기고, `?setup=1`이 있을 때만 연다. 이미 계정이 있으면 서버 `already_bootstrapped` 403이 한 번 더 막는다. `doSetup()` 성공 시에도 다시 숨긴다.

### 9.8 샘플 모드

게이트 아래 **샘플 모드로 둘러보기**는 예전 그대로 `localStorage`(30건 시드)로 동작합니다. Supabase가 없거나 CDN·네트워크가 막혀도 이 버튼만은 항상 살아 있습니다(발표·시연용).

> 무료 플랜은 7일 미사용 시 일시 정지된다. `🛡️-supabase-무료-프로젝트-활성-유지` 스케줄이 두 프로젝트를 함께 깨우고 있다.

---

## 10. 검증 체크리스트 (배포 전)

- [ ] `python3 -m http.server 8000` 후 **375px** 뷰포트에서 목록·카드·현황판·상세·폼 확인 (카드 한 줄 넘침 없음)
- [ ] 콘솔 **에러 0건** (특히 `renderHeader` 재작성 뒤 이벤트 중복/누락, `AGENTS` 접근)
- [ ] 모달 뒤로가기: 상세 → 뒤로가기(모달만 닫힘, 사이트 유지) → 다시 상세 → X 닫기 → 뒤로가기 **한 번에** 이전 화면
- [ ] 상세 → 수정 전환 후 뒤로가기: 모달이 한 번만 닫히고 엔트리가 쌓이지 않음
- [ ] 라이트박스 열고 뒤로가기 → 라이트박스만 닫히고 상세는 유지
- [ ] 사진 업로드: 6장 선택 시 5장만 반영 + 안내 토스트, 대표 변경, 삭제, 저장 파일명 `만나방_매물NN_i.jpg`
- [ ] 사진 없이 저장 시도 → 사진 영역 강조 + 토스트 + 저장 차단
- [ ] 등록 완료 → 단톡방 팝업 문구에 `07번 매물`(O) / `#07`(X), 제목 중복 없음, 링크 `?item=` 포함
- [ ] 손님 모드: 현황판 탭 없음, 등록·수정·삭제·메모·리뷰·사진 저장/공유 버튼 없음
- [ ] 손님 모드에서 새로고침 → 유지(sessionStorage), 탭 닫고 다시 열기 → 게이트
- [ ] 주선자 로그인 → 새로고침 유지 → 1시간 뒤 만료 안내
- [ ] **새로고침 유지(만료 경로)**: 로그인 후 `localStorage['mannabang.auth.v2'].access` 를 이미 만료된 JWT 로 바꾸고 새로고침 → 게이트로 안 튕기고 앱 유지(`refresh_token` 요청 1회)
- [ ] **일시 오류 방어**: 새로고침 직후 서버가 5xx/오프라인이어도 `mannabang.auth.v2` 가 지워지지 않고, 서버가 돌아오면 새로고침으로 다시 들어감
- [ ] 부팅 중 게이트가 깜빡이지 않음(`#bootSplash` 가 가림)
- [ ] `?item=p12` 링크로 열기: 로그인 상태면 주선자 권한, 비로그인이면 손님 모드로 상세
- [ ] 매칭 제안 → 현황판 이동 + 강조 + 카드 상단 배치
- [ ] ✨ 추천 매칭: 내 available 매물만 카드, 매물마다 TOP 3, 동성·진행중·기존 매칭 제외, 체크박스와 프로필 클릭 구분
- [ ] ✨ 추천 매칭: `TOP 1만 전부 선택` → 인앱 확인 모달 → 일괄 `제안중` 등록 후 현황판 이동(샘플·실전 모두)
- [ ] 📤 지인에게 발송: 후보별 `?share=` 링크·내 매물별 섹션·멘트 복사, 담당 주선자·비고 미포함, 샘플 모드에서는 안내
- [ ] 손님 모드에서 추천 탭 없음 · 375px 후보 1열 · PC 3열 · 하단 바 두 버튼이 한 줄
- [ ] `수락 · 일정 조율`, `패스`, `성사` 각각 눌러 두 매물 상태가 규칙대로 바뀌는지
- [ ] 마담 리뷰: 상대 담당일 때만 작성 버튼, private 리뷰가 다른 주선자에게 안 보임
- [ ] 랭킹 점수 = 화면 안내 공식과 일치
- [ ] 나이 표기가 전부 한국나이 (`1993년생 → 34세`, 2026년 기준)
- [ ] 검색: `34`, `34세`, `93년생`, `1993`, 직업, 지역, 바라는 조건으로 각각 검색
- [ ] `데모 데이터 초기화` → 30건으로 복귀
- [ ] `index.html` 외 파일 변경 없음, `git status`에 임시 파일 없음
- [ ] 커밋·푸시 후 GitHub Pages `built` 확인 + 라이브 200 + 하드 리프레시로 반영 확인

---

## 11. 남은 일 (TODO)

| 우선순위 | 항목 | 비고 |
| --- | --- | --- |
| **사용자 작업** | `schema.sql`(별도 보관) 실행 · `manna-admin` 배포 · `?setup=1`로 열고 **🛠 처음 계정 만들기**로 bootstrap | §9.7 순서. 이 세 가지 전에는 로그인이 동작하지 않는다 |
| 중간 | `수락` 시 **`검토중`** 단계 추가 여부 결정 | 미정. 넣으면 §8.3 절차 |
| 낮음 | 손님 입장코드 공유 방식 | 지금은 하나의 공용 코드. 필요하면 1회용 초대 링크로 (매물 본인 등록용 `?invite=`는 2026-12-04 추가됨) |
| 낮음 | 한 매물이 여러 매칭에 걸릴 때 `status` 충돌 정리 | 서버도 마지막 조작 기준. 매칭에서 파생 계산 검토 |
| 낮음 | 카톡 공유 SDK(카카오 JavaScript SDK) 도입 검토 | 지금은 Web Share/클립보드 |
| 낮음 | 실시간 반영 | Supabase Realtime (여러 명이 동시에 쓰기 시작하면) |
| 낮음 | 데이터 내보내기(JSON/CSV) | `manna_state` 결과를 그대로 저장하면 된다 |
| 낮음 | 기존 샘플 데이터(30건)를 실전 DB로 옮기기 | 필요해지면 `RPC`로 넣는 스크립트를 만든다 (지금은 빈 DB로 시작) |

---

## 12. 함정과 주의

1. **`renderHeader()`가 `#whoBox`의 innerHTML을 갈아끼운다.** 그 안의 `#whoExit`·`#emojiBtn` 리스너는 매번 다시 붙여야 한다(1836–1859). 새 버튼을 넣으면 여기서 연결.
2. **`STATE`/`state` 이름 혼동 금지.** `STATUS`(매물 상태 정의, 1288)와 `state`(전체 데이터, 1713)는 다르다.
3. **`--mint`는 이름만 mint.** 실제 값은 `#D4796A`(피치). 이름 보고 초록으로 착각하지 말 것.
4. **`innerHTML` + 사용자 입력 = XSS 위험.** 폼에서 들어온 값은 반드시 `esc()`를 거친다. 새 렌더 코드를 쓸 때 특히 주의.
5. **`save()`는 실패할 수 있다**(quota). 반환값을 무시하면 화면과 저장본이 갈라진다. 새 저장 경로도 반드시 확인.
6. **`photosOf()`는 Data URL만 통과**(2962). URL로 바꾸면 사진이 사라진 것처럼 보인다.
7. **줄 번호는 밀린다.** 이 문서의 앵커 주석(`/* ---- filters ---- */` 등)으로 먼저 찾는다.
8. **`window.__mannabang`**(4202)은 디버그용이다. 콘솔에서 `__mannabang.state.assets.length`처럼 확인할 수 있지만, 배포본에 남아도 무해하다(읽기 + 렌더 트리거).
9. **`AGENTS`에서 주선자를 지우면** `agentById()`(1470)가 `AGENTS[0]`을 반환해 이름이 조용히 바뀐다. 삭제 대신 `active` 플래그.
10. **공개 저장소다.** 실명·연락처·사진·키·비밀번호를 코드·문서·커밋 메시지 어디에도 남기지 않는다. 테스트용 스크립트를 저장소에 두지 않는다(작업 파일은 저장소 밖에서 관리).
11. **supabase-js 에 토큰 회전을 맡기지 말 것.** `refreshSession()`·`getSession()` 내부 회전은 우리 레코드의 refresh 사본을 죽인다(§9.5). 회전은 `cloud.js` 의 `refreshTokens()` 로만 한다.
