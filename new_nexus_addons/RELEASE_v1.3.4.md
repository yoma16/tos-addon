# New Nexus Addons v1.3.4

> Nexus Addons 프레임워크(제작: Ajinori/norisan)의 yomae 포크 버전입니다.
> `Ctrl + ` `(백틱) 으로 토글창을 열 수 있습니다. **Ajinori san 복귀 시 원본에 병합될 예정입니다.**

---

## 🇰🇷 한국어

### 이번 업데이트 (v1.3.4) — Inventory Plus 분류 보기 개선

> yomae_menu(요메뉴) v1.1.7 ~ v1.1.8 에서 게임으로 확인한 기능을 옮긴 것입니다. **New Nexus Addons 로는 아직 게임에서 확인하지 않았습니다.**
> 문제가 있으면 `addons/_nexus_addons/debug_log.txt` 를 보내 주세요.
>
> ⚠️ **yomae_menu(요메뉴)와 같이 켜지 마세요.** 둘 다 넣으면 Inventory Plus 는 시작하지 않고 채팅에 한 줄 알립니다. 둘 중 하나만 `data` 폴더에 두세요.

아래는 전부 `Ctrl + `` 목록의 **Inventory Plus** 가 켜져 있고 분류 보기를 쓰는 동안만 동작합니다(기본 꺼짐).

- **주문서 · 모루 등을 써도 분류 보기 유지**: 대상을 고르는 아이템을 쓰면 인벤이 가방 보기로 바뀌던 것을, 분류 보기 그대로 두고 대상 칸을 표시합니다(대상 아닌 칸 회색 · 대상 반짝임).
  마법 부여 스크롤, 강화 · 루시페리 강화 · 초월 · 아크 · 에테르 젬 · 성물 젬 레벨업 · 스킬젬 변환 · 귀속 해제 주문서, 모루, 소켓 티켓, 개인 상점 대상, 가챠 큐브.
  대상 고르기(우클릭 · 왼쪽 클릭 · 끌어 놓기)도 분류 보기 칸에서 됩니다.
- **New 탭**: 왼쪽 세로 탭의 즐겨찾기 바로 위에 New 탭이 생겼습니다. 누르면 새 아이템만 분류별로 보입니다. 새 아이템이 없으면 안내 한 줄이 나옵니다.
- **정리 · 필터 자리에 버튼 5개**: 분류 보기에서는 쓸 일이 없던 게임의 정리 · 필터 버튼 대신, 분류 보기 동안 아래 버튼이 나옵니다(가방 보기로 돌아가면 원래 버튼).
  - 접기 / 펼치기: 지금 탭의 분류를 한 번에 모두 접거나 폅니다(캐릭터별로 기억)
  - 새 표시 지우기: 모든 탭의 N 배지와 칸의 NEW 표시를 한 번에 끕니다
  - 정렬: 분류 안 순서를 들어온 순 → 이름순 → 등급순으로 바꿉니다(저장)
  - 아이커 ▾: 아이커 관리자(Goddess Icor Manager 를 켜 두었을 때)
  - 바로가기 ▾: 마켓 · 장비 보관함 · 가디스 장비 관리 · 몬스터 카드 · 아이템 개수 합침 설정

### 설치 방법
- **옛 nexus_addons 의 ipf 파일만 삭제**하고 이 애드온을 넣어 주세요.
- 또는 addon manager 에서 update 해 주세요.

---

## 🇺🇸 English

### What's new in v1.3.4 — Inventory Plus category view improvements

> These features were moved over from yomae_menu v1.1.7 – v1.1.8, where they were checked in game. **They have not been checked in game with New Nexus Addons yet.**
> If something breaks, please send `addons/_nexus_addons/debug_log.txt`.
>
> ⚠️ **Do not run it together with yomae_menu.** With both loaded Inventory Plus stays off and says so in chat. Keep only one of them in the `data` folder.

Everything below works only while **Inventory Plus** is on in the `Ctrl + `` list and the category view is in use (off by default).

- **The category view stays while scrolls, anvils and similar items pick a target**: using an item that asks for a target used to switch the inventory to the bag view; now the category view stays and marks the targets (other slots grey, targets blinking).
  Enchant scrolls; reinforce, Luciferi reinforce, transcend, ark, aether gem, relic gem level-up, skill gem convert and unlock belonging scrolls; anvils; socket tickets; personal shop targets; gacha cubes.
  Picking the target (right click, left click or drag) works on the category view slots too.
- **New tab**: a New tab sits right above Favorites in the left tab column. It shows only new items, grouped by category, with a one-line note when there are none.
- **Five buttons in place of sort / filter**: in the category view the game's sort and filter buttons did nothing useful, so these buttons take their place while the category view is on (the game's buttons come back in the bag view).
  - Fold / unfold: folds or unfolds every category on this tab at once (remembered per character)
  - Clear new marks: turns off the N badges and NEW labels on every tab at once
  - Sort: order inside a category cycles arrival → name → grade (saved)
  - Icors ▾: icor manager (when Goddess Icor Manager is on)
  - Shortcuts ▾: market, item cabinet, goddess equipment manager, monster cards, merged count settings

### How to install
- **Delete only the old nexus_addons ipf file** and add this addon.
- Or update from the addon manager.

---

## 🇯🇵 日本語

### 今回の更新 (v1.3.4) — Inventory Plus 分類表示の改善

> yomae_menu v1.1.7 ~ v1.1.8 でゲーム内確認した機能を移したものです。**New Nexus Addons ではまだゲーム内で確認していません。**
> 問題があれば `addons/_nexus_addons/debug_log.txt` を送ってください。
>
> ⚠️ **yomae_menu と同時に入れないでください。** 両方入れると Inventory Plus は起動せず、チャットに1行お知らせします。`data` フォルダにはどちらか一方だけを置いてください。

以下はすべて `Ctrl + `` 一覧の **Inventory Plus** がオンで、分類表示を使っている間だけ動きます(初期OFF)。

- **スクロール・金床などを使っても分類表示のまま**: 対象を選ぶアイテムを使うとインベントリがバッグ表示に変わっていたのを、分類表示のまま対象スロットを表示するようにしました(対象外は灰色・対象は点滅)。
  魔法付与スクロール、強化・ルシフェリ強化・超越・アーク・エーテルジェム・聖物ジェムレベルアップ・スキルジェム変換・帰属解除スクロール、金床、ソケットチケット、個人商店の対象、ガチャキューブ。
  対象の選択(右クリック・左クリック・ドラッグ)も分類表示のスロットでできます。
- **New タブ**: 左の縦タブのお気に入りのすぐ上に New タブができました。押すと新しいアイテムだけが分類ごとに表示されます。無いときは案内が1行出ます。
- **整理・フィルターの場所にボタン5つ**: 分類表示では使い道のなかったゲームの整理・フィルターボタンの代わりに、分類表示の間は次のボタンが出ます(バッグ表示に戻すと元のボタン)。
  - 折りたたみ / 展開: 今のタブの分類を一度にすべて折りたたむ / 展開します(キャラクターごとに記憶)
  - 新アイテム表示を消す: 全タブの N バッジとスロットの NEW をまとめて消します
  - 並び替え: 分類内の順番を 入手順 → 名前順 → 等級順 で切り替えます(保存)
  - イコル ▾: イコル管理(Goddess Icor Manager がオンのとき)
  - ショートカット ▾: マーケット・装備保管箱・ガディス装備管理・モンスターカード・アイテム個数まとめ設定

### インストール方法
- **古い nexus_addons の ipf ファイルだけを削除**して、このアドオンを入れてください。
- または addon manager から update してください。
