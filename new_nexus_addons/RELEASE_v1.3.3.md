# New Nexus Addons v1.3.3

> Nexus Addons 프레임워크(제작: Ajinori/norisan)의 yomae 포크 버전입니다.
> `Ctrl + ` `(백틱) 으로 토글창을 열 수 있습니다. **Ajinori san 복귀 시 원본에 병합될 예정입니다.**

---

## 🇰🇷 한국어

### 이번 업데이트 (v1.3.3) — Inventory Plus 개선

> yomae_menu(요메뉴) v1.1.7 의 수정을 옮긴 것입니다. **아직 게임에서 확인하지 않았습니다.**
> 문제가 있으면 `addons/_nexus_addons/debug_log.txt` 를 보내 주세요.
>
> ⚠️ **yomae_menu(요메뉴)와 같이 켜지 마세요.** 둘 다 넣으면 Inventory Plus 는 시작하지 않고 채팅에 한 줄 알립니다. 둘 중 하나만 `data` 폴더에 두세요.

아래는 전부 `Ctrl + `` 목록의 **Inventory Plus** 가 켜져 있을 때만 동작합니다(기본 꺼짐).

- **새 아이템은 분류 맨 뒤**: 분류 보기에서 나중에 들어온 아이템이 중간에 끼지 않고 그 분류의 **맨 뒤**에 놓입니다(새 아이템 표시가 있는 것이 맨 뒤, 그 밖은 들어온 순서).
  창고 · 팀 창고 · 우편에서 꺼낸 아이템은 새 아이템 표시가 꺼지면 원래 얻었던 순서 자리로 갑니다.
- **NEW 표시가 NoTrade 에 가려지지 않게**: 슬롯 개조의 NoTrade 글자보다 NEW 띠를 위에 그립니다(분류 보기 · 가방 보기 둘 다).
  분류 보기의 NEW 띠는 더 잘 보이는 **쨍한 빨강**으로 바꿨습니다(가방 보기의 NEW 는 게임 색 그대로).
- **접힘 상태를 캐릭터별로 기억**: 분류 보기에서 접은 머리글이 캐릭터마다 따로 저장됩니다. 처음 보는 캐릭터는 지금까지의 계정 공용 접힘에서 시작합니다.
- **마켓 창을 인벤 앞으로**: 마켓을 열면 게임이 인벤도 같이 여는데 인벤이 마켓 위에 보이던 것을, 마켓이 위에 오게 합니다(구매 · 판매 · 수령함). 인벤에서 끌어 판매 등록하는 것은 그대로입니다.

### 설치 방법
- **옛 nexus_addons 의 ipf 파일만 삭제**하고 이 애드온을 넣어 주세요.
- 또는 addon manager 에서 update 해 주세요.

---

## 🇺🇸 English

### What's new in v1.3.3 — Inventory Plus improvements

> These fixes were moved over from yomae_menu v1.1.7. **They have not been checked in game yet.**
> If something breaks, please send `addons/_nexus_addons/debug_log.txt`.
>
> ⚠️ **Do not run it together with yomae_menu.** With both loaded Inventory Plus stays off and says so in chat. Keep only one of them in the `data` folder.

Everything below works only while **Inventory Plus** is on in the `Ctrl + `` list (off by default).

- **New items go last in their category**: in the category view, items you just got no longer land in the middle; they are placed **at the end** of their category (items with the new flag last, the rest in the order they were obtained).
  Items taken out of the warehouse, team warehouse or mail move back to their original place once the new flag goes off.
- **NEW is no longer hidden by NoTrade**: the NEW badge is drawn over the slot decoration's NoTrade text (category view and bag view).
  The category view NEW badge is now a **bright red** that is easier to see (the bag view NEW keeps the game colour).
- **Folded headers per character**: headers you fold in the category view are saved for each character. A character seen for the first time starts from the old account-wide folds.
- **Market in front of the inventory**: opening the market also opens the inventory, which used to sit on top of the market; now the market stays in front (buy, sell and cabinet). Dragging items from the inventory to sell works as before.

### How to install
- **Delete only the old nexus_addons ipf file** and add this addon.
- Or update from the addon manager.

---

## 🇯🇵 日本語

### 今回の更新 (v1.3.3) — Inventory Plus の改善

> yomae_menu v1.1.7 の修正を移したものです。**まだゲーム内で確認していません。**
> 問題があれば `addons/_nexus_addons/debug_log.txt` を送ってください。
>
> ⚠️ **yomae_menu と同時に入れないでください。** 両方入れると Inventory Plus は起動せず、チャットに1行お知らせします。`data` フォルダにはどちらか一方だけを置いてください。

以下はすべて `Ctrl + `` 一覧の **Inventory Plus** がオンのときだけ動きます(初期OFF)。

- **新しいアイテムは分類の最後へ**: 分類表示で後から入ったアイテムが途中に割り込まず、その分類の**最後**に並びます(新アイテム表示のあるものが最後、それ以外は入手順)。
  倉庫・チーム倉庫・メールから取り出したアイテムは、新アイテム表示が消えると元の入手順の位置に移ります。
- **NEW 表示が NoTrade に隠れないように**: スロット改造の NoTrade 文字より NEW 帯を上に描きます(分類表示・バッグ表示の両方)。
  分類表示の NEW 帯は見やすい**鮮やかな赤**に変えました(バッグ表示の NEW はゲームの色のまま)。
- **折りたたみ状態をキャラクターごとに記憶**: 分類表示で折りたたんだ見出しをキャラクターごとに保存します。初めてのキャラクターはこれまでのアカウント共通の状態から始まります。
- **マーケット画面をインベントリの前に**: マーケットを開くとゲームがインベントリも開き、インベントリがマーケットの上に表示されていたのを、マーケットが上に来るようにしました(購入・販売・受取箱)。インベントリからドラッグして販売登録するのはそのままです。

### インストール方法
- **古い nexus_addons の ipf ファイルだけを削除**して、このアドオンを入れてください。
- または addon manager から update してください。
