# コンディション（BS・戦闘不能）の ActiveEffect 表現

> **表記規約**: **戦闘不能のタグは必ず ［］ でくくって表示する**——［完全死亡］［精神崩壊］［抹殺］［気絶］［失神］［仮死］［昏睡］［行動不可］［支配］。ルールブックの表記に合わせる。BS と負傷（ダメージそのもの）は名前のまま（文中では 「」 でくくる既存の書式）。**実装は `conditions.mjs` の `conditionDisplayName(kind, {quote})` が単一の出どころ**で、状態を名前で出す箇所（カード・付与した効果の名前・`CONFIG.statusEffects`・用途シートの選択肢・回復候補・チャート本文・選択ダイアログ）は必ずこれを通す。

ダメージや技能で付与される**状態（condition）**を ActiveEffect として表現するモデル。バッドステータス（[Bad_Status.md](../Game_Rules/Bad_Status.md)）と戦闘不能ダメージ状態（[Damage_Rules.md](../Game_Rules/Damage_Rules.md) §戦闘不能ダメージ）を同一モデルで扱う。AE 適用の土台は [Active_Effects.md](Active_Effects.md)（v2）。

> 付与 UI は Foundry 標準のステータスエフェクト（`CONFIG.statusEffects` / トークン HUD）。

---

## 0. 大原則（condition は自己完結する実体）

D&D と違い TNX の BS は**効果が一意固定でなく、効果値がインスタンスごとに可変**（邪毒n・衰弱-n・電子妨害n・重圧の対象能力値・萎縮/憎悪の対象…）。よって「定義が効果を固定所有するレジストリ」では不足。一方、効果値を**汎用の変更（changes）タブ**で設定すると、アイテムバフと区別がつかず condition の意味が失われる。

このため condition は次の二層で表す。**設定はすべて condition 自身に閉じる**。

| 層 | 中身 | 置き場所 |
|---|---|---|
| **同一性** | status id / `conditionKind` / 回復トリガ / 除去可否 / 「BS扱い」 | condition 定義（貼付で確定） |
| **効果値（可変）** | -n / 強度 n / 対象 ability・UUID 等 | **condition 専用フラグ**（詳細タブで設定） |

- **condition は汎用 changes タブを使わない。** 効果値は**詳細タブの condition 専用フィールド**（重複可と同じ場所）または貼付時ダイアログで設定し、`flags.tokyo-nova-axleration` に保持する。
- **効果はコードが `conditionKind` ＋効果値フラグを読んで適用**する（changes 経由でない）。これにより condition（status＋値フィールド）が**設定の唯一の出所**となり、手打ち changes で replicate できず、アイテムバフ（v2・changes 手打ち）と完全に住み分く。
- **アイテムバフ（v2）と condition は別系統**:
  - アイテムバフ … 変更タブで `key+mode+value` を手打ち（自由・Active_Effects v2）。
  - condition … status で貼り、詳細タブの専用欄で効果値を設定、適用はコード（kind 駆動）。
- 重複は既存の重複可フラグ（`stackable`）。**重複明記の BS のみ true**。非重複は最大採用（強度違いは最大 n）。1つの効果から1回の判定が受ける修正は1回分（「重複可」の規則は [Active_Effects.md](Active_Effects.md)「条件・評価・重複・持続」）。
- 効果文はルール本文を焼き込まず**ユーザー入力**（AE の description を流用。→ [Project_Overview](../../02_System/Project_Overview.md)「著作権・ライセンス」）。

## 1. condition のフラグ・スキーマ（`flags.tokyo-nova-axleration`）

既存の `effectId` / `stackable` に加える:

- `conditionKind`（string）… condition の種別。コードの適用分岐・回復・表示・除去判定の鍵。
- `magnitude`（number）… 可変の効果量（酩酊 2/5・衰弱 n・邪毒 n・電子妨害 n 等）。kind ごとに意味づけ。
- `targetAbility`（"reason"|"passion"|"life"|"mundane"）… 重圧の対象能力値。
- `targetUuid`（string）… 萎縮/憎悪の対象キャラ。用途のカードから付けたときは、書いていなければ付けた人（使用者）が入る（自分に付けたときは入れない。`applyConditionGrantContext`）。ほかのキャラクターを対象にするとき（偏向報道）は、付いたあとで変える。
- `targetMode`（"include"|"exclude"）… 対象を含む時/含まない時に -5（萎縮=include / 憎悪=exclude）。
- `durationUnit`（enum）… 回復トリガ（mainProcessStart / mainProcessEnd / cleanup / sceneEnd / cutEnd / treated / actEnd 等）。フラグ保持のみで、発火は別の仕組みが担う。

