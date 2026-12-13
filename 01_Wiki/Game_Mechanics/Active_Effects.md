# ActiveEffect キーリファレンス

2026-10-09の作業ツリーの実装に対応。AEの変更キーは変更先を指定し、値に書くFormulaは参照元を指定する。変更キーに `@` は付けない。式は [Formula_Reference.md](Formula_Reference.md) を参照。

## 種類と適用先

| 種類 | 用途 |
|---|---|
| 通常AE | キャラクターの能力値・所持技能・判定・ダメージ・状態 |
| 付与AE（type: enchantment） | アウトフィットの性能・構造属性 |

付与AEはアウトフィットに適用する。Actor標準転送・判定／ダメージ補正収集から除外され、ステータスと状態フラグも保存時に除去される。

- 自動適用オンの付与AEは「準備先に適用」「対象を選択して適用」のどちらか一つを指定する。選択対象は同じActorが所持する別のアウトフィット。
- 自動適用オフでは、準備先・選択対象・自身のいずれか一つ、または未指定。未指定なら用途カードのドロップ欄で付与先アウトフィットを指定する。
- 自動適用オフの通常AEは使用時付与用の定義。アウトフィット由来のパッシブ通常AEは準備済みまたは準備不要の場合に有効。
- 転送・付与済みコピーは元定義の自動適用設定と区別する。無効化・抑制された効果は適用しない。

## 通常AE：能力値・技能

`<能力>` は `reason`、`passion`、`life`、`mundane`。`<key>` は所持技能の `system.identificationKey`。

| 変更キー | 内容 |
|---|---|
| `system.abilities.<能力>.value` / `.control` | 能力値／制御値の実効値 |
| `system.cs.base` / `system.cs.value` / `system.cs.current` | CSベース／CS／CSカレント |
| `system.ar.max` | 付与ARの実効値 |
| `system.bounty.preact` | プレアクトで獲得する報酬点への修正（2026-12-14・案3）。プレアクトの報酬点＝【外界】＋この値（0未満にはしない）。アクト開始の自動設定（`buildPreActInit`）とシートの報酬点の再計算が読む（GPウィナー・別れた家族 など） |
| `system.combatSpeed.current` / `system.actionRank.value` | 【CSカレント】／【AR】そのもの（2026-12-14）。キャラクターに付いた効果だけが効き、効果がある間は保存値より優先する（CSカレントは表示・行動順が読む実効値 `combatSpeed.currentTotal` に、AR は現在の AR に着地）。他の対象の【AR】・【CSカレント】を変える効果は、用途の「適用される効果」（攻撃ならダメージ時の効果）で対象に付ける、持続「カット中」の効果で表す。【AR】は方式「加算」（例 −1・2026-12-14 ユーザー指示。AR は2以上にもなるため上書きにしない）、【CSカレント】は方式「上書き」。カットの終わりで消え、保存値に戻る。効果で変わった【AR】は0未満にしない。AR を書き込む処理（用途のコストの消費・メジャーアクションの消費・負傷による減少・カット進行の巻き戻しの記録・シートの「−」「＋」と現在AR の入力欄）は、効果を引く前の保存値（`storedActionRank`）から計算する。効果込みの値から計算すると、効果の分が保存値にも入り二重に引かれるため。`system.cs.current` は次のセットアップの決定に足す値で、こちらとは別 |
| `system.characterDefence.S` / `.P` / `.I` | キャラクターの防御力への加算（2026-12-13）。防具・義体・ヴィークルの合計（`aggregateDefence`）に足し、ダメージ算出とアウトフィットタブの防御力の表示が同じ値を読む。素のキー `system.defence.S` は効果が乗る品自身の防御力のため、別の名前空間にした。準備していない品の効果は乗らない |
| `system.guard.parry` | 自分がパリーしたときの受け値への加算（2026-12-13）。パリーが成立したとき（ファンブル・スート不一致でないとき）だけ、受け値の内訳に効果名で加わる。式は判定の結果（`@achievement` など）を参照できる。武器の受け値そのものを変える `system.guard.value` とは別 |
| `system.condition.dealt.<種別>` / `system.condition.taken.<種別>` | 与える／受けるBSの強度への加算（2026-12-13）。用途の適用効果で状態を付けるとき、使用者の dealt と付与先の taken を強度に足す。結果は0未満にしない。強度の欄がある種別だけ。数字をカードで決める前の［衰弱］には足さない。RL が任意に付ける効果には足さない |
| `system.condition.<種別>.modifier` | 自分が受けているBSによる修正を変える（2026-12-14）。値はルール文の修正の値（マイナスで書く）。上書き＝その修正に変更（INSコーヒープレミアム: 酩酊（小）を -1・酩酊（大）を -3）、加算＝修正に足す（UDOコーヒー: 衰弱に +1）。修正はプラスにならない（最大0）。数値の修正を持つBS（酩酊・衰弱）と、狼狽のメジャーアクションへの修正（ラミアロウアー: 0 に変更）が対象。値は数字だけ |
| `system.bodySlot.<部位キー>.capacity` | 身体部位の容量 |
| `system.baseAttack.damageType` | 生身のダメージ種別（S/P/I/X） |
| `system.handMaxSizeMod` | 手札上限修正（ネイティブ適用の例外） |
| `system.skill.<key>.level` | 一般技能・スタイル技能の実効レベル |
| `system.skill.<key>.usesBounty` | 技能の報酬点使用可否 |
| `system.skill.<key>.uses.max` / `.uses.type` | 他の技能の使用回数の最大値／種別（期間）を変える（2026-12-13・本体 `e842e39`。〈ハヤブサⅢ〉「〈ハヤブサ〉の使用回数制限を1カットに1回に変更する」）。種別の上書きは対象の技能の実効の種別 `uses.typeTotal` に着地し、設定の種別は変えない。制限の一覧と期間の境界での回復は実効の種別を読む |
| `system.skill.<key>.suits.spade` / `.heart` / `.diamond` / `.club` | 技能の使用可能スート |
| `system.skill.<key>.qualification.<資格キー>` | 技能の行動資格のオン/オフ（2026-12-12）。資格キーは `reaction`（すべて）・`dodge`・`parry`・`physicalReaction`・`mentalReaction`・`socialReaction`・`moveBlockReaction`・`escapeBlockReaction`・`checkReaction`。値はオン/オフの選択。リアクションの照合だけが読み、技能シートの資格の欄と用途の自動入力は素の資格のまま（〈獣の巣〉〈剣圧〉） |

