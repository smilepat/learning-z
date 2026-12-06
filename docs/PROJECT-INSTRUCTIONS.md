# ReadStep(learning-z) 프로젝트 지침

> 작성 2026-12-01 · 대상: 새 프로젝트 창에서 2단계 본 제작(41묶음, 레벨 2-1부터)을 이어 가는 에이전트
> 함께 읽을 문서: `docs/HANDOFF.md` 0-2절(진행 현황과 한 묶음 순서), `STATUS.md`
> 이 문서는 작업 방법을 적는다. 수치와 진행 현황은 HANDOFF와 STATUS가 정본이다.

---

## 1. 무엇을 만드는가

- ReadStep(가칭): 중국 학습자를 첫 시장으로 하는 아시아 어린이용 단계별 영어 읽기 서재. 화면 안내는 영어, 등장인물은 영어 이름(사용자 결정 2026-11-19).
- 참고 서비스는 업무 흐름만 공개 자료로 관찰하고 복제하지 않는다. 참고 서비스에 가입하거나 체험판을 쓰지 않는다.
- 2단계 본 제작: 1~2단계 720권 목표 중 남은 545권을 레벨 순서대로 채운다. 레벨별 목표 수(갈래, 아시아 소재 수)는 `data/levels.js`와 `docs/quota.csv`.
- 모든 글과 검수는 AI다. 시트와 보고서에는 "AI 검수, 사람 검수 아님"으로 적는다. 사람 줄별 검수는 아직 0줄.

## 2. 저장 위치

| 무엇 | 어디 | 비고 |
|---|---|---|
| 앱, 책 데이터, 문서 | GitHub `smilepat/learning-z` (공개, GitHub Pages) | 정본. 공개 주소 https://smilepat.github.io/learning-z/ |
| 웹용 표지, 그림 목록, 제작 기록, 작업 도구, 검수 입력 자료 | GitHub `smilepat/readstep-art` (비공개) | `tools/`, `review/ai-review-inputs/`, `manifest.csv`, `production-log.csv` |
| 표지 원본 PNG | 구글 드라이브(eltkorea 계정) `ReadStep/02_Art_Originals/<레벨>/` | 레벨별 폴더 id는 `tools/pipeline-a.js`의 `LVF` |
| 검수 시트 | 구글 시트(드라이브 `ReadStep/05_Review`), 시트 id는 `tools/pipeline-a.js`의 `SHEET_ID` | 줄 추가는 `appendRowsSafe` |
| 이 PC의 작업 사본(learning-z) | `C:\Users\user\.aside\u\0\sessions\2026-11-17_HfbTG3DGA3em8ZHG\artifacts\learning-z` | 함수에서 `RZ` |
| 이 PC의 작업 사본(readstep-art) | `C:\Users\user\.aside\u\0\sessions\2026-11-19_qribO3WdG1zHgzWq\artifacts\readstep-art` | 함수에서 `ARTD` |

- 이 환경에서는 git 명령을 쓰지 않고 GitHub 웹 업로드(`upG9`)로 올린다. 그래서 폴더마다 커밋이 나뉜다.
- 다른 PC에서 이어 받으면 위 로컬 경로가 없다. 그때는 두 레포를 받아 새 위치에 두고 `RZ`, `ARTD`를 그 위치로 바꾼다.

## 3. 새 창에서 매번 시작할 때

1. `docs/HANDOFF.md` 0-2절과 `STATUS.md`를 읽는다.
2. 원격과 로컬을 대조한다. learning-z는 `repoDiff2('learning-z', RZ)`(파일 수, 크기, 글자 파일 바이트)로 확인한다. readstep-art는 트리 API가 404라서 `manifest.csv`, `README.md`, `production-log.csv`, `tools/*.js`를 `https://github.com/smilepat/readstep-art/raw/main/<경로>`로 하나씩 받아 비교한다.
3. 다르면 원격이 정본이다. 다른 PC나 다른 창의 작업일 수 있으니 로컬로 덮어쓰지 말고, 원격 파일을 받아 로컬을 고친 뒤 사용자에게 무엇이 달랐는지 알린다.
4. REPL에 작업 함수를 불러온다. REPL은 중간에 초기화될 수 있으니(`uploadBatch is not defined` 같은 오류), 그러면 이 코드를 다시 실행한다.

