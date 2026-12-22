# ActiveEffect キーリファレンス

AEの変更キーは変更先を指定し、値に書くFormulaは参照元を指定する。変更キーに `@` は付けない。式は [Formula_Reference.md](Formula_Reference.md) を参照。

## 種類と適用先

| 種類 | 用途 |
|---|---|
| 通常AE | キャラクターの能力値・所持技能・判定・ダメージ・状態 |
| 付与AE（type: enchantment） | アウトフィットの性能・構造属性 |

付与AEはアウトフィットに適用する。Actor標準転送・判定／ダメージ補正収集から除外され、ステータスと状態フラグも保存時に除去される。

- 自動適用オンの付与AEは「準備先に適用」「対象を選択して適用」「置き換えた・増やした部位に準備したものに適用」（`flags.applyToEquipped`）のどれか一つを指定する。選択対象は同じActorが所持する別のアウトフィット。
- 「置き換えた・増やした部位に準備したものに適用」: 効果を持つアウトフィットが置き換えた部位、または効果で増やした部位に装備しているアウトフィットに写す（グリフォン「この部位に準備した白兵武器の受けに＋2」＝`system.guard.value[melee==1]` に＋2）。効果を持つアウトフィットを準備していないときは写さない。どのアウトフィットがどの部位に装備しているかは [Outfits.md](../Game_Rules/Outfits.md) の「置き換える部位と装備先」で決まり、装備先・準備・部位の数が変わるたびに写し直す。実装: `planPartUnits`（`scripts/rules/part-units.mjs`）・`rematerializeEquippedTransfers`（`scripts/core/item-transfer.mjs`）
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
| `system.bounty.preact` | プレアクトで獲得する報酬点への修正。プレアクトの報酬点＝【外界】＋この値（0未満にはしない）。アクト開始の自動設定（`buildPreActInit`）とシートの報酬点の再計算が読む（GPウィナー・別れた家族 など） |
| `system.combatSpeed.current` / `system.actionRank.value` | 【CSカレント】／【AR】そのもの。キャラクターに付いた効果だけが効き、効果がある間は保存値より優先する（CSカレントは表示・行動順が読む実効値 `combatSpeed.currentTotal` に、AR は現在の AR に着地）。他の対象の【AR】・【CSカレント】を変える効果は、用途の「適用される効果」（攻撃ならダメージ時の効果）で対象に付ける、持続「カット中」の効果で表す。【AR】は方式「加算」（例 −1・AR は2以上にもなるため上書きにしない）、【CSカレント】は方式「上書き」。カットの終わりで消え、保存値に戻る。効果で変わった【AR】は0未満にしない。AR を書き込む処理（用途のコストの消費・メジャーアクションの消費・負傷による減少・カット進行の巻き戻しの記録・シートの「−」「＋」と現在AR の入力欄）は、効果を引く前の保存値（`storedActionRank`）から計算する。効果込みの値から計算すると、効果の分が保存値にも入り二重に引かれるため。`system.cs.current` は次のセットアップの決定に足す値で、こちらとは別 |
| `system.characterDefence.S` / `.P` / `.I` | キャラクターの防御力への加算。防具・義体・ヴィークルの合計（`aggregateDefence`）に足し、ダメージ算出とアウトフィットタブの防御力の表示が同じ値を読む。素のキー `system.defence.S` は効果が乗る品自身の防御力のため、別の名前空間にした。準備していない品の効果は乗らない |
| `system.fleshGuard` | “生身”の受け値への加算。生身でパリーしたときの受け値、戦闘タブの生身の受け値の表示、式の生身の受け値（`@weapon-parry.guard.value`）が同じ値を読む。素のキー `system.guard.value` は効果が乗るアイテム自身の受け値のため、別の名前にした。準備していないアイテムの効果は乗らない（バンブーボーン・マッスルカーテン） |
| `system.controlAgainst.physical` / `.mental` / `.social` | 攻撃を受けるときの自分の制御値への修正。その系統の攻撃の対象になったとき、リアクションしない（制御値で受ける）ときと対決欄の無い攻撃で目標値になる制御値に足す（攻撃する側の `system.opposingControl` と合わせて、最低0）。攻撃の対象の行を作るときに、攻撃される側の効果から集める。判定・攻撃の条件は見ない。キャラクターの状態の条件は書ける（護部＝`system.controlAgainst.physical` に `@cut.others.prepared.key.guardian_unit + 1`）。実装: `gatherControlAgainstSources`・`targetControlValue`（`scripts/flow/attack-flow.mjs`） |
| `system.opposingControl` | 攻撃の目標値になる対象の制御値への修正。攻撃の判定のときに攻撃する側の効果から集め（この判定・この攻撃についての条件を書ける）、攻撃の記録（`opposingMods.control`）に載せる。リアクションしない対象の命中は、制御値にこの修正を足した値（最低0）と比べる。対象の制御値そのものは変えない（ヴォーパル＝`system.opposingControl[weapon.self==1;combined.stealth==1]` に −10） |
| `system.guard.parry` | 自分がパリーしたときの受け値への加算。パリーが成立したとき（ファンブル・スート不一致でないとき）だけ、受け値の内訳に効果名で加わる。式は判定の結果（`@achievement` など）を参照できる。武器の受け値そのものを変える `system.guard.value` とは別 |
| `system.condition.dealt.<種別>` / `system.condition.taken.<種別>` | 与える／受けるBSの強度への加算。用途の適用効果で状態を付けるとき、使用者の dealt と付与先の taken を強度に足す。結果は0未満にしない。ダウングレード・アップグレードは足した後の強度に効く（PPスキン＝最低1）。受ける邪毒の強度を下げる効果（スカベンジャーコート・PPスキン）もこのキーで書く（`system.condition.<種別>.modifier` は数値の修正を持つBSだけ）。強度の欄がある種別だけ。数字をカードで決める前の［衰弱］には足さない。RL が任意に付ける効果には足さない |
| `system.condition.<種別>.modifier` | 自分が受けているBSによる修正を変える。値はルール文の修正の値（マイナスで書く）。上書き＝その修正に変更（INSコーヒープレミアム: 酩酊（小）を -1・酩酊（大）を -3）、加算＝修正に足す（UDOコーヒー: 衰弱に +1）。修正はプラスにならない（最大0）。数値の修正を持つBS（酩酊・衰弱）と、狼狽のメジャーアクションへの修正（ラミアロウアー: 0 に変更）が対象。値は数字だけ |
| `system.bodySlot.<部位キー>.capacity` | 身体部位の容量（手乃目＝`eye-part` ＋1、ハンドレッグ＝`one-hand` ＋1 と `shoes` を上書き 0、マッスルデュオ＝`muscle` ＋2。増えた分はキャラクターの `partSlotsEffective`・`partSlotDeltas` に出る） |
| `system.category.ianus.slot.surface.capacity[prepared==1]` | IANUS の表層意識のスロットの数（相貌＝＋2、AEM＝＋1）。分類で IANUS を指し、準備している IANUS に写す |
| `system.baseAttack.damageType` | 生身のダメージ種別（S/P/I/X） |
| `system.handMaxSizeMod` | 手札上限修正（ネイティブ適用の例外） |
| `system.skill.<key>.level` | 一般技能・スタイル技能の実効レベル |
| `system.skill.<key>.usesBounty` | 技能の報酬点使用可否 |
| `system.skill.<key>.uses.max` / `.uses.type` | 他の技能の使用回数の最大値／種別（期間）を変える（〈ハヤブサⅢ〉「〈ハヤブサ〉の使用回数制限を1カットに1回に変更する」）。種別の上書きは対象の技能の実効の種別 `uses.typeTotal` に着地し、設定の種別は変えない。制限の一覧と期間の境界での回復は実効の種別を読む |
| `system.skill.<key>.suits.spade` / `.heart` / `.diamond` / `.club` | 技能の使用可能スート |
| `system.skill.<key>.qualification.<資格キー>` | 技能の行動資格のオン/オフ。資格キーは `reaction`（すべて）・`dodge`・`parry`・`physicalReaction`・`mentalReaction`・`socialReaction`・`moveBlockReaction`・`escapeBlockReaction`・`checkReaction`。値はオン/オフの選択。リアクションの照合だけが読み、技能シートの資格の欄と用途の自動入力は素の資格のまま（〈獣の巣〉〈剣圧〉） |