技能キーは末尾 `*` による前方一致も受理する。`system.skill` は技能型に限定され、同じ識別キーのアウトフィットには適用しない。値バフは原則として実効値を変更し、編集用の素値を保持する。

## 通常AE：判定

| 変更キー | 適用範囲 |
|---|---|
| `system.check.all` | 能力値判定・技能判定全般（制御判定を除く） |
| `system.check.<能力>` / `system.controlCheck.<能力>` | 能力値判定／制御判定 |
| `system.check.<key>` | 指定技能判定（末尾 `*` 可） |
| `system.check.style.<key>` / `system.check.works.<key>` | スタイル／組織の技能判定 |
| `system.check.society.nation` / `.city` / `.industry` / `.organization` | 社会技能の下位区分 |
| `system.check.unique.<特殊の値>` | スタイル技能の「特殊」がその値の技能の判定（例 `troopAcquire`＝トループ取得技能・2026-12-13） |
| `system.check.comboSkill.single` | 「技能：単独」のスタイル技能の判定（2026-12-13） |
| `system.check.withAbility.<能力値>` | その能力値を使った判定（能力値判定と技能判定・2026-12-13）。能力値はカードのスートで決まるため、カードを出した後の判定修正の算出で照合する。制御判定には乗らない |
| `system.check.general.alone` | 一般技能1つだけで、組み合わせない判定（2026-12-13）。他の技能と組み合わせた判定・スタイル技能だけの判定には乗らない |
| `system.check.society.<下位区分>.appearance` | その社会下位区分（国家・都市・業界・団体）の技能による登場判定（2026-12-13）。登場判定でない判定には乗らない |
| `system.check.all.appearance` / `.information` | 登場判定／情報収集判定 |
| `system.check.all.appearance.<area>` | 指定エリアへの登場判定 |
| `system.check.<key>.appearance` / `.appearance.<area>` / `.information` | 指定技能の特殊判定 |
| `system.check.<key>.<action>` | 指定技能のアクションタイミング限定判定 |
| `system.check.<usageType>` | 指定用途タイプの判定 |
| `system.check.meleeAttack` / `.rangedAttack` | 白兵攻撃／射撃攻撃の判定 |
| `system.check.cardValue` | 使用カードの数字を選択値で上書き |
| `system.check.suitChange` | スート変更許可マーカー（値不要） |

