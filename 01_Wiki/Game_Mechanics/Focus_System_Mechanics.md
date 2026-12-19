# FS判定（フォーカスシステム）実装設計

FS判定の実装設計の正本。ルール解釈の正本は [Focus_System.md](../Game_Rules/Focus_System.md)。

## 設計の前提

- **FS判定シートは設定の情報置き場と閲覧用**であり、**進行状態の正本ではない**。
- 1 ドキュメント＝1 FS判定。**1 つのジャーナルに複数ページを並べて並行 FS を表す運用は採らない**。並行して走る FS は正本側（`activeFocusSystems` 配列）で表現する。
- 起動はシーンコントロールから。判定要求 UI を踏襲し、手動設定とシートからの読み込みの両方を可能にする。

## 全体構成

| 層 | 実体 | 役割 |
|---|---|---|
| 設定 | FS判定シート（`JournalEntry` ＋ flags） | FS の設定を書き溜め、閲覧する。**実行状態は持たない** |
| 正本 | ワールド設定 `activeFocusSystems[]` | **進行中 FS の唯一の正本**（進行値・カット数を含む） |
| 操作・閲覧 | FS判定パネル（シーンコントロールから開く） | 進行値／カットのゲージ操作（RL）・閲覧（全員） |
| 通知 | FS開始カード／結果カード | チャットへの掲示。**状態は持たない**（正本の二重化を避ける） |

### 正本をシートに置かない理由

FS はカットをまたいで繰り返し参照・更新される長期状態であり、単発で閉じる判定要求カードとは機能が異なる。チャットカードを正本にすると RL が進行値を動かすたびに過去のカードへ遡る必要があり、並行 FS では更に探しづらい。ワールド設定に置くことで、いつでも同じ場所から参照でき、コンバットトラッカーのカット進行からも同じ値を読める。

## FS判定シート

FS判定シートは **`JournalEntry` のシート**で、アクトシートと同じ持ち方をする（`Journal.registerSheet` で登録し、データは `flags.tokyo-nova-axleration.focusSystem` に置く）。`JournalEntry` はサブタイプを持てない（`hasTypeData` が false）ため、DataModel ではなく flags ＋ `scripts/focus-system/data.mjs` の正規化（`readFocusSystemData`）で表す。

- 作成導線はジャーナルサイドバーの「FS判定シートを作成」ボタン（アクトシート作成ボタンと同型）。空の設定フラグを入れて作り、このフラグが「FS判定シートである」印になる（`isFocusSystemJournal`）。起動フォームの読み込み元の絞り込みにもこの印を使う。
- シート（`scripts/journal/tnx-focus-system-sheet.mjs`）と起動フォームは同じエディタ部品（`scripts/focus-system/editor.mjs`）を使う。

| フィールド | 型 | 内容 |
|---|---|---|
| （ジャーナル名） | Document | FS 名。flags には持たない |
| `restriction` | String | 制限（参加条件）。自由文・**表示のみで強制しない**（ルール7） |
| `defeatCondition` | Object | 敗北条件（下記・ルール2/16） |
| `defeatEffect` | String | 敗北時の処理（ダメージを受ける等・自由文・表示のみ。ルール17） |
| `targetProgress` | Number | 目標進行値（進行値ゲージの最大値。ルール1） |
| `supportSkillKeys` | Array | 支援判定の指定技能（識別キー・複数可。ルール11） |
| `rows[]` | Array | 進行判定の判定行（下記） |
| `memo` | String | メモ欄 |

支援判定の指定技能は配列で持つ（原作シートの「支援判定」欄は自由記入で複数書ける）。旧形式の単数 `supportSkillKey` は配列へ読み替える。

### 敗北条件 `defeatCondition`

敗北条件はカット経過とは限らない（ルール16）ため、自由文一本にせず種別を持たせる。種別の選択肢の正本は `DEFEAT_CONDITION_TYPES`（`scripts/rules/focus-system.mjs`）。

- `type: "cut"` — カット経過。`cutLimit`（敗北カット数）が有効になり、パネルにカットゲージと**残りカット数**を表示する
- `type: "other"` — それ以外。`text`（自由文）を表示し、**カットゲージと残りカット数は出さない**（「残りカット数」はカット条件限定の表現）

