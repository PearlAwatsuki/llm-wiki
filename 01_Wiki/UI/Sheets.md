# シート一覧

## Application API

全シート・HUD・ダイアログは ApplicationV2 で作る。ApplicationV1 は使わない。

## 実装済みシート

| クラス | 継承 | 対象 type | ファイル |
|---|---|---|---|
| TnxCharacterSheetBase | ActorSheetV2 | 基底（直接登録なし） | `scripts/actor/tnx-character-sheet-base.mjs` |
| TokyoNovaCastSheet | TnxCharacterSheetBase | cast | `scripts/actor/tnx-cast-sheet.mjs`（EXP 系＋セッション履歴のみ） |
| TokyoNovaGuestSheet | TnxCharacterSheetBase | guest | `scripts/actor/tnx-guest-sheet.mjs`（宣言のみの薄い派生） |
| TokyoNovaTroopSheet | TnxCharacterSheetBase | troop | `scripts/actor/tnx-troop-sheet.mjs`（宣言のみの薄い派生） |
| TokyoNovaExtraSheet | TnxCharacterSheetBase | extra | `scripts/actor/tnx-extra-sheet.mjs`（名前＋説明のみ・全ドロップ拒否） |
| TokyoNovaVehicleSheet | ActorSheetV2 | vehicle | `scripts/actor/tnx-vehicle-sheet.mjs`（[Vehicle_Actor_Design.md](../Documents/Vehicle_Actor_Design.md)） |
| TokyoNovaItemSheet | ItemSheetV2 | 基底（直接登録なし） | `scripts/item/tnx-item-sheet.mjs` |
| TokyoNovaStyleSheet | TokyoNovaItemSheet | style | `scripts/item/tnx-style-sheet.mjs` |
| TokyoNovaMiracleSheet | TokyoNovaItemSheet | miracle | `scripts/item/tnx-miracle-sheet.mjs` |
| TokyoNovaGeneralSkillSheet | TokyoNovaItemSheet | generalSkill | `scripts/item/tnx-general-skill-sheet.mjs` |
| TokyoNovaStyleSkillSheet | TokyoNovaItemSheet | styleSkill | `scripts/item/tnx-style-skill-sheet.mjs` |
| TokyoNovaOrganizationSheet | TokyoNovaItemSheet | organization | `scripts/item/tnx-organization-sheet.mjs` |
| TokyoNovaOutfitSheet | TokyoNovaItemSheet | general/weapon/armor/cyborg/ianus/tron/tap/vehicle/residence/combiner | `scripts/item/tnx-outfit-sheet.mjs` |
| TokyoNovaHousingAreaSheet | TokyoNovaItemSheet | housingArea | `scripts/item/tnx-housing-area-sheet.mjs` |
| TokyoNovaLifePathSheet | TokyoNovaItemSheet | lifePath | `scripts/item/tnx-life-path-sheet.mjs` |
| TnxScenarioSheet | DocumentSheetV2 | JournalEntry（アクト） | `scripts/journal/tnx-scenario-sheet.mjs` |
| TnxFocusSystemSheet | DocumentSheetV2 | JournalEntry（FS 判定） | `scripts/journal/tnx-focus-system-sheet.mjs` |
| TnxSceneConfig | SceneConfig | Scene | `scripts/app/tnx-scene-config.mjs`（エリア戦闘欄を追加。[Area_Combat_Board_Design.md](../../02_System/Area_Combat_Board_Design.md)） |
| TnxRecordSheet | ApplicationV2 | User（レコード） | `scripts/app/tnx-record-sheet.mjs` |

シートの登録は `scripts/core/register-sheets.mjs`。全 Actor / Item type がカスタムシートを持ち、コアの既定シートを使う type はない。

## 共通 UI パターン