`<action>` は `major`、`minor`、`reaction`、`move`、`auto`、`explanation`、`other`。アクションタイミングの場合のみ一致する。

`<usageType>` は `physicalAttack`、`mentalAttack`、`socialAttack`、`dodge`、`parry`、`mentalReaction`、`socialReaction`、`moveBlockReaction`、`escapeBlockReaction`、`reaction`、`move`、`escape`、`treatment`、`repair`、`modification`、`purchase`、`covering`、`declaration`。

`system.check.melee` は〈白兵〉技能、`system.check.meleeAttack` は白兵攻撃を指定する。判定補正は実行時に評価する。

## 通常AE：ダメージ・状態

`<系統>` は `physical`、`mental`、`social`。省略可能なキーで系統を省略すると全系統。

| 変更キー                                                               | 意味                               |
| ------------------------------------------------------------------ | -------------------------------- |
| `system.damage.dealt` / `system.damage.dealt.<系統>`                 | 与えるダメージへの加算                      |
| `system.damage.dealt.meleeAttack` / `.rangedAttack`                | 白兵／射撃攻撃のダメージへの加算                 |
| `system.damage.taken` / `system.damage.taken.<系統>`                 | 受けるダメージへの加算（負なら軽減）               |
| `system.damage.taken.S` / `.P` / `.I` / `.X`                       | 肉体ダメージ種別を指定した加算                  |
| `system.damage.vsStyle.<key>` / `system.damage.vsWorks.<key>`      | 対象のスタイル／組織を条件とする加算               |
| `system.damage.fromStyle.<key>` / `system.damage.fromWorks.<key>`  | 攻撃者のスタイル／組織を条件とする被ダメージ加算         |
| `system.damage.fromStyleSkill.<key>` | 攻撃に使ったスタイル技能のスタイルを条件とする被ダメージ加算（2026-12-13）。攻撃の判定に参加したスタイル技能（判定中に足した技能も含む）の `system.style` を攻撃カード・ダメージカードの `attackSkillStyles` に記録して照合する。攻撃者がそのスタイルを持つだけでは合致しない。記録の無い古いカードは空 |
| `system.damage.vsWet` / `system.damage.vsNotWet`                   | 対象がウェット／非ウェットなら加算（末尾に `.<系統>` 可） |
| `system.damage.reductionSkill` / `.<系統>` / `.<技能の key>`         | ［ダメージ軽減技能］の軽減量を増やす（値は正）。ダメージのカードの「このダメージを修正する技能を使う」で［ダメージ軽減技能］が参加したとき、1回の使用につき1回足す。`.<技能の key>` はその技能が参加したときだけ |
| `system.damage.replaceTag.<元タグ>` / `system.damage.addTag.<元タグ>`    | タグ置換／追加。値はタグキー                   |
| `damage.replaceEntry.<チャート>.<番号>` | 自分が受けるダメージのチャートの、その番号の項目の効果を変える（2026-12-14）。値は受ける状態のキー（「,」で複数）。例 剣龍 `damage.replaceEntry.physical.17` = `weakness`、フェイシャルリム `damage.replaceEntry.physical.18` = `weakness`。負傷（番号・治療）は残り、その項目の効果（付ける状態・負傷そのものの効果・AR の減少・派生ダメージ）は起きず、値の状態を受ける。チャートは physical / mental / social |
| `damage.dealtReplaceEntry.<チャート>.<番号>` | 武器に持たせる。その武器を使った攻撃で、相手のチャートのその番号の項目の効果を変える（2026-12-14）。例 ゲシュペンスト `damage.dealtReplaceEntry.physical.19` = `dead`、キルナイン（準備先に適用）`damage.dealtReplaceEntry.physical.9` = `doped-major`。攻撃に使った武器の効果だけを読む。受ける側の置き換えと同じ番号なら、こちらを使う |
| `system.ignore.all` / `system.ignore.bs` / `system.ignore.bs.<種別>` | 状態の効果を無視するマーカー                   |
| `ignore.bs.<種別>.reaction` | リアクションの判定でだけ、その状態の効果を無視する（2026-12-14・〈シェイクオフ〉）。達成値への修正と、その判定の制御値への修正の両方 |
| `system.ignore.damage` / `system.ignore.damage.<系統>`               | ダメージ由来の状態の効果を無視するマーカー            |

