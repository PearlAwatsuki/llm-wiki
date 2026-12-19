# HUD・ダイアログ・その他 UI

## TnxHud

| 項目 | 内容 |
|---|---|
| クラス | `TnxHud` extends `HandlebarsApplicationMixin(ApplicationV2)` |
| ファイル | `scripts/app/tnx-hud.mjs` |
| テンプレート | `templates/hud/hud.hbs` |
| 配置 | `position: fixed` 独立レイヤー |

### レイアウト (v13)

| エリア | 位置 | 内容 |
|---|---|---|
| `.hud-top-right` | 右上 (top:50px, right:360px) | シーン/ニューロカード操作 |
| `.hud-main-cards` | 右下 (bottom:80px, right:360px) | 山札・捨て札 |
| `.hand-area` | 下部中央 | 手札 (max-width:680px ≒ 5枚) |

### 構造

- 左上: TokenActionHUD 用に空け（1.0.0 後）
- 右カラム: シーン/ニューロカード・情報項目・山札/捨て札（折りたたみ可）
- 下バー: 上段に**参加者パネル**と**アクセスカードパネル**を横並び
  （各々アコーディオン開閉。設定 `hudParticipantsCollapsed` / `hudAccessCollapsed` で永続化）、
  下段に**ステータスパネル**（自分の状態の自動表示。手札の左隣・カードは手札/切り札と
  **同じ高さ 150px**＝幅はアクセスカード素材 179x249 の比のまま・アクセント強調）・手札・切り札

### 参加者パネル

- 自分以外の**接続中**ユーザー（手札所持）を**常時**表示（`revealPlayerHands` に依存しない）。
  並びは受け渡しダイアログと同じ規則（PL 名前順 → GM 名前順）。
- 行 = 名前 + 左にステータス列（常設・アクセスカード意匠・手札のカードと**同じ高さ 69px**・
  アクセント強調。組み立ては自分のステータスパネルと共通の `TnxHud._buildUserStatusCards(user)`。
  **RL は常に RL（"RULER"+「RL」リボンの CSS カード）**）+
  右に手札（幅は実枚数分・4枚を超えると**手札列の中で**折り返す=`max-width`）。
- プレイヤーのステータスは**登場三態を排他表示**:
  シーンプレイヤー（scene_player）／**登場中**＝登場していてシーンプレイヤーでない
  （専用画像が無いため "ON STAGE"+「登場中」リボンの CSS カード）／**舞台裏**（behind_the_scene）＝
  **文字通り舞台裏にいる＝登場していない**ことの表示（舞台裏枠の開始〜終了とは無関係）。
  ゴースト／抹殺は担当キャラクターの状態から追加表示。三態で基本埋まるが、
  万一空のときは破線の器で空を明示する（列は消さない）。
  行・パネルは実内容の幅で描き、幅の予約や flex 自動縮小をさせない
  （固定幅予約+自動縮小で手札が見切れていた）。
- 手札の表裏: `revealPlayerHands` オフは全員裏面のみ・**RL の手札は設定によらず常に裏面**。
  裏面カードは title/alt にカード名を載せない（ツールチップからの内容漏れ防止）。
- 行はカードのドロップ先（そのユーザーへ渡す）。→ [Card_Operations](../Game_Mechanics/Card_Operations.md) の D&D 表

### 手札取得

- **User flag 経由**（player Actor は無い）。`game.user` の flag（`handPileId` / `trumpCardPileId`、`user-flag-schema.mjs`）からカード置き場を解決する。

## レコードシート (ApplicationV2)

| 項目 | 内容 |
|---|---|
| クラス | `HandlebarsApplicationMixin(ApplicationV2)` |
| 導線 | プレイヤーリスト右クリック → 「レコードシートを開く」 |
| 表示 | User flag の EXP サマリ + 履歴テーブル |
| 編集 | 履歴追加・編集・削除 |

## ダイアログ

`scripts/ui/tnx-dialog.mjs` — DialogV2 を包んだ静的 `prompt()`（Promise を返す）と関数

| ダイアログ | 用途 |
|---|---|
| AmountInputDialog | 数値入力 |
| TargetSelectionDialog | 選択肢から1つ選ぶ |
| ListSelectionDialog | 一覧から選ぶ（複数選択・件数の上下限あり） |
| ChoiceButtonDialog | 縦積みボタンから1つ選ぶ |
| CardSelectionDialog | カード選択 |
| DealTrumpDialog | 切り札配布 |
| VehicleExitDialog | 同乗者が操縦者と一緒に退場するかの確認 |
| UsageSettingsMigrationDialog | 旧形式の用途設定の移行確認 |
| `confirmDialog()` / `noticeDialog()` | 確認・通知 |

## チャット表示

- `templates/chat/scene-card.hbs` — シーン/ニューロカードのチャット HTML
- カスタム ChatMessage クラスなし。`ChatMessage.create()` で生 HTML

## CSS

`css/04-hud.css` — HUD のスタイル（全 UI のスタイルは `css/01-base.css`〜`css/09-apps.css`）。HUD は情報項目・ステータス表示の意匠(角落としプレート・六角ネオンチップ・ヘアライン)で統一している。