- **view/edit モード**: `_isEditMode` をヘッダーのトグル（`_onToggleEditMode`）で切り替えて再描画する
- **ヘッダーの配置**: シートヘッダーのボタン（トグル操作・UUID をコピー・シートを閉じる、およびアウトフィットのフラグトグル）は**すべて右寄せ**。**左寄せは編集/閲覧切り替えトグルのみ**。Foundry 既定では `flex:1` の `.window-title` が余白を吸ってコントロールを右へ押し出すが、本システムはシートのタイトルを非表示にする（本文に名前を出す）ため、余白を吸う要素が無いとコントロールが左端へ寄る。編集モードトグルの `margin-right:auto` に依存すると、トグルが出ない場合（権限なし・閲覧のみ）に左寄せへ崩れるので、`.tokyo-nova.sheet .window-header { justify-content: flex-end; }` でヘッダー側を右寄せ既定にする。タイトルを表示するシート（アクト・FS 判定）は `flex:1` のタイトルが余白を吸うため影響を受けない
- **UUID コピー**: 全シートヘッダー
- **テキスト自動縮小**: キャラクターシート（`_applyTextSqueezing()`。ResizeObserver で再計測）
- **フラグトグル**: アウトフィットシートのヘッダーアイコン（準備済み・携帯中・プレアクト購入）
- **ContextMenu**: 全シートの閲覧/編集/削除（type 依存で複製・リンク解除等を追加）
- **コンボボックス（自由入力＋候補）**: `scripts/ui/combobox.mjs` の `enhanceComboboxes(root)`。標準の `<input list="x">` ＋ `<datalist id="x">` を、スタイル可能な独自コンボボックスへ「昇格」させる横断機構（number-input-spinner と同じ明示配線方式）。ネイティブ `<datalist>` はドロップダウンの見た目・スクロール・▼位置がブラウザ任せで制御できないため置き換える。元の `<input>` はそのまま値の器として使い（name/value/フォーム送信を壊さない）、候補は datalist から昇格時に読んで `list` 属性を外す（ネイティブ UI 無効化・冪等マーカ `data-tnx-combo`）。ドロップダウンは `document.body` 直下に `position:fixed`（親の overflow でクリップされない・`max-height`＋`overflow-y:auto` で必ずスクロール可）、見た目はアンカー入力の computed style を継承しテーマに依存しない。自由入力は常に許容（select 化しない）・↑↓/Enter/Esc 対応。CSS は `.tnx-combobox*`（`.tokyo-nova` に依存しない自立スコープ）。配線先は AE 設定シートの変更キー入力＋ partAdd 値入力（`scripts/core/effect-config-inject.mjs` の `renderActiveEffectConfig`）、部位スロットプリセットの占有部位入力（`part-slot-preset-app.mjs`）。同じ形の入力は `<input list>`＋`<datalist>` を書いて `enhanceComboboxes` を1行呼べば対応する

## キャラクターシートの構成

キャスト・ゲスト・トループは同じ部品を使う（トループは報酬点の代わりに人数）。

- **ヘッダー**: 名前・ID・WORKS・スタイル・消費経験点（閲覧モードは ID・WORKS／スタイルの右）、スタイル・神業、その下に**能力値・制御値**（閲覧＝判定の起動口を兼ねる平行四辺形の4枠／編集＝同じ位置に能力値管理）。
- **サイドバー**: ポートレート・パーソナルデータ・報酬点（トループは人数・資源＝左の線の枠）、その下に見出し「戦闘」で分けた **CS・AR**（資源とは別の部品＝略号｜能力値と同じ斜めの値の台｜右の欄。CS の副の値は右の小さな副の台、AR はカット進行中だけ台の縁を明るくし右に残りの行動の目盛り、カット進行外は暗い「—」。CS の見た目は状態で変えない。編集は 修正→CSを決定→CS→カレント、AR は 修正→現在AR）・搭乗中のヴィークルと降車。