技能キーは末尾 `*` による前方一致も受理する。`system.skill` は技能型に限定され、同じ識別キーのアウトフィットには適用しない。値バフは原則として実効値を変更し、編集用の素値を保持する。

## 通常AE：判定

| 変更キー | 適用範囲 |
|---|---|
| `system.check.all` | 能力値判定・技能判定全般（制御判定を除く） |
| `system.check.<能力>` / `system.controlCheck.<能力>` | 能力値判定／制御判定 |
| `system.check.<key>` | 指定技能判定（末尾 `*` 可） |
| `system.check.style.<key>` / `system.check.works.<key>` | スタイル／組織の技能判定 |
| `system.check.society.nation` / `.city` / `.industry` / `.organization` | 社会技能の下位区分 |
| `system.check.unique.<特殊の値>` | スタイル技能の「特殊」がその値の技能の判定（例 `troopAcquire`＝トループ取得技能） |
| `system.check.comboSkill.single` | 「技能：単独」のスタイル技能の判定 |
| `system.check.withAbility.<能力値>` | その能力値を使った判定（能力値判定と技能判定）。能力値はカードのスートで決まるため、カードを出した後の判定修正の算出で照合する。制御判定には乗らない |
| `system.check.general.alone` | 一般技能1つだけで、組み合わせない判定。他の技能と組み合わせた判定・スタイル技能だけの判定には乗らない |
| `system.check.society.<下位区分>.appearance` | その社会下位区分（国家・都市・業界・団体）の技能による登場判定。登場判定でない判定には乗らない |
| `system.check.all.appearance` / `.information` | 登場判定／情報収集判定 |
| `system.check.all.appearance.<area>` | 指定エリアへの登場判定 |
| `system.check.<key>.appearance` / `.appearance.<area>` / `.information` | 指定技能の特殊判定 |
| `system.check.<key>.<action>` | 指定技能のアクションタイミング限定判定 |
| `system.check.<usageType>` | 指定用途タイプの判定 |
| `system.check.meleeAttack` / `.rangedAttack` | 白兵攻撃／射撃攻撃の判定 |
| `system.check.cardValue` | 使用カードの数字を選択値で上書き |
| `system.check.suitChange` | スート変更許可マーカー（値不要）。持つアイテムに使用回数の制限があれば、変えるたびにその使用回数を1消費し、残りが無ければ変えられない（フォーリングスター） |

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
| `system.damage.fromStyleSkill.<key>` | 攻撃に使ったスタイル技能のスタイルを条件とする被ダメージ加算。攻撃の判定に参加したスタイル技能（判定中に足した技能も含む）の `system.style` を攻撃カード・ダメージカードの `attackSkillStyles` に記録して照合する。攻撃者がそのスタイルを持つだけでは合致しない。記録の無い古いカードは空 |
| `system.damage.vsWet` / `system.damage.vsNotWet`                   | 対象がウェット／非ウェットなら加算（末尾に `.<系統>` 可） |
| `system.damage.reductionSkill` / `.<系統>` / `.<技能の key>`         | ［ダメージ軽減技能］の軽減量を増やす（値は正）。ダメージのカードの「このダメージを修正する技能を使う」で［ダメージ軽減技能］が参加したとき、1回の使用につき1回足す。`.<技能の key>` はその技能が参加したときだけ |
| `system.damage.replaceTag.<元タグ>` / `system.damage.addTag.<元タグ>`    | タグ置換／追加。値はタグキー                   |
| `damage.replaceEntry.<チャート>.<番号>` | 自分が受けるダメージのチャートの、その番号の項目の効果を変える。値は受ける状態のキー（「,」で複数）。例 剣龍 `damage.replaceEntry.physical.17` = `weakness`、フェイシャルリム `damage.replaceEntry.physical.18` = `weakness`。負傷（番号・治療）は残り、その項目の効果（付ける状態・負傷そのものの効果・AR の減少・派生ダメージ）は起きず、値の状態を受ける。チャートは physical / mental / social |
| `damage.dealtReplaceEntry.<チャート>.<番号>` | 武器に持たせる。その武器を使った攻撃で、相手のチャートのその番号の項目の効果を変える。例 ゲシュペンスト `damage.dealtReplaceEntry.physical.19` = `dead`、キルナイン `damage.dealtReplaceEntry.physical.9[target.wet==0]` = `doped-major`。攻撃に使った武器（と準備したオプション）の効果だけを読む。受ける側の置き換えと同じ番号なら、こちらを使う。条件 `[target.wet==0]` / `[target.wet==1]` で、ダメージを受ける対象がウェットでない / ウェットのときだけに限れる |
| `system.ignore.all` / `system.ignore.bs` / `system.ignore.bs.<種別>` | 状態の効果を無視するマーカー                   |
| `ignore.bs.<種別>.reaction` | リアクションの判定でだけ、その状態の効果を無視する（〈シェイクオフ〉）。達成値への修正と、その判定の制御値への修正の両方。`ignore.*` のキーの条件（`[level==3]` 等）は効果を持つアイテム自身の値で見る（〈シェイクオフ〉の酩酊（大）＝`system.ignore.bs.doped-major.reaction[level==3]`） |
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
| `system.range.step` / `system.range.stepMax` | 武器の射程を段階で足す（数・加算）と、足したときの上限の段階（`close`/`short`/`middle`/`long`/`superLong`・上書き）（ロングボウ「射程に＋1段階する（最大で中）」）。最低・最大の射程をそれぞれずらす。上限を超えては足さず、もとから上限より長い射程は短くしない。上限が無ければ超遠まで。攻撃の射程とアウトフィットタブの表示は足した射程を読む |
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