```js
const ARTD0='C:\\Users\\user\\.aside\\u\\0\\sessions\\2026-11-19_qribO3WdG1zHgzWq\\artifacts\\readstep-art';
eval(await fs.readFile(ARTD0+'\\tools\\pipeline-a.js','utf8'));   // RZ, ARTD, loadData, insertBatch, addPack, applyEdits, setGloss, checkBatch, writeReview, genCov ...
globalThis.TODAY_D='YYYY-MM-DD';                                       // 오늘 날짜(기록에 들어감)
eval(await fs.readFile(path.join(ARTD,'tools','pipeline-b.js'),'utf8')); // toWebpX, driveUp, prepArt, buildRecords, appendRowsSafe, finishDocs, upG9, uploadBatch, liveCheck
eval(await fs.readFile(path.join(ARTD,'tools','pipeline-c.js'),'utf8')); // repoDiff2, dryCheck, findB, showGrid, prepSession
console.log(await prepSession('<이 창의 세션 폴더: 작업 지침의 tmp 폴더에서 \\tmp를 뺀 경로>'));
```

- `pipeline-a.js`는 `SESS`를 2026-11-19 세션으로 정한다. 파일 올리기(GitHub, 드라이브)는 자기 세션 폴더 안의 파일만 허용하므로, 반드시 `prepSession`으로 `SESS`를 이 창의 세션 폴더로 바꾼다. `prepSession`은 검수에 필요한 `review-rules.md`, `series-bible.md`, `icons.txt`도 그 폴더의 `tmp`에 만든다.

## 4. 한 묶음 순서

HANDOFF 0-2절의 9단계를 따른다. 37~40묶음에서 실제로 쓴 순서는 다음과 같다.

1. **주제 고르기:** 레벨 목표에서 이번 묶음 몫(갈래, 아시아 수)을 정한다(묶음당 9~10권). 주제마다 `findB(/낱말/i)`로 전체 책의 제목과 본문을 찾아, 다른 레벨에 같은 주제나 같은 문형이 있으면 바꾼다. 37묶음에서는 4권이 겹쳐 교체했다.
2. **원고:** `mkBook(lv, step, ph)`로 책 배열 `B{n}`을 만든다. `dryCheck(B{n})`로 파일에 넣기 전에 검사한다. 오류, 낱말 수, 문장 길이, 목록 밖 낱말, 해독 비율, 참고 서비스 제목(REF!), 우리 제목 겹침(OWN!), 따옴표로 시작하는 쪽을 본다.
3. **넣기:** `insertBatch`를 쓰고, `addPack({낱말:[영어 뜻, 중국어, 한국어]}, {id: 중국어 제목}, {id: 한국어 제목})`, `checkBatch`로 오류 0을 확인한다. 퀴즈의 낱말 문제 낱말은 반드시 뜻(G)이 있어야 한다.
4. **독립 검수:** `writeReview(B{n}, 'review-b{n}.json')`를 실행한다. 지시문 틀은 readstep-art `tools/review-prompt.md`(하위 작업, deep, 백그라운드). 기다리는 동안 표지를 만든다.
5. **표지:** `COV{n}={id:[프롬프트, 참고 그림 또는 null]}`, `genCov`는 한 번에 2장씩 부른다(120초 제한). `showGrid`로 9장을 모아 본다. 시리즈는 `ORIG('<기준 표지 id>')`를 참고 그림으로 쓴다(Tuk·Mo `tuk-wakes`, Sam `sam-box-b`, Pam `pams-top`, Ted `ted-pet`, Lily `lily-gets-up`). 아시아 소재에는 `ASIA_C`를 붙인다.
6. **검수 반영:** `applyEdits([...], CH{n})`로 고친 내용과 고치기 전 내용을 CH에 남긴다. 낱말 뜻은 `setGloss`로 고친다. 한 낱말에 뜻은 하나뿐이므로 바꾸기 전에 `findB`로 그 낱말이 나오는 책을 모두 확인한다. 반영하지 않은 지적은 이유를 메모에 남긴다. 책을 통째로 바꾸면 그 책만 다시 검수한다.
7. **원본과 시트:** `prepArt(n, ord, CP, 레벨)`를 실행한다(드라이브 원본 대조가 처음에 8/9로 나오면 잠시 뒤 다시 받아 확인). 이어서 `buildRecords(...)`를 실행하고 `startsQuote`가 false인지 본 뒤 `appendRowsSafe(rows)`를 실행한다. `bad: 0`이어야 한다.
8. **기록:** `finishDocs(n, ord, 레벨, {extraImgs, text}, README 메모, 시리즈 메모, pjFrom, pjTo, pjAdd, vFrom, vTo, 'review-b{n}.json')`를 실행한다. pjFrom/pjTo는 `data/project.js`의 "16~N묶음(...) 끝" 문장, vFrom/vTo는 `index.html`의 `?v=` 값이다. 그다음 `HANDOFF.md` 0-2절과 `STATUS.md` 수치를 고친다.
9. **업로드:** 한 호출에 2~3개씩 나눠 올린다(learning-z `art` / `data` / `docs` / `index.html`+`STATUS.md`, readstep-art `web` / 기록 3개 / `review/ai-review-inputs`). 끝나면 `repoDiff2`로 learning-z 전체를 대조하고, readstep-art는 올린 파일을 바이트로 대조한다. 마지막으로 `liveCheck(레벨, /새 책 제목/, 스크린샷 경로)`로 공개 서재 수치를 확인한다.