無視キーは値不要。状態・負傷の記録自体は削除しない。

## 付与AE：数値・特性

適用先はAE設定で指定する。以下は付与先アウトフィット自身の属性。対象型に存在しない属性は新設しない。

| 変更キー | 内容 |
|---|---|
| `system.attack.value` / `system.guard.value` | 攻撃力／受け値 |
| `system.attack.damageType` | ダメージ種別（S/P/I/X） |
| `system.defence.S` / `.P` / `.I` | 防御力 |
| `system.buy` / `system.hide` / `system.preserveExp` | 購入値／隠匿値／常備化経験点 |
| `system.appearancePenalty` / `system.hack` / `system.controlMod` | 危険値／電脳制御値／制御値修正 |
| `system.FAValue` | フルオート値 |
| `system.speedFactor` / `system.passenger` | 移動力／乗員数 |
| `system.cycle` / `system.combatSpeedMod` | サイクル／CS修正 |
| `system.appearanceTarget` / `system.cyberSecurity` / `system.analogSecurity` | 住宅施設の各値 |
| `system.uses.max` / `system.ammo.max` | 使用回数／装弾数の実効最大値 |
| `system.range.step` / `system.range.stepMax` | 武器の射程を段階で足す（数・加算）と、足したときの上限の段階（`close`/`short`/`middle`/`long`/`superLong`・上書き）（2026-12-13・ロングボウ「射程に＋1段階する（最大で中）」）。最低・最大の射程をそれぞれずらす。上限を超えては足さず、もとから上限より長い射程は短くしない。上限が無ければ超遠まで。攻撃の射程とアウトフィットタブの表示は足した射程を読む |
| `system.slot.capacity` / `system.slot.<種別>.capacity` | 通常／名前付きスロットの容量 |
| `system.equip.required.<部位キー>` / `system.equip.alternative.<部位キー>` | 必須／代替部位の追加。値は0以上の整数となる式（0は追加なし） |
| `system.name` | 名前装飾。値の `{}` は現在名に置換。なければ全置換 |

名前付きスロットには `surface`、`deep`、`unconscious`、`software`、`hardware` などを使い、存在する種別だけを変更する。

真偽の特性キーは `system.isFullAuto`、`system.isLaser`、`system.isFleshChange`、`system.isCyber`、`system.isMutantOrgan`、`system.isShiki`、`system.noPrepareRequired`、`system.isConsumption`、`system.isMalfunction`、`system.isDestroyed`。オン／オフを選ぶ。`isAction`・`noCombo` は対象外。

## 付与AE：構造属性