## 分類・部位の行操作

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

実装は `scripts/rules/outfit-row-operations.mjs`、`scripts/rules/enchantment-attributes.mjs`、`scripts/ui/outfit-row-operation-editor.mjs`。

## 分類で、ほかのアイテムの値を変える

「携帯しているアウトフィットの電制に＋2」（サイバーコート）のように、同じキャラクターが持つほかのアイテムの値を、分類で指して変える効果は、キー `system.category.<分類キー>.<属性>` で書く。属性は「付与AE：数値・特性」の表の `system.` より後（`hack`・`FAValue`・`appearancePenalty`・`defence.S` など）。分類キーには、アウトフィットの分類キー（主分類・副分類のどちらでも当たる）のほか、次の名前を使える。
- `outfit`: すべてのアウトフィット（サイバーコート＝`system.category.outfit.hack[carried==1;hack>=0]` に＋2）
- `vehicle`: ヴィークル。車両オプション（モバイルホールドなど、ヴィークルに付けるもの）も分類 `vehicle` を持つので、「準備しているヴィークルの制＋1（最大0）」のようにヴィークル本体だけを指すときは `cat.vehicleOption==0` を足す（メンテナンスピット・戦場の機士・ブルーゲイル・ジャイロボックス・ライドギャザー）。足さないと、制が＋のオプションまで 0 に下がる
- `generalSkill`・`styleSkill`: 一般技能・スタイル技能

アイテムの制御値修正・CS 修正・危険値を変えた結果は、キャラクターの制御値修正・CS・危険値の合計にも入る（合計は効果を当てたあとで数え直す。`_settleOutfitAggregates`）。効果を持つアウトフィットを準備していない（準備の要らないものを除く）ときは、値を変えない。付与AEは準備の有無を見ない（付与AEは「準備先に適用」などの設定で写す）。辞典の古いデータで、式に `@outfit.<識別キー>.isPreparedEffective` を書いて準備を見ているもの（アヘッド・ブラックバンク・ジャイロボックス など）は、同じ結果になる。実装: `normalEffectSourceIsAvailable`（`scripts/data/item/helpers.mjs`）

