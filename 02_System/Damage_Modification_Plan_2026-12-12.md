# ダメージの修正（技能の欄・カードからの使用）実装計画

> **実装担当へ:** 進め方は superpowers:subagent-driven-development（推奨）か superpowers:executing-plans。各ステップはチェックボックス（`- [ ]`）で追う。

**目的:** ダメージを増減する技能（約80件・他人に使うもの33件を含む）を技能の「ダメージ修正」欄に記録し、ダメージのカードから誰でも使えるようにする。組み合わせた技能の修正は、判定の修正・攻撃のダメージ修正と同じく合算する。あわせて、チャットカードのボタンを「RL だけ」「誰でも」の2種にそろえ、判定の結果や対象の有無による出し分けをやめる。

**構成:** 技能のダメージ修正は、今ある攻撃用の欄（`damageBonusSelf`）を1つの欄にまとめて使う。どこで効くかは、その技能が加わった用途で決まる。

| 用途 | 効き方 |
|---|---|
| 攻撃 | 与えるダメージの修正（今と同じ） |
| ダメージのカードから使う判定・宣言 | そのダメージの修正 |
| リアクション | 成立したときの軽減 |

用途の本体の技能と組み合わせた技能は、それぞれ1行ずつ供給する。行は合算し、同じ式キーの重複は「重複可」でなければ不採用にする（`usage-skill-sync.mjs`・`formula-duplicates.mjs` の今の流儀）。

ダメージのカードの「技能を使う」ボタンから、次の順で進む。
1. 用途（組み合わせを含む）を選ぶ。
2. 対象を選ぶ。
3. 判定する（判定の完了継続 `damageModify`）。
4. 合算した値を、選んだ対象の行の修正（`targets[i].mods`）へ積む。

**技術:** Foundry VTT v14 システム（ES モジュール）・vitest・eslint。

**仕様:** 2026-12-12 の会話でユーザーが承認した推奨案と、その後の指示（下の「仕様」節に写す）。

## 仕様（承認済みの推奨案と、いただいた方針）

1. 技能に、増加と軽減をまとめて記録する「ダメージ修正」欄を設ける。中身は次のとおり。
   - 式。増加は正、軽減は負。`@card`・`@achievement` は、その技能を使った判定の値を指す。
   - 適用系統（肉体・精神・社会）。
   - 重複可。
   - 対象条件。
   - 「値を使うときに入力する」。
   - ［ダメージ軽減技能］／［ダメージ増加技能］の属性。

   リアクションの「ダメージ軽減」欄は、この欄にまとめる。
2. 組み合わせた技能のダメージ修正は合算して適用する。判定の修正・攻撃のダメージ修正と同じ規則にする（2026-12-12 ユーザー指示）。
3. ダメージのカードに、誰でも押せる「技能を使う」ボタンを1つ置く。押すと、次の順で進む。
   1. 押した人が操作しているキャラクターの用途を出す。リアクションの一覧と同じく、組み合わせも出す。
   2. 修正する対象を選ぶ。複数対象の攻撃では、ここで選ぶ。
   3. 判定または宣言をする。
   4. 合算した値を、その対象の修正行に積む。

   消費は使用時に確定する。
4. 自動化しない効果は、ルール文を残して、次のどれかで扱う。
   - 手動の修正。
   - シーンコントロールバーからの RL のダメージ。
   - メモ。

   対象は、適用を遅らせる・ダメージカードそのものを変える・装備で値が決まる、といった効果。
5. 辞典の対象技能に、判定・宣言の用途を作る（消費と自分の判定のため）。
6. 廃止済みの「ダメージを修正」用途の残骸コードと、wiki の古い記述を整理する。
7. ボタンは「RL だけが触れる」「誰でも触れる」の区別だけにする。キャラクターの種類（攻撃側・対象・リアクションする人）専用のボタンは、リアクションを含めて廃止する。
   - カードは押した人の手札か山札から出す。
   - 資源は押した人が操作しているキャラクターから払う。GM 権限の人は、選択中（トークンに黄色い枠が出ている）のキャラクター。
8. 方針や提案が辞典のデータと合わないとき、または再現しきれないときは、辞典を根拠に反論する。
9. ボタン・入口は、判定の結果（命中・成否・成立）でも、対象の有無でも出し分けない。システムが自動で出す判断は、リアクションの成否から出すアクション側の判定の成否の表示だけ。今後この種の自動化はしない。
10. 判定・宣言の対象一覧にチェックボックスを置く。
    - 宣言と、対決でない判定では、全対象に付く。
    - 対決判定では、アクション側の判定が失敗した対象だけ外れる。
    - 手で付け直したり外したりできる。
    - 効果の適用先も、ダメージの対象も、チェックの付いた対象にする。
11. 判定の後に効果を自動で入れる処理（購入・回復・修理など）は、今のまま成功したときだけ入れる。
12. 判定へのリアクションの入口。
    - 右クリックメニュー「この判定にリアクションを行う」にする。
    - 対決でない判定は、この入口だけ。
    - 対決判定のカードにも同じ項目を出す。挙動は、カードの「リアクション」ボタンと同じ。
13. カバーリングは、攻撃のカードの「カバーリング」ボタンから起動する。
14. RL メニューの「対象ごとの勝敗を修正（手動）」は廃止する。
15. AE の「組み合わせても重複しない」は廃止し、「重複可」1つにまとめる（2026-12-13 ユーザー指示）。
    - 原則：1つの技能やアウトフィットの効果から、1回の判定が受ける修正は1回分。効果の対象は技能ではなく、その技能で行う判定であり、技能を組み合わせても1回の判定である。ダメージの算出も同じ。
    - 「重複可」が無い AE：1回の判定（またはダメージの算出）で当たった行のうち、最も効果の大きい1行だけを採る。
    - 「重複可」がある AE：当たった行を全て足す。同じ AE の重ねがけも足す（今と同じ）。
    - 実装の数える単位は AE 1つ。辞典では1つの効果は AE 1つで表している（2026-12-13 の走査で、同じ判定・ダメージに当たる AE を2つ以上持つ技能・アウトフィットは0件。用途で与える AE を含む）。