status id（`CONFIG.statusEffects`）が condition の一意性を担い、`conditionKind` がコード分岐を担う（同義になる想定でよいが、id は Foundry 連携・kind は適用ロジックの鍵として分ける）。

## 2. 詳細タブ UI（condition 専用フィールド）

`renderActiveEffectConfig` フック（重複可チェックボックスと同じ）で、AE が condition（`conditionKind` を持つ）のとき詳細タブに kind 別フィールドを出す:

- 数値修正型（酩酊・衰弱）: 「効果量」欄（`magnitude`）
- 強度型（邪毒・電子妨害）: 「強度 n」欄（`magnitude`）
- 重圧: 能力値ドロップダウン（`targetAbility`）
- 萎縮・憎悪: 対象選択（`targetUuid` ＋ `targetMode` は kind で固定）
- 共通: 回復トリガ（`durationUnit`）／重複可（`stackable`）

## 3. 効果分類（4型）と適用ロジック

適用はアイテムバフと同じ**2注入点**（[Active_Effects.md](Active_Effects.md) §1）に condition 用コードを追加する。

### ① 数値修正型 — コードが派生値／判定に加算
酩酊・衰弱。`conditionKind`＋`magnitude` を読み、対象へ -magnitude。
- 酩酊(小/大) = 全（上方）判定の達成値 -magnitude ＋ 全制御値 -magnitude。
- 衰弱(-n) = 全制御値 -magnitude。
- 制御判定への達成値ペナルティは無し（論点1: 上方判定のみ）。

### ② 行動制限型 — kind による遮断（数値でない）
恐慌・重圧・捕縛・気絶/失神/仮死/昏睡。消費側が active condition を見て遮断/警告。
- 重圧 = `targetAbility` を使う上方判定を不可（スート→能力値一致の技能判定＋能力値判定。制御は可）。判定時にブロックする。
- 捕縛 = 指定武器で攻撃不可。**対象武器の指定機構**＝効果設定シート詳細タブの `対象武器` プルダウン（対象アクターの `type:"weapon"` アイテム＋**生身**）。保持は **`targetWeapon`＝アイテム ID・空=生身**（攻撃の「攻撃で使用」`attackItemId` と同型）。

### ③ 計算型 — kind＋強度をコードが算出（`computeJammingPenalty`）
電子妨害n。**準備中(`isPrepared`)**のアウトフィットを `category∈{武器・アーマーギア・サイバーウェア・トロン・サイコアプリ}` かつ電制(hack)≤`magnitude` で数え（上限10）、全（上方）判定にマイナス。
- **−10**: 電制≤n の **全身義体(`fullCyborg`)・ヴィークル**を準備、または該当**タップ(`tap`)で `isGhost` 登場中**。
- **ウェット**（準備中アウトフィットに**ウェットの識別キー** `WET_IDENT_KEY` あり）かつ該当1個以上 → **−1**。ウェットは専用フィールドでなく **「ウェット」アウトフィットを識別キーで検出**（新フィールド不要）。実キーは **`wet`**（辞典の値）。以前の `background_wet` もウェットとして扱う。
- 強度違いは最大 n（非重複）。

### ④ 継続ダメージ型 — kind＋強度
邪毒n。`magnitude=n` を保持。クリンナップごとに山札1枚＋n の肉体ダメージを受ける。クリンナップの境界処理（`scripts/session/time-boundary.mjs`）が受付カードを出し、受けたキャラクターの操作者か RL がボタンで引く（カードは自動で引かない）。

### 条件付き攻撃判定デバフ（萎縮・憎悪）
攻撃判定時（〈白兵〉〈射撃〉〈心理〉〈圧力〉を識別キーで検出）に `game.user.targets` を読み、`targetUuid` と照合して達成値 -5（`targetMode`）。戦闘に依存しない。

## 4. BS 一覧の kind 割り当て

| BS | 型 | 効果値フラグ | 重複 |
|---|---|---|---|
| 恐慌 | ② | （なし） | 非 |
| 邪毒 | ④ | magnitude=n | 非（最大n） |
| 重圧 | ② | targetAbility | 非 |
| 衰弱 / 衰弱(-n) | ① | magnitude=n（全制御値 -n） | **重複** |
| 捕縛 | ② | 対象武器（`targetWeapon`＝アイテムID・空=生身） | **武器ごと** |
| 酩酊(小/大) | ① | magnitude=2/5 | 小大別・**重複** |
| 萎縮 | ①+対象 | targetUuid・targetMode=include | **対象ごと** |
| 憎悪 | ①+対象 | targetUuid・targetMode=exclude | 対象ごと存在・ペナルティ非重複 |
| 電子妨害 | ③ | magnitude=n | 非（n違いも非重複） |

