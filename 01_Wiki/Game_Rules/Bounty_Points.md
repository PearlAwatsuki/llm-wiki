# 報酬点 (Bounty Points)

## 概要

報酬点はキャストの財産を表すポイント。現金・資産の抽象的な表現。

## 入手方法

- **プレアクト自動付与**: 自分の外界点と同値の報酬点が自動付与される。
- **前金（オープニング）**: RL から依頼の対価として付与されることが多い。善意でアクトに関わるハンドアウトのキャストなど、前金を受け取らないケースもある。

### RL による配布（前金の実装）

上記「前金」を卓上で行うための機能。RL が対象キャストと点数を指定してチャットカードを投稿し、カードの対象行のボタンを**そのアクターの所有者**（または RL）がクリックして `system.bounty` に加算する。判定要求と同じアクター登録方式で、所有者が自分のアクターを更新するため**権限委譲を必要としない**。

- **点数は負数も受け付ける**。報酬点のペナルティ（没収）が同じ機構で表現でき、配布と没収で別々の仕組みを作らずに済む。
- 前金はシナリオに記載されるものなので、**アクトシートのプリセット**（判定要求プリセットと同じ枠組み）に載せられる。
- 着地は `system.bounty`（`bountyBase` は非変更）＝シートの ±1 ボタン・判定消費・社会ダメージ軽減と同じ。

## 消費方法

一部の技能判定と同時に消費することで、その判定の達成値を底上げできる。
（具体的な達成値ボーナス量はルールブック参照）

## リセットタイミング

ルール上はポストアクトで一度失われる。次回プレアクトで再び外界点分が付与される。
実態としてキャストは常に外界点分の報酬点を持っているように見えるが、ルール上は毎アクトリセット＋再付与。

## 実装方針

### アクターのフィールド（`scripts/data/actor/common/character-base.mjs`）

```javascript
bounty:     new fields.NumberField({ initial: 0, integer: true }),  // アクト中の増減分
bountyBase: new fields.NumberField({ initial: 0, integer: true }),  // 外界点由来の基礎点
```

有効報酬点 = `bountyBase + bounty`。両フィールドとも初期値は 0。

- **`bountyBase`** はプレアクト時にキャストの外界点実効値で書き込む（`_computeMundaneTotalValue`）
- **`bounty`** はアクト中の増減（前金・消費）を反映
- キャストシートの `effectiveBounty` コンテキスト変数でまとめて計算: `(bountyBase ?? 0) + (bounty ?? 0)`
- **表示位置**: キャストシートサイドバー「パーソナルデータ」セクション末尾
- **ボタン `bounty-adjust-btn`**: キャストシートで ±1 調整。`system.bounty` のみ更新（bountyBase は非変更）

### 判定フローとの連携

判定の種別・情報収集の文脈・参加技能から資格を求め、入力直前と消費確定時に残高と使用禁止状態を確認する。再判定は付与技能を含むその時点の構成を使う。元判定で消費した点数は返還しない。

| 判定種別 | 使用可能量 |
|---|---|
| 技能判定 (`skillCheck`) | **参加技能（ベース＋組み合わせ）のいずれか**が `usesBounty === true` なら `bountyBase + bounty`、そうでなければ `0` |
| **情報収集判定**（アクトシート起点・技能はテキスト） | **`usesBounty` フラグに関わらず消費可能＝常に `bountyBase + bounty`** |
| 能力値判定 (`abilityCheck`) | **常に `0`（能力値判定では報酬点を消費できない）** |
| 制御判定 (`controlCheck`) | 常に `0`（制御判定に報酬点は使えない） |
| スート不一致 | 常に `0`（`_execute` 内でスキップ） |
| ファンブル・A の達成値 21 固定 | 報酬点の入力・消費なし。A を 11 として使用する場合は通常の資格判定に従う |

報酬点を消費できるのは**技能判定のみ**。**報酬点使用可能技能（`usesBounty`）を組み合わせていれば、ベース技能でなくても使用できる**。判定は `comboUsesBounty(skillSystems)`（`tnx-check-engine.mjs`・参加技能の some）。

- **報酬点使用不可（口座凍結/信用失墜）**: 負傷の効果中は使用可能量が 0 になる。禁止の判定は判定経路で一か所にまとめてある。入力後にも残高と禁止状態を再確認し、技能判定・カードなし購入・社会ダメージ軽減では、実際に減算した点数を達成値や軽減へ反映する。

### 社会ダメージの報酬点による軽減

リアクション判定が**成立**（一般定義 → [Check_Rules](Check_Rules.md)「判定の成立」）した対象は、ダメージカードの自分の行の数字クリックで報酬点を使い軽減できる（1点=軽減1・算出後〜適用前・所持数上限で**宣言時に `system.bounty` から実減算**）。詳細 → [Damage_Rules](Damage_Rules.md)「社会攻撃」。

### 消費の記帳

- **判定での使用（`bountyUsed`）も、社会ダメージの軽減も、使用確定時に `system.bounty` から自動減算する**（有効報酬点 `bountyBase + bounty` の増減は `bounty` 側に載せる＝シートの±ボタンと同じ着地）。
- 再判定の「量は再判定時点の所持から取り直す」規約は、元判定で使った分が実際に減っていることで成り立つ。

`TnxCheckFlow._execute` 内でカードをプレイした後、`bountyAvailable > 0` の場合のみ `_promptBountyUsage` を呼ぶ。

### 報酬点入力ダイアログ（`_promptBountyUsage`）

`DialogV2.wait` + `amount-input-dialog.hbs` テンプレートで実装（`AmountInputDialog` と同パターン）。
`actions: { decrement, increment }` で `stepDown()` / `stepUp()` を呼ぶ。
**キャンセル・閉じた場合は 0 を返す**（判定続行。報酬点なしで達成値計算）。

## 技能との連携

### `usesBounty: BooleanField`（一般技能・スタイル技能）

```javascript
usesBounty: new fields.BooleanField({ initial: false }),
```

- **`initial: false`** — デフォルトは「報酬点使用不可」。ルールブックで可能と明記されている技能のみ `true` に設定する。
- 一般技能（`scripts/data/item/general-skill.mjs`）とスタイル技能（`scripts/data/item/style-skill.mjs`）が持つ。代用時も含め、一貫してその技能自身の値を使う。
- 技能判定で使えるかは `checkAllowsBounty`（`scripts/flow/bounty-spending.mjs`）が決める。情報収集なら常に可、それ以外は参加技能の `comboUsesBounty`。

## 関連

- [[Terminology]] — ゲーム用語集（外界点 = `system.mundane`）