**アイテムを準備しているとき、スタイル技能の修正を増やすもの**: 「〈咆哮〉のダメージに＋2」（ブラストハウリング）のように、アイテムが特定のスタイル技能の判定修正・ダメージ修正を増やすものは、効果では書かず、その技能の欄（`checkBonusSelf`・`damageBonusSelf`、付ける効果の値の式）に `+ N * @outfit.<アイテムの識別キー>.isPreparedEffective` を足して書く（〈咆哮〉＝`@card + 2 * @outfit.blast_howling.isPreparedEffective`）。技能の修正の欄に、ほかのアイテムの効果から足すキーが無いため。同じ書き方の前例: ラバーラバー・鎧皮・キラーフェイス。F の振り分けで、武身（〈ウェポンフォロー〉）・指導者のタクト（〈陣頭指揮〉）・チアーマイク（〈声援〉）・エクスバーナー（〈ロケットスタート〉）・勘定方（〈ターボブースト〉）も入れた

**値を変える先のアイテムの条件**: このキーの角括弧には、値を変える先のアイテムの条件を書ける。当てはまれば 1、当てはまらなければ 0 として比べる。条件はキーと一緒に変える先のアイテムに写り、そのアイテムの値で毎回見る。
- `prepared`: 準備している（準備の要らないものも当たる）。`carried`: 携帯している
- `melee`・`ranged`: 白兵武器・射撃武器（アイテムの「白兵武器」「射撃武器」の欄）
- `cat.<分類キー>`・`part.<部位キー>`・`company.<企業名>`・`key.<識別キー>`: その分類・部位・企業・識別キーのもの。`|` で区切るとどれか（アンダーマネージ＝千早製の防具 `company.千早|CHIHAYA|C2==1`）
- `source`: 変える先が、この効果を持つアイテム自身（ニューラルワイア「ほかのニューラルウェアの電制に＋2」＝`system.category.neuralware.hack[prepared==1;source==0]`）。写すときに見て、写した先には残さない
- `combine`: 変える先が、この効果を持つアイテムとコンバインしているもの（自分自身も当たる。コンバイナーの「コンバインしている」がオンの間）。マイティシルエット「この防具をコンバインした場合、コンバイン後の防具の制御値修正に＋1（最大0）」＝`system.category.outfit.controlMod[combine==1;controlMod<=0]` に＋1とダウングレード0。マイティシルエット自身は制の欄を持たないので、コンバインした防具にだけ乗る。`source` と同じく、写すときに見て写した先には残さない（`combinedWithBearer`）
- それ以外の名前は、変える先のアイテムの値（`hack>=14`・`hide>=10`・`isFullAuto==1` など）

例:
- 乱砲＝両手持ちの射撃武器と搭載兵器のうちフルオートのもの `system.category.ranged.FAValue[prepared==1;part.two-hands==1;isFullAuto==1]` と `system.category.mounted.FAValue[prepared==1;isFullAuto==1]` に＋2
- インキュアス＝下着・スーツの危険値 `system.category.outfit.appearancePenalty[prepared==1;part.underwear|suit==1]` に＋1 と「ダウングレード」0（最大0）
- ウォールセンス＝電制14以上の武器の受け `system.category.weapon.guard.value[hack>=14]` に `min(@prepared.key.wall_sense, 5)`
- シャドウコート＝携帯していて準備していない、隠匿値10以上のサイバーウェアでない武器の危険値 `[carried==1;prepared==0;hide>=10;cat.cyberware==0]`
- ルックアウト＝ほかのサイバーウェアの電制に `min(@prepared.key.lookout, 3)`。値を変える先がルックアウトのときは、その先のルックアウト自身を数えないように、`key.lookout==1` の行で `min(@prepared.key.lookout - 1, 3)`

設定画面では、条件の候補に `key.` を出し、打つとアウトフィットの識別キーを候補に出す（`scripts/rules/ae-condition-suggestions.mjs`）。実装: `itemConditionValue`・`itemChangeTargets`・`buildTransferredEffectData`（`scripts/data/item/helpers.mjs`）

**効果で増やした部位**: 部位の数を増やす効果（`system.bodySlot.<部位>.capacity` に加算）をアイテムが持つと、増えた分の部位はそのアイテムの部位として覚え（`system.partSlotSources`）、装備先の選択で「片腕（アイテム名）」のように見分けられる。キャラクターの部位の数そのものは、ただ増える。

## 条件・評価・重複・持続

条件はキーの角括弧に書き、複数条件は `;` で区切る。解析・比較は `parseEffectConditions` / `evalEffectConditions` に従う。数値変更は定数または決定的な式と、AE の種類（追加・減算・乗算・ダウングレード・アップグレード・上書き）を使う。選択値・文字列・マーカーは各表の規約を優先する。

効果の設定画面では、変更のキーに `[` を打つと、キーの候補が条件の候補に切り替わる。候補は書き終えた条件（`;` まで）に次の条件と `]` を足したキー全体で、選べばそのまま読めるキーになる。判定・攻撃の条件を見るキー（判定の修正・与えるダメージ・受けるダメージ・パリーの受け値・相手の制御値・`uses.free.*`）には、そのキーで意味のある判定・攻撃の条件を、それ以外のキーにはアイテム自身の値の条件（`level>=1` など。数と比べ方は書き換えて使う）を出す。識別キーで指す条件（`combined.*`・`style.*`・`effect.*`）は、はじめは入口だけを出し、`combined.` などを打つと、効果を持つキャラクターの技能・アイテムと辞典の識別キーを候補に出す（`scripts/rules/ae-condition-suggestions.mjs`）。