## 欄をまとめる根拠（辞典の数え）

- 攻撃用の欄 `damageBonusSelf` を持つ技能は63件で、すべてタイミングがメジャーアクション。〈愛の狩人〉〈妖魔の狩人〉〈戦場の嵐〉などがあり、攻撃に組み合わせて使う。
- ダメージのカードから使う技能は、タイミングが「ダメージ算出」「ダメージ適用の直前」など。リアクションの軽減を持つ技能は、タイミングがリアクション。
- 組み合わせの条件「全技能のタイミングが同じ」（`timingConflict`）があるので、この3つの用途に同じ技能が混ざることはない。だから欄は1つで足り、効き方は用途の種類で決められる。
- リアクションの「ダメージ軽減」欄（`damageReductionSelf`）を使う辞典の技能は0件。

## 全体の制約

- UI・通知・ラベルは日本語。開発用語を UI に出さない。UI はメモ欄ではない。
- 非表示になる項目はリセットする（例外なし）。技能は `rules/skill-hidden-fields.mjs`、用途は `rules/usage-hidden-fields.mjs`。
- 式の参照キーは公開キーを使う（`@skill.<識別キー>.level`・`@abilities.<能力>.value`・`@style.<識別キー>.level`・`@card`・`@achievement`）。`@item.<key>.system.*` は使わない。
- ダメージ軽減の可否は RL の判断（2026-07-20 裁定）。「軽減技能で軽減できない」等はシステムで分岐しない。
- 神業のダメージカード（`f.miracle`）は軽減を通さない（17-3）。
- 本番の Foundry（30000）への書き込みは、`/api/status` が 000 のときだけ。手順はバックアップ → 差分確認 → 置き換え → 一致確認。
- コミットは検証済みの項目ごと。末尾に `Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>`。

## 重点確認（テストで押さえる6点）

1. 神業のダメージカードと、適用済みのカードにはボタンを出さない（押せない）。 → タスク5のテスト
2. 適用済みの対象と、神業で防がれた対象は選べない。判定中にその対象が適用されたら、行を積まずに知らせる。 → タスク3・5のテスト
3. 判定が不成立（ファンブル・スート不一致・失敗）なら修正行を積まない。消費は判定時に確定済み。 → タスク5のテスト
4. 再判定で値が変わったら、その判定の行を置き換える（二重に積まない）。 → タスク5のテスト
5. 「対象：自分」の技能で、使う人がダメージの対象にいなければ、選べる対象が無い旨を知らせて止める。 → タスク3のテスト
6. 組み合わせた2技能が同じ式キー（例: 両方 `@card`）を使うとき、重複可でなければ片方を不採用にする（判定の修正と同じ）。 → タスク5のテスト

---

### タスク1: 技能の「ダメージ修正」欄をまとめる

**ファイル:**
- 変更: `scripts/data/item/common/skill-base.mjs`（欄の追加と移行）
- 変更: `templates/item/parts/skill-check-effects.hbs`。攻撃の中にあるダメージ修正の欄を、独立した「ダメージ修正」の区切りへ移す。リアクションの「ダメージ軽減」の行は削除する。
- 変更: `scripts/rules/skill-hidden-fields.mjs`
- テスト: `tests/rules/skill-hidden-fields.test.mjs`・`tests/data/skill-damage-modify.test.mjs`（新規）

**インターフェース:**
- そのまま使うもの: `damageBonusSelf`（式。正＝増加・負＝軽減）・`damageBonusSelfStackable`・`damageBonusSelfCondition`
- 足すもの（技能の `system`）:
  - `damageBonusCategories: { physical, mental, social: Boolean }`（既定すべて true）
  - `damageBonusManual: Boolean`（既定 false）… 値を使うときに入力する。装備で値が決まる技能などに使う。
  - `damageSkillKind: String`（`""` | `"reduction"` | `"increase"`）… ［ダメージ軽減技能］／［ダメージ増加技能］の属性
- 廃止: `damageReductionSelf`・`damageReductionCategories`・`damageReductionSelfStackable`

- [ ] **ステップ1: 失敗するテストを書く** — `tests/data/skill-damage-modify.test.mjs`
  - 「旧リアクション軽減を移す」: `migrateData({ damageReductionSelf: "@skill.x.level + 2", damageReductionCategories: { physical: true, mental: false, social: false }, damageReductionSelfStackable: true })` の結果を確かめる。
    - `damageBonusSelf === "-(@skill.x.level + 2)"`
    - `damageBonusCategories` と `damageBonusSelfStackable` が写る
    - 旧3欄が消える
  - 「両方あるときはタイミングで選ぶ」:
    - タイミングがリアクションなら、旧軽減を採る。
    - それ以外なら、今の `damageBonusSelf` を残す。
  - 「旧欄が空なら何もしない」: `migrateData({ damageReductionSelf: "", damageBonusSelf: "3" })` で `damageBonusSelf === "3"` のまま。
  - `tests/rules/skill-hidden-fields.test.mjs` に「値を使うときに入力する技能は式の欄を初期値へ戻す」を足す。`damageBonusManual: true` のとき、次の値へ戻ること。
    - `damageBonusSelf: ""`
    - `damageBonusSelfStackable: false`
    - `damageBonusSelfCondition` は `{kind:"none",mode:"exclude",key:""}`
- [ ] **ステップ2: 失敗を確認** — `npx vitest run tests/data/skill-damage-modify.test.mjs tests/rules/skill-hidden-fields.test.mjs` → FAIL
- [ ] **ステップ3: 実装**
  - skill-base.mjs に欄を足し、`migrateData` で旧3欄を移す。
  - skill-hidden-fields.mjs に `{ hidden: s => s.damageBonusManual === true, fields: [...] }` を足す。
  - テンプレートの「ダメージ修正」の区切りに、次の順で並べる: 式・重複可・対象条件・適用系統・値を使うときに入力する・属性（なし／ダメージ軽減技能／ダメージ増加技能）。