## 5. 戦闘不能ダメージ状態

| 状態 | 型 | 効果 | 回復（発火は15/13） |
|---|---|---|---|
| 気絶 / 失神 | ② | メインプロセス不可（移行判定も） | カット進行終了 |
| 仮死 / 昏睡 | ②＋終端予約 | メインプロセス不可＋「シーン終了までに未治療→完全死亡」 | 治療(目標値20)→2シーン後 |
| 完全死亡 / 精神崩壊 / 抹殺(社会) | 終端マーカー | キャラロスト（社会はセッション終了後） | 原則不可（神業等） |

「この効果は BS として扱う」スタイル技能効果も `conditionKind` を持たせ、BS 解除で解除可能にする。

### 回復モデル

回復は **受動（時間の境界で回復・失効）と能動（マイナー/メジャーの放棄などの行動を支払う）の両方**で行う。受動の回復は時間の境界の処理（`scripts/session/time-boundary.mjs`・`scripts/rules/time-boundary.mjs`）が、能動の回復はキャラクターシートの状態タブの BS カード（`TnxCharacterSheetBase`）が行う。

## 6. 5論点の解釈

1. `check`系の「あらゆる判定」は**上方判定のみ**。制御判定は「制御判定」を指定した効果のみ対象。
2. 重圧 = 指定能力値を使う判定が不可（そのままの意味。制御は可）。
3. 萎縮/憎悪 = 対象 UUID ＋ `game.user.targets` 照合で完結する（戦闘に依存しない）。
4. 重複明記なしの BS は全て非重複。強度違いは最大 n。
5. 効果値は **condition 自身の専用フィールド**で設定（汎用 changes でなく）。付与 UI は既存ステータスエフェクト。

## 7. 実装範囲と他機構との分担

**実装範囲**: condition フラグスキーマ＋詳細タブ UI（kind 別効果値）／kind 別適用（①数値・②重圧捕縛の遮断・③電子妨害算出・萎縮憎悪の対象照合）／11 BS＋戦闘不能の `CONFIG.statusEffects` 定義・kind 割り当て／持続単位フラグ（基盤のみ）／効果文ユーザー入力。

**他機構が担うもの**: ダメージ算出本体・チャート参照→付与トリガ（ダメージ判定）／邪毒・恐慌・メインプロセス不可の発火（カット進行）／回復タイミングの発火・仮死昏睡の死亡確定（時間管理）。

## 8. カード決定型 BS のドロー機構

効果が**カードを引いて決まる** BS のドロー機構。`flow/condition-resolution.mjs`（山札ドロー・チャット受付）／`rules/condition-resolution.mjs`（純ロジック）に実装。

**実装範囲**: 状態カスケード（`inflicts`→別状態を status のみ・hideFromList で自動付与・多重防止・循環なし）／ダメージ由来 AE のリスト非表示（`effects-sheet-mixin` 除外・技能由来は表示）／衰弱・重圧のカードドロー（BS受付チャット→山札ドロー→スート→対象能力値・N◎VA値→magnitude、ジョーカーはダイアログで引き直し/ワイルドカード、ドロー主体=衰弱RL/重圧受けたキャラ。**トークン右クリック「ステータス効果の設定」からの付与もバッジのみ**（CONFIG.statusEffects の flags に hideFromList を追加＝ダメージ適用と同様、シートのアクティブエフェクト一覧に行を出さない）。**受付チャットは全体公開**（**個人送信チャットは判定要求の任意選択以外に存在させない**）。ドローは `discard.draw(deck)` で行い、表向き化して再取得する。スートは純関数 `normalizeSuit`（tnx-check-engine）で正規化する（Foundry 標準デッキは複数形 "spades" 等）。判定フローと共用。実ジョーカー（suit=joker または value=99）だけが引き直し・指定を選べる。山札・捨て札の不足、ドロー失敗、不正なデータでは通知して効果決定を保留する。邪毒も共通）／controlNegate（制御判定で無効/降格。判定要求カード標準機構＋通常の制御判定フロー・完了継続で結果適用）／`applyDamageChartResult`（ダメージ値→負傷状態の付与入口）／純粋ロジックは単体テスト（conditionNeedsDraw/drawResultFlags/negateOutcome）。