## 5. 원고와 검수에서 지킬 것

기본은 HANDOFF 0-2절 "검수에서 자주 나온 규칙"과 `review-rules.md`다. 37~40묶음에서 더 확인한 것은 다음과 같다.

- **낱말 목록:** or, now, oh, all, new, then, him, sleepy, grandma, grandpa, kid, hit, mad는 1단계 목록에 없다. 쓰면 새 낱말(1단계 최대 4개, 2단계 최대 6개)로 등록한다. 제목과 퀴즈 보기도 목록 낱말을 쓴다.
- **따옴표:** 본문과 퀴즈 문장을 큰따옴표로 시작하지 않는다(시트에서 잘린다). `Ted says, "..."`처럼 말한 사람을 앞에 둔다.
- **화자:** 3인칭으로 가다가 "I"나 "We"가 갑자기 나오지 않게 한다. 1인칭이면 첫 쪽에서 화자를 세운다.
- **오해되는 표현:** put on(입다)과 put down(내려놓다), 밤에는 sleep(nap은 낮잠), "a bit of"는 쓰지 않는다.
- **퀴즈:**
  - 정답은 하나만 되게 한다. 현실에서도 맞을 수 있는 오답(사과도 빨갛다, 달을 보면 하늘도 본다)은 피한다.
  - 순서 문제는 "right after"로 묻는다.
  - 예/아니요 질문에 보기 3개를 붙이지 않는다.
  - 낱말 문제의 정답 문구는 낱말 뜻(G) 문구와 맞춘다.
- **안전과 역할:** 물가에는 어른과 함께 간다. 칼은 어른만 쓴다. 엄마만 돌보는 장면을 반복하지 않는다. 남자아이만 기본값으로 두지 않는다.
- **문화:** 풍습은 실제와 맞춘다. 장기는 빨강과 검정 말, 월병 소는 팥과 노른자, 첫돌 물건 잡기에서 책을 잡는 것은 좋은 뜻이다. 한 나라만의 풍습은 나라를 밝힌다.
- **그림 낱말:** 그 쪽의 중심 명사는 아이콘에 넣는다. 반전이 나오기 전 쪽에는 반전 물건의 아이콘을 넣지 않는다. 한 쪽에 아이콘은 3개까지다.

## 6. 알려진 문제와 대처

