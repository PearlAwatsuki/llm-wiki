# 判定システム

> リアクション用途は `reaction` に統合し、技能の `actionQualifications` と独立した対決手段から資格を解決する。現行仕様・移行・検証範囲は [用途システム](Usage_System.md) 冒頭を参照。技能定義・用途固有設定・実効値の分離は維持する。

TNX の判定ルールの正本。

> **用途設定の責務分離**。技能定義・用途固有入力・実効値を分ける現行方針は [用途システム](Usage_System.md) に記載。エディタと起動・再判定は同じ純粋関数で技能由来の修正を導出する。判定式の評価や重複採否のルールは変更しない。

## 判定の種類

### 能力判定

1. RL が能力値・目標値を決定
2. 指定された能力値に対応するスートのカードを出す
3. 達成値 = カード値 + 指定能力値（実効値）
4. 目標値と比較。場合によっては差分値（達成値 − 目標値）を算出

### 技能判定

1. RL が技能・目標値を決定
2. 指定技能で使用できるスートのうち好きなスートのカードを出す
3. 判定成立（カードを出した時点）
4. 報酬点の使用を決定（使う場合：1点 = 達成値 +1、上限は所持点数のみ）
5. 達成値 = カード値 + 出したスート対応の能力値実効値 + 使用報酬点
6. 目標値と比較。場合によっては差分値を算出

**重要**: 技能の「初期スート」に関係なく、出したカードのスートに対応する能力値が使われる。
例: ♠♥の両方が使える技能で♥を出した場合 → 生命値で計算。

技能レベルは達成値に**加算しない**。レベルが寄与するのは:
- 使用可能なスートの数（レベルが高いほど選択肢が増える）
- 一部スタイル技能・アウトフィットの発動条件・装備条件

## スート ↔ 能力値対応表

| スート | 記号 | 能力値キー | 表示名 |
|---|---|---|---|
| スペード | ♠ | `reason` | 理性 |
| クラブ | ♣ | `passion` | 感情 |
| ハート | ♥ | `life` | 生命 |
| ダイヤ | ♦ | `mundane` | 外界 |

## カード値の対応

| カード | 判定値 | 備考 |
|---|---|---|
| 2〜10 | 数字通り | |
| J / Q / K（絵札） | 10 | 山札判定時のみファンブル（→下記） |
| A（エース） | 11 **または** 達成値21固定 | 判定時にプレイヤーが選択 |
| Joker | スート・値ともに自由宣言 | ワイルドカード |
| 切り札（Trump） | — | 消費することで手札1枚を Joker として扱える。消費後はシーンカードへ |

### Aの「達成値21固定」

- 選択した場合、達成値はちょうど21で確定する
- 能力値・報酬点・修正値は一切加算されない（完全固定）
- 自動成功ではない（目標値が21を超えることもある）

### Joker の使い方

- スートと数値の両方を自由に宣言して使用
- 例:「♠9 として使う」「♥A として使う」など

### 切り札（Trump）の使い方

1. 切り札を消費することを宣言する
2. 手札から好きな1枚を選び、Joker として扱う（スート・値を自由宣言）
3. 消費した切り札はそのシーンのシーンカードになる（シーンの雰囲気を塗り替える）

## 自動失敗の条件

| 条件 | 判定 | 備考 |
|---|---|---|
| 使用できないスートのカードを出した | 自動失敗 | プレイヤーの選択は妨げない（UI で拒否しない） |
| 山札判定で絵札（J/Q/K）が出た | ファンブル（致命的失敗） | RL によりペナルティが追加される場合もあるが、ルール上は失敗のみ |
| 手札判定で絵札 | ファンブルにならない（通常の判定値10） | |

## 能力値の実効値

判定で加算する能力値は、キャストシート閲覧モードに表示される全修正込みの実効値：

```
totalValue = growth + Σ(style.value × styleLevel) + mod + effectMod + abilityOutfitMod
```

コード参照: `scripts/actor/tnx-cast-sheet.mjs` の `_prepareAbilities()`（`totalValue` フィールド）