- [ ] **ステップ4: 通過を確認** — 同じコマンド → PASS。`npx vitest run` 全体と `npx eslint scripts` も通す。
- [ ] **ステップ5: コミット** — `feat: 技能のダメージ修正を1つの欄にまとめ、リアクションの軽減欄を移す`

### タスク2: 用途の種類で効き方を決めて供給する

**ファイル:**
- 変更: `scripts/rules/usage-skill-sync.mjs:106-127`（行の振り分け）
- 変更: `scripts/rules/style-skill-usage-defaults.mjs`（`damageReductionSelf` の供給をやめる）
- テスト: `tests/module/reaction-effects.test.mjs`・`tests/module/usage-skill-sync.test.mjs`（既存に追加）

**インターフェース:**
- 消費するもの: タスク1の欄。
- 生み出すもの: 用途の実効値の行。
  - リアクション用途: 参加した技能の `damageBonusSelf` を `damageReductions` へ `formula: "-(式)"`（正＝軽減のまま。attack-flow.mjs:1279 以降は変えない）・`categories` で供給する。
  - それ以外の用途: 今と同じく `damageBonuses` へ供給する。行に次の3つを足す。
    - `categories`（技能の `damageBonusCategories`）
    - `manual`（技能の `damageBonusManual`）
    - `skillKind`（技能の `damageSkillKind`）

    手入力の技能は、式が空でも `manual: true` の行を1つ出す。

- [ ] **ステップ1: 失敗するテスト**
  - 「リアクション用途では軽減行になる」: `damageBonusSelf: "-3"` の技能が参加したリアクション用途で、`effective.damageReductions` に `formula: "-(-3)"` の行が1つあり、`damageBonuses` には行が無い。
  - 「判定用途では修正行になり、組み合わせの2技能で2行」: 本体と組み合わせた技能の2行が `effective.damageBonuses` にあり、`categories`・`skillKind` を持つ。
  - 「手入力の技能は式が空でも行を出す」。
- [ ] **ステップ2: 失敗を確認** → FAIL
- [ ] **ステップ3: 実装**
- [ ] **ステップ4: 通過を確認** — 全体・eslint → PASS
- [ ] **ステップ5: コミット** — `feat: 技能のダメージ修正を用途の種類に応じて修正行・軽減行として供給する`

### タスク3: カードから使うときの純ロジック

**ファイル:**
- 作成: `scripts/rules/damage-skill-use-logic.mjs`
- テスト: `tests/module/damage-skill-use-logic.test.mjs`

**インターフェース（生み出すもの）:**
- `enumerateDamageSkillOptions({ skills, combos, timingKeys }) -> Array<{ itemId, baseId, skillIds, usageId, comboId, usageName }>`
  - リアクションの `enumerateReactionOptions`（rules/reaction-qualification.mjs:227）と同じ組み立て方で、組み合わせを並べる。
  - ベースにするのは、タイミングが `timingKeys`（カードの段階に合うもの）に入るレベル1以上の技能。その判定・宣言の用途（用途が無い技能は並べない）を使う。
  - 足す技能は、同じタイミングの非アクションのスタイル技能で、ダメージ修正（式または手入力）を持ち、技能欄が「単独」でないもの（リアクションの一覧と同じ規則）。
  - 検証は `timingConflict`・共通スート・組み合わせ不可（`noCombo`）。
  - 同じ構成は1件にまとめる。保存した技能の組み合わせは別に並べる。
- `damageModifyTargetChoices(f, { actorUuid, targetMode }) -> Array<{ index, label, selectable, reason }>`
  - `f.targets` のうち、適用済み（`f.applicationRows[i].status === "done"`）と、神業で防がれたもの（`protectedBy`）は `selectable:false`。
  - `targetMode === "self"` なら、使う人自身の行だけを selectable にする。無ければ全行 false にし、`reason:"あなたはこのダメージの対象ではありません"` を付ける。
- `filterRowsByCategory(rows, category) -> rows` … 行の `categories[category] !== false` だけを残す。
- `reductionSkillBonus(changes: Array<{key, value}>, { category, skillKeys: string[] }) -> number`
  - キー `system.damage.reductionSkill` と `system.damage.reductionSkill.<系統>` の値を足す。
  - 参加した［ダメージ軽減技能］の識別キーごとに、`system.damage.reductionSkill.<識別キー>` の値も足す。
  - 数値以外は無視する。
- `buildDamageModifyRows({ sources, bonus, bonusLabel, checkMessageId }) -> Array<{label, value, checkMessageId}>`
  - 採用された各行を1行ずつ出す。
  - `bonus` が 0 でなければ、上乗せの行（`value: -bonus`）を足す。

- [ ] **ステップ1: 失敗するテスト**
  - 組み合わせの列挙: 同じタイミングの2技能で、単体2件と組み合わせ1件を出す。技能欄が「単独」の技能は足されない。タイミングの違う技能は足されない。
  - 対象: 対象：自分で本人がいない（重点確認5）。適用済みと防がれた対象（重点確認2）。
  - 系統で行を絞る。
  - AE キーの3つの接尾辞と、数値以外の無視。
  - 上乗せが0のときは、上乗せの行が無い。
- [ ] **ステップ2: 失敗を確認** → FAIL
- [ ] **ステップ3: 実装**（DOM・game に触れない純関数）
- [ ] **ステップ4: 通過を確認** → PASS
- [ ] **ステップ5: コミット** — `feat: ダメージのカードから使う用途の一覧・対象・上乗せを求める純ロジックを足す`

### タスク4: AE キー「［ダメージ軽減技能］の軽減量」

**ファイル:**
- 変更: `scripts/core/effect-config-inject.mjs`・`scripts/data/item/helpers.mjs`（`damage.taken` と同じ箇所にキーを登録）
- 変更: `llm-wiki/01_Wiki/Game_Mechanics/Active_Effects.md` §2.8（キーの正本）
- テスト: `tests/module/ae-public-keys.test.mjs`（既存に追加）