| 変更キー | 値・操作 |
|---|---|
| `system.outfitCategories` | 分類の行操作（追加・指定行の変更・削除・全体置換） |
| `system.equip.rows` | 装備部位の行操作（追加・指定行の変更・削除・全体置換） |
| `system.majorCategory` / `system.minorCategory` | 主分類のみ変更。通常の小分類変更時は大分類も補完 |
| `system.additionalCategories` | 旧形式。副分類を追加／副分類配列全体を上書き |
| `system.equip.parts` | 旧形式。部位行の追加／部位配列全体を上書き |
| `system.equip.relation` / `system.equip.optional` | 旧形式。全部位行の requirement／optional にも反映 |
| `system.range.min` / `system.range.max` / `system.attackArea` | 射程／攻撃範囲 |
| `system.isMeleeWeapon` / `system.isRangedWeapon` / `system.canStun` | 白兵武器／射撃武器／スタン可能 |
| `system.shikiType` / `system.combatSpeedModGhostIgnore` | 式神タイプ／ゴースト時のCS修正無視 |
| `system.buy.mode` / `system.hide.mode` / `system.guard.mode` | 値の方式（属性ごとの選択肢） |
| `system.<属性>.mode` | preserveExp、appearancePenalty、hack、defence、controlMod、speedFactor、passenger、cycle、combatSpeedMod の方式（none/value/reference） |
| `system.uses.isLimit` / `system.uses.type` / `system.ammo.isLimit` | 使用回数制限／回復区分／弾数制限 |
| `system.exclusive` | 専用条件の行を追加／上書き |
| `system.description` / `system.img` | 説明（追加／上書き）／画像（上書き） |
| `system.operateSkillKey` / `system.housingArea` / `system.useHousingAreaDrop` | 操縦技能キー／住宅エリア参照文字列／住宅エリア利用 |

選択・真偽・上書き専用文字列は上書きに固定し、保存時も検証する。構造属性は派生計算前の実効データへ適用し、解除時に素値へ戻す。

## 分類・部位の行操作（2026-10-09）

分類キーの全一覧と保存先は [Outfit_Category_Keys.md](../Documents/Outfit_Category_Keys.md)。部位の必須／選択候補・任意・表示は [Outfits.md](../Game_Rules/Outfits.md)。

`system.outfitCategories` と `system.equip.rows` は変更タイプを「上書き」に固定し、操作フォームで次を選ぶ。AEの「上書き」は変更タイプであり、行操作の「全体置換」とは別。

| operation | 分類 | 部位 |
|---|---|---|
| `add` | 副分類を追加 | 行を追加 |
| `update` | 指定行の項目を変更 | 指定行の項目を変更 |
| `remove` | 指定副分類を削除（主分類は削除不可） | 指定行を削除 |
| `replace` | 全体を置換。先頭が主分類、残りが副分類。空配列不可 | 全体を置換。空配列も可 |

対象は固定ID、または項目の一致条件で指定する。主分類は予約ID `primary`、副分類と部位は保存された `rowId` を使用する。既存行には読込時の互換移行でIDを補い、新規行にもIDを付け、編集・並べ替え時は保持する。配列番号を対象IDにしない。部位の削除・置換時は、占有候補 `partOrChoice` の番号を行IDから引き直す。

条件は指定した全項目の完全一致。対象なし、または複数一致で「一致する全行」がオフの場合は、その操作を適用しない。無効な項目・分類の矛盾も停止し、対象Item Sheetに理由を表示する。他のAE変更まで一括取消しする処理ではない。

フォームの「変更しない」は元の値を保持する。自由記述は変更チェックを付けてから編集し、未変更と空文字への変更を区別する。「行を選ぶための参照装備」は候補確認用であり、実際の付与先はAEの適用先設定で決まる。

保存値はJSON。例えば「防具の副分類を持つ行」の小分類を変更する場合：

```json
{"operation":"update","selector":{"mode":"condition","match":{"major":"armor"},"all":false},"changes":{"minor":"armorGear"}}
```

この条件は主分類にも一致し得る。特定の副分類だけを指定する場合は `{"mode":"id","id":"対象のrowId"}` を使用する。`add` / `replace` は `rows`、`update` は `selector` と `changes`、`remove` は `selector` を持つ。

分類の変更項目は `major` / `minor` / `majorOther` / `minorOther`。通常の小分類から親大分類を補完し、`reference` / `other` は既存の大分類を保持する。大分類だけの変更で既存小分類と矛盾する場合は、小分類も指定するか未選択を明示する。

部位では `kind`、`requirement`、`optional`、`value`、`partKey`、`slots`、`refSubKind`、`hostMajor`、`hostMinor`、`hostMinorExclude`、`hostFeature`、`hostKey` を行ごとに変更できる。`rowId` 自体は変更項目にしない。

