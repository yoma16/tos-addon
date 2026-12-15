# New Nexus Addons v1.3.2

> Nexus Addons 프레임워크(제작: Ajinori/norisan)의 yomae 포크 버전입니다.
> `Ctrl + ` `(백틱) 으로 토글창을 열 수 있습니다. **Ajinori san 복귀 시 원본에 병합될 예정입니다.**

---

## 🇰🇷 한국어

### 이번 업데이트 (v1.3.2) — 새 기능 Inventory Plus (인벤 분류 보기)

> ⚠️ 이 기능은 **yomae_menu(요메뉴) v1.1.5 에서 게임 안 확인을 마친 기능**을 옮긴 것입니다. **New Nexus Addons 자체로는 게임 안에서 시험하지 못했습니다.**
> (검색 관련 마지막 수정 — 검색하면 맨 위로 · 탭에 결과가 없으면 "모두 보기" — 은 요메뉴에서도 아직 확인 전입니다.)
> 문제가 있으면 `addons/_nexus_addons/debug_log.txt` 를 보내 주세요.
>
> ⚠️ **yomae_menu(요메뉴)와 같이 켜지 마세요.** 둘 다 넣으면 이 기능은 시작하지 않고 채팅에 한 줄 알립니다. 둘 중 하나만 `data` 폴더에 두세요.

- **기본 꺼짐.** `Ctrl + `` 목록의 **Inventory Plus** 를 켜면 동작합니다. 톱니 버튼 = 설정창.
- **분류 보기**: 인벤토리 제목 줄의 **[분류 보기]** 버튼으로 게임의 가방 보기 ⇄ 옛 인벤 같은 분류 보기를 바꿉니다(누르기 전까지는 게임 그대로).
  - 왼쪽 세로 탭 12개: 즐겨찾기(맨 위) · 모두 보기 · 장비 · 소비 · 제작서 · 카드 · 재료 · 젬 · 프리미엄 · 하우징 · 비약 연성술 · 퀘스트. 큰 묶음 · 분류 머리글을 누르면 접힙니다. 한 줄 12칸.
  - **즐겨찾기 = 칸을 Alt + 좌클릭**(다시 하면 빼기). 장비는 그 한 개, 나머지는 종류로 기억하고 계정 단위로 저장합니다. "모두 보기" 맨 위에도 즐겨찾기 묶음이 나옵니다.
  - 새 아이템이 들어온 탭에 빨간 **N**(인벤을 닫을 때까지). 보고 있는 탭을 다시 누르면 새 아이템 칸으로 차례로 이동합니다.
  - 검색칸에 쓰면 분류 보기가 그것만 남기고 맨 위로 올라갑니다. 지금 탭에 없으면 "모두 보기" 로 넘어갑니다.
  - 우클릭 사용 · 끌어서 다른 창(창고 · 퀵슬롯 · 장비 창 등)에 놓기는 게임과 같습니다. **자리 옮기기 · 정리 · 우선 보관은 가방 보기에서** 합니다.
    분류 보기 칸을 인벤 안에 놓아도 아무 일도 일어나지 않게 막았습니다(게임의 놓기 처리가 장비 해제를 보내는 것을 막는 안전장치 3겹).
  - 주문서 대상 고르기처럼 다른 창이 인벤 칸에 표시를 거는 동안은 자동으로 가방 보기, 끝나면 분류 보기로 돌아옵니다.
- **설정(톱니)**: 분류 보기 버튼(켬) · **인벤 슬롯 개조**(끔 — 카드 = 일러스트, 스킬젬 = 스킬 아이콘, 제작서 = 만들 아이템, 어시스터 카드 = 몬스터 그림, 거래 불가 아이커 = NoTrade)
  · **아이템 개수 합침**(켬 — [등록] 창에 겹치지 않는 사용 아이템을 끌어 놓으면 첫 칸에 총 개수, 나머지 칸은 희미하게. 분류 보기에서는 칸 하나)
  · **아이커 옵션 검색**(켬 — 인벤 검색이 아이커 옵션 · 스킬젬 클래스(소드맨, 소드맨계열, 스킬젬) · 띄어 쓴 낱말도 찾습니다)
- 설정 파일: `addons/_nexus_addons/<계정>/inventory_plus.json` · `inventory_plus_tree.json`. 목록에서 끄면 분류 보기를 닫고 꾸민 칸을 되돌립니다.

### 설치 방법
- **옛 nexus_addons 의 ipf 파일만 삭제**하고 이 애드온을 넣어 주세요.
- 또는 addon manager 에서 update 해 주세요.

---

## 🇺🇸 English

### What's new in v1.3.2 — new feature Inventory Plus (inventory category view)

> ⚠️ This feature was **moved over from yomae_menu v1.1.5, where it was confirmed in game. New Nexus Addons itself has not been tested in game.**
> (The last search fix - scroll to the top on search, fall back to "All" when the tab has no match - is not confirmed in yomae_menu yet either.)
> If something breaks, please send `addons/_nexus_addons/debug_log.txt`.
>
> ⚠️ **Do not run it together with yomae_menu.** With both loaded this feature stays off and says so in chat. Keep only one of them in the `data` folder.