**インターフェース:**
- キーは `system.damage.reductionSkill`（＋`.physical`／`.mental`／`.social`／`.<技能の識別キー>`）。
- 値は正で、軽減量を増やす。
- 効くのは、属性が［ダメージ軽減技能］の技能が参加した用途を「技能を使う」で使ったときだけ。1回の使用につき1回足す。識別キー付きのキーは、その技能が参加したときに足す。

- [ ] **ステップ1: 失敗するテスト** — 「AE の選択肢に［ダメージ軽減技能］の軽減量が出る」（既存の damage.taken のテストと同じ形）。
- [ ] **ステップ2〜4:** 失敗確認 → 登録 → 通過確認
- [ ] **ステップ5: コミット** — `feat: ［ダメージ軽減技能］の軽減量を増やす AE キーを足す`

### タスク5: ダメージのカードの「技能を使う」と判定の完了継続

**ファイル:**
- 作成: `scripts/flow/damage-skill-use.mjs`
- 変更: `scripts/flow/check-continuations.mjs`（`damageModify` を `covering` の後に追加）
- 変更: `scripts/flow/item-activation.mjs`（`openExtra.damageModify` のとき通常判定へ合流させる。`openExtra.repair` と同じ扱い）
- 変更: `scripts/flow/damage-flow.mjs` の `renderDamageCard`（状態領域にボタンを置く）
- テスト: `tests/module/damage-skill-use.test.mjs`・`tests/module/check-flow-continuations.test.mjs`（既存に追加）

**インターフェース:**
- 消費するもの:
  - タスク2の行、タスク3の関数、タスク4のキー
  - `resolveUserIdentityActor`（attack-flow.mjs）
  - `ChoiceButtonDialog`・`AmountInputDialog`（ui/tnx-dialog.mjs）
  - `evaluateBonusRows`（rules/tnx-formula.mjs）と `selectFormulaContributions`（rules/formula-duplicates.mjs）。damage-flow.mjs:222-234 の攻撃のダメージ修正と同じ評価の仕方にする。
  - `applyDamagePatch`（damage-flow.mjs）、`activateItemCheck`（item-activation.mjs）
- 生み出すもの:
  - `openDamageSkillUse(message: ChatMessage) -> Promise<void>`
    - 実行者は `resolveUserIdentityActor()`。
    - `enumerateDamageSkillOptions` の一覧を `ChoiceButtonDialog` で出す。
    - 次に対象を選ぶ（`targetMode` は用途の対象欄。単体＝1つ・範囲系＝複数可・自分＝自動）。
    - 判定の用途なら `activateItemCheck(actor, item, { usageId, skillIds, damageModify: { messageId, targetIndices } })` を呼ぶ。
    - 宣言の用途なら、消費（`resolveConsumeRowsForActor` → `promptConsumption` → `applyConsumptionPlan`）の後に `completeDamageModify(ctx, null)` を呼ぶ。
    - 一覧が空なら「使える技能がありません」と知らせて止める。
  - `completeDamageModify(cc, result, { suitMismatch, messageId }) -> Promise<void>`
    - 判定が成立したとき（`!fumble && !suitMismatch && success !== false`。判定なしは成立扱い）だけ進む。
    - 用途の実効値 `damageBonuses` を、カードの系統で絞る（`filterRowsByCategory`）。
    - `manual` の行は `AmountInputDialog` で値を受ける。
    - 残りの行は、対象ごとに `evaluateBonusRows` で評価し、`selectFormulaContributions` で重複を除いて合算する。
    - 参加技能に［ダメージ軽減技能］があり、合計が負なら、`reductionSkillBonus` を上乗せする。
    - カードを読み直し、選んだ対象ごとに `buildDamageModifyRows` の行を `targets[i].mods` へ積む（`applyDamagePatch`）。
    - 読み直した時点で適用済みの対象には積まずに知らせる。
  - 継続 `damageModify`:
    - `apply` は `completeDamageModify`。
    - `rerun` は、同じ判定（`checkMessageId`）の行を取り除いてから積み直す。

- [ ] **ステップ1: 失敗するテスト**
  - 「神業・適用済みのカードにはボタンを出さない」（重点確認1）: `renderDamageCard` に `f.miracle: true`／`f.applied: true` を渡すと `.tnx-damage-skill-btn` が無い。通常のカードではある（GM でなくても出る）。
  - 「不成立なら行を積まない」（重点確認3）: `result.fumble: true` なら `applyDamagePatch` が呼ばれない。
  - 「再判定で行を置き換える」（重点確認4）: 同じ `checkMessageId` で2回呼ぶと、行は1組。
  - 「判定中に適用された対象には積まない」（重点確認2）。
  - 「組み合わせた2技能の修正を合算する」: 式 `-3` と `-2` の2行で、合計 -5。
  - 「同じ式キーの重複は不採用」（重点確認6）: 両方 `@card` で重複可なしなら、1行だけ採用。
  - 「系統の合わない行は足さない」。
  - 「上乗せは［ダメージ軽減技能］が参加したときだけ」。
  - `check-flow-continuations.test.mjs` に、表に `damageModify` があり `apply`/`rerun` を持つこと。
- [ ] **ステップ2: 失敗を確認** → FAIL
- [ ] **ステップ3: 実装** — ボタンは「技能を使う」（クラス `tnx-chat-btn tnx-damage-skill-btn`）。表示条件は `!f.applied && !f.miracle` だけで、使う人では絞らない。
- [ ] **ステップ4: 通過を確認** — 全体・eslint → PASS
- [ ] **ステップ5: 隔離 Foundry で確認** — 次の場面で、カードの内訳と最終ダメージを目視する。
  - 〈見切り〉: 自分・カードの数字。
  - 〈女神の灯〉: 他人・カードの数字＋レベル。
  - 〈戦女神〉: 他人の攻撃・【感情】・AR 消費。
  - 〈ライフガード〉: 守る側が攻撃側のダメージを減らす。
  - 組み合わせ（〈烈火の如く〉など）の合算。
  - 〈探偵覚悟〉の上乗せ。
  - 複数対象で1体だけ選ぶ。
