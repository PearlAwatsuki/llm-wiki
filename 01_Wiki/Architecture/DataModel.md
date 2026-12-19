# DataModel 設計

> リアクション用途は `reaction` に統一し、技能の `actionQualifications` と独立した対決手段から資格を解決する。現行仕様・移行・検証範囲は [用途システム](../Game_Mechanics/Usage_System.md) 冒頭を参照。技能定義・用途固有設定・実効値は分離する。

データは `template.json` でなく Foundry v13 推奨の **TypeDataModel** で定義する。

## 概要

| カテゴリ | type | 権威 |
|---|---|---|
| Actor | cast / guest / troop / extra | `system.json` → `documentTypes.Actor` + `CONFIG.Actor.dataModels` |
| Item | style ほか（`scripts/data/item/`・system.json を正とする） | 同上 |
| Card | playingCards / neuroCards / other | 同上 |
| 型数 | **直書きしない**（`scripts/data`・system.json が正） | `template.json` は使わない |

## 命名・配置

### クラス命名

プレフィックスなし: `CastDataModel`, `StyleSkillDataModel` 等 (dnd5e 流派)

### ファイル配置

```
scripts/data/
  abstract.mjs              # SystemDataModel + mixin()
  helpers.mjs               # attributeField(), damageField() 等 (Actor 側)
  actor/
    common/
      biography.mjs
      attributes.mjs
      actor-base.mjs
    cast.mjs, guest.mjs, troop.mjs, extra.mjs
  item/
    common/
      base.mjs, usage.mjs, skill-base.mjs, outfit-base.mjs, extensible.mjs
    helpers.mjs             # defenceField(), attackField() 等 (Item 側)
    style.mjs, weapon.mjs, ...
  card/
    common/base.mjs         # CardBaseTemplate (Item とは独立)
    playing-cards.mjs, neuro-cards.mjs, other.mjs
```

## Mixin パターン

1 type が複数 template を合成する構造 (例: cast = biography + attributes + actorBase)。

```javascript
// scripts/data/abstract.mjs
export class SystemDataModel extends foundry.abstract.TypeDataModel {
  static mixin(...mixins) { /* class extends this + プロトタイプ合成 + 静的 migrateData 合成 */ }
}
```

> **静的 migrateData の合成**: `mixin()` はプロトタイプ（インスタンス）メソッドしかコピーしないため、template の**静的** `migrateData` は concrete モデルでは実行されなかった（cleanData の初期値補完で実害は隠れていた）。`mixin()` 内で各 template の静的 `migrateData` を順に適用してから親へ委譲するよう修正。これにより `OutfitBaseTemplate` / `UsageTemplate` 等の template 側マイグレーションが concrete モデルでも有効になる（`uses.value→spent` 移行はこれに依存）。

```javascript

// scripts/data/actor/cast.mjs
export class CastDataModel extends SystemDataModel.mixin(
  BiographyTemplate, AttributesTemplate, ActorBaseTemplate
) {
  static defineSchema() {
    return { ...super.defineSchema(), /* cast 固有 */ };
  }
}
```

登録 (`scripts/tnx.mjs` の `init` フック):

```javascript
CONFIG.Actor.dataModels.cast = CastDataModel;
```

## defineSchema 記述方針

- 基本は**インライン**定義
- 繰り返しパターンはヘルパー関数化 (`damageField()`, `attackField()` 等)
- 1 type 専用の小さな繰り返しはファイル内ローカル関数 (例: `style.mjs` の `abilityField()`)

## HTMLField

`description` (トップレベル) は `HTMLField`。

`system.json` の `documentTypes.*.htmlFields: ["description"]` で宣言:

- Item 全 type / Card 全 type
- Actor: cast, guest, extra (biography 保有 type のみ)
- troop は biography 非保有のため対象外（player 型は無い）

## シートとの接続

**DataModel とシートロジックは分離**:

- シートは `actor.system.xxx` でアクセスする方式を維持
- シートロジックを DataModel に寄せない
- 経験点はキャストと User flag の同期をフックで行う（`scripts/core/exp-user-sync.mjs`）。`prepareDerivedData` では計算しない

## マイグレーション

移行は2段で行う。

- **読み込み時の変換**: 各 DataModel の `migrateData` が、旧形式のソースを読み込みのたびに今の形へ変換する（保存はしない）。
- **ワールドの一回限りの移行**: `scripts/core/migrations.mjs` が版番号（`dataVersion`）ひとつで管理し、表に並べた移行を昇順に GM クライアントで適用する。移行を足す手順はファイル冒頭のコメントにある。個々の移行は `scripts/core/*-migration.mjs`。

## 設計上の注意点

| 項目 | 内容 |
|---|---|
| `history` | `ObjectField` — ランダム ID キーのオブジェクトマップ。EmbeddedDocument ではない |
| `styleSkill` 配列 | 要素の構造（`comboSkill` の `{value, name, isMandatory, …}` など）を SchemaField で定義する |
| 神業書き換え | styleSkill の `miracleRewrite` |
| User | **DataModel 不可**。システムデータは flag のみ |