AEの結果は派生計算前の実効データに適用する。元データへ書き込まず、無効化・解除で戻る。編集フォームにも実効値を焼き込まない。旧形式の分類・部位キーも互換用に残るが、新規設定は行操作を使用する。

実装は `scripts/rules/outfit-row-operations.mjs`、`scripts/rules/enchantment-attributes.mjs`、`scripts/ui/outfit-row-operation-editor.mjs`。純関数・スキーマ・DOMフォームはローカルテスト済み。Foundry実機での操作・再保存は未検証。

## 条件・評価・重複・持続

条件はキーの角括弧に書き、複数条件は `;` で区切る。解析・比較は `parseEffectConditions` / `evalEffectConditions` に従う。数値変更は定数または決定的な式と、加算・上書き・乗算・上限／下限のモードを使う。選択値・文字列・マーカーは各表の規約を優先する。

恒常の数値変更はリテラル値を先に、式を後に適用する。方式「下げる」（上限）・「上げる」（下限）の行だけは、数字の値・式の値の両方の段の後にまとめて適用する（数字の上限の後に式の加算が来て上限を越えないように・2026-12-13 本体 `fix: 効果の上限・下限を、式の加算の後に効かせる`）。式同士の循環参照を前提にしない。使用回数の最大値の式はAE適用前に評価され、その後最大値へのAEが乗る。容量変更で消費済み回数・弾数を巻き戻さない。

**この判定・この攻撃についての条件（2026-12-14）**: 判定の修正（`check.*`）・与えるダメージ（`damage.dealt*`）・受けるダメージ（`damage.taken*`）・パリーの受け値（`system.guard.parry`）・`uses.free.*` のキーには、角括弧に次の条件を書ける。当てはまれば 1、当てはまらなければ 0 として比べる（例 `[combined.stealth==1]`、`[weapon.flesh==0]`）。判定・攻撃の情報が無いところでは、これらの条件を持つ行は乗らない。これ以外の条件は今までどおり。
- `combined.<識別キー>`: この判定・攻撃に、その技能が組み合わされている。末尾 `*` で前方一致。受けるダメージでは相手の攻撃に組み合わされた技能（ノイザーコート）
- `weapon.self`: この効果を持つアイテムが、この攻撃・このパリーに使った武器（ヴォーパル・アサシンヘア）
- `weapon.laser` / `weapon.flesh`: 攻撃に使った武器がレーザー武器 / “生身”（生身を書き換える武器を含む。物理攻撃だけ）。リアクション・受けるダメージ・パリーでは相手の攻撃の武器（クリスタルコート・守人の指輪・AD：テクニカル）
- `timing.<アクション名>`: この判定のタイミング。`major` はイニシアチブのメジャーを含む（〈実況中継〉＝`[timing.major==0;timing.reaction==0]`）
- `bounty.used`: この判定で報酬点を使った。報酬点を使った後に足す（マネージメントブレイン）
- `covering.self`: このダメージをカバーで代わりに受けていて、そのカバーの判定にこの効果を持つ技能を組み合わせた（〈女神の慈愛〉）

`uses.free.<識別キー>`（2026-12-14）: その技能の使用回数を消費しない。消費の行から外すので、使用回数が0でも使える（〈霞斬りⅡ〉＝`uses.free.<霞斬りの識別キー>`）。

同一AEの重複と式の参照重複は別の照合。式の重複は [Formula_Reference.md](Formula_Reference.md) を参照。