- [ ] **ステップ6: コミット** — `feat: ダメージのカードから技能を使い、組み合わせた技能の修正を合算してダメージへ積む`

### タスク6: 廃止済みの「ダメージを修正」用途の残骸を外す

**ファイル:**
- 変更: `scripts/flow/damage-flow.mjs`（`handleDamageModifyClick` と、攻撃側合計のクリック登録 ~L516-524 を削除）
- 変更: `scripts/flow/tnx-check-flow.mjs`（クリック待ちの種類から `modifyDamage` を削除 ~L1698-1736・1781）
- 変更: `scripts/app/usage-sheet-context.mjs:187`（`isModifyDamage` を削除）と、対応するテンプレートの条件
- 変更: `scripts/app/usage-sheet-submit.mjs:100` のコメント（「ダメージを修正の『修正値』を兼ねる」を除く）
- テスト: `tests/import-integrity.test.mjs`・`tests/template-integrity.test.mjs`・`tests/rules/untested-exports.test.mjs`（既存）

- [ ] **ステップ1:** 削除し、`npx vitest run` 全体と eslint を通す（参照切れが無いこと）。
- [ ] **ステップ2: コミット** — `refactor: 廃止済みの「ダメージを修正」用途のクリック待ちを外す`

### タスク7: ボタンの使える人を「RL だけ」「誰でも」にそろえる

**原則（2026-12-12 ユーザー裁定）:**
- ボタンは RL 専用のものを除いて全員に出し、誰でも実行できる。キャラクターの持ち主かどうかでは制限しない。
- カードは、押した人の手札か山札から出す。
- 資源を使う操作の支払い元は、押した人が操作しているキャラクター（`resolveUserIdentityActor`）。
  - PL: 選択中の自分のトークン。無ければ、割り当てたキャラクター。
  - GM 権限の人: 選択中（トークンに黄色い枠が出ている）のキャラクター。
  - どれも無ければ、知らせて止める。
- 押した人が書き換えられない記録（カード・アクター）への書き込みは、RL 側へ委譲する（既存の `applyMessagePatch`／ソケット経路）。

| 箇所 | 今 | 変更後 |
|---|---|---|
| ダメージカードを出す・カードを追加で出す（attack-flow.mjs:800・damage-flow.mjs:132,329,634） | 攻撃者の持ち主か RL だけ | 全員。カードは押した人の手札か山札から出す |
| ダメージ適用（damage-flow.mjs:764,795,800,1357,1369・damage-application.mjs:35） | 対象の持ち主か RL | 全員。書き換えられない対象は RL 側へ委譲 |
| 手動修正の行の選択（damage-flow.mjs:1031-1041） | 自分が持つ攻撃者・対象の行だけ | 全行 |
| 報酬点による軽減（damage-flow.mjs:595,998） | 対象の持ち主か RL だけ | 全員。報酬点は押した人が操作しているキャラクターから払う |
| リアクション（attack-flow.mjs:1179） | カード作成時に固定したリアクターの持ち主だけ | 全員。実行者は押した人が操作しているキャラクター（固定したリアクターは既定の候補） |
| 神業の適用・使用（miracle-flow.mjs:541,559,577） | 対象の持ち主か RL | 全員。使う神業は押した人が操作しているキャラクターのもの |
| 再判定（tnx-check-flow.mjs:1607,2048） | 判定者の持ち主か RL | 全員 |
| 報酬点の受け取り・支払い（bounty-grant.mjs:51） | その行のキャラクターの持ち主か RL | 全員 |
| RL 専用のもの（register-ui-injections.mjs の RL メニュー・フォーカスの進行値の反映 focus-system/result.mjs:52） | RL だけ | 変えない |

- [ ] **ステップ1: 失敗するテスト**
  - 表の各行で「持ち主でない PL にも表示され、押せる」（描画関数に `game.user.isGM=false`・`isOwner=false` を与える）。
  - 報酬点による軽減の支払い元が `resolveUserIdentityActor()` のキャラクターになる。GM で選択中のトークンが無ければ、知らせて止める。
  - 委譲の行は「ソケットへ依頼が出る」。
- [ ] **ステップ2〜4:** 失敗確認 → 実装 → 全体・eslint 通過
- [ ] **ステップ5: 隔離 Foundry で確認** — PL 2人（片方は対象を持たない）と GM で、次を押す。
  - ダメージ適用
  - 手動修正
  - リアクション
  - 報酬点による軽減
  - 技能を使う
  - ダメージカードを出す
- [ ] **ステップ6: コミット** — `feat: ボタンを RL 専用と誰でも押せるものの2種にそろえる`

### タスク8: 判定・宣言の対象一覧のチェックボックス

**考え方（2026-12-12 ユーザー指示）:**
- 効果を適用する先は、判定・宣言の対象になったキャラクター。
- 宣言と、対決でない判定では、全対象が命中したのと同じ状態になる。
- 対決判定では、対象のリアクションの成否によって、実際に適用されるかどうかが変わるだけ。
- チェックボックスは判定・宣言の対象のもので、効果とダメージはどちらもそこから決まる。

**ファイル:**
- 作成: `scripts/rules/target-inclusion.mjs`
- 変更:
  - `scripts/flow/attack-flow.mjs`（対象の行にチェックボックス）
  - `scripts/flow/usage-effects.mjs`（効果の適用欄の対象行）
  - `templates/parts/usage-effect-tray.hbs`
  - `scripts/flow/damage-flow.mjs:144・334`（載せる対象）
- テスト: `tests/module/target-inclusion.test.mjs`（新規）・`tests/module/usage-effects.test.mjs`（既存に追加）