### 判定行 `rows[]`

| フィールド | 内容 |
|---|---|
| `threshold` | 進行値＝**切り替えの閾値**（ルール8）。一番上が初期値 |
| `skillKeys` | 指定技能（識別キー・複数可）。旧形式の単数 `skillKey` は配列へ読み替える |
| `targetValue` | 目標値 |
| `progressMod` | 進行修正（下記） |
| `note` | 備考 |

行は手動並び替え可（TNX 標準）。**有効行の決定は閾値 ≦ 現在進行値 を満たす行のうち閾値が最大の 1 行**（ルール12）。飛ばされた行が無視される挙動（ルール9）はこの定義から自動的に満たされる。

**支援判定に専用の目標値欄は持たない**——ルール5 により支援判定の目標値は進行判定と同じなので、その時点の有効行の `targetValue` を使う。

## 進行修正 `progressMod`

進行修正は固定値のこともあれば、アウトフィットのデータ（例: タップのサイクル数）やアクター側の数値（例: 生命の能力値・制御値に係数をかけた値）を参照することもある（ルール4・補足）。実装は `scripts/focus-system/progress-mod.mjs`。

`{ source, param, formula }` の 3 要素で表す。

- `source` — `none`（固定値）／`outfit`（アウトフィット）／`actor`（キャラクター）
- `param` — 参照するパラメータ。`source` が `none` 以外のとき、**グループ形式プルダウン 1 本**で選ぶ（`outfit` ならアウトフィット種別ごとの optgroup、`actor` なら能力値／制御値等の optgroup）。技能プルダウンの分類グループ化と同じ形式。`outfit` の値は「種別.フィールド」の論理キー、`actor` の値は `system` 直下のドットパス
- `formula` — 式。`param` の解決値が **`@param`** として入る。係数は式で表現する（`@param * 2`、`floor(@param / 2)`）。`source` が `none` のときは式に数値を書くだけ

**式キーでアイテムを直接指定することはできない**——キャラクターがどのタップを装備しているかは FS 側から特定できないため。`outfit` を選んだ場合、**判定時に判定者の準備済みアイテムから該当種別を探して解決**し、複数該当すれば判定者に選ばせる（`resolveProgressModForActor`）。アイテムのフィールドの形が不揃いなため、`total` → `value` → 直値の順で数値を取り出す。

UI の非対称を避けるため、アクター側パラメータも式直書きではなく**プルダウン選択に統一**する。プルダウンに出す候補は内部キーの生値ではなく表示ラベルとする（種別×パラメータの対応表を持つ）。式評価は既存の `evaluateFormula` を使う（→ [Formula_Reference.md](Formula_Reference.md)）。

## FS判定パネル（進行状態の正本）

ワールド設定 `activeFocusSystems`（scope: world）に進行中 FS の配列を持つ（`scripts/focus-system/state.mjs`）。書き込みは RL（GM）のみ。

```
{
  id,                 // ランダム ID
  sourceUuid,         // 読み込み元シート（手動設定なら null）
  name, restriction, defeatCondition, defeatEffect,
  targetProgress, supportSkillKeys, rows[], memo,   // 起動時のスナップショット
  progress, cut       // 進行状態
}
```

**スナップショット方式**——起動後にシートを編集しても進行中の FS は変わらない（`buildFocusSystemSnapshot`）。

シーンコントロールの「FS判定」ボタンから開く。判定要求ボタンが GM 限定なのに対し、**こちらは全員に表示**する（プレイヤーが進行状況を参照できるようにするため）。RL は編集可、PL は閲覧のみ。**進行中の FS が無いときは「進行中のFS判定はありません」を表示**する。設定が変わると、開いているパネルを全クライアントで再描画する（パネルのボタン以外——チャットの「進行値に加算」・カット連動——による更新でも表示が追随する）。

進行値・カットは**現在値／最大値のゲージ**で表示し、RL が手動でも増減できる。既存の `outfit-slot-gauge` はピップ式で 5〜10 個規模向けのため進行値 30 には合わない。**セレクタを広げず、バー式のゲージ部品を別に持つ**。