| 문제 | 대처 |
|---|---|
| REPL 초기화(함수가 사라짐) | 3절 코드를 다시 실행한다. 진행 중인 묶음의 책은 이미 `books.js`에 있으므로 `loadData`로 다시 읽는다 |
| 업로드 호출이 120초를 넘어 끊김 | 남은 것을 나눠 다시 올린다. 커밋 목록과 `repoDiff2`로 빠진 커밋을 찾는다(38묶음에서 docs 커밋이 빠졌음) |
| raw 주소 캐시 때문에 방금 올린 파일이 다르게 보임 | 최신 커밋 sha 주소(`raw.githubusercontent.com/.../<sha>/<경로>`)로 다시 대조한다 |
| 드라이브 원본 대조가 처음 8/9 | 몇 초 뒤 다시 내려받으면 9/9가 됐다(39묶음) |
| 표지 여러 장을 한 번에 만들면 시간 초과 | 2장씩 나눠 부른다 |
| 구글 드라이브·시트 탭에서 `page.evaluate`가 막힘(Aside Vault 자동 입력, 48묶음부터) | pipeline-c의 `prepArtL`, `appendRowsL`을 쓴다 |
| 검수 하위 작업 응답 시간 초과 | 다른 모델로 다시 보낸다(48묶음 GPT-6.2 Sol) |
| `genCov` 참고 그림이 문자열이면 실패(`expected array`) | `[ORIG('leo-river')]`처럼 배열로 넘긴다(41묶음) |
| `finishDocs`가 12월 기록을 못 찾아 11월 마지막 줄 뒤에 붙임(38~40 순서가 거꾸로 됐음) | 41묶음에서 `pipeline-b.js`의 날짜 정규식을 고치고 순서를 바로잡음 |
| `liveCheck`가 1단계 탭만 누름 | 41묶음에서 레벨 앞 숫자로 단계 탭을 고르게 고침 |

## 7. 하지 말 것, 먼저 물을 것

- 결제, 요금제 변경, 파일·레포 삭제, 레포 공개 범위 변경, 브랜치 병합은 사용자가 요청할 때만 한다.
- 다른 PC나 다른 창의 작업을 덮어쓰지 않는다. 같은 레포를 다른 창이 쓰고 있으면 고칠 파일을 알리고, 올리기 직전에 원격을 다시 확인한다.
- 에이전트가 정한 수치나 목록은 근거나 판단 기준을 함께 적는다. 사용자 결정과 에이전트 가정을 섞지 않는다(HANDOFF 6-1, 6-2).

## 8. 지금 위치와 다음 일 (2026-12-07, 59묶음 뒤)