**インターフェース:**
- `targetIncludedOf(t, { opposed: boolean }) -> boolean`
  - `t.included` が true/false ならその値を返す。
  - 無ければ、対決判定なら `t.state !== "miss"`、それ以外なら true を返す。

**決めたこと:**
- 対象を持つ判定・宣言のカードは、対象一覧の各行にチェックボックスを1つずつ持つ。
  - 攻撃・対決判定のカードでは、対象の行に置く。
  - 対決でない判定・宣言のカードでは、効果の適用欄にある今の対象行をこれとする。
  - 効果の適用欄は、別に対象のチェックボックスを持たない。
- 誰でも手で付け直せ、外せる。
  - 変えた値は、対象の `included` に保存する。
  - 押した人がカードを書き換えられなければ、RL 側へ委譲する。
  - 攻撃のカードでは、ダメージカードを出した後は変えない（締め切り）。カバーされた対象の行には置かない。
- 「効果を適用」は、チェックの付いた対象へ付与する。
- 「ダメージカードを出す」は、`state === "hit"` で絞るのをやめ、チェックの付いた対象を載せる。0体なら対象なしのカードにする。

- [ ] **ステップ1: 失敗するテスト**
  - 対決でない判定・宣言は、全対象が付く。
  - 対決判定で失敗した対象は外れ、成功・リアクション待ちは付く。
  - 手で付けた失敗の対象は付き、手で外した成功の対象は外れる。
  - 効果の付与先とダメージカードに載る対象が、どちらもチェックの付いた対象と一致する。
- [ ] **ステップ2〜4:** 失敗確認 → 実装 → 全体・eslint 通過
- [ ] **ステップ5: 隔離 Foundry で確認** — 2体への攻撃で1体が回避する。外れたチェックを付け直して、ダメージカードと効果の適用先に入ることを見る。宣言のカードで、全対象に付いていることを見る。
- [ ] **ステップ6: コミット** — `feat: 判定・宣言の対象一覧にチェックボックスを置き、効果とダメージの対象にする`
- 記録との照合: リポジトリの履歴では、対象のチェックボックスは効果の適用欄（2026-08-30 `8f78795` から）にあるだけ。そこでは命中した対象だけを行にしていて、失敗した対象は行ごと外していた。チェックを外す形ではなかった。

### タスク9: 判定の結果・対象の有無によるボタンの出し分けをやめる

**原則（2026-12-12 ユーザー裁定）:**
- ボタン・入口は、判定の結果（命中・成否・成立）でも、対象の有無でも出し分けない。今後もこの種の自動化はしない。
- 進行による締め切り（ダメージカードを出した後・適用済み・再判定は一度だけ）は、結果ではないので残す。
- 判定の後に効果を自動で入れる処理は、今のまま成功したときだけ入れる。対象は、登場判定（appearance-check.mjs:189）・情報収集（info-gathering.mjs:94）・改造（modification-flow.mjs:217）・購入（purchase-flow.mjs:303）・回復（recovery-flow.mjs:296）・修理（repair-flow.mjs:92）・再判定での成功時の再実行（tnx-check-flow.mjs:1567）・カバーリングの成立・ダメージの修正の行。

| 箇所 | 今 | 変更後 |
|---|---|---|
| ダメージカードを出す（attack-flow.mjs:794-797） | 全対象が解決済みで、命中が1体以上のとき（対象が無ければ出す） | ダメージカードを出す前なら常に出す |
| 対決判定のカードの「リアクション」ボタン（attack-flow.mjs:304・747-781） | 対象のないカードで、判定が未決のときだけ | 対象の有無・判定の結果によらず出す（ダメージカードを出す前まで） |
| 対象の行のクリック（リアクションの入口・attack-flow.mjs:728-731・976） | 攻撃全体の失敗（ファンブル・ミス・敗北）で出さない | 結果によらず出す（ダメージカードを出す前まで） |
| 効果の適用欄（usage-effects.mjs `usageEffectTrayContext`・`attackCardEffectMode`・415） | 全対象の解決まで出さない。命中0なら出さない。対象も代償効果も無ければ出さない | 常に出す。適用先はタスク8のチェックの付いた対象。対象行が無ければ、押した時点で押した人がターゲットしているキャラクターへ適用する |
| 報酬点による軽減（damage-flow.mjs:593） | リアクションが成立した対象だけ | 社会ダメージの未適用の対象なら常に出す |
| ダメージカードの追加・適用（damage-flow.mjs:631-632・759） | 全対象が神業で防がれたら出さない | 常に出す |
| ダメージカードの「ダメージ適用」（damage-flow.mjs:650-651・760） | 対象が無ければ出さず「対象未選択（適用は手動で行ってください）」 | 出す。カードに対象が無いときは、押した時点で押した人がターゲットしているキャラクターへ適用する（ターゲットが無ければ知らせる） |
| 対象の変更（attack-flow.mjs:1499 `canEditAttackTargets`） | 攻撃全体が失敗しておらず、対象が1つ以上あるときだけ | ダメージカードを出す前なら常に出す（対象の無いカードでも対象を足せる） |
| 右クリックメニュー「この判定にリアクションを行う」（rules/reaction.mjs `canAcceptCheckReaction`・check-reaction-flow.mjs `canReactToCheck`） | ファンブル・スート不一致・リアクションで失敗した判定には出さない | 出す（ダメージカードを出す前まで・制御判定を除く） |
| カバーリング・技能を使う（タスク11・タスク5で足すボタン） | — | 結果・対象の有無によらず出す。押したときに選べる対象が無ければ知らせる |

- [ ] **ステップ1: 失敗するテスト** — 表の各行について、次の状態でボタン（入口）があること。
  - ミス
  - 失敗
  - ファンブル
  - リアクション待ち
  - 全員が防がれた
  - 対象なし