**他機構が担うもの**: ダメージ算出本体（カード＋攻撃力−軽減）→ダメージ判定 ／ block 系（恐慌=リアクション・気絶=メインプロセス・捕縛=攻撃武器・狼狽=ムーブ/メジャー）の発火→カット進行 ／ 萎縮憎悪の発火→ダメージ判定 ／ 邪毒・回復タイミング→カット進行・時間管理。

### 対象 BS（正本 Bad_Status.md に照合）
- **衰弱（数字なし）**: 「受ける際に RL が山札1枚を引き、対応スートの制御値をカードの数字分減少」→ スート＝対象能力値（その1つの制御値）、数字＝`magnitude`。
- **重圧（能力値指定なし）**: 「能力値指定がない場合は…山札1枚を引き、そのスートに対応する能力値に重圧」→ スート＝対象能力値のみ（数字なし）。能力値が**指定される**場合は引かず手動指定（現状の abilityField 維持）。
- **除外**: 邪毒のクリンナップ毎ドローは**効果決定でなく継続ダメージの発火**＝カット進行（別系統）。衰弱(-数字)/萎縮/憎悪/電子妨害は引かない。

### 仕様
- **数値**: N◎VA 値（絵札=10・A=11）で**統一・例外なし**（`getCardCheckValue` と同一）。
- **ドロー主体は BS で異なる**: **重圧＝受けたキャラクター（プレイヤー）**、**衰弱＝RL（GM）** が引く。
- **自動ドローしない**。付与時に**「BS受付状態」**（判定の pending と同様の待機状態）へ入り、適切な主体がドローして確定する。発火タイミングは付与時。
- **ジョーカー**: 明記なし。ダイアログで (a) 引き直し / (b) 引いた本人がワイルドカードとして**スート＋数字を任意決定**、のいずれかを選べるようにする。
- **山札が空**のケースは考慮しない。
- ドローしたカードは**捨て札へ**（消費）。結果は `flags.tokyo-nova-axleration.conditions[<kind>]`（targetAbility ＋ 衰弱は magnitude）へ書き込み、**チャットに記録**（例「衰弱: ♥7 → 生命の制御値 −7」）。
- **効果決定カードは1枚に一本化**: 「山札を引く」ボタンのカードと結果のカードを分けず、同一カードの状態領域を `conditionDraw` フラグからライブ描画する（未解決=ボタン／解決後=引いたカード+効果表示に置換。checkRequest・攻撃カードと同型）。結果には引いたカード（スート・数字・ワイルドカード指定）も明示。フラグ更新は非作者なら GM へ委譲（`applyMessagePatch`=自スコープフラグ限定の汎用パッチ委譲）。

### 実装メモ（既存インフラ）
- 山札/捨て札: `TnxActionHandler.getActiveDeck()` / `getActiveDiscardPile()`。スート→能力値: `SUIT_TO_ABILITY`。数値: `getCardCheckValue`。
- 「BS受付状態」は判定の pending（`TnxCheckFlow.context`・HUD 表示・RL 要求フロー）と同型を流用しうる。主体振り分け（プレイヤー/GM）は RL 要求フローと同様。

## 参照

- [Active_Effects.md](Active_Effects.md)（v2 適用モデル）
- [Bad_Status.md](../Game_Rules/Bad_Status.md) / [Damage_Rules.md](../Game_Rules/Damage_Rules.md)
- [Time_Management.md](../Game_Rules/Time_Management.md)（回復タイミングの時間単位）


## 特殊タグ［支配］（dominated）

- **支配されたキャラクターは RL 操作になる**。タグは type なしのマーカー（行動ブロック・ロスト処理なし・戦闘不能グループ・非重複）。
- 付与＝攻撃した側のダメージで付く状態の置き換え・追加（チャート適用時・`applyDamageTagMods`）。組み合わせた攻撃に働く分は、技能の「ダメージ修正」の式の上書き（`@override.damage.dealtReplaceTag.stupor(dominated)` など）、神業に働く分は、いつも働く効果で書く（昏睡・精神崩壊→支配、抹殺に支配を足す）。「変更できる」もの（〈急所外し〉・不殺＝［仮死］［完全死亡］を［気絶］に）は `dealtReplaceTagOption` で書き、「ダメージ適用」の画面の「ダメージを変える」で選んだときだけ変わる。負傷由来の付与だけが対象で、手動で付けた状態には効かない。
- 解除: 上書き由来＝［昏睡］と同じ（治療目標値 20・`replacedFrom` が根拠・treatment-flow が参照）。追加由来＝追加元チャートの治療/無効化で同時解除（woundSource 紐づき・目標値には関与しない）。
- 適用効果は、ダメージのカードの「効果」の欄のボタンで付ける（自動では付かない）。タグを変える効果は、ダメージを適用する前に付ける。
- 正本: [Damage_Rules.md](../Game_Rules/Damage_Rules.md)「特殊タグ［支配］」