**「重複可」1つの規則（2026-12-13 ユーザー指示・本体 `dc5dbaa`。「組み合わせても重複しない」を廃止して統合）**:
- 原則: 1つの技能やアウトフィットの効果から、1回の判定が受ける修正は1回分。効果の対象は技能ではなく、その技能で行う判定であり、技能を組み合わせても1回の判定である。ダメージの算出も同じ。
- 「重複可」の無い AE: 1回の判定（またはダメージの算出）で当たった行のうち、最も効果の大きい1行だけを採る（例: 銭蜘蛛＝〈知覚〉〈隠密〉〈電脳〉各 +1 で〈知覚〉と〈電脳〉を組み合わせても +1）。マイナスの修正は重いほうが「効果の大きい」1行（例: 〈知覚〉-1・〈電脳〉-2 の効果で両方を組み合わせれば -2。2026-12-13 ユーザー確定）。同じ効果のインスタンスが複数あれば、最も効果の大きい1つ（攻撃側＝最大・受けるダメージ＝最小）。
- 「重複可」のある AE: 当たった行を全て足す。同じ AE の重ねがけも足す。
- 数える単位は AE 1つ。辞典では1つの効果は AE 1つで表している。
- 旧フラグ `noComboStack` は読まない。設定画面の欄は外し、ワールドの AE からは移行（データ版 11）で、辞典の48件からも消した。辞典で値が変わる AE は無い（2行以上の判定・ダメージの行を持ち旧フラグの無い12件は、1回の計算で当たる行が1つだけ）。
- 2026-07-17 の是正（「1つの効果の行はすべて合算」・[Audit_and_Review.md](../../02_System/Audit_and_Review.md)「是正追補」）は、この指示で改めた。

効果時間 `nextCheck`（判定1回）は使用時に付与された実体を対象とし、通常判定は完了処理後、攻撃はダメージ解決後に失効する。パッシブ定義・転送コピーを消費しない。中止では消費せず、シーンをまたいで保持し、アクト終了で失効する。

## 設定例

| 目的 | 種類 | 変更キー | モード | 値 |
|---|---|---|---|---|
| 生命を2増やす | 通常 | `system.abilities.life.value` | 加算 | `2` |
| 〈白兵〉判定を2増やす | 通常 | `system.check.melee` | 加算 | `2` |
| 白兵攻撃ダメージを3増やす | 通常 | `system.damage.dealt.meleeAttack` | 加算 | `3` |
| Pダメージを3軽減 | 通常 | `system.damage.taken.P` | 加算 | `-3` |
| 指定先の攻撃力を2増やす | 付与 | `system.attack.value` | 加算 | `2` |
| 指定先の名前を装飾 | 付与 | `system.name` | 上書き | `{}（強化）` |

## 旧キーとの対応

| 旧表記 | 現在の公開キー／設定 |
|---|---|
| `check.*` / `controlCheck.*` / `damage.*` / `ignore.*` | 先頭に `system.` を付ける |
| `system.ability.life` / `system.control.life` | `system.abilities.life.value` / `.control` |
| `system.partSlot.<部位>` | `system.bodySlot.<部位>.capacity` |
| `system.attack` / `system.attack.total` | `system.attack.value` |
| `system.guardValue` / `.value` / `.total` | `system.guard.value` |
| `system.guardValue.mode` | `system.guard.mode` |
| `name` | `system.name` |
| `system.slot.normal.capacity` | `system.slot.capacity` |
| `item.<技能キー>.system.levelTotal` | `system.skill.<技能キー>.level` |
| `item.<アウトフィットキー>.system.*` | 付与AEの適用先設定＋対象属性の `system.*` |

旧キーの受理と保存データの移行完了は別。`system.category.<分類>.<属性>` や旧識別キー指定は互換経路として存在するが、新規の個別付与は型と適用先設定で表す。`system.self.*`、`system.parent.*`、`item.self.system.*`、`item.parent.system.*` はAE変更キーとして使わない。

## 実装の参照先

- 公開キー・候補: `scripts/rules/ae-public-keys.mjs`、`scripts/core/effect-config-inject.mjs`
- キー解析・適用可否: `scripts/data/item/helpers.mjs`
- 型・付与先: `scripts/rules/ae-kind.mjs`
- 構造属性: `scripts/rules/enchantment-attributes.mjs`
- 実効値の適用: `scripts/data/actor/common/character-base.mjs`
- 用途からの付与: [Usage_System.md](Usage_System.md)

過去の設計・移行経緯は `02_System/AE_*_2026-09-20.md` を参照。本ページは現在の入力リファレンス。