- [ ] **ステップ2〜4:** 失敗確認 → 実装 → 全体・eslint 通過
- [ ] **ステップ5: 隔離 Foundry で確認** — 外れた攻撃・ファンブルの攻撃・リアクション待ちの攻撃・対象なしの攻撃で、次を押す。
  - ダメージカードを出す
  - リアクション
  - 効果の適用
  - 報酬点による軽減
  - ダメージカードの追加・適用
- [ ] **ステップ6: コミット** — `feat: 判定の結果と対象の有無によるボタンの出し分けをやめる`

### タスク10: 判定へのリアクションの入口

**決めたこと（2026-12-12 ユーザー指示）:**
- 右クリックメニューの項目名を「リアクションを行う」から「この判定にリアクションを行う」に改める（register-ui-injections.mjs:96）。
- 対決でない判定は、この右クリックメニューだけを入口にする（今と同じ）。
- 対決判定のカード（攻撃を含む）にも、この項目を出す。挙動は、カードの「リアクション」ボタンを押したときと同じで、入口が違うだけ。
  - 対象のない対決判定: カードの「リアクション」ボタン（`handleOpenReactionClick`）と同じ。
  - 対象のある対決判定: 押した人が操作しているキャラクターが対象にいれば、その対象の行のクリック（`handleTargetRowReactionClick`）と同じ。いなければ、リアクションする対象（代理）を選ぶ。

- [ ] **ステップ1: 失敗するテスト**
  - 対決でない判定・対象のない対決判定・対象のある対決判定のカードに、項目が出る。
  - 対決判定では、項目とカードの「リアクション」ボタンが同じ関数を呼ぶ。
- [ ] **ステップ2〜4:** 失敗確認 → 実装 → 全体・eslint 通過
- [ ] **ステップ5: コミット** — `feat: 判定へのリアクションの入口を「この判定にリアクションを行う」にそろえる`

### タスク11: カバーリングをボタンから起動する

**決めたこと（2026-12-12 ユーザー指示）:**
- 攻撃のカードに「カバーリング」ボタンを置く。ダメージカードを出す前なら常に出し、誰でも押せる。
- 押した後の流れ。
  1. 押した人が操作しているキャラクター（`resolveUserIdentityActor`）のカバーリング用途を出す。
  2. カバーする対象を選ぶ。選べるのは、カバーされていない全対象から、そのキャラクター自身を除いたもの。命中かどうかは問わない。
  3. 判定する。成立の扱いは今のまま（成功したときだけカバーの印を付ける）。
- 今の「アイテムからカバーリング用途を使う → 待ち受け → 命中した対象の行をクリック」は廃止する。
  - 廃止するのは `startAchievementAction("covering")`、attack-flow.mjs:957 の分岐、`handleCoveringClick`。
  - アイテムからカバーリング用途を使ったときは、「攻撃のカードの『カバーリング』から使ってください」と知らせる。
- `completeCoveringFromCheck` の「命中した対象だけ」（`t.state !== "hit"`）の条件を外す。

- [ ] **ステップ1: 失敗するテスト**
  - ボタンが、命中・回避・リアクション待ちのどれでも出る。
  - 選べる対象に、押した人のキャラクター自身とカバーされた対象が入らない。
  - 回避した対象もカバーできる。
- [ ] **ステップ2〜4:** 失敗確認 → 実装 → 全体・eslint 通過
- [ ] **ステップ5: 隔離 Foundry で確認** — 〈カバーリング〉で、他人の攻撃の対象をカバーする。
- [ ] **ステップ6: コミット** — `feat: カバーリングを攻撃のカードのボタンから起動する`

### タスク12: 「対象ごとの勝敗を修正（手動）」の廃止

- 廃止するもの。
  - RL メニューの項目（register-ui-injections.mjs:103-110）
  - `manualOutcomeTargetIndexes`・`editTargetOutcomes`・`applyManualTargetState`
  - 対象の `manualState`
  - 表示の「（裁定）」
- 保存済みのカードの `manualState` は読まずに捨てる。
- [ ] **ステップ1:** 削除し、全体と eslint を通す（参照切れが無いこと）。
- [ ] **ステップ2: コミット** — `refactor: 対象ごとの勝敗の手動修正を廃止する`

### タスク13: 辞典のデータ

**対象:** タスク1の欄・用途・上乗せ AE。

**手順:** 試行 → 隔離へ書き込み → 2回目0件 → 実機確認 → 本番へ置き換え → 一致確認 → コミット → wiki 記録（従来どおり）。

- [ ] **ステップ1: 技能の欄（約80件）**
  - 式は記載から作る。
    - ［カードの数字］→ `@card`
    - ［達成値］→ `@achievement`
    - ［レベル］→ `@skill.<識別キー>.level`
    - ［あなたの【X】］→ `@abilities.<X>.value`
    - 軽減は負に包む。
  - 装備で値が決まるものは「値を使うときに入力する」にする: 〈歪曲〉〈元力追撃〉〈刹那喜路〉〈ブレイクヒット〉〈緊急回避ボム〉〈シンクロアタック〉〈疾き盾〉〈アームブロック〉〈絶刀：双撃〉〈堅牢なる盾〉。
  - 属性はタグどおりに入れる。〈ライフガード〉〈免罪符〉〈フォーミダブル〉は属性なし。
  - 適用系統は記載の系統にする。
  - 今ある攻撃用の63件は変えない。
- [ ] **ステップ2: リアクションの軽減（8件）** — 〈死の眼光〉〈豪気功〉〈気炎万丈〉〈斥力〉〈人格障壁〉〈後光〉〈ドーントレス〉〈ミラクルドッジ〉に、負の式を入れる。
- [ ] **ステップ3: 組み合わせて足す技能** — 〈烈火の如く〉〈士道〉〈緊急特番Ⅱ〉〈最後の砦Ⅱ〉〈円環〉。特別扱いはせず、ステップ1と同じく欄に入れる。組み合わせれば合算される。
- [ ] **ステップ4: 常時の上乗せ** — 〈探偵覚悟〉〈突撃チャレンジ〉〈クロムメタルパニック〉〈タフセイバー〉〈常在戦場〉〈忠義の魂〉〈用心棒〉〈心の芯〉〈鉄の筋肉〉〈出力向上〉は、AE `system.damage.reductionSkill[.系統|.識別キー]` で入れる。
- [ ] **ステップ5: 用途** — 上の技能と、適用を遅らせる5件に用途を作る。
  - 技能欄が「なし」「宣言」の技能は宣言、ほかは判定にする。
  - 記載に「【AR】を消費する」とあるものは、消費先に AR 1 を入れる。