## 回復・治療系スタイル技能（用途の回復設定）

BS・戦闘不能・負傷を除去する回復・治療系スタイル技能の表現。数も種類も多いため**用途の設定でフレキシブルに構成**する（AE キーではない＝回復は能動的な行動でありアイテムロール原則に乗せる。回復判定へのバフは既存の `check.*`/`check.all` がそのまま効く）。

- **回復できるもの**: 使用時に、対象が現在受けている状態と効果、［故障］［破壊］しているアウトフィットを一覧から選ぶ（チェックボックス・全選択あり）。用途の側に範囲・個数の設定は無い。どれを回復できるかは卓が判断する。システムが絞るのは神業由来の状態だけ（下記）。
- **受けたシーン（`flags.receivedScene`）**: 状態（コンディション）は生成時（`preCreateActiveEffect`・付与経路を問わず）に「どのアクトの何シーン目に受けたか」`{act: sessionState.actId, number: sessionState.sceneNumber}` を持つ。神業の治癒の「そのシーンで受けたものしか」（《腹心》《人命救助》《黄泉還り》）を卓が確かめるための記録で、回復の候補は絞らない。回復対象の選択では「（受けたシーン: <アクトの名前> / シーン<番号>）」と出す（アクトは ID でなく名前。見つからなければ番号だけ。`receivedSceneLabel`）。**付与したコピーは元の効果の刻印を引き継がない**: 用途で効果を付与するとき、元の効果（辞典や技能の上の定義）に刻まれた `receivedScene` を消してから作るので、付与先には付与した時点の場面が刻まれる。
- **神業由来の状態（`flags.fromMiracle`）**: 神業の用途から生じた状態・効果の印。**神業の治療でしか除去できない**（回復の候補列挙と治療メニュー起点の両方でゲート）。刻む側は神業版ダメージカードの適用（終端状態の直接付与・`applyDamageChartResult` の `extraFlags`）で、カスケード（`createActiveEffect` フックの inflicts）も供給元の印を引き継ぐ。
- **目標値**: 発動タブの目標値設定に**一本化**（回復専用の式欄は持たない＝目標値の入力先を二重化しない）。「解説参照」「その他」の自由記入欄の式が `@condition.magnitude`（選択した状態の強度・複数選択時は最大）・`@condition.woundValue`（負傷のダメージ値＝**治療対象のダメージのチャート値**・同）を参照できる（→ [Check_Rules](../Game_Rules/Check_Rules.md)「用途の目標値の扱い」）。チャート値は保存された `woundValue` フラグ優先・無ければ kind のチャート行番号から導出（`woundChartValue`＝トークントグル/手動付与の負傷はフラグを持たないため）。
- **フロー**: アイテムロール→対象解決（ターゲット1体・無ければ確認して自分）→**対象が現在受けている状態から回復対象を選択**→宣言用途＝消費適用して即除去／check 用途＝判定（`ctx.recovery` 完了継続・成功で除去・失敗はそのまま・目標値なしは達成値報告のみ＝適用は卓裁定）。
- **回復したことの提示**: 帰結だけの短いカードを**別に出さない**。その使用を表しているカードの帰結行に「〈対象〉の〈状態〉を回復した」と出す——神業（治癒・黄泉還り等）＝神業カード／宣言の治療＝アイテムの解説カード（他の宣言用途と同じ）／判定の治療＝判定結果カード（`stampCardOutcome`。→ [Templates.md](../UI/Templates.md)）。**失敗は帰結行を出さない**（判定結果カード自身が「失敗」と示すため）。状態名の表記は `conditionDisplayName(kind, {quote:true})` 一本＝戦闘不能だけ ［］・**負傷（ダメージ）は「」**（［］ でくくると戦闘不能と読み違えるため）。修理・改造も同じ機構（判定結果カードの帰結行）。
- **治療メニューとの一本化**: シートの状態クリック「治療」も本機構の用途起動に一本化（継続は `ctx.recovery` に統一）。入口 `treatment-flow.mjs` がクリックされた状態を**ダメージインスタンス（負傷＋紐づき戦闘不能/支配）**へ展開し（`resolveTreatmentKinds`）、**選んだ治療者**（操作可能なキャスト/ゲストから選択・既定=担当キャラ・1体なら即決。担当キャラ固定だと RL が複数ゲストを操作するとき破綻するため）の治療用途をすべて並べる（範囲で絞らない）。用途が無ければ「治療できる技能が無い」で中止、複数あれば用途を選ぶ。選んだ用途は prebound 文脈（患者・クリック状態）で recovery-flow へ合流する（対象解決・回復対象選択をスキップ）。目標値の分岐は用途の目標値で表す（→ [Damage_Rules](../Game_Rules/Damage_Rules.md)「治療の用途」）。
- **除去の意味論（既存規約の流用）**: BS＝その効果のみ（woundSource は辿らない＝BS を回復してもダメージは治療されない）。**戦闘不能＝元となる負傷（ダメージ）ごと治療する**（戦闘不能はダメージそのもの＝医療の治療と同じ扱い。孤立＝手動付与のみ単体除去）。負傷＝治療と同じ範囲（負傷＋紐づき戦闘不能＋非BS。BS は残る）。除去権限が無ければ treatmentApply ソケットで GM 委譲。
- **社会負傷の治療**は専用スタイル技能か神業のみ（〈医療〉不可）。治療メニューは社会負傷をブロックしない（卓が守る）。
- 実装: `recovery-flow.mjs`（フロー・候補の列挙 `listRecoverableEffects`）・`treatment-flow.mjs`（治療メニューの入口 `startTreatment`・`resolveTreatmentKinds`）・`rules/miracle.mjs`（神業由来のゲート `recoveryCandidateAllowed`）。再判定は失敗→成功の遷移でのみ除去を再実行（`rerunOnSuccessOnly`）。