**AE の種類は選んだ文言どおりに効く**（Foundry 公式と同じ。`scripts/rules/ae-change-types.mjs`）。追加は足し、減算は引く（減算にマイナスの値なら実質の追加）。乗算は掛け、ダウングレードは低いときだけ置き換え（上限）、アップグレードは高いときだけ置き換え（下限）、上書きは置き換える。行は優先度の小さい順に効く。優先度を入れなければ種類の既定（乗算10・追加20・減算20・ダウングレード30・アップグレード40・上書き50）で、上書きの後に追加は乗らない。優先度を手で入れれば順を変えられる（上書きの後に追加を乗せる、など）。

恒常の数値変更は、優先度20以下の行をリテラル値・式の順に適用し、優先度が20を越える行（ダウングレード・アップグレード・上書きなど）を数字・式の両方の段の後に優先度の順でまとめて適用する（数字の上限の後に式の加算が来て上限を越えないように）。修正の欄に着地するキー（プレアクトの報酬点の修正 `bountyPreactMod`・キャラクター防御力・肉体のガード値・部位の数・CS カレントへの修正）のダウングレード・アップグレード・上書きは、修正の欄ではなく、修正を足した後の最後の値に効く（`system.finalValueRules` に記録し、プレアクトの報酬点・防御力・ガード値・部位の数・セットアップの CS で使う）。

判定の修正（`check.*`）・与えるダメージ・受けるダメージなど、判定やダメージのときに集める修正では、乗算・ダウングレード・アップグレード・上書き（と優先度を20より後ろにした行）は、ほかの修正をすべて足した合計に効く。内訳には「効果名（上書き 0）」のような行で、合計との差を出す（合計が変わらなければ行は出さない）。式の重複を除く経路では、重複を除いた後の合計に効く。

与える・受けるBSの強度への修正（`system.condition.dealt|taken.<種別>`）のダウングレード・アップグレード・上書きは、修正の合計ではなく、もとの強度に修正を足した後の強度に効く（PPスキン「［BS：邪毒n］を受ける場合、nに－1する（最低1）」＝加算 −1 とアップグレード 1。邪毒1は1のまま、邪毒3は2）。実装: `applyConditionMagnitudeMods`（`scripts/rules/conditions.mjs`）

**「（最低N）」「（最大N）」の書き方**: 辞典の「〜に＋1する（最大0）」「〜に－10する（最低1）」は、同じキーに加算の行と、ダウングレード N（最大）・アップグレード N（最低）の行を並べて書く（リビングフレーム・インキュアス・社支給武器＝危険値や「制」に＋1 とダウングレード 0、聖母勅令＝【CSカレント】に −10 とアップグレード 1、中古品＝常備化経験点に −1 とアップグレード 1）。ダウングレード・アップグレードは値全体に効くので、もとから範囲の外にある値も範囲に入れる（「制」が＋1のヴィークルにダウングレード 0 を効かせると 0 になる）。辞典で「最大0」を付ける危険値・「制」は、対象になるアイテムでは0以下なので、この違いは出ない。次の値は、コードが結果を止めるので、行を足さなくてよい: 攻撃の目標値になる相手の制御値（ヴォーパル・最低0）、相手のパリーの受け値（粉砕・最低0）、相手とヴィークルの防御力（タイガーハウル・最低0）、BSによる修正（UDOコーヒー・最大0）、BSの強度（スカベンジャーコート・最低0）。

式同士の循環参照を前提にしない。使用回数の最大値の式はAE適用前に評価され、その後最大値へのAEが乗る。容量変更で消費済み回数・弾数を巻き戻さない。