## UIフロー

### HUD中心フロー

**カード選択はダイアログではなく HUD で行う。** ダイアログは判定コンテキスト（種別・スート・目標値）の表示のみ。

#### プレイヤー主導（自発判定）

1. キャストシートの技能行/能力値/制御値クリック、またはアクトシートのハンマーボタン
2. `TnxCheckFlow.open(context)` → `TnxCheckDialog` 起動（コンテキスト表示のみ）+ HUD がペンディング状態に
3. プレイヤーが HUD 上の手札カードをクリック（有効スートのカードを強調表示）
   - カードホバー時: 達成値プレビューをバッジ表示（**報酬点含まない暫定値**）
   - スート不一致カードをクリックした場合: 達成値0の失敗として処理（プレイを拒否しない）
4. A クリック: 「11として使う / 達成値21固定」ダイアログ
5. Joker クリック: スート・値宣言ダイアログ（`_promptJokerDeclaration`）
6. 切り札モード中にカードクリック: そのカードを Joker として使い切り札消費
7. カードがプレイされる（捨て札へ移動）
8. 報酬点入力ダイアログ（`_promptBountyUsage`）— スート不一致・制御判定・`bountyAvailable=0` の場合はスキップ
9. 達成値計算 → チャットに結果カード投稿
10. ダイアログを閉じると判定キャンセル（`_onClose` → `TnxCheckFlow.cancel()`）

**判定の種類**: 判定ダイアログの「判定の種類」で、正体・変装を看破する判定・正体を隠す・変装する判定・隠匿しているものを見つける判定・住宅オプションを解除する判定・運命を占う判定と、辞典の効果が場面で修正を絞る種類（人を探す・人の情報を得る判定、物を探す判定、住宅のセキュリティを解除する判定、住宅以外のセキュリティを解除する判定、建物・施設に侵入する判定、危険を察知する判定、姿を隠す判定、追跡する判定、追跡に抵抗する判定、視覚による判定、他人に頼みごとをする判定）を選べる（攻撃・制御判定・登場・情報収集・購入の判定には出さない。登場・情報収集・購入は始め方で種類が決まる）。選んだ種類は効果の条件 `kind.*` で読み、結果カードの判定の名前になる。「正体・変装を看破する判定」で相手を1体ターゲットしていると、目標値はその相手の制御値（カードを出したときに、相手の `system.controlAgainst.identityDetect` を足して決まる）。相手がいないと、ターゲットの仕方をダイアログに出す。判定の目標値への修正（`system.check.targetValue`）は目標値の下に内訳が出る。武器を使う物理攻撃の判定ダイアログには「武器を投射して攻撃する」のチェックも出る（[Damage_Rules.md](../Game_Rules/Damage_Rules.md)）。決まりは [Active_Effects.md](Active_Effects.md)

#### RL 主導（判定要求）

1. 左サイドバー（GM のみ表示）のボタン → `TnxRlRequestApp` 起動
2. 対象アクター・判定種別（能力/技能）・判定の種類（任意。正体を隠す・変装する判定など）・能力値 or 技能・目標値を設定。判定の種類はカードに出て、判定に持ち込まれる（効果の条件 `kind.*`。目標値を空にした「正体・変装を看破する判定」は、判定する人がターゲットした相手の制御値で決まる）。応答のダイアログには、効果の「指定技能への応じ方を足す」による技能も指定充足として並ぶ（ミステリアスNo.1）
3. 「要求を送信」→ チャットに判定要求カードを投稿（全員に見える）
4. 対象アクターの**所有者権限を持つユーザー**がカードの「判定する」ボタンをクリック
5. 上記プレイヤー主導フロー(2〜9)が実行される
6. 達成値計算 → 要求カードを更新（結果を反映） — socket 送信経由

チャットカードの更新（ステップ6）にはソケット通信が必要。

## チャット表示内容（判定結果カード）

