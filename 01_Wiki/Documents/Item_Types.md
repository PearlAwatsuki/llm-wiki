# Item 型定義

全 17 type が `scripts/data/item/` の DataModel で定義されている。

## 共通 Template

| Template | ファイル | 内容 |
|---|---|---|
| base | `common/base.mjs` | description (HTMLField) |
| usage | `common/usage.mjs` | actions[] — `{ type, name, description }` |
| skillBase | `common/skill-base.mjs` | level, suits (spade/heart/diamond/club), isAction |
| outfitBase | `common/outfit-base.mjs` | 下記「outfitBase フィールド」参照 |
| extensible | `common/extensible.mjs` | slots[] — `{ kind, count }` プール方式（kind 6 種、count は `{mode,value}`） |

## outfitBase フィールド

| フィールド | 型 | 備考 |
|---|---|---|
| brackets | ArrayField | 項目 param と値 value。射程のみ rangeMin・rangeMax を読む。切り替え中の bracketOn は派生計算で作る |
| attachedOutfits | ArrayField | 付属品の uuid・name・slots。同じ付属品を複数行に置ける |
| attachedTo | StringField | 取り込んだ付属品が保持する付属元のアイテムID |
| isPrepared | BooleanField | 準備済み（＝部位への装備。即使用可能） |
| isCarrying | BooleanField | 携帯中（アクトに持参） |
| `isPre-play` | BooleanField | プレアクト購入 |
| isCheckAcquired | BooleanField | 判定取得 |
| isOption | BooleanField | オプションか。データ準備時に部位行 `kind=option` から派生して設定する |
| isConsumption | BooleanField | 消費アイテム |
| noPrepareRequired | BooleanField | 準備不要で使用可の例外（部位「-」品など） |
| fromStyleSkillKey | StringField | スタイル技能由来マーク（自動取得の重複防止。プレフィックス照合） |
| isMutantOrgan / isShiki / shikiType | Boolean/String | 特性フラグ: 変異器官・式神装備（タイプ= attack/defense/drive/independent） |
| company | String | 企業: 解説冒頭の「企業/種別：」にあたる企業名。シートのヘッダー・辞典カードの名前の上に出す |
| furigana | String | フリガナ: 公式のルビ。辞典ブラウザのあいうえお順の読み・カードのルビ |
| isDerivedData / derivedDataRefs | Boolean/Array | 派生データ: 本体＝常備化経験点を消費しない／派生元＝取得時に `derivedDataRefs`（uuid+name）から自動生成 |
| quantity | SchemaField | `{value, max}` — 消費アイテムの現在/最大個数 |
| buy | SchemaField | `{mode: none/value/reference, value}` — 購入値 |
| preserveExp | SchemaField | `{mode: none/value/reference, value}` — 常備化経験点 |
| hide | SchemaField | `{mode: none/value/reference/control, value}` — 隠匿値 |
| appearancePenalty | SchemaField | `{mode: none/value/reference, value}` — 危険値 |
| hack | SchemaField | `{mode: none/value/reference, value}` — 電脳制御値 |
| exclusive | ArrayField | 専用（**辞典参照の配列** `{type: style/organization, key}`。指定のみで enforcement なし） |
| part | ArrayField | `{rowId, kind, requirement, optional, value, partKey, slots, hostMajor, hostMinor, hostMinorExclude, hostFeature, hostKey, refSubKind}`。`requirement` は `and`（必須）／`or`（選択候補）、`optional` は行単位の任意。`partOrChoice` は選択候補の行番号。`partRelation` / `partOptional` は旧データの互換用。詳細は [装備部位](../Game_Rules/Outfits.md) |
| uses | SchemaField | `{isLimit, type, max, spent}` — 使用回数（spent=消費済み・D&D 方式）。**max は StringField で数値も式も受ける**。実効値は派生 `uses.maxTotal`＝式を解いた結果に AE が乗ったもので、**消費・表示は必ず実効値を読む**（`usesMaxTotalOf`・`scripts/data/item/uses.mjs`）。**追加の制限 `extraLimits`**（`[{type, max, spent}]`）で期間の違う制限を複数持てる（下の「複数の制限」） |
| majorCategory | StringField | 大分類（choices 付き）|
| minorCategory | StringField | 小分類キー。大分類と連動。解説参照・その他にも対応 |
| majorCategoryOther / minorCategoryOther | StringField | 主分類「その他」の自由記述 |
| additionalCategories | ArrayField | `{rowId, major, minor, majorOther, minorOther}`。分類キーの全一覧は [Outfit_Category_Keys.md](Outfit_Category_Keys.md) |
| identificationKey | StringField | 識別キー（全アイテム型共通） |
| parentItemId / parentSlotKind | StringField | 親アウトフィットの ID／スロット種別（オプション品用） |
| combineGroupId | StringField | コンバイン連携グループ ID |

> 生体装備はカテゴリ「生体装備」で識別する（専用フラグは持たない）。サイバーウェアかどうかも専用フラグでなく主分類・副分類で判定する。

## Type 一覧