**この判定・この攻撃についての条件**: 判定の修正（`check.*`）・与えるダメージ（`damage.dealt*`）・受けるダメージ（`damage.taken*`）・パリーの受け値（`system.guard.parry`）・`uses.free.*` のキーには、角括弧に次の条件を書ける。当てはまれば 1、当てはまらなければ 0 として比べる（例 `[combined.stealth==1]`、`[weapon.flesh==0]`）。判定・攻撃の情報が無いところでは、これらの条件を持つ行は乗らない。これ以外の条件は今までどおり。
- `combined.<識別キー>`: この判定・攻撃に、その技能が組み合わされている。末尾 `*` で前方一致。受けるダメージでは相手の攻撃に組み合わされた技能（ノイザーコート）
- `style.<スタイルの識別キー>`: この判定・攻撃に、そのスタイルのスタイル技能が組み合わされている。受けるダメージでは相手の攻撃。`combined`・`style` は `|` で区切るとどれか（電心聖歌＝`[style.vasara|mayakashi==1]`、鬼羽＝武器のダメージ修正の条件 `style.kage==1`、スピードリーダー＝`system.check.all[style.vasara==0;style.mayakashi==0;style.ayakashi==0]`）
- `weapon.self`: この効果を持つアイテムが、この攻撃・このパリーに使った武器（ヴォーパル・アサシンヘア）
- `weapon.parent`: この効果を持つアイテム（オプション）の準備先が、この攻撃・このパリーに使った武器（クリスタルコート）
- `weapon.origin`: 用途で付けたこの効果の元のアイテムが、この攻撃・このパリーに使った武器（デモンサイズ・ドラゴンブラスト・黒同・青天・インナービースト・ライトニングボルト・ディスオナード・裁きのイコン・鎮魂の猟銃。武器の用途で自分に付け、その武器での攻撃にだけ乗る。「この武器による攻撃の〜」を用途で自分に付ける効果は、この条件が無いとほかの武器の攻撃にも乗る）。用途を使わず常に効く「この武器による攻撃の達成値・ダメージに＋N」は、効果ではなく武器の「判定修正」「ダメージ修正」の欄で表す（SP21X・タチミツルギ・聖滅銃など。[Outfits.md](../Game_Rules/Outfits.md)。同じ値の効果を重ねると二重に足される）。条件が付くものも、欄の「条件」（効果のキーの［ ］の中と同じ書き方）で表す（ナイトフォースE／NM・線冷など。判定修正の条件はこの判定の文脈、ダメージ修正の条件はこの攻撃とこの対象の文脈で確かめ、当てはまらなければ内訳に 0 と「条件に合わない」で残す）。`weapon.self` の効果は、判定・ダメージの修正でないもの（ヴォーパルの相手の制御値）や、武器でないアイテムが「この武器」を指すものに使う
- `weapon.laser` / `weapon.flesh`: 攻撃に使った武器がレーザー武器 / “生身”（生身を書き換える武器を含む。物理攻撃だけ）。リアクション・受けるダメージ・パリーでは相手の攻撃の武器（クリスタルコート・守人の指輪・AD：テクニカル）
- `timing.<アクション名>`: この判定のタイミング。`major` はイニシアチブのメジャーを含む（〈実況中継〉＝`[timing.major==0;timing.reaction==0]`）
- `bounty.used`: この判定で報酬点を使った。報酬点を使った後に足す（マネージメントブレイン）
- `stun.declared`: この攻撃でスタン攻撃を宣言した（線冷＝武器のダメージ修正の条件 `stun.declared==1`）
- `attack.single`: この攻撃の対象が「単体」。受けるダメージでは相手の攻撃（〈ファイアファイター〉＝`system.damage.taken.physical[attack.single==0]`）
- `attack.area`: この攻撃の対象が「範囲」か「範囲（選択）」（マズルフィンガー＝武器の判定修正の条件 `attack.area==1`）
- `attack.fullAuto`: この攻撃がフルオート射撃（用途の消費先に「使用武器（フルオート射撃）」がある。ナイトフォースE／NM＝武器の判定修正の条件 `attack.fullAuto==1`）
- `attack.vehicleCrew`: この攻撃の対象に、ヴィークルの乗員（操縦者か同乗者）が一人でもいる。攻撃する側の判定でだけ見る（ガーンデーヴァ＝対象に操縦者も同乗者もいなければ－5。武器の判定修正の条件 `attack.vehicleCrew==0`）
- `covering.self`: このダメージをカバーで代わりに受けていて、そのカバーの判定にこの効果を持つ技能を組み合わせた（〈女神の慈愛〉）
- `effect.<識別キー>`（末尾 `*` で前方一致）: この効果を持つキャラクターが、その識別キーの技能・アイテムの用途で付けた効果を受けている。誰が付けたかは問わず、無効にした効果は数えない（SR09ロングゲイズ＝〈狙撃体勢〉の効果中、SRAメドゥーサ＝〈エイミング〉の効果中。どちらも武器の判定修正の条件）
- `bs.self`: この効果を持つキャラクターが受けているバッドステータスの数。効果を無視しているBSも、バッドステータスとして数える効果（下の「バッドステータスとして数える」。重ねて受けていれば重ねた数）も数える（邪鬼の面・烈火の鱗＝`[bs.self>=1]`、Mxスティール・〈エイミング〉＝`[bs.self==0]`）
- `self.wet`: この効果を持つキャラクターがウェット（蛇盾＝武器の判定修正の条件 `self.wet==1`。武器の欄の条件では、self はその武器の持ち主）
- `self.damage.<系統>`: この効果を持つキャラクターが受けているダメージ（`physical`・`mental`・`social`）。`|` で区切ると合計（降魔刀・浄土＝肉体か精神のダメージを受けていれば `system.attack.value[self.damage.physical|mental>=1]`、〈ジャッジメントタイム〉＝効果を受けている人が社会ダメージを受けているとき `system.damage.taken.physical[self.damage.social>=1]`）
- `self.skill.<識別キー>`: この効果を持つキャラクターが取得しているその技能のレベル。取得していなければ 0（式で読むなら `@skill.<識別キー>.level`。マクアフティルの〈血脈⑬：神族〉の分は武器のダメージ修正の式 `4 + 4 * min(1, @skill.bloodline_divine.level)`）
- `cut.active`: この効果を持つキャラクターがカット進行に参加している（ファイアアックス＝カット進行以外。武器の判定修正の条件 `cut.active==0` と「パリーの判定にも加える」）
- `self.prepared.<絞り込み>`・`self.skills.<絞り込み>`・`self.partSlot.<部位キー>`・`cut.others.prepared.<絞り込み>`: 準備しているアイテム・取得している技能・部位の数と、カット進行に参加するほかのキャラクターの人数。下の「数える条件と式」
- `attacker.granter`: このダメージを与えたのが、この効果を付けたキャラクター。受けるダメージで見る（〈マーキング〉＝あなたが対象に与える肉体ダメージ `system.damage.taken.physical[attacker.granter==1]`）
- `weapon.hack`: 攻撃に使った武器に電制がある。電制が「－」なら無い、0 は有る（バーチャルアーマー）