| タブ | 内容 |
|---|---|
| 技能 | 先頭にタイミングごとの使用技能・アウトフィット（用途の timing で束ねたボタン。**空のタイミングは群ごと出さない**・並びはルール上の行動順・差し込みタイミングとその他＋解説参照は後ろ・用途の「技能タブの一覧に表示しない」が立つ行は除外）、その下に一般技能・スタイル技能 |
| アウトフィット | 先頭に見出し「使用武器・防御力」と、項目名の列を揃えた3行（攻撃／パリー／防御力。名前と値は隣接、項目名と単位は控えめ・値は強調色、未設定は暗い「—」。weaponRefs による使用武器の選択・空欄は生身・「生身（名前）」表記／防御力は準備済みの防具・義体と搭乗中ヴィークルの種別合計）。その下に大分類別グループ・部位占有パネル |
| 状態 | ActiveEffect 一覧・バッドステータス一覧（`templates/parts/` の partial）。閲覧モードの BS カードは**左クリックで行動を支払う回復**（回復できる種別のみ）・**右クリックでメニュー**（治療・効果を編集・効果を無視する） |
| セッション履歴 | 履歴一覧（TnxHistoryMixin）・レコードシート同期トグル（cast 専用） |
| 詳細 | ライフパス 3 スロット・キャラクター説明エディタ |

ゲスト・トループにセッション履歴タブはない。

### タイミングごとの一覧の群

- 差し込みタイミング（「ダメージ算出の直前」など）は `getSkillOptions().timing` の名前つき選択肢と自由記述の両方を群にする。群の並びは選択肢の定義順→自由記述の順。群はラベルで束ねる（自由記述に同名を手入力した用途と選択肢を選んだ用途は同じ群に入る）。
- リアクションは該当する用途があるときだけ表示し、位置はアクションの並び（メジャー→リアクション→オート）を保つ。

### アクター画像

共通サイドバーの単一画像枠に立ち絵（actor.img）またはコマ画像を表示する。編集モードのみ画像上部のスイッチを表示し、クリックで切り替える。編集モードで表示画像をクリックすると立ち絵・コマのどちらも画像選択を直接開き、対象の画像フィールドだけを保存する。閲覧モードは選択中の画像だけを表示する。表示選択はシートインスタンス内で保持し、アクターデータには保存しない。通常アクターのコマ設定はプロトタイプ（以後配置するコマ）、非リンクトークンの合成アクターではそのトークンが対象。

### 履歴入力のフォーカス

キャスト履歴・レコードシートが保存同期で再描画されるときは、入力中の行と項目へフォーカスを戻し、未保存の値・カーソル位置を保つ。キャストの履歴タブは DOM 挿入前に表示状態へ戻し、フォーカスは `preventScroll` で戻す。履歴タブのスクロール位置も PARTS の同期対象に含める。レコードシートは経験点サマリと列ヘッダーを固定し、履歴一覧だけをスクロールする。

## アウトフィットシートタブ構成

| タブ | 内容 |
|---|---|
| 説明 | 概要サマリ（型別）+ ProseMirror エディタ |
| 設定 | 全フィールド編集（カテゴリ・各数値・フラグ群） |
| 用途 | usage テンプレート一覧（usage を持つ 10 種のみ） |
| エフェクト | ActiveEffect 管理 |

housingArea は専用シート（説明 + 修正値 7 種）。lifePath は説明 + 設定（種別・習得技能・識別キー）の 2 タブ。

## アクトシート（TnxScenarioSheet）

- `JournalEntry` はサブタイプを持たないため、作成ダイアログで型を選べない。
- 導線: ジャーナルディレクトリの「アクトシートを作成」ボタン
- 構造: flag + 独自タブ UI（ハンドアウト・情報項目・シーン・テキスト）
- JournalEntryPage のカスタムサブタイプにはしない（通常ジャーナルに混ざるため）。

### 情報項目の追加目標値

情報項目で「目標値を追加」を押すと、本文を持つ追加情報を作る。各追加情報の技能名の選択欄で1段目の技能行を選び、その条件の目標値を入力する。「目標値だけを追加」は同じ本文へ別の条件を足す。各条件の×はその条件だけを削除し、追加情報の×は本文を含むブロックを削除する。技能の指定がない古いデータは「すべての使用技能（共通）」として表示する。

技能の選択肢は技能名だけを表示する。連番・入口の目標値・「元の技能＋目標値」のラベルは出さない。

### シーンのエリア指定と開始時の入力