進行値ゲージには最大値（目標進行値）・現在値に加えて、**判定行の閾値をマーカーとして刻む**（切り替わりポイントが目で分かる形。目標進行値を超える閾値は刻まない）。カットゲージは `defeatCondition.type === "cut"` のときのみ表示する。

### カットの連動

カットが1つ終わる（`tnxCutEnd`）たびに、`defeatCondition.type === "cut"` の実行中 FS の経過カットを +1 する（`advanceFocusCuts`・GM 側）。パネルの表示は `cutLimit − 経過` のカウントダウン。

### 達成・敗北の確定

敗北時にはダメージを受けるなどの処理が入る（ルール17）ため、**敗北を確定する操作が必要**。パネルに「達成」「敗北」の確定ボタンを置き、押すと `activeFocusSystems` から除去して結果カードを投稿する。

**敗北時の処理はシステムが自動化しない**——内容が FS ごとに異なるため。結果カードから「ダメージを与える」導線を置き、RL 任意ダメージ付与（→ [Damage_Rules.md](../Game_Rules/Damage_Rules.md)「RL による任意のダメージ付与」）へ繋ぐ。

## 起動フロー

1. パネルの「新しい FS判定を開始」→ 起動フォーム（`scripts/app/focus-system-start-app.mjs`）。FS判定シートと同じエディタ部品を使うので、判定行を含む全項目を手動でも設定できる
2. 先頭の**読み込み元プルダウン**でワールド内の FS判定シートを選ぶ（「手動設定」も選べる）。選択で内容がエディタへ流し込まれ、そのまま手で直せる
3. 送信 → `activeFocusSystems` に追加し、**FS開始カード**（全体公開）を投稿。カードは名称・制限・敗北条件・判定行・現在の進行値／カットを掲示する**通知**であり、状態は持たない

## 進行判定・支援判定の要求

どちらも単発で閉じる判定なので、**既存の判定要求機構（`checkRequest`）にそのまま乗せる**（`scripts/focus-system/request.mjs`・`scripts/rules/focus-system-request.mjs`）。カードには FS の文脈（`focusSystemId`・`focusSystemKind`）を持たせ、結果を進行値・支援へ反映できるようにする。`postCheckRequest` の `extra` は `checkRequest` のトップレベルへ展開されるため、読み取りは `checkRequest.focusSystemKind` で行う。

| | 技能 | 目標値 | 宛先 |
|---|---|---|---|
| 進行判定 | **有効行**の `skillKeys` | 有効行の `targetValue` | メインプロセスを行うキャスト**1名**（ルール14） |
| 支援判定 | `supportSkillKeys` | 有効行の `targetValue`（ルール5） | AR の残った参加キャスト（複数人可・ルール15） |

**参加アクター＝コンバットトラッカーの登録者**（ルール13）。FS 側に参加者リストは持たない。Combat が無い場合はワールドのキャストから選ぶフォールバックを置く。有効行が無いときは要求を組めない。

- **自動送信**: カット進行のプロセス開始で、各実行中 FS について自動で要求を送る（`autoSendFocusChecks`・GM 側）。メインプロセス開始 → その手番のキャスト（トラッカーの `mainCombatantId`）へ進行判定、イニシアチブプロセス開始 → AR の残った参加キャストへ支援判定。有効行の無い FS・宛先の無いプロセスは警告せずにスキップする。
- **手動送信**: パネルのボタンから送るときは宛先をダイアログで選ぶ。進行判定は単一選択でメインプロセスのキャストを既定選択、支援判定は複数選択で AR の残った者を既定でチェックする（AR 0 の者には「（AR0）」と表示）。

## 結果の反映

### 進行判定 → 進行値の加算（手動ボタン）

進行判定要求カードで**成功**した対象行に、RL（GM）にだけ「進行値に加算」ボタンを出す（ダメージ適用と同じ手動ボタン方式）。押すと獲得進行値を算出して FS の進行値へ加算し（ゲージの最大値でクランプ）、カードに反映済みを記録して再適用を防ぐ（`applyFocusProgress`・`scripts/focus-system/result.mjs`）。

獲得進行値 ＝ `floor(差分値 ÷ 10 ＋ 進行修正) ＋ 支援ボーナス`（`computeProgressGain`）。