- `target.troop` / `target.troopClass` / `target.wet`: ダメージを与える対象がトループ（種類が「トループ」のものだけ。エニグマ・分身はトループ級キャラクターで入らない） / トループのアクター（エニグマ・分身も） / ウェット。ダメージの算出で対象ごとに見る。対象が決まっていなければ乗らない（ロンサムショット＝武器のダメージ修正の条件 `target.troop==1`）
- `target.damage.<系統>`: ダメージを与える対象が受けているダメージ（`|` で区切ると合計）（オメガブレイド＝武器のダメージ修正の条件 `target.damage.social>=17`）
- `target.effectBySelf.<識別キー>`（末尾 `*` で前方一致）: ダメージを与える対象が、攻撃する人がその識別キーの技能・アイテムの用途で付けた効果を受けている（〈ハンターズクオリ〉＝あなたの〈マーキング〉の効果を受けている対象）
- 対象のスタイル・ワークスで決まるダメージ（`damage.vsStyle.*`・`damage.vsWorks.*`）にも、これらの条件を書ける（浄血＝`system.damage.vsStyle.ayakashi[weapon.flesh==1]`）

**数える条件と式**: 準備しているアイテム・取得している技能などの数を、条件（角括弧の中）と式の両方で同じ名前で読む。条件は `self.prepared.key.rock_palm>=2` のように数と比べ、式は `@prepared.key.rock_palm` のように数そのものを読む。
- `self.prepared.<絞り込み>`（式 `@prepared.<絞り込み>`）: この効果を持つキャラクターが準備しているアウトフィットのうち、絞り込みに合うものの数。準備の要らないものは数え、壊れたものは数えない。絞り込みが無ければ準備しているアウトフィットの数
- `self.skills.<絞り込み>`（式 `@skills.<絞り込み>`）: 取得している一般技能・スタイル技能のうち、絞り込みに合うものの数。絞り込みは `key`・`style` だけ（〈信念の剣〉＝フェイトのスタイル技能の数 `@skills.style.fate`）
- `self.partSlot.<部位キー>`（式 `@partSlot.<部位キー>`）: キャラクターの部位の数（効果込み）。部位キーか部位の名前で引く。無い部位は 0（〈アタックアーム〉＝片腕の数 `@partSlot.one-arm`）
- `cut.others.prepared.<絞り込み>`（式 `@cut.others.prepared.<絞り込み>`）: 今のカット進行に参加している、自分以外のキャラクターのうち、絞り込みに合うアイテムを準備している人数。自分が参加していなければ 0（護部）

絞り込みは、ドットで区切った名前と値の組か、1語のもの。並べると全部に合うものを数える。
- `key.<識別キー>`・`cat.<分類キー>`（大分類・小分類。副分類でも当たる）・`part.<部位キー>`・`style.<スタイルの識別キー>`（技能だけ）: この4つは `|` で区切るとどれか（条件だけ。式の @ 参照には `|` を書けないので、式では数を足す）
- `guard.<数>`・`hide.<数>`・`exp.<数>`: 受・隠匿値・常備化経験点がその数以上。「－」の値は当たらない
- `melee`・`ranged`: 白兵武器・射撃武器（アイテムの「白兵武器」「射撃武器」の欄）。`defence`: 防御力を持つもの（防御力の欄が数値）

例: 連慶＝`system.check.physicalAttack[self.prepared.key.linked_blessing>=2]` に `min(@prepared.key.linked_blessing - 1, 3)`、岩掌＝`system.guard.value[self.prepared.key.rock_palm>=2]` に＋2、五針＝受が2以上の白兵武器をふたつ以上 `[self.prepared.melee.guard.2>=2]`、フォースピストル＝隠匿値12以上の片手持ちの白兵武器（武器のダメージ修正の条件） `[self.prepared.melee.part.one-hand.hide.12>=1]`、天の衣＝`[self.prepared.part.suit.exp.10>=1;self.prepared.part.coat.exp.10>=1]`、ステイマッスル＝防御力を持つ「部位：皮膚」のもの `[self.prepared.defence.part.skin>=1]`、SAオプティマイズ・ファッションリーダーの「防具」はボディアーマーとアーマーギア（ファッションと生体装備の防具は入れない）`cat.bodyArmor|armorGear`、勝負眼＝`min(floor((@prepared.cat.fashion + @prepared.cat.cosmetic) / 2), @skill.winning_eye.level)`。読めない絞り込みは、条件では当てはまらず、式では 0。実装: `countPreparedOutfits`・`countSkills`・`partSlotCount`・`countOthersInCut`（`scripts/data/item/helpers.mjs`）、式は `countReference`（`scripts/rules/tnx-formula.mjs`）

`effect.*`・`bs.*`・`self.*`・`cut.active` はキャラクターの状態なので、判定・攻撃の文脈が無いところでも見る。`self.*`・`cut.active` は、アイテムの値を書き換えるキー（降魔刀・浄土の攻撃力）やキャラクターの値のキーでも読む（アイテムの効果なら持ち主を見る）。

キャラクターの防御力（`system.characterDefence.<S|P|I>`）に攻撃の条件（`weapon.*`・`combined.*` など）を書くと、シートの防御力には入れず、ダメージを受けるときにその攻撃が条件に合えば足す（バーチャルアーマー＝電制のある武器による攻撃に対してだけ `system.characterDefence.S[weapon.hack==1]` ほか＋2）。実装: `gatherContextCharacterDefence`（`scripts/data/item/helpers.mjs`）・`characterDefenceAgainst`（`scripts/flow/damage-flow.mjs`）。