- 단계 1(레벨 1-1~1-5)은 각 66권이고, 갈래 수와 아시아 수가 모두 목표와 같다. 47묶음까지 레벨 2-1도 78권으로 목표와 같다(이야기 58 중 정보글 31, 파닉스 20, 아시아 16, 허구 47). 54묶음까지 레벨 2-2도 78권으로 목표와 같다(이야기 58 중 정보글 31, 파닉스 20, 아시아 16, 허구 47). 55~59묶음으로 레벨 2-3을 만드는 중이다. 전체 591권, 검사기 오류 0, 2단계 진행 411 / 545권.
- **다음: 60묶음, 레벨 2-3.**
  - 현재 60권(이야기 45 중 정보글 23, 파닉스 15, 아시아 13)이고 목표는 78권(이야기 58, 파닉스 20, 아시아 16, 허구 47)이다.
  - 남은 18권은 정보글 8, 허구 이야기 5, 파닉스 5, 아시아 3이다. 9권씩 2묶음이다(묶음당 정보글 4, 허구 3, 파닉스 2, 아시아 2 안팎, 에이전트 기준: 남은 수를 묶음 수로 고르게 나눔). 2-3에서 쓴 주제(55~59묶음): 연못 캠핑, 병아리, 등불 축제, 지갑 돌려주기, 레모네이드 가게, 나침반, 빙산, 열대 우림, 새 부리, 공 받기, 나방, 첫 썰매, 북 공연, 모래성, 버섯, 공룡 화석, 해마, 다리, 팬케이크, 깃발, 폭풍 밤, 종이배, 신발 찾기, 고슴도치, 산호초, 해바라기, 등대, 공원 간식, 민달팽이, 새집, 받아쓰기 시험, 꽃병, 딱따구리, 악어, 바퀴, 유리, 스케이트, 벽돌 길, 큰 수박, 자전거 배우기, 개 목욕, 타조, 다람쥐, 강, 눈. 파닉스 2-3에서 쓴 소리 글자: s·sh·l·r·n 연속자음(시범), mp, ch, tch, th, wh, fl, sn, sl, sk, br. 시범 묶음(11~12)의 2-3 주제는 `findB`로 확인한다. 55묶음 검수에서 자주 걸린 것은 HANDOFF 0-2절 목록을 본다. 2-3 기준: 80~110낱말, 6~8쪽, 한 쪽 3문장, 문장 12낱말 이하, P4(연속자음 bl·cr·st 등, 이중자음 sh·ch·th·wh·ng·nk, 끝 -es·-ed·-ing), 과거형 이야기 시작(S05는 2-3부터 과거형), and/but/then. 검수 지시문의 숫자와 해독·시제 규칙을 2-3에 맞게 바꾼다(묶음당 정보글 3~4, 허구 2~3, 파닉스 2~3, 아시아 2, 에이전트 기준). 2-2에서 쓴 주제(48~54묶음): 장난 상자, 열린 대문, 저녁 밥, 바둑, 도서관 책, 개 꼬리, 불가사리, 듣기, 수영장 다이빙, 버릇없는 강아지, 길 잃은 아이, 대나무 숲, 하늘색, 무당벌레, 새의 비행, 선인장, 구멍 난 가방, 상자 동굴, 발코니 토마토, 시골 별 보기, 친구 집 외박, 양털, 박쥐, 구름, 무화과, 놀이 규칙, 나무 심기, 치과, 자동차 여행, 얼룩말, 상어, 달걀, 운동, 장미, 케이크 판매, 붓글씨, 공원 운동 기구, 햄스터, 천둥, 북극곰, 피부, 열기구, 투표, 낙엽, 새 관찰, 장보기, 모자, 바다 소금, 뱀, 뜨고 가라앉기, 소방관, 동전 숨기기, 모래 언덕, 종이학, 지하철, 초록 수프, 철새, 지렁이, 화산, 재채기. 2-2 기준(낱말 수, 쪽수, 문장 길이)은 시작 전에 `data/levels.js`에서 확인하고 검수 지시문 숫자도 바꾼다. 2-1(41~47묶음)은 이야기 3, 정보글 4, 파닉스 2, 아시아 2로 나눴다(남은 수를 묶음 수로 고르게 나눈 에이전트 기준).
  - 2-1에서 쓴 주제(2-2에서 겹치지 않게)는 `findB`로 확인한다(41~45묶음: 종이, 펭귄, 낙타, 뼈, 씨앗, 문어, 곰, 자석, 고양이 수염, 고래, 카카오, 물, 비단, 거미줄, 단풍, 헬멧, 해와 별, 캥거루, 눈송이, 채소 색, 거북, 기린, 오리 깃털, 바람, 코끼리 코, 나비, 물고기 헤엄).
  - 2-1 기준(`data/levels.js`): 50~70낱말, 6~8쪽, 한 쪽 2문장, 문장 10낱말 이하, 파닉스 P3(silent e: a_e, i_e, o_e, u_e), 현재형과 can, like, have. 허구 목표 47권.
  - 갈래가 문형·듣기에서 이야기(Story, Fact book)로 바뀐다. 2단계는 낱말 목록이 누적 목록(`data/wordlist.js`의 BAND1 163 + BAND2 423, 검사기는 `WL.sets[2]`)이고 목록 안 비율 기준은 90%, 새 낱말은 책당 6개까지다(`js/check.js`). 시작 전에 이 목록과 `docs/phonics-track.md` P3을 읽고, 검수 지시문의 낱말 목록 칸과 새 낱말 한도도 2단계 것으로 바꾼다.
  - 2-1에 이미 있는 시리즈는 S02(Sam·Pam·Ted, P3), S04 Amy(아시아 동네), S05 Leo와 할아버지(아시아), S06 Ella(정보글)다. 인물 설정은 `docs/series-bible.md`.
- 사용자에게 받아야 할 것(변동 없음): 사람 검수자, 레포 이름, 서비스 이름, 레포 공개 범위. 자세한 목록은 HANDOFF 0절과 STATUS의 결정 대기.