- [ ] **ステップ6: 記録だけにするもの**
  - 適用を遅らせる5件（RL のダメージで扱う）。
  - ダメージカードを変える〈点穴〉〈最後の審判〉〈ミラクルヒット〉〈ロックオン〉。
  - 〈腐敗の指先〉〈ピンポイント〉。
  - カバーへの上乗せ〈最後の砦〉〈女神の慈愛〉。
  - 他人の軽減への上乗せ〈スタンディングカバー〉。
  - 使用で付く上乗せ〈血脈⑭：海魔の一族（魔性）〉〈旗印〉。効果の付与は、使用型の技能の作業(b)で入れる。
  - 〈絶刀：双撃〉の〈絶刀〉の回数消費。
- [ ] **ステップ7: コミット**（系統ごとに）

### タスク14: wiki

- [ ] 「ダメージを修正」用途の記述（Damage_Rules・Usage_System・Check_Rules）を、2026-11-15（9125b07）の廃止と、この計画の仕組みに改める。
- [ ] 裁定を記録する（仕様7・9〜14）。
  - ボタンの2種。
  - 結果・対象の有無で出し分けない。
  - 判定・宣言の対象一覧のチェックボックス。
  - 判定へのリアクションの入口。
  - カバーリングのボタン。
  - 勝敗の手動修正の廃止。
- [ ] この計画の仕組みを記録する。
  - ダメージ修正の欄を1つにまとめ、効き方は用途の種類で決まること。
  - 組み合わせの合算。
  - カードからの使用。
  - 反論の義務。
- [ ] 古い記述を改める。
  - 「全対象解決＋命中1以上で表示」など。
  - ルールに無い造語「オープンリアクション」（wiki 9ファイルとコードのコメント）を、「対象のない対決判定へのリアクション」に改める。
- [ ] Skill_Usage_Roadmap を直す。
  - 6.97 の見出し「範囲をユーザーに確認する」を、全て入れる指示に合わせて改める。
  - 358 行の誤り（modifyDamage）を正す。
- [ ] コミット（llm-wiki）

### タスク15: 「組み合わせても重複しない」を「重複可」にまとめる

**根拠（2026-12-13 の辞典の走査・AE 187件）:**
- 記録: [AE_Formula_Duplication_Design_2026-09-20.md](AE_Formula_Duplication_Design_2026-09-20.md) の「AEの『重複可』は、同じAEの重複適用と、そのAE内の式キーの重複の両方を許可する」と同じ向き。
- 「組み合わせても重複しない」が付いた AE は48件で、どれも「重複可」は付いていない。まとめた後も1行だけ採る。
- 「重複可」が付いた AE は5件（〈記憶隠し〉〈封じ手〉〈悪魔の密告〉〈仁義なき戦い〉、アウトフィットのスターピース）。判定・ダメージの行を2行以上持つものは無い。
- どちらも付いておらず、同じ種類の行を2行以上持つ AE は6件。〈軌道分析〉（回避・受け）、〈黒き指令〉（3系統の攻撃）、〈戦術予報〉〈弱点看破〉〈輝きは我にあり〉（与える肉体・精神ダメージ）、〈不屈の灯〉（受ける肉体・精神ダメージ）。1回の計算に当たるのはどれか1行なので、まとめた後も値は変わらない。
- よって、辞典の値が変わる AE は無い。

**ファイル:**
- 変更: `scripts/data/item/helpers.mjs`（`_gatherBonusSources` の `eff.noComboStack` を `!eff.stackable` に。`collectActorEffectBuffs` と転送コピーの `noComboStack` を外す）
- 変更: `scripts/core/effect-config-inject.mjs:301-310`（「組み合わせても重複しない」の欄を外す）
- 変更: 起動時の移行（`scripts/core/migrations.mjs` の流儀）で、全 AE の `flags.tokyo-nova-axleration.noComboStack` を `setForcedDeletion` で消す。ワールドのアクター・アイテム・埋め込みアイテムの AE が対象。
- 変更: 辞典の48件の AE から `noComboStack` を消す。
- テスト: `tests/data/item/helpers.test.mjs`（211-226 行・404-409 行）

- [ ] テストを書き換える（実データの値で）。
  - 「重複可」なしの銭蜘蛛（`check.perception`・`check.stealth`・`check.cybertech` が各 +1）で〈知覚〉と〈電脳〉を組み合わせた判定 → `[{ name: "銭蜘蛛", value: 1 }]`。
  - 同じ AE に「重複可」を付けると → `value: 2`。
  - 式の内訳: 「重複可」なしなら `formulaRows` は採った1行だけ。
  - `collectActorEffectBuffs` の結果に `noComboStack` が無い。
- [ ] 失敗を確かめる → 実装 → 通るのを確かめる（`npx vitest run tests/data/item/helpers.test.mjs`）。
- [ ] 移行のテスト: `noComboStack` を持つ AE から消え、他のフラグ（`stackable`・`effectId` など）は残る。
- [ ] 辞典の48件から消し、隔離 Foundry で、銭蜘蛛を持つキャラクターが〈知覚〉と〈電脳〉を組み合わせた判定の内訳で +1 になるのを確かめる。
- [ ] wiki: [Conditions.md](../01_Wiki/Game_Mechanics/Conditions.md)・[Audit_and_Review.md](Audit_and_Review.md) など「重複可」を説明している箇所に、1つにまとめた規則を書く。
- [ ] コミット「feat: AE の『組み合わせても重複しない』を『重複可』にまとめる」