| type | mixin | 固有フィールド（主要） |
|---|---|---|
| **style** | base | isPersona, isKey, level, miracle, reason/passion/life/mundane (value/control) |
| **miracle** | base + usage | furigana, usageCondition, uses, **asOther** `{mode: ""\|choice\|log, selected=選んだ効果の uuid, choices[{skillUuid=区分の技能, uuid=参照先の神業}]}`（他の神業として使う: 《万能道具》《半身》《神意》=choice＝〈フォルム〉等を選ぶときに選んで固定・《突然変異》=log。区分と参照先は**どちらもドロップ**で指定） |
| **generalSkill** | base + usage + skillBase | generalSkillCategory, initialSkill, onomasticSkill |
| **styleSkill** | base + usage + skillBase | unique, style, comboSkill[], timing[], target, range, confrontation[], uses, special/performance/secret/mystery, 自動取得（autoAcquireItems[]＝インポートボックスで関連付け）, 取得・経験点（expFree, excludeFromCount, levelRef `{enabled, key}`）, 神業書き換え（miracleRewrite） |
| **weapon** | base + outfitBase + extensible | attack `{damageType, value}`, guardValue `{mode,value}`, range `{min,max}`, **isFleshChange**（生身変更装備） |
| **armor** | base + outfitBase | defence `{mode,S_defence,P_defence,I_defence}`, controlMod `{mode,value}` |
| **ianus** | base + outfitBase + extensible | controlMod `{mode,value}` |
| **cyborg** | base + outfitBase | defence, attack `{damageType, value}`, guardValue `{mode,value}` |
| **tron** | base + outfitBase + extensible | なし |
| **tap** | base + outfitBase + extensible | cycle `{mode,value}`, combatSpeedMod `{mode,value}`, **combatSpeedModGhostIgnore**（ゴースト時無視） |
| **vehicle** | base + outfitBase + extensible | speedFactor `{mode,value}`, passenger `{mode,value}`, controlMod `{mode,value}`, attack, defence, guardValue `{mode,value}`（受け値・受け値を持つ準備しているヴィークルはアウトフィットタブの「パリーで使用」とパリー用途の使用武器に選べる。「攻撃で使用」には出ない。玄歩） |
| **residence** | base + outfitBase + extensible | appearanceTarget, cyberSecurity, analogSecurity, housingArea（UUID・エリアランクをバッジ表示）, useHousingAreaDrop |
| **housingArea** | base | area（セキュリティランク: なし/レッド/イエロー/グリーン/ホワイト/サンクチュアリ）, buyRatingMod, preserveExpMod, slotMod, *Mod 群（隠匿値修正は持たない） |
| **combiner** | base + outfitBase | combine `{source1, source2, appearance, params}`, isCombineActive, combatSpeedMod |
| **general** | base + outfitBase | なし |
| **organization** | base | なし |
| **lifePath** | base | lifePathType（origin/experience/encounter/空文字）, skillName |

## カスタムシート有無

| カスタムシートあり | 備考 |
|---|---|
| style, miracle, generalSkill, styleSkill, organization | 各型専用のシート |
| weapon, armor, ianus, cyborg, tron, tap, vehicle, residence, combiner, general | TokyoNovaOutfitSheet |
| housingArea | TokyoNovaHousingAreaSheet |
| lifePath | TokyoNovaLifePathSheet |

## styleSkill 特有の注意

- `miracleRewrite` — 神業書き換え技能（区分 `unique = miracleChange`）の設定。`targetKey`（書き換える神業の識別キー・指定は必須で未指定は申し出ない）／`effect`（`ref`=別の神業と同じ・`own`=この技能の用途）／`refUuid`／`description`（独自効果型の効果文＝効果文は必ず書き換わるため選択は持たない）／`rewriteCondition`＋`condition`（経験点の取得条件・既定オフ）
- `unique` の initial は `"none"`
- `timing[]` は styleSkill 固有（複数可の配列）。アウトフィットは単一の `timing` を持たない（タイミングは用途側で管理）

## usage テンプレート

判定システムの基盤。

- `usage-list.hbs` — edit ハンドラ `_onUsageEdit`
- `usageCreate` アクション（`TokyoNovaItemSheet._onActionCreate`）— 用途タイプを選んで用途を作る（選択肢は `usageTypeLabelsFor`）

## アウトフィット系の modeValueField

`{mode: "none"|"value"|"reference", value: Number}` 構造を `modeValueField()` ヘルパー（`helpers.mjs`）で統一。
「0」と「そもそもない」を区別するため、none 時はシートで「-」表示。reference は「解説参照」と表示し、数値入力を隠す。

## extensible スロット

`slots[] = [{kind, count: {mode,value}}]` プール方式。
kind 6 種（`SLOT_KINDS`、`scripts/data/item/common/extensible.mjs`）：`normal`（スロット）/ `surface`（表層意識）/ `deep`（深層意識）/ `unconscious`（無意識）/ `software`（ソフトウェア）/ `hardware`（ハードウェア）。
装備側はスロット数のみを設定。オプション品との連携先 kind は `parentSlotKind` で記録。

## ヘルパー関数（`scripts/data/item/helpers.mjs`）

- `defenceField()` — armor/cyborg/vehicle 共用
- `attackField()` — weapon/cyborg 共用
- `modeValueField(choices?)` — `{mode,value}` SchemaField（全アウトフィット型で共用）
- 部位まわりの純関数は `scripts/data/item/part-helpers.mjs`: `computePartOccupancy` / `computeHostOccupancy` / `formatPartDesignation` / `joinPartDesignations`（コンバイン併記は「部位1+部位2」）等

## 参照

- DataModel: `scripts/data/item/*.mjs`
- カテゴリ定義: `scripts/data/item/outfit-categories.mjs`
- 装備品ルール: [Outfits.md](../Game_Rules/Outfits.md)

## スタイル技能の数値供給フィールド

`StyleSkillDataModel` に `damageBonusCategories`（physical/mental/socialのBoolean、各initial=true）、`guardBonusSelf`（式文字列、initial空）、`guardBonusSelfStackable`（Boolean、initial=false）を持つ。前者は既存 `damageBonusSelf` の供給先制限、後二者はパリー受け値への寄与。技能編集画面で設定する。用途の既存guardフィールドを再利用し、専用の受け値計算機構は持たない。