- 差分値は成功時のみ定義（失敗/ファンブルは進行なし）。
- 進行修正は有効行の `progressMod` を判定者アクターに対して解決する。
- 支援ボーナスは判定者本人に乗った支援 AE の実効値 `system.focus.progressBonus`。加算した後、その change を持つ支援 AE を除去して消費する（ゲージのクランプで加算が切り捨てられても使い切る）。

### 支援判定 → 記帳と支援 AE（自動適用）

支援判定の成立は判定結果が出た時点で決まる機械的な帰結なので、結果確定時（GM 側）に**自動適用**する（`autoApplyFocusSupport`）。二重適用は `focusSupportApplied` で防ぐ。

- 支援者を**メジャー記帳**する（`TnxCombat.markMajorAction`・成否を問わない）。AR は FS 側で直接引かず、戦闘の一般則でイニシアチブ終了時に AR−1＋CSカレント0 が適用される（[Combat_Flow.md](../Game_Rules/Combat_Flow.md)「AR・メジャーアクション・プロセス所有の一般則」）。
- **成功なら**、支援者がターゲットした対象へ**支援 AE**を付与する。AE は中身のある本物の change＝`system.focus.progressBonus += 1`（実フィールド `AttributesTemplate.focus.progressBonus`、素値0）で、ネイティブ AE 適用が実フィールドへ着地させる。アクター上の素の `system.*` 効果はカスタム適用パス（`_applyEffectBuffs` の self 分岐）で空返しのため二重加算しない。
- 支援 AE の持続は TNX の持続 `tnxDuration: "cut"` で指定し、カット終了で自動失効する（ネイティブの duration は本システムでは動かない）。使われなかった支援はカット終了で消え、使われた分は進行判定での消費が先に除去する。
- 支援者が要求カードで応答するとき、`onDoCheck`（`tnx-rl-request-app`）が**レティクルの1体**を `extra.focusSupportTargetId` として判定フローへ流す。レティクルが1体でないときは共通の対象選択ダイアログ（`target-resolution.promptTargetToken`・他用途と同じ）で1体を選ばせる（キャンセルのみ中止）。`tnx-check-flow._execute` が結果に `focusSupportTargetId` を載せて `emitCheckResult` で要求カードへ返す。
- 支援判定要求カードの各支援者行には、適用済みの表示（「支援成立 → 対象の進行 +1」／「支援失敗」）を出す。

## 判定要求プリセット（アクトシート「判定要求」タブ）

FS判定と同じ「事前に設定して読み込む」構造を、判定要求にも用意する。シナリオに記載のある判定要求を事前に書いておき、卓では選ぶだけで起動できるようにする。

アクトシート（`JournalEntry` の flags）に `checkRequests[]` を持つ。

```
{ id, label, checkType, identificationKey, customSkillName,
  validSuits, targetValue, targetValueHidden, description }
```

`label` は RL がつける分かりやすい名前（プレースホルダー＝「判定要求n」）。手動並び替え可。判定要求ダイアログの先頭に読み込み元プルダウンを置き、選択で各欄を自動投入する。

**対象アクターはプリセットに含めない**——卓の状況で変わるため起動時に選ぶ。

## 純ロジック（TDD 対象）

- `activeProgressRow(rows, progress)` — 閾値 ≦ 進行値 のうち閾値が最大の 1 行を返す（該当なしは null）
- `computeProgressGain(diff, progressMod, supportBonus)` — 獲得進行値
- `resolveProgressMod({ source, param, formula }, { paramValue })` — `@param` を注入した式評価
- `clampGauge` / `gaugeMarkers` — ゲージのクランプ（0 ≦ 現在値 ≦ 最大値）と閾値マーカーの位置算出
- `buildFocusSystemSnapshot` — 起動時のスナップショット
- `buildProgressRequest` / `buildSupportRequest` — 進行/支援判定要求の技能・目標値の決定（有効行からの導出）
- プリセットの読み込み投入（プリセット → フォーム値への写像）

## 参照

- [Focus_System.md](../Game_Rules/Focus_System.md) — ルール正本
- [Check_System.md](Check_System.md) — 判定要求の実装（踏襲元）
- [Formula_Reference.md](Formula_Reference.md) — 式で使えるキー
- [Check_Rules.md](../Game_Rules/Check_Rules.md) — 代用判定