- 判定者名
- 技能名: 組み合わせ技能を「+」でつなぐ（例: 〈射撃〉+〈知覚〉）。能力値判定は能力値名
- 使用カード（スート・値）
- 通常判定: 達成値 / 目標値 / 差分値 / 成否マーク
- 制御判定: 「達成値 ≤ 制御値 ▶ 成功」形式（成否の表記に ▶ 使用）
- 報酬点使用量（0 の場合は非表示）
- 結果: 成功 / 失敗 / ファンブル

## RL 判定要求の対象

複数対象への同時送信が基本（Monk's Token Bar 方式）。全員とは限らず選択制。
対象は**アクター（キャスト）を登録**する（
「判定する」はそのアクターの所有者権限を持つユーザーが押せる＝接続状況・キャラクター割り当てに
依存しない）。制御判定要求（controlNegate）も同じ targets 形式（actorId/actorName のみ）に統一。

## チャット結果の公開範囲

- 秘匿ルールは存在しない
- ただし RL が個人を対象に行った判定の結果は秘匿される傾向にある
- **捨て札は全員が平等に見ることができる**（カードの内容は公開情報）
- → 実装方針: デフォルトは全員公開。RL 主導要求ダイアログに roll mode（公開 / GM+本人のみ）の選択肢を設ける

## 情報収集項目（アクトシート連動）

アクトシート（JournalEntry の flags）で情報収集項目を管理する。扱いの正本は [Scenario_Progress](../Game_Rules/Scenario_Progress.md)「情報収集判定の扱い」。

### データ構造

```javascript
// JournalEntry.getFlag("tokyo-nova-axleration", "infoItems")
infoItems = [
  {
    id: "randomId",
    title: "情報名",          // 例: "黒幕の素性"
    isPublic: boolean,        // 公開中かどうか
    contents: [
      {
        id: "contentId",
        text: "情報の内容テキスト",
        isDisclosed: boolean, // 開示済みかどうか
        skills: [
          { id: "skillId", identificationKeys: ["技能の識別キー"], tn: 12 }
          // 表示名は識別キーから辞典で引く。識別キーの無い自由記述行は name を持つ
        ],
        tiers: [              // 同じ行で目標値を上げると追加で判明する内容
          { id: "tierId", text: "...", isDisclosed: boolean,
            targets: [{ id: "targetId", skillId: "skillId", tn: 15 }] }
        ]
      }
    ]
  }
]
```

書き込みは `updateInfoItems`（`scripts/session/info-items.mjs`）で直列化し、公開操作と判定による開示が競合しないようにする。

### 判定の起動と開示

実装は `scripts/flow/info-gathering.mjs`。

