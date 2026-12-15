# New Nexus Addons v1.3.1

> Nexus Addons 프레임워크(제작: Ajinori/norisan)의 yomae 포크 버전입니다.
> `Ctrl + ` `(백틱) 으로 토글창을 열 수 있습니다. **Ajinori san 복귀 시 원본에 병합될 예정입니다.**

---

## 🇰🇷 한국어

### 이번 업데이트 (v1.3.1) — 게임 UI 개편 패치 대응 2차

> ⚠️ 이번 수정은 **yomae_menu(요메뉴) v1.1.5 에서 게임 안 확인을 마친 수정**을 옮긴 것입니다. **New Nexus Addons 자체로는 게임 안에서 시험하지 못했습니다.**
> 문제가 있으면 `addons/_nexus_addons/debug_log.txt` 를 보내 주세요.
>
> ⚠️ **yomae_menu(요메뉴)와 같이 켜지 마세요.** 같은 이름을 쓰는 부분이 있어 둘을 같이 넣으면 충돌합니다. 둘 중 하나만 `data` 폴더에 두세요.

- **몬스터 카드 체인저(MCC) 다시 동작**: 마을에서 인벤토리 제목 줄의 MCC 버튼 → 전용 창.
  프리셋 10개(이름 · 카드 12칸)를 고르고 [지금 카드 저장] · [장착] · [해제]. 색 유지 체크(빨강 · 파랑 · 보라 · 초록)한 색은 건드리지 않습니다.
  팀 창고가 열려 있으면 모자란 카드를 창고에서 꺼내 끼우고, 뺀 카드는 창고에 넣습니다. 전에 저장한 프리셋 · 이름은 그대로 이어집니다. 게임의 F1 창은 열지 않습니다.
  CCH 의 "MCC 연동"도 다시 동작합니다.
- **여신 아이커 매니저 — 각인 저장**: 목록 창의 [각인 저장] 이 게임 창 대신 **목록 창 안의 저장 상자**를 엽니다(아이커 · 부위 · 각인 번호를 고르고 저장 전/후 옵션 비교).
  게임의 장비 관리 창 크기 · 기능은 바꾸지 않습니다.
- **인던 목록의 대표 직업**: 내 캐릭터 직업 아이콘 · 이름 우클릭으로 표시 직업을 다시 고를 수 있습니다(F1 의 대표 직업도 같이 바뀝니다).
- **스탯 포인트 퀘스트 확인**: F1 에는 버튼이 없어졌으므로, nexus 목록에서 이 기능의 설정(톱니) 버튼으로 엽니다.
- **내 버프창**: HUD 편집기가 버프 창 자리를 맡으므로 내 버프 숨김을 켜도 창을 옮기거나 자물쇠 버튼을 붙이지 않습니다(숨김은 그대로). 자리는 HUD 편집기에서.
- **팀 창고 분류 이름**: 일본어 · 영어 클라이언트에서도 한국어로 나오던 분류 이름을 클라이언트 언어로 표시합니다.
- **무테키(Muteki, 남은 시간 표시)**: 버그 수정과 설정창 개편.
  - 고친 것: 스킬을 쓸 때마다 나던 에러, 등록을 지우거나 "이 캐릭터에서는 숨김" 을 해도 남던 게이지, 맵 이동 뒤 걸려 있던 버프가 안 뜨던 것,
    꺼 둔 상태에서 버프창 좌클릭 등록 창이 뜨던 것, 검색어에 괄호가 있으면 나던 에러, 설정을 바꿀 때마다 파티 채팅에 알림이 다시 나가던 것.
  - 설정창: 맨 위 **"지금 걸려 있는 버프"** 의 아이콘을 누르면 바로 등록 / 해제. 버프 하나가 한 줄(게이지 · 아이콘, 색 견본, 고급 + 로 알림 · 스킬 연동 등),
    이름 옆에 버프 번호, **위치 잡기**로 게이지 자리 옮기기, 수동 시간 · 스킬 연동에 "모든 캐릭터에 적용".
  - 기존 설정(`muteki.json`)은 그대로 읽힙니다. "프레임 잠금" 스위치는 없어지고 게이지는 늘 클릭을 통과합니다(자리는 그대로).
- **CCH(캐릭터 변경 도우미)**
  - 세트 3개 → **5개**(탭 1~5). 기존 세트 1~3 은 그대로, 4 · 5 는 빈 세트로 생깁니다.
  - **세트마다 카드첩(컬러 카드 12칸)**: [지금 낀 카드를 이 세트에 저장] → 꺼내기 때 그 카드로 바꿔 끼우고(팀 창고에서 꺼냄), "넣기를 누르면 카드도 창고로" 를 켠 세트는 넣기 때 빼서 창고에 넣습니다.
    "12칸 전부 / 고른 칸만"(칸을 눌러 고름), 칸에 실제 카드 그림, 보기 전환(지금 낀 카드 · 세트에 저장한 카드 · 꺼내면 · 넣으면).
    예전의 캐릭터별 "카드도 창고로" 값은 모든 세트에 복사됩니다.
  - 설정창을 **끌어서 옮길 수 있고** 자리를 기억합니다. 화면보다 길면 높이를 줄이고 안쪽을 스크롤합니다.
  - 메시지 · 툴팁 한국어.

### 설치 방법
- **옛 nexus_addons 의 ipf 파일만 삭제**하고 이 애드온을 넣어 주세요.
- 또는 addon manager 에서 update 해 주세요.

---

## 🇺🇸 English

### What's new in v1.3.1 — game UI update support, part 2

> ⚠️ These fixes were **moved over from yomae_menu v1.1.5, where they were confirmed in game. New Nexus Addons itself has not been tested in game.**
> If something breaks, please send `addons/_nexus_addons/debug_log.txt`.
>
> ⚠️ **Do not run it together with yomae_menu.** They share names and conflict; keep only one of them in the `data` folder.

- **Monster Card Changer (MCC) works again**: in town, the MCC button on the inventory title row opens its own window.
  Pick one of 10 presets (name and 12 cards), then [Save equipped] / [Equip] / [Remove]. Colours marked "keep" (red, blue, purple, green) are left alone.
  With the team warehouse open, missing cards are fetched from it and removed cards are stored in it. Your saved presets and names carry over. The game's F1 window is not opened.
  The CCH "MCC linkage" works again too.
- **Goddess Icor Manager — engrave save**: [Icor save] in the list window opens a **save panel inside the list window** (pick icor, slot and engrave number, compare before/after) instead of the game window.
  The game's equipment window is not resized or changed.
- **Indun List representative class**: right-click your own class icon or name to choose the displayed class again (the F1 representative class changes too).
- **Status point quest check**: F1 has no button for it any more; open it with this feature's settings (gear) button in the nexus list.
- **My buff frame**: the HUD editor owns the buff frame position, so turning on my-buff hiding no longer moves the frame or adds the lock button (hiding still works). Move it in the HUD editor.
- **Team warehouse category names** follow the client language instead of always showing Korean.
- **Muteki (remaining time display)**: bug fixes and a new settings window.
  - Fixed: an error on every skill use, gauges staying after unregistering or "hide on this character", buffs not showing again after a map change,
    the buff bar left-click register prompt appearing while the feature is off, an error when searching with brackets, party chat notices re-sent on every setting change.
  - Settings: click an icon in **"Buffs on you now"** at the top to register / unregister. One row per buff (gauge / icon, colour swatches, "Advanced +" for notices, skill link and more),
    buff ids next to names, **Position mode** to move the gauges, "apply to all characters" for manual time / skill link.
  - Your existing settings (`muteki.json`) are kept. The "frame lock" switch is gone; gauges always let clicks through (their position is kept).
- **CCH (Character Change Helper)**
  - 3 sets → **5 sets** (tabs 1-5). Sets 1-3 are kept; 4 and 5 start empty.
  - **Card book (12 colour cards) per set**: [Save equipped cards to this set] → take-out swaps to those cards (fetched from the team warehouse); sets with "store cards too" also remove the cards and store them on deposit.
    "All 12 / only picked slots" (click slots to pick), real card art in the slots, view switch (equipped / saved / after take-out / after deposit).
    The old per-character "store cards too" value is copied to every set.
  - The settings window **can be dragged** and remembers its spot. It shrinks to the screen height and scrolls inside.
  - Korean messages and tooltips.

### How to install
- **Delete only the old nexus_addons ipf file** and add this addon.
- Or update from the addon manager.

---

## 🇯🇵 日本語

### 今回の更新 (v1.3.1) — ゲームUI改編パッチ対応 その2

> ⚠️ 今回の修正は **yomae_menu v1.1.5 でゲーム内確認を終えた修正**を移したものです。**New Nexus Addons 自体はゲーム内で試せていません。**
> 問題があれば `addons/_nexus_addons/debug_log.txt` を送ってください。
>
> ⚠️ **yomae_menu と同時に入れないでください。** 同じ名前を使う部分があり、両方入れると競合します。`data` フォルダにはどちらか一方だけを置いてください。

- **モンスターカードチェンジャー(MCC)が再び動作**: 街でインベントリのタイトル行の MCC ボタン → 専用画面。
  プリセット10個(名前・カード12枠)を選んで[今のカードを保存]・[装着]・[解除]。維持にチェックした色(赤・青・紫・緑)は触りません。
  チーム倉庫が開いていれば足りないカードを倉庫から搬出して装着し、外したカードは倉庫へ入れます。以前に保存したプリセット・名前はそのまま使えます。ゲームの F1 画面は開きません。
  CCH の「MCC 連動」も再び動作します。
- **ゴッデスイコルマネージャー — 刻印保存**: リスト画面の[刻印保存]がゲーム画面ではなく**リスト画面内の保存パネル**を開きます(イコル・部位・刻印番号を選び、保存前後のオプションを比較)。
  ゲームの装備管理画面のサイズ・機能は変えません。
- **インダンリストの代表職業**: 自分のキャラクターの職業アイコン・名前の右クリックで表示職業を選び直せます(F1 の代表職業も一緒に変わります)。
- **ステータスポイントのクエスト確認**: F1 にボタンがなくなったため、nexus 一覧のこの機能の設定(歯車)ボタンで開きます。
- **自分のバフ欄**: HUD編集がバフ欄の位置を管理するため、バフ非表示をオンにしても欄を動かしたり鍵ボタンを付けたりしません(非表示はそのまま)。位置は HUD編集で。
- **チーム倉庫の分類名**: 日本語・英語クライアントでも韓国語で出ていた分類名をクライアントの言語で表示します。
- **Muteki(残り時間表示)**: バグ修正と設定画面の刷新。
  - 修正: スキル使用のたびに出ていたエラー、登録解除や「このキャラでは非表示」の後も残っていたゲージ、マップ移動後にかかっていたバフが出なかった問題、
    オフなのにバフ欄の左クリックで登録確認が出ていた問題、検索語に括弧があると出ていたエラー、設定を変えるたびにパーティーチャットへ通知が再送されていた問題。
  - 設定画面: 一番上の**「今かかっているバフ」**のアイコンを押すとすぐ登録 / 解除。バフ1つが1行(ゲージ・アイコン、色見本、「詳細 +」で通知・スキル連動など)、
    名前の横にバフ番号、**位置調整**でゲージの位置を移動、手動時間・スキル連動に「全キャラクターに適用」。
  - 既存の設定(`muteki.json`)はそのまま読み込まれます。「フレームロック」スイッチはなくなり、ゲージは常にクリックを通します(位置はそのまま)。
- **CCH(キャラクターチェンジヘルパー)**
  - セット3個 → **5個**(タブ 1~5)。既存のセット1~3はそのまま、4・5は空のセットとして追加されます。
  - **セットごとのカード帖(カラーカード12枠)**: [今のカードをこのセットに保存] → 搬出時にそのカードへ入れ替え(チーム倉庫から搬出)、「収納時にカードも倉庫へ」をオンにしたセットは収納時に外して倉庫へ入れます。
    「12枠すべて / 選んだ枠のみ」(枠を押して選択)、枠に実際のカード画像、表示切替(今のカード・セットの保存・搬出後・収納後)。
    以前のキャラクター別「カードも倉庫へ」の値は全セットにコピーされます。
  - 設定画面を**ドラッグで移動**でき、位置を記憶します。画面より長い時は高さを縮めて中をスクロールします。

### インストール方法
- **古い nexus_addons の ipf ファイルだけを削除**して、このアドオンを入れてください。
- または addon manager から update してください。