**技能の効果の設定**（効果の設定シートの欄。アイテムの効果に出る）:
- この条件のとき、この技能・武器を使えない（`flags.unusableWhen`）: キーの角括弧の中と同じ書き方で、キャラクターの状態の条件を書く。当てはまる間は、その効果を持つ技能を判定にも宣言にも使えず、組み合わせにも足せない。武器の効果に書くと、その武器を攻撃・パリーに使う判定を始められない（タイガーハウル＝「部位：片腕」のサイバーウェアを準備していない限り使用できない `self.prepared.cat.cyberware.part.one-arm==0`、SP21X＝ウェットは使用不可 `self.wet==1`。`weaponUseBlockNames`）。アウトフィットの効果に書くと、そのアウトフィットの用途を使えない（妖精の手袋＝ウェットのみ使用可能 `self.wet==0`、出前＝カット進行中は使えない `cut.active==1`。`activateItemCheck` が `weaponUseBlockNames` で止める）。シートの技能の行は灰色になるが押せて、押すと使えない理由を警告のダイアログ（「使用できません」）で知らせる。黙って使えなくはしない（〈八卦〉＝“ウェット”のみ使用できる `self.wet==0`、〈信念の剣〉＝バッドステータスを受けている間は使えない `bs.self>=1`、〈ヘヴィファイト〉など＝ヴィークルを準備している間のみ使用できる `self.prepared.cat.vehicle==0`）。実装: `gatherConditionalUseBlocks`。止めるのは `activateItemCheck`（用途を選ぶ前と、組み合わせが決まったあと）と `TnxCheckFlow` の判定の起動・技能の追加・カードを出すとき。ダイアログは `TnxCheckFlow.noticeBlocked`
- バッドステータスとして数える（`flags.countsAsBadStatus`）: 受けている間、受けているバッドステータスの数（条件 `bs.self`）に足す。重ねて受けていれば重ねた数だけ数える（破砕剣）。実装: `countEffectBadStatuses`（`scripts/rules/conditions.mjs`）

**用途で付ける効果の設定**（効果の設定シートの欄）:
- 付ける条件（`flags.grantConditions`）: キーの角括弧の中と同じ書き方で、攻撃の記録で見る条件（例 `weapon.flesh==1`）。合わないと、攻撃・ダメージのカードの効果の欄に出さず、付けない。空ならいつでも付ける（〈雷電〉＝“生身”の攻撃だけ［BS：電子妨害］）
- 攻撃を対決：不可として扱う（`flags.forcesUnopposable`）: 受けているキャラクターのリアクションでは、攻撃の対決欄に「不可」を足す。対決不可へのリアクションを許す効果・技能（〈運命の輪Ⅱ〉など）は効く（〈天命尽きる時〉。持続はメインプロセス）。実装: `rules/reaction-qualification.mjs` `reactionRowsFor`

`uses.free.<識別キー>`: その技能の使用回数を消費しない。消費の行から外すので、使用回数が0でも使える（〈霞斬りⅡ〉＝`uses.free.<霞斬りの識別キー>`）。

同一AEの重複と式の参照重複は別の照合。式の重複は [Formula_Reference.md](Formula_Reference.md) を参照。

**「重複可」の規則**:
- 原則: 1つの技能やアウトフィットの効果から、1回の判定が受ける修正は1回分。効果の対象は技能ではなく、その技能で行う判定であり、技能を組み合わせても1回の判定である。ダメージの算出も同じ。
- 「重複可」の無い AE: 1回の判定（またはダメージの算出）で当たった行のうち、最も効果の大きい1行だけを採る（例: 銭蜘蛛＝〈知覚〉〈隠密〉〈電脳〉各 +1 で〈知覚〉と〈電脳〉を組み合わせても +1）。マイナスの修正は重いほうが「効果の大きい」1行（例: 〈知覚〉-1・〈電脳〉-2 の効果で両方を組み合わせれば -2）。同じ効果のインスタンスが複数あれば、最も効果の大きい1つ（攻撃側＝最大・受けるダメージ＝最小）。
- 「重複可」のある AE: 当たった行を全て足す。同じ AE の重ねがけも足す。
- 重ねたときの上限（効果の設定「重ねたときの上限」＝`flags.stackMax`。数字か式）: 同じ効果の修正の合計の大きさを上限で止める。マイナスの修正も大きさで止める。用途で付けるときの置き換えがあれば、上限の式もそのときの値で数字になる（電心聖歌＝6、ウォーレイジ＝5（同じアウトフィットを複数準備）、〈エアトリック〉＝`@skill.air_trick.level + 1`、破砕剣＝`@skill.shattering_sword.level * 2`（－2を［レベル］回））。
- 数える単位は AE 1つ。辞典では1つの効果は AE 1つで表している。
- 旧フラグ `noComboStack` は読まない。ワールドの AE からは移行（データ版 11・`scripts/core/no-combo-stack-migration.mjs`）で取り除く。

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

旧キーの受理と保存データの移行完了は別。旧識別キー指定は互換経路として存在するが、新規の個別付与は型と適用先設定で表す。分類で指して複数のアイテムの値を変えるときは `system.category.<分類>.<属性>`（上の「分類で、ほかのアイテムの値を変える」）を使う。`system.self.*`、`system.parent.*`、`item.self.system.*`、`item.parent.system.*` はAE変更キーとして使わない。

## 実装の参照先

- 公開キー・候補: `scripts/rules/ae-public-keys.mjs`、`scripts/core/effect-config-inject.mjs`、キーの条件の候補は `scripts/rules/ae-condition-suggestions.mjs`
- キー解析・適用可否: `scripts/data/item/helpers.mjs`
- 型・付与先: `scripts/rules/ae-kind.mjs`
- 構造属性: `scripts/rules/enchantment-attributes.mjs`
- 実効値の適用: `scripts/data/actor/common/character-base.mjs`
- 用途からの付与: [Usage_System.md](Usage_System.md)