- **起動**: HUD の情報項目にある判定ボタン（項目に1つ）から `startInfoGatheringCheck` を呼ぶ。アクト開始済みで、担当キャラクターがいることが前提。
- **応じ方**: 指定への応答ダイアログ（`designation-response`）が1回で選ばせる。指定技能（未所持はグレーアウト）・代用技能・指定充足・代用判定（目標値の行ごとに常設）。→ [指定技能への応答](#指定技能への応答)
- **開示**: 判定成功で RL の承認なしに自動開示する。達成値以下の目標値の内容はまとめて開示する。回数制限は設けない（「基本1シーン1回」は卓が守る）。
- **書き込みの委譲**: アクトジャーナルは GM 所有なので、PL の開示はソケットで GM に委ねる。アクティブな GM がいなければ PL に警告する。
- **卓への公開**: 開示を実際に適用した後、GM 側が結果カードへ「情報を開示した」の行を加え、今回新たに判明した分の公開カードを送る。どちらも新規開示があったときだけ行う。
- **報酬点**: `usesBounty` に関わらず使える（→ [Bounty_Points](../Game_Rules/Bounty_Points.md)）。

## 判定起動の対象

| 種別 | 状況 | 備考 |
|---|---|---|
| 情報収集判定（技能） | HUD の情報項目の判定ボタン | TN はアクトシートの情報項目から。上の「判定の起動と開示」 |
| RL 要求判定（能力・技能） | RL 要求チャットカード | TN は要求カードに含む |
| 購入判定（〈信用〉技能） | 辞典ブラウザのアウトフィットカードの「購入」ボタン | TN は購入値。`scripts/flow/purchase-flow.mjs`（→ [Purchase_and_Modification](../Game_Rules/Purchase_and_Modification.md)「購入判定」） |
| 登場判定 | シナリオコントロールパネルの「登場判定」ボタン | TN は現在のシーンのエリアのセキュリティ・ランクから。`scripts/flow/appearance-check.mjs`（→ [Appearance_Check](../Game_Rules/Appearance_Check.md)） |

PLが目標値を手入力するフローは採用しない（Foundry VTT のデータ駆動設計に反する）。

## 辞典ブラウザ

D&D 5e の Compendium Browser に相当する独立したアプリ（`scripts/app/tnx-dictionary-browser.mjs`）。辞典（コンペンディウム）サイドバータブ上部のボタンから開く。
- タブは8種（`BROWSER_TABS`）。各タブでグループ化と検索で絞り込める
- **購入判定との接続**: アウトフィットのカードの「購入」ボタンから、`buy.value` を TN として購入判定を起動する

## 能力判定のプレイヤー側起動経路

- キャストシートの能力値（理性・感情・生命・外界）の数値をクリック → 判定ダイアログ起動
- 能力値判定はRL主導が基本で自発はほぼないが、トリガーとして一応残す
- TN はこの経路では稀なケースとして入力を許容（主流フローはRL要求カード経由）

## ボーナス修正の供給元

| 修正の種類 | 供給元 |
|---|---|
| 技能判定ボーナス（大半） | ActiveEffect（アウトフィット提供含む） |
| 登場判定ペナルティのみ | `outfitMod`（AE 経由でなく直接集計） |

技能判定のボーナスは判定バフ（`check.*`/`controlCheck.*` 着地）で実装済み（[Active_Effects.md](Active_Effects.md)）。
組み合わせの**解決**（ベース/コンボの確定・個数制限）は用途設定時に確定する方式で、判定起動時は保存済みの `baseSkillRef`/`skillRefs` を読むのみ（[Usage_System.md](Usage_System.md)）。

## usage `actions[]` DataModel

項目の一覧は [Usage_System.md](Usage_System.md)「データ構造」を正本とする。判定に関わる設計の要点:

- `controlCheck` は用途タイプではなく独立した判定種別
- `baseSkillRef`: 判定の主体は用途である。ベース技能を用途が明示的に持つことで、用途起動の連鎖の不具合を構造的に防ぐ
- `_id`: インデックスでなく ID で参照するため、配列の要素を足し引きしても ID が変わらない
- `timing.value = "blank"` / `target = "blank"` は「自由（指定なし）」の意味

## 実装詳細

### モジュール構成

| ファイル | 役割 |
|---|---|
| `scripts/rules/tnx-check-engine.mjs` | 計算ロジック（UI なし）。`getCardCheckValue`, `calcSkillCheck`, `calcControlCheck`, `getComboSuits`, `getAbilityBySuit`, `ALL_SUITS`, `SUIT_TO_ABILITY` をエクスポート |
| `scripts/flow/tnx-check-flow.mjs` | フロー管理シングルトン（`TnxCheckFlow` static class）|
| `scripts/app/tnx-check-dialog.mjs` | `TnxCheckDialog`（ApplicationV2）— コンテキスト表示のみ |
| `templates/dialog/check-dialog.hbs` | ダイアログ本体（スート表示・山札から判定ボタン）|
| `templates/chat/check-result.hbs` | 判定結果チャットカード |

### `CheckContext` typedef

```javascript
/**
 * @typedef {object} CheckContext
 * @property {"skillCheck"|"controlCheck"|"abilityCheck"} type
 * @property {string}        actorId          - 判定を行うキャスト Actor ID
 * @property {string[]}      skillIds         - 使用技能 Item ID（能力値判定は空 []）
 * @property {string}        skillLabel       - 表示用技能名 "〈電脳〉+〈ハッキング〉" 等
 * @property {string[]}      validSuits       - 使用可能スート ["spade","heart"] 等
 * @property {number|null}   targetValue      - 目標値（未決定は null）
 * @property {number}        bountyAvailable  - 使用可能報酬点（0 のとき報酬点ダイアログをスキップ）
 * @property {string|null}   requestMessageId - RL 要求 ChatMessage ID（自発判定は null）
 */
```

### `TnxCheckFlow` 公開 API

```javascript
// 判定状態の確認
TnxCheckFlow.isPending     // boolean: 判定進行中か
TnxCheckFlow.context       // CheckContext | null
TnxCheckFlow.trumpMode     // boolean: 切り札モード中か

// 起動・キャンセル
await TnxCheckFlow.open(context)   // 判定開始。ダイアログ + HUD を更新
TnxCheckFlow.cancel()             // 判定中止。ダイアログ閉じ、HUD リフレッシュ
TnxCheckFlow.toggleTrumpMode()    // 切り札モード切替

// 実行（HUD から呼ぶ）
await TnxCheckFlow.executeFromHand(cardId)  // 手札カードをクリック
await TnxCheckFlow.executeFromDeck()        // 山札から判定

// 内部注入（tnx.mjs の init で設定）
TnxCheckFlow.dialogClass = TnxCheckDialog
```

### 判定起動のエントリーポイント一覧

| 起動元 | 呼出し方 | 引数の注意点 |
|---|---|---|
| キャストシート 技能行クリック | `_onStartSkillCheck` → `open()` | 用途（check タイプ）を解決し、`baseSkillRef` からベース技能を決定。`skillRefs` + 親技能自動追加でコンボを構成。`bountyAvailable` は **ベース技能** の `usesBounty` で判定 |
| キャストシート 能力値クリック | `_onStartAbilityCheck` → `open()` | `abilityCheck` 型。`validSuits` は1スートのみ |
| キャストシート 制御値クリック | `_onStartControlCheck` → `open()` | `controlCheck` 型。`bountyAvailable: 0` 固定 |
| HUD 情報項目の判定ボタン | `startInfoGatheringCheck()`（`info-gathering.mjs`） | `game.user.character` をアクターとして使用。応じ方は指定への応答ダイアログで選ぶ |
| RL 要求チャット「判定する」 | `TnxRlRequestApp.onDoCheck()` → `open()` | identificationKey でキャラ上の技能を解決。技能未所持なら早期 return |

### `_onStartSkillCheck` のコンボ解決フロー

1. 技能行クリック → 技能アイテムの `check` タイプ用途を取得（複数なら選択ダイアログ）
2. `selectedUsage.baseSkillRef.itemId` からベース技能を解決（空の場合は親技能 ID にフォールバック）
3. `selectedUsage.skillRefs` からコンボ技能を収集
4. 用途所持技能（親）がベース技能と異なる場合はコンボに自動追加（非アクション技能からの起動）
5. 全技能スートの積集合で `validSuits` を計算 → `TnxCheckFlow.open()` へ渡す

---

## RL 判定要求フロー

### 概要

GM がシーンコントロールの「判定要求」ボタンからダイアログを開き、対象 PL に判定を要求する機能。

**ファイル構成:**

| ファイル | 役割 |
|---|---|
| `scripts/app/tnx-rl-request-app.mjs` | `TnxRlRequestApp` — ダイアログ本体・送信処理・判定実行ハンドラ |
| `templates/app/rl-request-app.hbs` | 判定要求ダイアログ UI |
| `templates/chat/check-request.hbs` | 判定要求チャットカード（静的 HTML）|
| `scripts/core/register-document-hooks.mjs` | `getSceneControlButtons` フック（判定要求ボタン） |
| `scripts/tnx.mjs` | `renderChatMessageHTML` フック（表にして一括登録） |

### フロー詳細

```
1. GM がシーンコントロール → トークングループ → 「判定要求」ボタンをクリック
   → TnxRlRequestApp.render(true)

2. ダイアログで入力:
   - 判定種別: skillCheck / abilityCheck / controlCheck
   - 技能: 一般技能コンペンディウムの identificationKey から選択、または「その他」(自由入力 + スート手動選択)。
     プルダウンは**分類グループ(optgroup)×正規ソート順**＝シートの技能リストと同じ並び
     (無条件取得技能→製作→芸術→操縦→社会→コネ)
   - 能力値: abilityCheck/controlCheck 時は理性/感情/生命/外界を選択
   - 目標値: number-input-spinner + 非公開フラグ(targetValueHidden)
   - 説明文: textarea (省略可)
   - 対象アクター: ワールドのキャストのチェックボックス(
     接続状況・キャラクター割り当てに依存しない)

3. 送信 → TnxRlRequestApp._onSubmit():
   - skillLabel, validSuits, targetValue, targets を組み立てる
   - ChatMessage.create({ content, flags.checkRequest: {...} })

4. 全クライアントが ChatMessage を受信 → renderChatMessage フック:
   - targetValueHidden かつ非 GM → 目標値を「（非公開）」表示
   - 対象アクターの**所有者権限を持つユーザー**(isOwner=GM 含む) → 「判定する」ボタンを注入
   - それ以外 → 「待機中…」を注入
   - results[actorId] が存在する場合 → 結果を注入（ボタンを置き換え）

5. PL が「判定する」クリック → TnxRlRequestApp.onDoCheck(flagData, actorId, messageId):
   - skillCheck + identificationKey: 応答ダイアログ(_promptSkillUse)は二段階
     - 第1段: 「〈指定技能〉で判定」/「代用判定」/「キャンセル」
     - 第2段(「〈指定技能〉で判定」時): **用途名のプルダウン**(_promptUsageChoice)。中身は
       指定技能自身の用途+コンボ候補(指定技能を参加技能に含む他アイテムの用途・
       enumerateRequestComboCandidates・識別キー照合)の統合(buildRequestUsageChoices)で、
       **どちらも「判定」タイプ限定**(判定タイプ内でも固定値・NPC取得・
       バフ宣言フラグは要求カードに結果を返せないため除外)。**1件なら第2段を出さず自動起動**・
       0件は警告して中止。選択で _activateItemCheck へ用途 ID 直接指定
       (消費・判定ボーナス・適用効果は共通前段で解決)
     - 代用判定: 別技能+手動修正(可否・ペナルティの裁定は卓)。未所持時はこれのみ提示
   - abilityCheck: bountyAvailable = actorBounty（全技能で報酬点使用可）
   - controlCheck: bountyAvailable = 0
   - skillCheck + その他: bountyAvailable = 0, validSuits = flagSuits → TnxCheckFlow.open を直接開く

6. 判定完了 → TnxSocketHandler → message.update(flags.results) → renderChatMessage 再発火 → 結果表示
```

### ChatMessage フラグ構造

```javascript
// flags["tokyo-nova-axleration"].checkRequest
{
    checkType:      "skillCheck" | "abilityCheck" | "controlCheck",
    identificationKey: string | null,    // 技能識別キー（その他・能力値判定時は null）
    skillLabel:        string,            // 表示用名称
    validSuits:        string[],          // skillCheck(識別キーあり) は []（PL 側で解決）
    targetValue:       number | null,
    targetValueHidden: boolean,
    description:       string,
    targets: [{ actorId, actorName }],  // ボタンは所有者権限で判定するため userId/userName は持たない
    results: {
        [actorId]: {
            achievement: number | null,
            success:     boolean | null,  // null = 目標値なし
            fumble:      boolean,
            cardValue:   number,
            controlVal:  number | null,   // controlCheck のみ
        }
    },
    status: "pending" | "closed",
}
```

### 設計上の注意点

- `identificationKey` が空の場合（その他）: PL の技能アイテムを検索しない。RL が指定したスートを使用。
- `validSuits: []`（識別キーあり）の場合: `onDoCheck` 内で `getComboSuits()` により PL 自身の技能から解決する。
- `renderChatMessageHTML` は ChatMessage の更新ごとに再発火するため、results が追記された時点で自動的にボタン→結果に切り替わる。
- 目標値が `null` の場合はチャットカードに「—」表示。成否判定はスキップ（達成値のみ表示）。

### number-input-spinner ダイアログ実装パターン

数値入力を含むダイアログは必ず `number-input-spinner` を使う。`DialogV2.prompt` ではなく `DialogV2.wait` を使い `actions` で +/- を制御する:

```javascript
const spinnerContent = await foundry.applications.handlebars.renderTemplate(
    "systems/tokyo-nova-axleration/templates/dialog/amount-input-dialog.hbs",
    { label: "ラベル", initialValue: 0, min: 0, max: MAX },
);
const result = await foundry.applications.api.DialogV2.wait({
    window:   { title: "タイトル" },
    classes:  ["tokyo-nova", "tnx-amount-dialog"],
    position: { width: 480 },
    content:  `<p>説明文</p>${spinnerContent}`,
    actions: {
        decrement: (_event, target) => target.closest(".number-input-spinner")?.querySelector("input[type='number']")?.stepDown(),
        increment: (_event, target) => target.closest(".number-input-spinner")?.querySelector("input[type='number']")?.stepUp(),
    },
    buttons: [
        {
            action: "ok", icon: "fas fa-check", label: "確定", default: true,
            callback: (_event, _button, dialog) => parseInt(dialog.element.querySelector("[name=amount]")?.value) || 0,
        },
        { action: "cancel", icon: "fas fa-times", label: "キャンセル", callback: () => 0 },
    ],
    close: () => 0,
});
```

`amount-input-dialog.hbs` の input は `name="amount"` 固定。`min: 0` を指定すれば `stepDown()` が自動でクランプする。

### HUD 達成値プレビュー

HUD カードホバー時に `card.preview` バッジを表示（`templates/hud/hud.hbs`、`.card-preview-value` CSS）。

- **スート一致**: `getCardCheckValue(card.value) + getAbilityBySuit(suit, abilitiesCtx)` を表示
- **スート不一致**: `"0"` を赤背景で表示
- **Joker**: `"?"` を表示（宣言前のため不明）
- **A**: `null`（ダイアログ選択後に確定するため表示なし）
- **報酬点は含まない**（カード選択後に入力するため）。プレビューは暫定値であることを前提とした設計。

## 参照

- [Card_Operations.md](Card_Operations.md) — 物理的なカード移動処理
- [Usage_System.md](Usage_System.md) — usage テンプレート
- [Check_Rules.md](../Game_Rules/Check_Rules.md) — ゲームルール正本
- [Bounty_Points.md](../Game_Rules/Bounty_Points.md) — 報酬点・usesBounty フィールド詳細

## 指定技能への応答

判定要求・情報収集判定・登場判定など「指定技能」を持つ判定に**どう応じるか**の決定は一段であり、選択肢は**縦積みボタンのダイアログ1回**で選び切る。選択肢は**4系統**。

1. **指定技能そのもの** — 所持していれば選べる。**未所持はグレーアウト＋クリック不能**で存在だけ見せる（指定の全体像は保つ）。
2. **代用技能**（`substituteTarget`・恒常の同一性宣言） — 代用元が指定に含まれる所持技能。「どんな場面でもその技能としてふるまえる」の定義から**当然選択肢に並ぶ**。ペナルティなしの正規選択肢。辞典では〈友人手帳〉〈身体記憶〉〈製品知識〉〈ユニバーサルドローン〉〈写し技〉〈イレギュラーズ〉（一般技能）・〈メカニック〉（〈製作〉）・〈マルチドライバー〉（〈操縦〉。別の種類のヴィークルでの移動・離脱・ドッジも行えるようになる。[Outfits.md](../Game_Rules/Outfits.md)「対応する操縦」）。
3. **指定充足宣言**（`designationStandIn`） — 「特定種別の判定で、条件を満たす指定技能として扱える」効果の構造表現（例:「あらゆる業界社会による情報収集判定として扱える」）。判定種別は**情報収集・登場の2種**（enum は拡張可能）。条件は「指定を問わない」「あらゆる社会」「あらゆる社会（日本を除く）」社会の下位区分（国家/都市/業界/団体）「あらゆるコネ」。
   - **設定する場所**: スタイル技能のシートの「設定」タブ →「他の技能との関係」→「指定技能として扱う」。「情報収集判定」「登場判定」のチェックと条件を1行に並べ、「＋」で行を足す。
   - **表すもの**: 指定されていなくても使える技能（〈ヴィジョナリー〉「〈ヴィジョナリー〉の判定で登場判定を行なう」＝登場判定・指定を問わない）と、特定の種類の指定技能の代わりに使える技能（〈千里眼〉「あらゆる業界社会による判定として扱う」＝情報収集判定・業界社会）。「組み合わせて行なう登場判定の達成値に＋」（〈スクランブル〉など）や「登場判定と組み合わせて使用する」（〈薄影〉〈みかじめ〉）は、組み合わせるだけなのでチェックを入れない。
   - **「判定」の用途が要る**: 選択肢で選ぶと、その技能の「判定」の用途で判定が始まる。「技能：〈社会：アストラル〉」のように組み合わせて使う技能（〈千里眼〉）も、用途はスタイル技能の側に置き、元の技能が〈社会：アストラル〉になる。一般技能の側には置かない。用途が無いと、情報収集判定は始められず、登場判定は解説のカードが出るだけになる。
   - **辞典に入れたもの（21件）**: 情報収集・業界社会＝〈千里眼〉〈壁に耳あり〉〈拾い聞き〉〈企業の網〉〈情報屋〉〈影の支配者〉、情報収集・あらゆる社会＝〈フロム①：フューチャー〉〈風の噂〉、登場・指定を問わない＝〈ヴィジョナリー〉〈パルクール〉〈ワンダラー〉〈裏読み〉〈レスキューコール〉〈影踏み〉〈単独行動〉〈バックステージパス〉〈送迎車〉〈ホームストリート〉〈観測霊〉、両方＝〈隠れバディ〉（日本を除くあらゆる社会）〈メニーフレンズ〉（あらゆるコネ）。
   - **代用技能とは別系統**: 代用技能は組み合わせを前提としたメカニクスだが、指定充足は特定種別の判定限定で、その判定で指定された技能のうち条件を満たすものとして扱えるだけ（技能の効果なので RL の許可などの逐次裁定は要らない）。指定の判定でも代用元の技能として組み合わせられるわけではない。同一性を与えず、**組み合わせ機構からは一切参照されない**。
4. **代用判定** — 常設の明示的選択肢。**代用判定は、選んだ技能の代用として行うのではなく、指定技能の代用として行うもの**。代用の対象は指定の束（例: 代用（指定技能）〈社会：ストリート、企業、真教〉）であり、目標値の異なる行が複数ある文脈（情報項目）では**行（目標値）ごと**に並ぶ。

- 技能を選んだ後の用途/コンボ候補の解決（1件は自動）。
- **登場判定は例外**: 指定は候補の提示であって制限ではない（全技能を選べる）ため、ダイアログは全技能のプルダウン＋ゴースト選択を使う。代用技能・指定充足はシーン指定/社会・コネの**候補グループへの合流**で効かせる。
- 実装: 選択肢の組み立ては `rules/designation-response.mjs`（純）・ダイアログと解決は `designation-response.mjs`。消費点はここ1箇所。

### 社会技能の下位区分

指定充足の条件「業界社会」等を照合するため、**社会技能の下位区分（国家/都市/業界/団体）をデータに持つ**（`generalSkill.societyClass`・辞典側で設定・未設定=「あらゆる社会」にのみ合致）。団体社会がほぼ無限に増えうるため、対象を列挙で代替することはしない。あわせて固有名詞技能の**区分**（社会/製作/操縦/芸術/コネ）を明示フィールド化（`onomasticType`・読みはフィールド優先・空はプレフィックス導出=既存データ無移行）し、シートは固有名詞技能のとき**名前欄の左に区分プレフィックス（「社会：」等）を自動表示**して固有名詞部分だけを入力させる（保存形はフル名のまま）。
