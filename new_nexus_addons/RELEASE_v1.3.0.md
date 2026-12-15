# New Nexus Addons v1.3.0

> Nexus Addons 프레임워크(제작: Ajinori/norisan)의 yomae 포크 버전입니다.
> `Ctrl + ` `(백틱) 으로 토글창을 열 수 있습니다. **Ajinori san 복귀 시 원본에 병합될 예정입니다.**

---

## 🇰🇷 한국어

### 이번 업데이트 (v1.3.0) — 게임 UI 개편 패치 대응

> ⚠️ **인게임에서 일부만 확인했습니다.** 새 클라이언트에 맞춰 고쳤지만 모든 기능을 게임 안에서 시험하지는 못했습니다.
> 문제가 있으면 `addons/_nexus_addons/debug_log.txt` 를 보내 주세요(에러가 난 기능 이름이 남습니다).
>
> ⚠️ **yomae_menu(요메뉴)와 같이 켜지 마세요.** 같은 이름을 쓰는 부분이 있어 둘을 같이 넣으면 충돌합니다. 둘 중 하나만 `data` 폴더에 두세요.

- **새 인벤토리**
  - CCH · No Check · 에테르젬 · 전직 도우미 · 아이커 버튼이 인벤토리 **제목 줄**로 옮겨졌습니다(아이템 칸을 가리지 않습니다).
  - No Check 를 꺼 둔 경우에도 인벤 검색 줄이 깨지던 문제를 고쳤습니다.
- **팀 창고(AWH)**: 목록이 통째로 비던 문제를 고쳤습니다(종류별 트리 그대로).
- **CCH**
  - 넣기를 누르면 F1 창만 뜨고 아무것도 안 되던 문제를 고쳤습니다.
  - 팀 창고의 CCH 버튼이 [창고 확장] 버튼과 겹치지 않게 그 아래로 옮겼습니다.
  - 카드·장비가 끼워지지 않으면 몇 초 뒤 다음 단계로 넘어갑니다(멈춰 있지 않음).
- **연속 재련**: 새 장비 관리 창의 [강화] 버튼에 맞췄습니다. 실패하면 자동으로 다시, 옵션으로 "성공후 계속" · "목표 +N 에서 멈춤".
- **여신 아이커 매니저**: 게임의 장비 관리 창 크기를 바꾸지 않습니다. 한 부위 부여(E) · 세트 적용은 그대로, "각인 저장" 은 게임의 각인 탭을 엽니다.
- **내 버프 숨김 · 분리 버프 · 보스 디버프 창**: 새 버프 창에 맞췄습니다. 숨긴 버프가 되살아나지 않고, 보스에게 건 디버프가 다시 표시됩니다.
  HUD 편집기에서 버프 창 자리를 저장했으면 그 자리를 덮어쓰지 않습니다.
- **그 밖**: 퀘스트 일지 줄 · ESC 닫기 에러, 확인창 자동 예(보스 소환 조각 등), 에테르젬 추출.
- **쉬는 기능**: 몬스터 카드 체인저(MCC — 카드 프리셋이 F1 창으로 옮겨졌습니다), 스탯 포인트 퀘스트 확인 버튼, 인던 목록의 대표 직업 우클릭.
  MCC 를 꺼 둔 상태에서 F1 카드 프리셋 [적용] 이 먹통이 되던 문제도 고쳤습니다.

### 설치 방법
- **옛 nexus_addons 의 ipf 파일만 삭제**하고 이 애드온을 넣어 주세요.
- 또는 addon manager 에서 update 해 주세요.

---

## 🇺🇸 English

### What's new in v1.3.0 — game UI update support

> ⚠️ **Only partly tested in game.** Everything was adapted to the new client, but not every feature could be tried in game.
> If something breaks, please send `addons/_nexus_addons/debug_log.txt` (it records which feature failed).
>
> ⚠️ **Do not run it together with yomae_menu.** They share names and conflict; keep only one of them in the `data` folder.

- **New inventory**
  - The CCH, No Check, Aethergem, Job Change and icor buttons moved to the inventory **title row** (they no longer cover item slots).
  - The inventory search row no longer breaks when No Check is turned off.
- **Team warehouse (AWH)**: fixed the list being completely empty (category tree as before).
- **CCH**
  - Fixed Store only opening the F1 window and doing nothing.
  - The CCH buttons on the team warehouse sit under the [Expand] button instead of overlapping it.
  - A card or item that will not equip is skipped after a few seconds instead of stalling.
- **Continuous Reinforce**: works with the single [Reinforce] button of the new equipment window. Retries on failure; optional "Keep going" and "Stop at +N".
- **Goddess Icor Manager**: no longer resizes the game's equipment window. One-slot apply (E) and set apply work; "Icor save" opens the game's engrave tab.
- **My buff hiding, separate buffs, boss debuff window**: adapted to the new buff window. Hidden buffs stay hidden and your debuffs on a boss show again.
  A buff frame position saved in the HUD editor is no longer overwritten.
- **Other**: quest journal row and ESC close errors, No Check auto-confirm (boss summon pieces etc.), aether gem extraction.
- **Paused**: Monster Card Changer (MCC — card presets moved into the F1 window), the status point quest button, the representative-class right-click in the Indun List.
  With MCC turned off, the F1 card preset [Apply] button no longer stops working.

### How to install
- **Delete only the old nexus_addons ipf file** and add this addon.
- Or update from the addon manager.

---

## 🇯🇵 日本語

### 今回の更新 (v1.3.0) — ゲームUI改編パッチ対応

> ⚠️ **ゲーム内では一部しか確認できていません。** 新クライアントに合わせて修正しましたが、すべての機能をゲーム内で試せてはいません。
> 問題があれば `addons/_nexus_addons/debug_log.txt` を送ってください(エラーが出た機能名が記録されます)。
>
> ⚠️ **yomae_menu と同時に入れないでください。** 同じ名前を使う部分があり、両方入れると競合します。`data` フォルダにはどちらか一方だけを置いてください。

- **新インベントリ**
  - CCH・No Check・エーテルジェム・転職ヘルパー・イコルのボタンをインベントリの**タイトル行**へ移しました(アイテム枠を隠しません)。
  - No Check をオフにしていてもインベントリの検索行が崩れる問題を修正しました。
- **チーム倉庫(AWH)**: リストが空になる問題を修正しました(種類別ツリーはそのまま)。
- **CCH**
  - 収納を押すと F1 画面だけが開いて何も起きない問題を修正しました。
  - チーム倉庫の CCH ボタンを[倉庫拡張]ボタンの下へ移しました(重なりません)。
  - カード・装備が装着されない場合は数秒後に次の段階へ進みます(止まりません)。
- **連続強化**: 新しい装備管理画面の[強化]ボタンに対応しました。失敗すると自動で再強化、オプションで「成功後継続」「目標 +N で停止」。
- **ゴッデスイコルマネージャー**: ゲームの装備管理画面のサイズを変えなくなりました。1部位付与(E)・セット適用はそのまま、「刻印保存」はゲームの刻印タブを開きます。
- **自分のバフ非表示・分離バフ・ボスデバフ欄**: 新しいバフ欄に対応しました。非表示にしたバフが戻らず、ボスにかけたデバフが再び表示されます。
  HUD編集でバフ欄の位置を保存している場合、その位置を上書きしません。
- **その他**: クエスト日誌の行・ESC で閉じる時のエラー、No Check の自動確認(ボス召喚の欠片など)、エーテルジェムの取り外し。
- **停止中の機能**: モンスターカードチェンジャー(MCC — カードプリセットが F1 画面へ移動)、ステータスポイントのクエスト確認ボタン、インダンリストの代表職業の右クリック。
  MCC をオフにしている時に F1 カードプリセットの[適用]が効かなくなる問題も修正しました。

### インストール方法
- **古い nexus_addons の ipf ファイルだけを削除**して、このアドオンを入れてください。
- または addon manager から update してください。