## 効果の無視ゲート（「ダメージや BS の効果を受けない」）

まれに「特定の（あるいは全ての）ダメージや BS の**効果を受けない**」効果が存在する。これは**ダメージ・BS を防ぐ／消す機構ではない**——タグ・BS・負傷そのものは付与され**残る**（シートにバッヂも出る）。無視するのは、それらが与える**具体的な効果（数値ペナルティ・行動制限の両方）だけ**。

- **対象の宇宙＝自分が受けているコンディションの効果**。効果が数値（酩酊 −2／衰弱／邪毒／電子妨害／萎縮・憎悪 −5）でも行動制限（重圧の判定不可・恐慌のリアクション不可・捕縛の武器不可・狼狽のムーブ不可）でも区別しない（どれも「コンディションの効果」）。※「行動制限」は BS と別の分類ではない＝**重圧・恐慌・捕縛・狼狽も BS**。数値か制限かで軸を割らない。
- **指定の粒度（個別・グループ・全ての全域）**: 個別 BS ／ 全 BS ／ ダメージ由来（全・系統別）／ 全て。「全〈系統〉ダメージの効果を受けない」で無視されるのは**その系統のダメージから生じた効果一式**（負傷自身の数値効果＋付随した BS＋付随した戦闘不能）。ダメージ由来は各効果の `woundCategory`（負傷自身）／`woundSource` → 元負傷の `woundCategory` で辿る。
- **消費段階のゲート**（付与時ではない）: 効果を**読み取って適用する各消費点**で、無視対象の行を飛ばす。標準の値バフ／判定バフ／ダメージバフと違い「加算」でなく「除外」。コンディションの効果は各サブシステムに**異なる時点で着地する**（達成値＝判定時・制御値／部位＝派生値算出時・恐慌／捕縛／邪毒＝フェーズ13）ため**単一パイプラインには畳めない**（文脈依存の実行時効果があり、個別読みが妥当）。堅牢性は**正規アクセサ `getEffectiveConditions(actor)` を必ず経由**する規約で担保（各行に `effectIgnored` を付与・消費点追加時は grep 全数掃引＝`readFlag`／`AE_FLAG_PARAMS` と同じ）。存在自体（バッヂ・回復・治療・カスケード）は別途 `readConditions`／`actor.effects`（無視されても残る）。
- **表示**: 無視中の BS はバッヂを残しつつ取り消し線＋淡色、tooltip に供給元名（ignore を与えた効果名）。トークンのステータスアイコンは対象外。
- **手動オーバーライド（卓ツール）**: ルール由来の AE とは別に、RL／プレイヤーが**個別インスタンスの効果をその場で止める**。BS バッヂのコンテキストメニュー「効果を無視する／無視を解除する」で `flags…manuallyIgnored` をトグル（可否ゲートなし・いつでも）。`ignore.*` と同じ `effectIgnored` に合流し、消費側の抑止・取り消し線を共有（tooltip は「手動で無視中」）。位置づけは「手動ダメージ修正」など既存の"卓の最終裁定"ツールと同じ＝ゲームルールそのものではない。
- **達成値への修正だけを受けない効果は別のキー**: 本文が「影響（効果）を受けない」でなく「判定への修正を受けない」なら、`ignore.check.*` を使う（〈悪辣〉〈不屈の盾〉）。［BS：捕縛］で武器を使えないなどの、使えなくする効果は残る。
- AE キー（`ignore.all`／`ignore.bs`[`.<kind>`]／`ignore.damage`[`.<系統>`]）と実装詳細は [Active_Effects.md](Active_Effects.md)「通常AE：ダメージ・状態」。純関数 `ignoreRuleMatches`／`gatherIgnoreRules`／`getEffectiveConditions`（`conditions.mjs`・テスト付き）。