- **Off by default.** Turn on **Inventory Plus** in the `Ctrl + `` list. The gear button opens its settings.
- **Category view**: the **[Category view]** button on the inventory title row switches between the game's bag view and an old-style category view (nothing changes until you press it).
  - 12 vertical tabs: Favorites (top), All, Equipment, Consumables, Recipes, Cards, Materials, Gems, Premium, Housing, Pharmacy, Quest. Click a group or category header to fold it. 12 slots per row.
  - **Favorites = Alt + left click a slot** (again to remove). Equipment is remembered per item, everything else per kind, saved per account. "All" also shows a favorites group at the top.
  - A red **N** on tabs that got new items (until you close the inventory). Clicking the open tab again jumps to its new items one by one.
  - Typing in the search box filters the view and scrolls to the top; with no match on the current tab it switches to "All".
  - Right-click use and dragging to other windows (warehouse, quickslot, equipment window, ...) work as in the game. **Moving, sorting and bag priority are done in the bag view.**
    Dropping a category-view slot anywhere in the inventory does nothing (a three-layer guard keeps the game's drop handler from sending an unequip).
  - While another window marks inventory slots (e.g. picking a scroll target) the bag view is shown, and the category view comes back afterwards.
- **Settings (gear)**: category view button (on) · **slot decoration** (off - card art, skill gem skill icon, recipe target item, assister monster picture, NoTrade on untradable icor)
  · **item merge** (on - drop non-stackable usable items into the [Register] window; the first slot shows the total and the others fade, one slot in the category view)
  · **icor option search** (on - the inventory search also matches icor options, skill gem classes and space-separated words)
- Files: `addons/_nexus_addons/<account>/inventory_plus.json` and `inventory_plus_tree.json`. Turning the feature off in the list closes the category view and restores the decorated slots.

### How to install
- **Delete only the old nexus_addons ipf file** and add this addon.
- Or update from the addon manager.

---

## 🇯🇵 日本語

### 今回の更新 (v1.3.2) — 新機能 Inventory Plus (インベントリ分類表示)

> ⚠️ この機能は **yomae_menu v1.1.5 でゲーム内確認を終えた機能**を移したものです。**New Nexus Addons 自体はゲーム内で試せていません。**
> (検索まわりの最後の修正 — 検索すると一番上へ・タブに結果がなければ「すべて」へ — は yomae_menu でもまだ確認前です。)
> 問題があれば `addons/_nexus_addons/debug_log.txt` を送ってください。
>
> ⚠️ **yomae_menu と同時に入れないでください。** 両方入れるとこの機能は起動せず、チャットに1行お知らせします。`data` フォルダにはどちらか一方だけを置いてください。

- **初期OFF。** `Ctrl + `` 一覧の **Inventory Plus** をオンにすると動きます。歯車ボタン = 設定画面。
- **分類表示**: インベントリのタイトル行の **[分類表示]** ボタンでゲームのバッグ表示 ⇄ 旧インベントリのような分類表示を切り替えます(押すまではゲームのまま)。
  - 左の縦タブ12個: お気に入り(一番上)・すべて・装備・消費・製作書・カード・材料・ジェム・プレミアム・ハウジング・秘薬錬成術・クエスト。グループ・分類の見出しを押すと折りたたみ。1行12枠。
  - **お気に入り = 枠を Alt + 左クリック**(もう一度で解除)。装備はその1個、その他は種類で記憶し、アカウント単位で保存します。「すべて」の一番上にもお気に入りグループが出ます。
  - 新しいアイテムが入ったタブに赤い **N**(インベントリを閉じるまで)。表示中のタブをもう一度押すと新しいアイテムの枠へ順に移動します。
  - 検索欄に入力すると分類表示がそれだけを残して一番上へ。今のタブに無ければ「すべて」へ切り替えます。
  - 右クリック使用・他の画面(倉庫・クイックスロット・装備画面など)へのドラッグはゲームと同じです。**並べ替え・整理・優先保管はバッグ表示で**行います。
    分類表示の枠をインベントリ内に置いても何も起きないようにしています(ゲームのドロップ処理が装備解除を送るのを防ぐ3重の安全装置)。
  - 巻物の対象選択のように他の画面がインベントリの枠に表示を付けている間は自動でバッグ表示、終わると分類表示に戻ります。
- **設定(歯車)**: 分類表示ボタン(オン)・**インベントリスロット改造**(オフ — カード = イラスト、スキルジェム = スキルアイコン、製作書 = 作るアイテム、アシスターカード = モンスター画像、取引不可イコル = NoTrade)
  ・**アイテム個数まとめ**(オン — [登録]画面に重ならない使用アイテムをドロップすると最初の枠に合計数、残りの枠はうっすら。分類表示では1枠)
  ・**イコルオプション検索**(オン — インベントリ検索でイコルのオプション・スキルジェムのクラス・空白区切りの単語も探します)
- 設定ファイル: `addons/_nexus_addons/<アカウント>/inventory_plus.json`・`inventory_plus_tree.json`。一覧でオフにすると分類表示を閉じ、改造した枠を元に戻します。

### インストール方法
- **古い nexus_addons の ipf ファイルだけを削除**して、このアドオンを入れてください。
- または addon manager から update してください。