- アクトシートでシーンのエリアを選ぶと、そのエリアの登場判定目標値を使う。このとき「登場判定」の選択欄と数値欄は出さず、エリアの選択欄をラベルを除く行の残り全幅に広げる。「エリア準拠」は選択肢にない。
- エリア未設定では、登場判定を未設定・数値指定・不可から選ぶ。数値指定で数値が空なら10から始める。
- 開始ダイアログは別の処理。シーンプレイヤーが「任意」なら開始時に選ぶ。登場判定が未設定なら目標値・指定技能をまとめて尋ね、既に入っている指定技能は編集できる初期値として出す。設定済みの項目は尋ねない。住宅施設の舞台選択は候補があるときに使え、選んだプレイヤーに応じて候補が変わる。

### エンディング

エンディングに登場判定はない。アクトシートではエリア・登場判定・指定技能を表示せず、開始時にも設定を求めない。パネルの PL 操作は「登場」で担当キャラクターを自由登場させる。RL による手動登場・事前の登場キャラクター指定も使える。チームはクライマックス終了（別フェイズへの移行）時に自動解散し、エンディングへ直接移る場合も解散する。クライマックス内のシーン移動では維持する。

### キーハンドアウト

ルール上の扱い:

- ペルソナとキーは1対1。キーは PS を持たず、公開条件と推奨タイミングは短い通常の input。
- 担当本人が公開できる。公開してもペルソナ・PS・取得済みのコネは変わらない。
- アクトシートは RL の原稿編集専用。PL はコントロールパネルから専用の ApplicationV2 で読み返す。

データと表示:

- アクト設定の `useKeyHandouts`（既定 false）で使う。原稿は各 `handouts` 行の `keyHandout` に置き、ハンドアウトと同じ編集部品を使う。
- `handoutGroups` で対応する2行を1つの `handout-pair` の枠にまとめ、内部の区切りと組の間の余白で区別する。PS と対象ユーザーはペルソナ側だけに置く。公開条件・推奨タイミングは input で保存してエスケープ表示し、本文だけをリッチテキストにする。
- ハンドアウトは `handouts` 配列としてアクトの Journal の flag に保存し、フォーム変更時に行 ID で更新する。`userId` から `user.character` を解決し、古い `actorId` は読み替える。シーンプレイヤー指定・巡回順序・PC へのコネは行 ID を参照する。

送信と公開:

- RL は、開始前は本文の中、開始後はアクトタブの専用 fieldset から送る。番号・スタイルから解決した題名と担当名を表示し、紙飛行機アイコンで送信する。何度でも送れる。
- 送信は現在の原稿を本人と RL に私信で送り、`keyHandoutDeliveries.<handoutId>` に配布済みの記録を保存する。公開済みの印は再送しても残る。担当が変われば保存記録と私信の宛先も変わる。
- PL は本文の中で読み返し・公開する。読み返しは配布済みの記録だけを読み、原稿は読まない。チャットを消しても読み返せる。
- 公開は担当の PL だけができる。RL のパネル・閲覧アプリに公開ボタンは出さず、公開の権限判定でも RL を拒否する。公開要求は ID だけをソケットで GM に送り、GM が担当・公開状態を確かめる。公開は元の私信を変えず、本文・コネ・スタイル・推奨スート・公開説明・推奨タイミングを含む新しい公開カードを送り、記録を公開済みにする。二重には公開しない。
- 秘匿は Foundry 標準の私信と TNX のユーザー別閲覧判定による。PL にアクトの編集画面は出さない。クライアントに共有されるデータの暗号化や独立したサーバー側の認可はしない。

ハンドアウト全般:

- 読み込みと開始は別で、開始前にもパネルから配布できる。送信カードは内容と解決済みのコネ情報を持つ。受け取ったとき、NPC は辞典から複製し、PC・自由記述は技能を作る。同名は重複させない。
- 開始時にコネを自動取得しない。アクトの終了で原稿やチャットは消さず、経験点の配布後にアクト限定の技能を残すか消すかを選ぶ。

## 参照

- テンプレート: [Templates.md](Templates.md)