## 負傷そのものの直接効果（特定技能ペナルティ／使用不可／報酬点不可）

一部のダメージ（負傷）は BS へのカスケードではなく、**負傷そのもの**が効果を課す。この 7 負傷は inflicts/notes で表さない。効果は damage-chart の負傷 def に直接持たせ、`readConditions` の実効行から消費点が読む。

### 対象と効果（3メカニクス）

| 負傷 | ① 数値 −5 | ② 技能使用不可 | ③ 報酬点不可 | 持続 |
|---|---|---|---|---|
| 眼部損傷 phys-14 | 〈知覚=perception〉 | — | — | 治療まで |
| 口座凍結 soc-13 | — | 〈信用=stature〉固定 | ○ | 治療まで |
| 造反 soc-14 | — | 〈社会〉選択 | — | 治療まで |
| 人脈消失 soc-15 | — | 〈コネ〉選択 | — | 治療まで |
| 信用失墜 soc-6 | — | 〈信用=stature〉固定 | ○ | 次シーン（休眠） |
| スキャンダル soc-7 | — | 〈社会〉選択 | — | 次シーン（休眠） |
| 信頼喪失 soc-8 | — | 〈コネ〉選択 | — | 次シーン（休眠） |

- **「使用」＝判定**（組み合わせ参加技能も含む）。②は判定に参加する技能（ベース＋組み合わせ）の識別キーで照合。
- **使用不可は判定起動時にブロック**（警告のダイアログを出して判定を開かない。宣言の技能も同じく止める。重圧が「カードを消費できず完全ブロック」なのに合わせた完全ブロック）。照合は `gatherSkillUseWarnings`（重圧の能力値ブロック `getCheckBlock` とは別関数だが、起動ブロックの体裁は共通）。
- **技能の識別は識別キー**で行う（名前照合しない）。固定（知覚/信用）は def にキーをハードコード（判定ロジックの構造的最小限＝§4.1 許容）、選択（社会/コネ）は付与時にユーザーが選び `targetSkill`（識別キー）に確定。

### データ構造

- 負傷 def（`damage-chart.mjs`）: `skillPenalty:{skillKey,value}` ／ `skillBlock:{skillKey}` or `{category:"society"|"contact"}` ／ `bountyBlock:true` ／ `sceneDeferred:true`。
- condition インスタンスフラグ（`flags…conditions[<kind>]`）: `targetSkill`（選択結果の識別キー）・`pendingScene`（次シーン発火の休眠）。`readConditions` が両者を読む。

### 消費点（既存注入点を流用）

- ① `gatherConditionCheckSources`（達成値 −value・上方判定のみ・酩酊と同経路＝チャート内訳に自動表示）。ctx に参加技能識別キー `skillKeys`（`ctx.skillIds`→`identificationKey`）を渡す。
- ② `TnxCheckFlow.open` の `_activationBlockReason` が `gatherSkillUseWarnings` を参照し、該当すれば**警告のダイアログ＋起動中止（判定を開かない）**。
- ③ `hasBountyBlock`（`_onStartSkillCheck` の `bountyAvailable` を 0 に落とす＝消費ダイアログ自体をスキップ）。
- いずれも `active` かつ `!pendingScene`（休眠除外）。`effectIgnored`（無視ゲート）は入力側 `getEffectiveConditions` 経由で既に除外。

### 重圧の起動ブロック

重圧（対象能力値の上方判定不可）は、カードプレイ時（`_execute` の `getCheckBlock`）だけでなく**能力値判定の起動時にもブロックする**:

- **能力値判定**は起動時にブロック。`_activationBlockReason` が `type==="abilityCheck"` かつ対象能力値が重圧なら起動中止。さらにシートで**対象能力値をグレーアウト**し、押すと理由を警告のダイアログで知らせる（下記の共通ユーティリティ `applyTriggerDisable`）。制御判定トリガーは残す（重圧は制御可）。
- **技能判定**の重圧は、使うスート＝能力値が**カードで決まる**ためカードプレイ時（`_execute`）でブロック（起動時には確定できない）。
- **山札からの判定**。能力値や参加技能から禁止を確定できればドロー前に止める。技能判定のスートは通常どおり引いてから、必要な宣言・スート変更を反映して照合する。重圧で拒否された実カードは元の山札の位置へ戻り、判定はカード選択待ちに戻る。公開済みの札の情報は残る。

### 使用不可トリガーのグレーアウト（共通ユーティリティ）

「判定トリガーをグレーアウトする」機能を再利用可能な単体関数 `applyTriggerDisable(root, selector, evaluate, { keepAction })`（`scripts/ui/ui-trigger-disable.mjs`・テスト付き）に分離。`_onRender` から呼び、`evaluate` が無効化理由を返した要素に共通クラス `.tnx-trigger-disabled`（淡色・not-allowed）を付け、`check-trigger` を外す（tooltip に理由）。

**黙って使えなくしない**: 技能と能力値の判定トリガーは `keepAction: true` で `data-action` を残し、押せるままにする。押すと起動の照合で止まり、理由を警告のダイアログ（「使用できません」・`TnxCheckFlow.noticeBlocked`）で知らせる。判定の起動・判定ダイアログでの技能の追加・カードを出すときの止め方も、通知ではなくこのダイアログ。`keepAction` を付けない呼び出し（`data-action` を外してクリック不能にする）は、技能・アイテムを使う場面以外だけ（辞典の購入ボタン、使い方の設定画面で破壊できる分類の行が残り1つのときの削除）。

- **技能の使用不可**（造反/人脈消失/口座凍結 等の負傷）: `startSkillCheck` トリガーを、その技能の識別キーが `gatherSkillUseWarnings` に該当すればグレーアウト。複数テンプレート（tab-abilities×2・extra-sheet・tab-combat×3）に散在する技能トリガーを、レンダー後に一括処理（テンプレート個別条件を持たない）。
- **重圧の能力値**: `startAbilityCheck` トリガーを `getCheckBlock` でグレーアウト（能力値と技能で同じ関数を共有＝「能力値と同様」の見た目に統一）。
- 機能ブロックは `activateItemCheck`（用途を選ぶ前と、組み合わせが決まったあと。宣言もここで止まる）と `_activationBlockReason`（open）で担保（グレーアウトは視覚的予告）。

### 判定修正のマイナス表記

判定ボーナス／内訳の値は、負値（酩酊 −2・眼部損傷 −5 等）が `+-5` にならないよう Handlebars ヘルパー `signed`（負値は `-n`・0以上は `+n`）で表記する。`check-result.hbs` の合計・各内訳（`checkBonus`／各 source `value`）に適用。

### 選択（社会/コネ「ひとつ」）と休眠

- **選択タイミング＝付与時**。**付与経路を問わない `createActiveEffect` フック**（`promptWoundSkillSelection`・衰弱/重圧のドロー受付と同じ場所）で、対象の所持技能から該当プレフィックス（`society_`/`contact_`）の一般技能を候補にダイアログ提示 → `targetSkill`（識別キー）を `setFlag`。**付与ユーザー＝対象の所有者/GM**（フック `userId` 一致）の画面で選ぶ。候補ゼロは通知して選択なし（負傷自体は付与される）。
  - `applyDamageChartResult`（ダメージ適用経路のみ）ではなくフックに置くのは、トークンのステータス効果トグル等でも選択ダイアログを出すため。ドロー（衰弱/重圧）が経路を問わず出るのと同じ。
- **次シーンものは ignore と別方法で off**: 休眠 `pendingScene` は `readConditions` が **`def.sceneDeferred` から導出**（`sceneFired` が立つまで true）。付与時のフラグ設定に依存しない＝**付与経路を問わず自動で休眠**。消費点は `pendingScene` を除外＝発火まで効果 off。発火（シーン境界＝`sceneFired` を立てる）はシーン進行・時間管理が担う。`effectIgnored`（無視ゲート）とは別フラグ・別意味論（無視＝取り消し線／休眠＝未発火）。

### 他機構との関係

- 次シーン発火（`pendingScene` の解除）＝シーン進行・時間管理。
- 報酬点は技能判定と同時消費のみ（[Bounty_Points.md](../Game_Rules/Bounty_Points.md)）＝判定時ゲートで足りる（他経路なし）。
- 正本: [Damage_Rules.md](../Game_Rules/Damage_Rules.md) 各負傷。
