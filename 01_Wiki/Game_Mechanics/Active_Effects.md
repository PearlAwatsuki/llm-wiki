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
| `system.combatSpeed.current` | 【CSカレント】そのもの。キャラクターに付いた効果だけが効き、効果がある間は保存値より優先する（表示・行動順が読む実効値 `combatSpeed.currentTotal` に着地）。他の対象の【CSカレント】を変える効果は、用途の「適用される効果」（攻撃ならダメージ時の効果）で対象に付ける、持続「カット中」・方式「上書き」の効果で表す。カットの終わりで消え、保存値に戻る。`system.cs.current` は次のセットアップの決定に足す値で、こちらとは別。【AR】は消費・回復する値なので、効果では書かない（下の「1回だけ行う処理」） |
| `system.characterDefence.S` / `.P` / `.I` | キャラクターの防御力への加算。防具・義体・ヴィークルの合計（`aggregateDefence`）に足し、ダメージ算出とアウトフィットタブの防御力の表示が同じ値を読む。素のキー `system.defence.S` は効果が乗る品自身の防御力のため、別の名前空間にした。準備していない品の効果は乗らない |
| `system.fleshGuard` | “生身”の受け値への加算。生身でパリーしたときの受け値、戦闘タブの生身の受け値の表示、式の生身の受け値（`@weapon-parry.guard.value`）が同じ値を読む。素のキー `system.guard.value` は効果が乗るアイテム自身の受け値のため、別の名前にした。準備していないアイテムの効果は乗らない（バンブーボーン・マッスルカーテン） |
| `system.controlAgainst.physical` / `.mental` / `.social` / `.all` | 攻撃を受けるときの自分の制御値への修正（`.all` は系統を問わない。〈継承式〉・ブラックリボルバー）。その系統の攻撃の対象になったとき、リアクションしない（制御値で受ける）ときと対決欄の無い攻撃で目標値になる制御値に足す（攻撃する側の `system.opposingControl` と合わせて、最低0）。攻撃の対象の行を作るときに、攻撃される側の効果から集める。判定・攻撃の条件は見ない。キャラクターの状態の条件と、攻撃した人が組み合わせた技能・スタイルの条件 `against.*`（ブラックリボルバー。下の「相手の判定への修正」）は書ける（護部＝`system.controlAgainst.physical` に `@cut.others.prepared.key.guardian_unit + 1`）。実装: `gatherControlAgainstSources`・`targetControlValue`（`scripts/flow/attack-flow.mjs`） |
| `system.controlAgainst.identityDetect` | 正体・変装を看破する判定の対象になったときの、自分の制御値への修正。看破する人が判定ダイアログで「判定の種類」を「正体・変装を看破する判定」にして、相手を1体ターゲットしていると、目標値はその相手の制御値（出したカードのスートの能力値）にこの修正を足した値になる（最低0）。カードを出したときに、相手の効果から集めて決める。〈人化〉などのスタイル偽装技能 10 件＝`@skill.<識別キー>.level * 4`、ミメティック＝＋2、書き割り＝スタイル偽装技能を取得しているとき＋2（`[self.skills.key.human_form|…>=1]`）、ホロホーム＝その上で住宅施設を準備しているとき＋2。上書きの行は足した後の値を置き換える（スタンフォード＝上書き `@outfit.stanford.hide.total`＝このアウトフィットの隠匿値が目標値）。キャラクターの状態の条件は書ける。実装: `identityDetectTargetValue`（`scripts/rules/check-kinds.mjs`） |
| `system.opposingControl` | 攻撃の目標値になる対象の制御値への修正。攻撃の判定のときに攻撃する側の効果から集め（この判定・この攻撃についての条件を書ける）、攻撃の記録（`opposingMods.control`）に載せる。リアクションしない対象の命中は、制御値にこの修正を足した値（最低0）と比べる。対象の制御値そのものは変えない（ヴォーパル＝`system.opposingControl[weapon.self==1;combined.stealth==1]` に −10） |
| `system.guard.parry` | 自分がパリーしたときの受け値への加算。パリーが成立したとき（ファンブル・スート不一致でないとき）だけ、受け値の内訳に効果名で加わる。式は判定の結果（`@achievement` など）を参照できる。武器の受け値そのものを変える `system.guard.value` とは別 |
| `system.condition.dealt.<種別>` / `system.condition.taken.<種別>` | 与える／受けるBSの強度への加算。用途の適用効果で状態を付けるとき、使用者の dealt と付与先の taken を強度に足す。結果は0未満にしない。ダウングレード・アップグレードは足した後の強度に効く（PPスキン＝最低1）。受ける邪毒の強度を下げる効果（スカベンジャーコート・PPスキン）もこのキーで書く（`system.condition.<種別>.modifier` は数値の修正を持つBSだけ）。強度の欄がある種別だけ。数字をカードで決める前の［衰弱］には足さない。RL が任意に付ける効果には足さない |
| `system.condition.<種別>.modifier` | 自分が受けているBSによる修正を変える。値はルール文の修正の値（マイナスで書く）。上書き＝その修正に変更（INSコーヒープレミアム: 酩酊（小）を -1・酩酊（大）を -3）、加算＝修正に足す（UDOコーヒー: 衰弱に +1）。修正はプラスにならない（最大0）。数値の修正を持つBS（酩酊・衰弱）と、狼狽のメジャーアクションへの修正（ラミアロウアー: 0 に変更）が対象。値は数字だけ |
| `system.bodySlot.<部位キー>.capacity` | 身体部位の容量（手乃目＝`eye-part` ＋1、ハンドレッグ＝`one-hand` ＋1 と `shoes` を上書き 0、マッスルデュオ＝`muscle` ＋2。増えた分はキャラクターの `partSlotsEffective`・`partSlotDeltas` に出る） |
| `system.category.ianus.slot.surface.capacity[prepared==1]` | IANUS の表層意識のスロットの数（相貌＝＋2、AEM＝＋1）。分類で IANUS を指し、準備している IANUS に写す |
| `system.baseAttack.damageType` | 生身のダメージ種別（S/P/I/X） |
| `system.handMaxSizeMod` | 手札上限修正（ネイティブ適用の例外） |
| `system.handMaxSizeOverride` | 手札上限を指定枚数に固定する。論理意匠・〈ファイブカード〉で使う |
| `system.opposingDodgeMod` | 使用武器の効果が攻撃に対するドッジの達成値を修正する |
| `system.shiki.single`・`system.shiki.limit`・`system.shiki.all` | [式神装備の深化](../../02_System/Shiki_Deepening_Design.md) |
| `system.skill.<key>.level` | 一般技能・スタイル技能の実効レベル |
| `system.skill.<key>.usesBounty` | 技能の報酬点使用可否 |
| `system.skill.<key>.uses.max` / `.uses.type` | 他の技能の使用回数の最大値／種別（期間）を変える（〈ハヤブサⅢ〉「〈ハヤブサ〉の使用回数制限を1カットに1回に変更する」）。種別の上書きは対象の技能の実効の種別 `uses.typeTotal` に着地し、設定の種別は変えない。制限の一覧と期間の境界での回復は実効の種別を読む |
| `system.skill.<key>.suits.spade` / `.heart` / `.diamond` / `.club` | 技能の使用可能スート |
| `system.skill.<key>.qualification.<資格キー>` | 技能の行動資格のオン/オフ。資格キーは `reaction`（すべて）・`dodge`・`parry`・`physicalReaction`・`mentalReaction`・`socialReaction`・`moveBlockReaction`・`escapeBlockReaction`・`checkReaction`。値はオン/オフの選択。リアクションの照合だけが読み、技能シートの資格の欄と用途の自動入力は素の資格のまま（〈獣の巣〉〈剣圧〉） |
| `system.skill.<key>.vehicleAction.<行動>` | ヴィークルを準備しているとき、その一般技能で行動を行なえるかのオン/オフ。行動は `move`（移動）・`escape`（離脱）・`dodge`（ドッジ）・`moveBlockReaction`・`escapeBlockReaction`（移動・離脱を妨げるリアクション）。グライド「〈操縦〉ではなく〈回避〉でドッジを行なう」＝`system.skill.evasion.vehicleAction.dodge` をオン、`system.skill.operate_*.vehicleAction.dodge` をオフ（エアブレード・ヒューマンドローン・グラディエーターも同じ） |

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
| `system.check.targetValue` | 判定の目標値への修正（判定する人の効果から集める）。目標値の無い判定・目標値を相手の制御値で決める判定には足さない。判定ダイアログの目標値の下に内訳が出る。条件で判定をしぼる（大盛り＝`system.check.targetValue[kind.purchase==1;purchase.cat.food==1]` に＋5）。購入では、いつでも入手できるか・カードを出さずに買えるかも、足した目標値で決まる（[Purchase_and_Modification.md](../Game_Rules/Purchase_and_Modification.md)）。「次の判定まで」の効果なら、制御判定でない次の判定で消える。実装: `gatherCheckTargetValueSources`・`TnxCheckFlow._applyTargetValueMods` |
| `system.check.cardValue` | 使用カードの数字を選択値で上書き。「次の判定まで」などの続く効果で使い、行の条件（`combined.*`・`style.*`）も書ける（〈鞄持ち〉） |
| `system.check.suitChange` | スート変更許可マーカー（値不要）。キーに判定の条件を書ける（オペトランク＝〈スーパードクター〉を組み合わせた判定 `system.check.suitChange[combined.super_doctor==1]`）。制御判定では効かない。アウトフィットの使用で付ける効果（オペトランク：宣言で「次の判定まで」の効果を自分に付ける）にし、使用回数は宣言のときに消費する。スートを変えても何も消費しない。次の当てはまる判定（制御判定以外）が終わると消える |
| `system.check.suitChange.control` | 制御判定でもスートを変えられる（奇跡の生還）。判定のダイアログの「スートを変更する」が制御判定にも出る。奇跡の生還は宣言で「次の判定まで」の効果として自分に付け、次の制御判定が終わると消える |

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
| `system.damage.reductionSkill` / `.<系統>` / `.<技能の key>`         | ［ダメージ軽減技能］の軽減量を増やす（値は正）。ダメージのカードの「このダメージを修正する技能・アイテムを使う」で［ダメージ軽減技能］が参加したとき、1回の使用につき1回足す。`.<技能の key>` はその技能が参加したときだけ |
| `system.damage.dealtReplaceTag.<元の状態>` / `system.damage.dealtAddTag.<元の状態>` | 与えるダメージのチャートが付ける状態を置き換える／足す（攻撃する側の効果）。値は新しい状態のキー |
| `system.damage.dealtReplaceTagOption.<元の状態>` | 与えるダメージのチャートが付ける状態を「変更できる」（攻撃する側の効果）。値は新しい状態のキー。変えるかどうかは、「ダメージ適用」の画面の「ダメージを変える」で選ぶ（不殺「［仮死］［完全死亡］を与える場合、［気絶］に変更できる」＝`.coma`・`.dead` に `faint`）。神業のダメージは適用の画面を出さないので、選べない |
| `damage.replaceEntry.<チャート>.<番号>` | 自分が受けるダメージのチャートの、その番号の項目の効果を変える。値は受ける状態のキー（「,」で複数）。例 剣龍 `damage.replaceEntry.physical.17` = `weakness`、フェイシャルリム `damage.replaceEntry.physical.18` = `weakness`。本文が状態の名前で書いているものも、その状態を付ける番号を並べて書く。［完全死亡］は斬首（16）と頭部損傷（21）だけなので、〈異形化〉「［完全死亡］となるダメージを受けた場合は、［仮死］となる」は `.physical.16`・`.physical.21` = `coma`（カットの間）、〈斬られ役〉〈プリベント14〉「［完全死亡］を［気絶］に変更できる」は同じ番号 = `faint`（次に受けるダメージまで。ダメージを適用する前に使って付ける）。神業がチャートの値で与えるダメージにも働く（〈異形化〉は「神業以外によって」なので、神業の［完全死亡］には使わない。効果の名前に書いてある）。負傷（番号・治療）は残り、その項目の効果（付ける状態・負傷そのものの効果・AR の減少・派生ダメージ）は起きず、値の状態を受ける。チャートは physical / mental / social |
| `damage.dealtReplaceEntry.<チャート>.<番号>` | 武器に持たせる。その武器を使った攻撃で、相手のチャートのその番号の項目の効果を変える。例 ゲシュペンスト `damage.dealtReplaceEntry.physical.19` = `dead`、キルナイン `damage.dealtReplaceEntry.physical.9[target.wet==0]` = `doped-major`。攻撃に使った武器（と準備したオプション）の効果だけを読む。受ける側の置き換えと同じ番号なら、こちらを使う。条件 `[target.wet==0]` / `[target.wet==1]` で、ダメージを受ける対象がウェットでない / ウェットのときだけに限れる |
| `system.ignore.all` / `system.ignore.bs` / `system.ignore.bs.<種別>` | 状態の効果を無視するマーカー                   |
| `ignore.bs.<種別>.reaction` | リアクションの判定でだけ、その状態の効果を無視する（〈シェイクオフ〉）。達成値への修正と、その判定の制御値への修正の両方。`ignore.*` のキーの条件（`[level==3]` 等）は効果を持つアイテム自身の値で見る（〈シェイクオフ〉の酩酊（大）＝`system.ignore.bs.doped-major.reaction[level==3]`） |
| `system.ignore.damage` / `system.ignore.damage.<系統>` / `system.ignore.damage.<系統>.<番号>` | ダメージ由来の状態の効果を無視するマーカー。番号はダメージチャートの項目（1〜21）で、その項目だけを無視する（〈ドレッドノート〉＝使うときに選んだ肉体ダメージ） |
| `system.ignore.check.minus` / `.styleSkill` / `.styleSkillMinus` / `.bs` | 判定への修正だけを受けない。マイナスの修正（スタイル技能・アウトフィット・バッドステータス。〈不屈の盾〉）／スタイル技能による修正（プラスも）／スタイル技能によるマイナスの修正／バッドステータスによる修正。受けなかった修正は、内訳に 0 と理由が残る。［BS：捕縛］で武器を使えないなどの、使えなくする効果と、ダメージによる修正（眼部損傷）は残る |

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
| `system.equip.required.<部位キー>` | 必須の部位を足す。値は0以上の整数となる式（0は足さない） |
| `system.equip.alternative.<部位キー>` | 別の部位としても準備できるようにする。値はその部位を使う数。どちらで準備するかは、アイテムのシートで選ぶ（下の「別の部位としても準備できるようにする」） |
| `system.name` | 名前装飾。値の `{}` は現在名に置換。なければ全置換 |

名前付きスロットには `surface`、`deep`、`unconscious`、`software`、`hardware` などを使い、存在する種別だけを変更する。

真偽の特性キーは `system.isFullAuto`、`system.isLaser`、`system.isFleshChange`、`system.isCyber`、`system.isMutantOrgan`、`system.isShiki`、`system.noPrepareRequired`、`system.isConsumption`、`system.ghostPreparable`（ゴーストの間も準備していられる。ラグウェアー・ヒューマンドローン・レディバード。シートに欄は無く、効果だけで切り替える）、`system.isMalfunction`、`system.isDestroyed`。オン／オフを選ぶ。`isAction`・`noCombo` は対象外。`system.isMalfunction`・`system.isDestroyed` のオンだけは、ほかのキーと違って「効いている間だけオンになる」行ではない（下の「アウトフィットに［故障］［破壊］を与える」）。

## 付与AE：構造属性

| 変更キー | 値・操作 |
|---|---|
| `system.outfitCategories` | 分類の行操作（追加・指定行の変更・削除・全体置換） |
| `system.equip.rows` | 装備部位の行操作（追加・指定行の変更・削除・全体置換） |
| `system.majorCategory` / `system.minorCategory` | 主分類のみ変更。通常の小分類変更時は大分類も補完 |
| `system.additionalCategories` | 旧形式。副分類を追加／副分類配列全体を上書き |
| `system.equip.parts` | 旧形式。部位行の追加／部位配列全体を上書き |
| `system.equip.relation` / `system.equip.optional` | 旧形式。全部位行の requirement／optional にも反映 |
| `system.range.min` / `system.range.max` / `system.attackArea` | 射程／攻撃範囲（ソニックスクリュー＝`system.range.max[self.skill.from_outer_space>=1]` に `short`） |
| `system.isMeleeWeapon` / `system.isRangedWeapon` / `system.canStun` | 白兵武器／射撃武器／スタン可能 |
| `system.shikiType` / `system.combatSpeedModGhostIgnore` | 式神装備のタイプ（上書き＝変える。〈知性獲得〉。追加＝元のタイプを残して足す。〈複数属性〉。足したタイプも `shikiType.<タイプ>` の条件・絞り込みに当たり、シートには「攻撃・操縦」と並ぶ）／ゴースト時のCS修正無視 |
| `system.buy.mode` / `system.hide.mode` / `system.guard.mode` | 値の方式（属性ごとの選択肢） |
| `system.<属性>.mode` | preserveExp、appearancePenalty、hack、defence、controlMod、speedFactor、passenger、cycle、combatSpeedMod の方式（none/value/reference） |
| `system.uses.isLimit` / `system.uses.type` / `system.ammo.isLimit` | 使用回数制限／回復区分／弾数制限 |
| `system.exclusive` | 専用条件の行を追加／上書き |
| `system.description` / `system.img` | 説明（追加／上書き）／画像（上書き） |
| `system.operateSkillKey` / `system.housingArea` / `system.useHousingAreaDrop` | 操縦技能キー（空なら小分類で決まる。鐙「「小分類：ドローン」としても扱う」のように小分類が2つあれば、どちらの〈操縦〉でも操れる）／住宅エリア参照文字列／住宅エリア利用 |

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
| `alternative` | （使えない） | 今の部位は変えずに、別の部位としても準備できるようにする（下の「別の部位としても準備できるようにする」） |

対象は固定ID、または項目の一致条件で指定する。主分類は予約ID `primary`、副分類と部位は保存された `rowId` を使用する。既存行には読込時の互換移行でIDを補い、新規行にもIDを付け、編集・並べ替え時は保持する。配列番号を対象IDにしない。部位の削除・置換時は、占有候補 `partOrChoice` の番号を行IDから引き直す。

条件は指定した全項目の完全一致。対象なし、または複数一致で「一致する全行」がオフの場合は、その操作を適用しない。無効な項目・分類の矛盾も停止し、対象Item Sheetに理由を表示する。他のAE変更まで一括取消しする処理ではない。

フォームの「変更しない」は元の値を保持する。自由記述は変更チェックを付けてから編集し、未変更と空文字への変更を区別する。「行を選ぶための参照装備」は候補確認用であり、実際の付与先はAEの適用先設定で決まる。

保存値はJSON。例えば「防具の副分類を持つ行」の小分類を変更する場合：

```json
{"operation":"update","selector":{"mode":"condition","match":{"major":"armor"},"all":false},"changes":{"minor":"armorGear"}}
```

この条件は主分類にも一致し得る。特定の副分類だけを指定する場合は `{"mode":"id","id":"対象のrowId"}` を使用する。`add` / `replace` / `alternative` は `rows`、`update` は `selector` と `changes`、`remove` は `selector` を持つ。

分類の変更項目は `major` / `minor` / `majorOther` / `minorOther`。通常の小分類から親大分類を補完し、`reference` / `other` は既存の大分類を保持する。大分類だけの変更で既存小分類と矛盾する場合は、小分類も指定するか未選択を明示する。

部位では `kind`、`requirement`、`optional`、`value`、`partKey`、`slots`、`refSubKind`、`hostMajor`、`hostMinor`、`hostMinorExclude`、`hostFeature`、`hostKey` を行ごとに変更できる。`rowId` 自体は変更項目にしない。

AEの結果は派生計算前の実効データに適用する。元データへ書き込まず、無効化・解除で戻る。編集フォームにも実効値を焼き込まない。旧形式の分類・部位キーも互換用に残るが、新規設定は行操作を使用する。

実装は `scripts/rules/outfit-row-operations.mjs`、`scripts/rules/enchantment-attributes.mjs`、`scripts/ui/outfit-row-operation-editor.mjs`。

### 別の部位としても準備できるようにする

「「部位：片腕」の武器を「部位：片脚」として準備できる」（レッグホルダー）のような効果は、選べる部位を足すだけにする。どの部位で準備するかは、その効果を受けているアイテムのシートの、部位の枠に出る**「準備する部位」**の欄で選ぶ（効果を受けていないアイテムには出ない）。選ぶと、使う部位の数・準備先・オプションかどうかも、選んだ部位のものになる。効果が無くなれば、元の部位に戻る。「ひとつまで」などの数の上限はプレイヤーが見る。

| 場合 | 書き方 | 例 |
|---|---|---|
| 分類で指したアイテムの身体部位 | `system.category.<分類キー>.part.<部位キー>[条件]` に `or`（2つ以上使うなら `or:<数>`） | レッグホルダー＝`system.category.weapon.part.one-leg[part.one-arm==1]`、〈剛力〉＝`system.category.weapon.part.one-hand[part.two-hands==1;melee==1]`、鉄躯＝`system.category.mounted.part.two-hands` |
| 効果が付いたアイテム自身の身体部位 | `system.equip.alternative.<部位キー>` に使う数 | |
| ほかのアウトフィットに準備する | 部位の行操作「別の部位でも準備できるようにする」（`alternative`） | Wアタッチメント＝`system.category.ranged.equip.rows[part.one-hand==1]` に `{"operation":"alternative","rows":[{"kind":"option","hostMajor":"vehicle","hostMinor":"drone","slots":1}]}` |
| 選択項目で選んだアイテム | `item.#{choice.<欄>}.system.equip.rows` に同じ行操作 | 〈フォルム①〉ほか |

「部位を無視して」「片手を使わずに」準備できるもの（ハンドイン・フェアリーハンド）は、部位「独立」（`independent`）を足す。実装: `scripts/rules/part-alternatives.mjs`

## 分類で、ほかのアイテムの値を変える

「携帯しているアウトフィットの電制に＋2」（サイバーコート）のように、同じキャラクターが持つほかのアイテムの値を、分類で指して変える効果は、キー `system.category.<分類キー>.<属性>` で書く。属性は「付与AE：数値・特性」の表の `system.` より後（`hack`・`FAValue`・`appearancePenalty`・`defence.S` など）。分類キーには、アウトフィットの分類キー（主分類・副分類のどちらでも当たる）のほか、次の名前を使える。
- `outfit`: すべてのアウトフィット（サイバーコート＝`system.category.outfit.hack[carried==1;hack>=0]` に＋2）
- `vehicle`: ヴィークル。車両オプション（モバイルホールドなど、ヴィークルに付けるもの）も分類 `vehicle` を持つので、「準備しているヴィークルの制＋1（最大0）」のようにヴィークル本体だけを指すときは `cat.vehicleOption==0` を足す（メンテナンスピット・戦場の機士・ブルーゲイル・ジャイロボックス・ライドギャザー）。足さないと、制が＋のオプションまで 0 に下がる
- `generalSkill`・`styleSkill`: 一般技能・スタイル技能

アイテムの制御値修正・CS 修正・危険値を変えた結果は、キャラクターの制御値修正・CS・危険値の合計にも入る（合計は効果を当てたあとで数え直す。`_settleOutfitAggregates`）。効果を持つアウトフィットを準備していない（準備の要らないものを除く）ときは、値を変えない。付与AEは準備の有無を見ない（付与AEは「準備先に適用」などの設定で写す）。辞典の古いデータで、式に `@outfit.<識別キー>.isPreparedEffective` を書いて準備を見ているもの（アヘッド・ブラックバンク・ジャイロボックス など）は、同じ結果になる。実装: `normalEffectSourceIsAvailable`（`scripts/data/item/helpers.mjs`）

**アイテムを準備しているとき、スタイル技能の修正を増やすもの**: 「〈咆哮〉のダメージに＋2」（ブラストハウリング）のように、アイテムが特定のスタイル技能の判定修正・ダメージ修正を増やすものは、効果では書かず、その技能の欄（`checkBonusSelf`・`damageBonusSelf`、付ける効果の値の式）に `+ N * @outfit.<アイテムの識別キー>.isPreparedEffective` を足して書く（〈咆哮〉＝`@card + 2 * @outfit.blast_howling.isPreparedEffective`）。技能の修正の欄に、ほかのアイテムの効果から足すキーが無いため。同じ書き方の前例: ラバーラバー・鎧皮・キラーフェイス。F の振り分けで、武身（〈ウェポンフォロー〉）・指導者のタクト（〈陣頭指揮〉）・チアーマイク（〈声援〉）・エクスバーナー（〈ロケットスタート〉）・勘定方（〈ターボブースト〉）も入れた

**値を変える先のアイテムの条件**: このキーの角括弧には、値を変える先のアイテムの条件を書ける。当てはまれば 1、当てはまらなければ 0 として比べる。条件はキーと一緒に変える先のアイテムに写り、そのアイテムの値で毎回見る。
- `prepared`: 準備している（準備の要らないものも当たる）。`carried`: 携帯している
- `melee`・`ranged`: 白兵武器・射撃武器（攻撃力の欄を持つアイテムの「白兵武器」「射撃武器」の欄。生体装備には、武器でないのに分類の既定で「白兵武器」の印が付いているものがあり、それは当たらない）
- `cat.<分類キー>`・`part.<部位キー>`・`company.<企業名>`・`key.<識別キー>`: その分類・部位・企業・識別キーのもの。`|` で区切るとどれか（アンダーマネージ＝千早製の防具 `company.千早|CHIHAYA|C2==1`）
- `source`: 変える先が、この効果を持つアイテム自身（ニューラルワイア「ほかのニューラルウェアの電制に＋2」＝`system.category.neuralware.hack[prepared==1;source==0]`）。写すときに見て、写した先には残さない
- `combine`: 変える先が、この効果を持つアイテムとコンバインしているもの（自分自身も当たる。コンバイナーの「コンバインしている」がオンの間）。マイティシルエット「この防具をコンバインした場合、コンバイン後の防具の制御値修正に＋1（最大0）」＝`system.category.outfit.controlMod[combine==1;controlMod<=0]` に＋1とダウングレード0。マイティシルエット自身は制の欄を持たないので、コンバインした防具にだけ乗る。`source` と同じく、写すときに見て写した先には残さない（`combinedWithBearer`）
- `parent`: 変える先が、この効果を持つアイテムを付けている親（武器オプションなら、付けた武器）。`used`: 変える先が、この攻撃に使った武器。どちらも、用途で付けるときに見て、当てはまるアイテムの id で指す行に書き換える（`resolveLandingRows`）
- それ以外の名前は、変える先のアイテムの値（`hack>=14`・`hide>=10`・`isFullAuto==1` など）

例:
- 乱砲＝両手持ちの射撃武器と搭載兵器のうちフルオートのもの `system.category.ranged.FAValue[prepared==1;part.two-hands==1;isFullAuto==1]` と `system.category.mounted.FAValue[prepared==1;isFullAuto==1]` に＋2
- インキュアス＝下着・スーツの危険値 `system.category.outfit.appearancePenalty[prepared==1;part.underwear|suit==1]` に＋1 と「ダウングレード」0（最大0）
- ウォールセンス＝電制14以上の武器の受け `system.category.weapon.guard.value[hack>=14]` に `min(@prepared.key.wall_sense, 5)`
- シャドウコート＝携帯していて準備していない、隠匿値10以上のサイバーウェアでない武器の危険値 `[carried==1;prepared==0;hide>=10;cat.cyberware==0]`
- ルックアウト＝ほかのサイバーウェアの電制に `min(@prepared.key.lookout, 3)`。値を変える先がルックアウトのときは、その先のルックアウト自身を数えないように、`key.lookout==1` の行で `min(@prepared.key.lookout - 1, 3)`

設定画面では、条件の候補に `key.` を出し、打つとアウトフィットの識別キーを候補に出す（`scripts/rules/ae-condition-suggestions.mjs`）。実装: `itemConditionValue`・`itemChangeTargets`・`buildTransferredEffectData`（`scripts/data/item/helpers.mjs`）

**用途で自分に付ける効果に書いたとき**: 使った人のキャラクターに付き、当てはまるアイテムすべての値を変える（ゾーンキャッスル＝シーンの間、タップとソフトウェアの電制＋3、ターボユニット、キックロッカー）。付ける先のアイテムを選ぶダイアログは出さない。分類・識別キー・id で指すキーを使わず、アイテムの欄だけを書いたキー（`system.attack.value` など）の効果は、付ける先のアイテムを選ぶ。実装: `analyzeGrantLanding`・`itemGrantCandidates`

**効果で増やした部位**: 部位の数を増やす効果（`system.bodySlot.<部位>.capacity` に加算）をアイテムが持つと、増えた分の部位はそのアイテムの部位として覚え（`system.partSlotSources`）、装備先の選択で「片腕（アイテム名）」のように見分けられる。キャラクターの部位の数そのものは、ただ増える。

## 条件・評価・重複・持続

条件はキーの角括弧に書き、複数条件は `;` で区切る（すべてに当てはまるとき）。武器の欄の「条件」・技能のダメージ修正の対象条件・「この条件のとき、使えない／準備できない」・付ける条件のように、条件だけを書く欄では、`||` で区切ると「または」になる（〈未来に約束〉＝`cut.active==1 || scene.backstage==1`）。キーの角括弧の中には `||` を書けないので、「または」は同じ効果に行を並べて書く。解析・比較は `parseEffectConditions` / `evalEffectConditions` に従う。数値変更は定数または決定的な式と、AE の種類（追加・減算・乗算・ダウングレード・アップグレード・上書き）を使う。選択値・文字列・マーカーは各表の規約を優先する。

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
- `weapon.parent`: この効果を持つアイテム（オプション）の準備先が、この攻撃・このパリーに使った武器（クリスタルコート）。用途で付けた効果では、元のオプションの準備先を見る（ヒートブレイド・Death13・インドラ）
- `weapon.origin`: 用途で付けたこの効果の元のアイテムが、この攻撃・このパリーに使った武器（デモンサイズ・ドラゴンブラスト・黒同・青天・インナービースト・ライトニングボルト・ディスオナード・裁きのイコン・鎮魂の猟銃。武器の用途で自分に付け、その武器での攻撃にだけ乗る。「この武器による攻撃の〜」を用途で自分に付ける効果は、この条件が無いとほかの武器の攻撃にも乗る）。用途を使わず常に効く「この武器による攻撃の達成値・ダメージに＋N」は、効果ではなく武器の「判定修正」「ダメージ修正」の欄で表す（SP21X・タチミツルギ・聖滅銃など。[Outfits.md](../Game_Rules/Outfits.md)。同じ値の効果を重ねると二重に足される）。条件が付くものも、欄の「条件」（効果のキーの［ ］の中と同じ書き方）で表す（ナイトフォースE／NM・線冷など。判定修正の条件はこの判定の文脈、ダメージ修正の条件はこの攻撃とこの対象の文脈で確かめ、当てはまらなければ内訳に 0 と「条件に合わない」で残す）。`weapon.self` の効果は、判定・ダメージの修正でないもの（ヴォーパルの相手の制御値）や、武器でないアイテムが「この武器」を指すものに使う
- `weapon.laser` / `weapon.flesh`: 攻撃に使った武器がレーザー武器 / “生身”（生身を書き換える武器を含む。物理攻撃だけ）。リアクション・受けるダメージ・パリーでは相手の攻撃の武器（クリスタルコート・守人の指輪・AD：テクニカル）
- `parry.flesh`: “生身”でパリーした（生身を書き換える武器を含む）。リアクションの `weapon.flesh` は相手の武器を見るので、自分のパリーはこちらで見る（〈拳法〉＝`system.check.parry[parry.flesh==1;combined.melee==1]`、プライマルソウル・〈鱗の王〉）
- `timing.<アクション名>`: この判定のタイミング。`major` はイニシアチブのメジャーを含む（〈実況中継〉＝`[timing.major==0;timing.reaction==0]`）
- `kind.<判定の種類>`: この判定の種類（`|` で区切るとどれか）。`appearance`（登場判定）・`information`（情報収集判定）・`purchase`（購入判定）は判定の始め方で決まる。`identityDetect`（正体・変装を看破する判定）・`identityHide`（正体を隠す・変装する判定）・`concealedDetect`（隠匿しているものを見つける判定）・`housingOptionDisable`（住宅オプションを解除する判定）・`fortune`（運命を占う判定）は、判定ダイアログの「判定の種類」か、RL の判定要求の「判定の種類」で選ぶ（攻撃・制御判定・登場・情報収集・購入の判定では選ばない）。フーダニット＝`system.check.stealth[kind.identityHide==1]`、モナハン＝`system.check.perception[kind.identityDetect|concealedDetect==1]`、ニューロデッキ＝`system.check.all[kind.fortune==1;cut.active==0]`、ノックレス＝`system.check.all[kind.housingOptionDisable==1]`。辞典の効果が場面で修正を絞る種類として、ほかに `personSearch`（人を探す・人の情報を得る判定）・`objectSearch`（物を探す判定）・`housingSecurityDisable`（住宅のセキュリティを解除する判定）・`securityDisable`（住宅以外のセキュリティを解除する判定）・`intrusion`（建物・施設に侵入する判定）・`dangerSense`（危険を察知する判定）・`hideSelf`（姿を隠す判定）・`tracking`（追跡する判定）・`trackingResist`（追跡に抵抗する判定。グレイダスト＝`system.check.all[kind.trackingResist==1]`）・`visual`（視覚による判定。クロームアイ）・`request`（他人に頼みごとをする判定）も選べる（〈指名手配〉＝`kind.personSearch`）。実装: `scripts/rules/check-kinds.mjs`
- `purchase.cat.<分類キー>`: その判定で買う・手に入れるアイテムの分類（大分類・小分類・副分類。`|` で区切るとどれか）（ファクトリーセル＝`system.check.purchase[purchase.cat.drug==1]`）。購入判定のほか、判定で選んだアウトフィットを得る技能（〈サバイバルサーチ〉など）でも読む（プランター「フーズのアウトフィットを取得する判定」）。購入判定だけに絞るときは `kind.purchase==1` も書く（大盛り「フーズを購入する判定」＝`system.check.targetValue[kind.purchase==1;purchase.cat.food==1]`）
- `bounty.used`: この判定で報酬点を使った。報酬点を使った後に足す（マネージメントブレイン）
- `stun.declared`: この攻撃でスタン攻撃を宣言した（線冷＝武器のダメージ修正の条件 `stun.declared==1`）
- `attack.single`: この攻撃の対象が「単体」。受けるダメージでは相手の攻撃（〈ファイアファイター〉＝`system.damage.taken.physical[attack.single==0]`）
- `attack.area`: この攻撃の対象が「範囲」か「範囲（選択）」（マズルフィンガー＝武器の判定修正の条件 `attack.area==1`）
- `check.single`: この判定の用途の「対象」が「単体」。攻撃に限らない（19MIX「「対象：単体」の判定」）
- `attack.fullAuto`: この攻撃がフルオート射撃（用途の消費先に「使用武器（フルオート射撃）」がある。ナイトフォースE／NM＝武器の判定修正の条件 `attack.fullAuto==1`）
- `attack.vehicleCrew`: この攻撃の対象に、ヴィークルの乗員（操縦者か同乗者）が一人でもいる。攻撃する側の判定でだけ見る（ガーンデーヴァ＝対象に操縦者も同乗者もいなければ－5。武器の判定修正の条件 `attack.vehicleCrew==0`）
- `effect.<識別キー>`（`*` はどこにでも書け、`|` で区切るとどれか）: この効果を持つキャラクターが、その識別キーの技能・アイテムの用途で付けた効果を受けている。誰が付けたかは問わず、無効にした効果は数えない（SR09ロングゲイズ＝〈狙撃体勢〉の効果中、SRAメドゥーサ＝〈エイミング〉の効果中。どちらも武器の判定修正の条件）。タイミングが「常時」の技能が持つ、常に乗る効果も「その技能の効果を受けている」に数える（〈血脈：巨人の一族（魔性）〉は「常に魔性を発現している」ので、魔性の効果中を条件にする〈血脈Ⅱ〉⑧が当たる。このために、常時の技能に修正の無い効果「魔性（常に発現）」を置いた）。効果の有無だけを示す印の効果（修正の行が無い効果）を用途で付けて、この条件で読むこともある（〈薬師走り〉の効果中＝〈薬師走りⅡ〉、ノーライフラインの「解除」）
- `effect.cat.<分類キー>`（`|` で区切るとどれか）: この効果を持つキャラクターが受けている効果のうち、その分類のアイテムの用途で付いたものの数（酔猿拳＝ドラッグの効果を受けている `effect.cat.drug>=1`、〈薬師走りⅡ〉＝ドラッグの効果を2つ以上 `effect.cat.drug>=2`）
- `bs.self`: この効果を持つキャラクターが受けているバッドステータスの数。効果を無視しているBSも、バッドステータスとして数える効果（下の「バッドステータスとして数える」。重ねて受けていれば重ねた数）も数える（邪鬼の面・烈火の鱗＝`[bs.self>=1]`、Mxスティール・〈エイミング〉＝`[bs.self==0]`）
- `bs.self.<状態の種類>`: この効果を持つキャラクターが、その状態を受けているか（1 / 0）。戦闘不能の状態（`erased` 抹殺 など）も書ける（灼鬼「［BS：恐慌］を受けている間」＝`[bs.self.panic==1]`、〈パワーゲーム〉「［抹殺］を受けている間は使用できない」＝`[bs.self.erased==0]`）
- `self.wet`: この効果を持つキャラクターがウェット（蛇盾＝武器の判定修正の条件 `self.wet==1`。武器の欄の条件では、self はその武器の持ち主）
- `self.damage.<系統>`: この効果を持つキャラクターが受けているダメージ（`physical`・`mental`・`social`）。`|` で区切ると合計（降魔刀・浄土＝肉体か精神のダメージを受けていれば `system.attack.value[self.damage.physical|mental>=1]`、〈ジャッジメントタイム〉＝効果を受けている人が社会ダメージを受けているとき `system.damage.taken.physical[self.damage.social>=1]`）
- `self.ability.<能力値>`: この効果を持つキャラクターの能力値の実効値（`reason`・`passion`・`life`・`mundane`）（イワト盛り「【生命】が10以上の時に使用可能」＝使えない条件 `self.ability.life<10`）
- `self.style.<スタイルの識別キー>`: この効果を持つキャラクターが持っているそのスタイルのレベル。持っていなければ 0（コモンセンスⅡ「コモンが準備した場合」＝`[self.style.common>=1]`）
- `self.appearing`: この効果を持つキャラクターが、今のシーンに登場している（エルヴィス「あなたが登場してるシーンへの他のキャラクターの登場判定」・サーベイランス・TBG会員証「シーンに登場している間」・キングチェアー＝`[self.appearing==1]`、〈戦闘訓練〉・ショックブザー「シーンに登場しているキャラクターのみ使用可能」＝使えない条件 `self.appearing==0`、〈天災〉〈ビッグオーダー〉「あなたが舞台裏にいる間しか使用できず」＝使えない条件 `self.appearing==1;combined.emperors_garden==0`。〈帝王の庭〉と組み合わせれば、登場していても使える）
- `self.ghost`: この効果を持つキャラクターがゴーストで、今のシーンに登場している（北斎・ギーク・カットプロセス・クレイドル・〈路傍の石〉）
- `self.troops`: この効果を持つキャラクターのトループ（種別がトループのもの。エニグマ・分身は入らない）のうち、今のシーンに登場しているグループの数。壊滅したもの（人数0）は数えない。トループのシートの「所有者」がそのキャラクターのものと、そのキャラクターのトループ取得技能・用途の「取得するアクター」に設定してあるもの（〈北風と太陽〉〈全戦力投入〉＝使えない条件 `self.troops==0`、〈狂信者〉「エキストラかトループを所持して登場させている必要がある」＝`self.troops==0;self.extras==0`）
- `self.extras.<絞り込み>`: この効果を持つキャラクターが持っているエキストラのアウトフィット（小分類「エキストラ」）のうち、絞り込みに合い、そのエキストラ（エキストラの欄でつないだキャラクター）が今のシーンに登場しているものの数（優秀な秘書など「このエキストラがあなたと同じシーンに登場している場合」＝`self.extras.key.<自分の識別キー>>=1`。脱獄常習犯は使えない条件 `self.extras.key.habitual_escapee==0`）
- `scene.phase.<フェイズ>`・`scene.area.<エリア>`（`|` で区切るとどれか）: 今のフェイズ（`opening`・`research`・`climax`・`ending`）・今のシーンのエリア（`red`・`yellow`・`green`・`white`・`sanctuary`）（カストラート＝クライマックスフェイズ `scene.phase.climax==1`、アンシーカー＝ホワイトエリアかグリーンエリア `scene.area.white|green==1`）
- `scene.stage.own`・`scene.stage.self`・`scene.stage.parent`: シーンの舞台に選んだ住宅施設が、この効果を持つキャラクターのもの（〈魔王の領域〉・キングチェアー） / この効果を持つ住宅施設自身（宮殿・ライブハウス） / この効果を持つオプションの準備先の住宅施設（キッチン・ミュージアム）。舞台は、シーンに登場するときの画面で住宅施設を選んだときだけ記録する
- `scene.backstage`: 舞台裏で、この効果を持つキャラクターにスポットが当たっている（グッドオールドデイズ）
- `scene.others`・`scene.others.prepared.<絞り込み>`・`scene.others.style.<スタイルの識別キー>`・`scene.others.effectBySelf.<識別キー>`: 今のシーンに登場している、ほかのキャラクターの人数 / そのうち絞り込みに合うアイテムを準備している人数 / そのスタイルを持つ人数 / この効果を持つキャラクターが、その技能・アイテムで付けた効果を受けている人数（〈契約〉「対象が登場しているシーン」＝`scene.others.effectBySelf.contract>=1`。ほかの人の〈契約〉は数えない）（〈シークレットタイム〉＝ほかに一人だけ `scene.others==1`、クランシンボル＝クランシンボルを準備しているほかのキャラクターがいる `scene.others.prepared.key.clan_symbol>=1`、AAヘア＝`scene.others.style.vasara|mayakashi|ayakashi>=1`）
- 今のシーンのことは、セッションの状態（フェイズ・エリア・舞台・舞台裏・登場しているキャラクター・チーム）から読む。実装: `sceneFacts`（`scripts/rules/scene-facts.mjs`）・`sceneStateValue`（`scripts/data/item/helpers.mjs`）。読み方はセッションの側が渡す（`setSceneFactsProvider`。`scripts/session/session-state.mjs`）
- `self.ar`: この効果を持つキャラクターの、今の【AR】（〈リブート〉「あなたの【AR】が0でなければ使用できない」＝使えない条件 `self.ar>=1`）
- `self.skill.<識別キー>`: この効果を持つキャラクターが取得しているその技能のレベル。取得していなければ 0。`*` を書くか `|` で区切ると、当たる技能のうちいちばん高いレベル（式で読むなら `@skill.<識別キー>.level`。マクアフティルの〈血脈⑬：神族〉の分は武器のダメージ修正の式 `4 + 4 * min(1, @skill.bloodline_divine.level)`）
- `cut.active`: この効果を持つキャラクターがカット進行に参加している（ファイアアックス＝カット進行以外。武器の判定修正の条件 `cut.active==0` と「パリーの判定にも加える」）
- `self.prepared.<絞り込み>`・`self.skills.<絞り込み>`・`self.partSlot.<部位キー>`・`cut.others.prepared.<絞り込み>`: 準備しているアイテム・取得している技能・部位の数と、カット進行に参加するほかのキャラクターの人数。下の「数える条件と式」
- `attacker.granter`: このダメージを与えたのが、この効果を付けたキャラクター。受けるダメージで見る（〈マーキング〉＝あなたが対象に与える肉体ダメージ `system.damage.taken.physical[attacker.granter==1]`）
- `weapon.hack`: 攻撃に使った武器に電制がある。電制が「－」なら無い、0 は有る（バーチャルアーマー）

- `target.troop` / `target.troopClass` / `target.wet`: ダメージを与える対象がトループ（種類が「トループ」のものだけ。エニグマ・分身はトループ級キャラクターで入らない） / トループのアクター（エニグマ・分身も） / ウェット。ダメージの算出で対象ごとに見る。対象が決まっていなければ乗らない（ロンサムショット＝武器のダメージ修正の条件 `target.troop==1`）
- `target.damage.<系統>`: ダメージを与える対象が受けているダメージ（`|` で区切ると合計）（オメガブレイド＝武器のダメージ修正の条件 `target.damage.social>=17`）
- `target.effectBySelf.<識別キー>`（末尾 `*` で前方一致）: ダメージを与える対象が、攻撃する人がその識別キーの技能・アイテムの用途で付けた効果を受けている（〈ハンターズクオリ〉＝あなたの〈マーキング〉の効果を受けている対象）
- `target.effect.<識別キー>`（`|` でどれか・`*` は途中にも書ける）: ダメージを与える対象が、その識別キーの技能・アイテムの効果を受けている（だれが付けたかは見ない。魔骨弾＝〈魔性〉の効果を受けている対象）
- `target.style.<スタイルの識別キー>`（`|` で区切るとどれか）・`target.works.<組織の識別キー>`・`target.prepared.<絞り込み>`・`target.bs`・`target.self`: 対象がそのスタイルを持っている / 対象がその組織のワークス技能を持っている / 対象が絞り込みに合うアイテムを準備している数 / 対象が受けているバッドステータスの数 / 対象がこの効果を持つキャラクター自身。ダメージの算出では対象ごとに見る。判定では、攻撃の対象（攻撃でなければ判定するときにターゲットしていたキャラクター）の全員を見て、いちばん小さい値で比べる（全員に当てはまるときだけ当たる）（藤の代紋＝挙げたスタイルを持たない相手、ドッグファイト＝ヴィークルを準備している相手 `target.prepared.cat.vehicle>=1`、〈闇夜の狩り〉＝バッドステータスを受けている相手 `target.bs>=1`、アデュタント＝「他者に使用する」判定 `target.self==0`）
- `weapon.<絞り込み>`: 攻撃・パリーに使った武器が絞り込みに合う（絞り込みは下の「数える条件と式」と同じ。“生身”は当たらない）（タンスロート＝口の武器での攻撃 `system.check.physicalAttack[weapon.part.mouth==1]`、ベアーム＝両手持ちの白兵武器）。受けるダメージでは攻撃した人の武器（ジェネラル＝搭載兵器からのダメージ `system.damage.taken[weapon.cat.mounted==1]`）。ほかに `weapon.child`（使った武器が、この効果を持つアイテムに準備したもの。紅蜂「このヴィークルに準備した搭載兵器」）・`weapon.sibling`（使った武器が、この効果を持つオプションの準備先に準備したもの。特務機）・`weapon.option.<絞り込み>`（使った武器に、絞り込みに合うオプションを準備している。ウィアードショット＝特殊弾）・`weapon.granting`（使った武器が、この効果を持つキャラクターが受けている効果を付けた元。バトルテッキー）
- `attack.thrown`: 武器を投射した攻撃。物理攻撃の判定ダイアログの「武器を投射して攻撃する」にチェックを入れた攻撃（武器を使う攻撃だけに出る）。チェックは攻撃のカードとダメージに引き継ぐ（貫威＝`system.damage.dealt.physical[attack.thrown==1]` に＋2）
- `attack.damageType.<S|P|I…>`（`|` で区切るとどれか）: この攻撃のダメージの種別（バックドラフト＝`system.damage.dealt[attack.damageType.I==1]`、〈鋼鉄の城〉＝S・P・I の攻撃から受けるダメージ）
- `attacker.any`・`attacker.troop`: このダメージが攻撃によるもの（攻撃した人がいる。臥烟「攻撃以外から受ける」＝`attacker.any==0`） / このダメージを与えたのがトループ（ソーナナ「トループからあなたが受けるダメージ」＝`system.damage.taken.physical[attacker.troop==1]`）。受けるダメージで見る
- `covering.any`: このダメージをカバーで代わりに受けている（どの技能のカバーでも。ブレイブレスキュー・ターミネーター）
- `against.combined.<識別キー>`・`against.style.<スタイルの識別キー>`・`against.timing.<アクション名>`: リアクションと、攻撃を受けるときの制御値で、相手の判定（攻撃）に組み合わされた技能・スタイル技能のスタイル・相手の判定のタイミング（〈継承式〉「メジャーアクション以外の判定に対する制御値」＝`system.controlAgainst.all[against.timing.major==0]`、電脳殺し＝〈電脳〉を組み合わせた攻撃へのリアクション `system.check.reaction[against.combined.cybertech==1]`、フラジール＝`against.combined.art_*`、破邪の祝詞＝`against.style.ayakashi`）
- `reaction.combined.<識別キー>`: このダメージを受ける人が、この攻撃へのリアクションに組み合わせた技能（スタントスタッフ＝〈運動〉でリアクションしたとき）
- `reduction.self`: ［ダメージ軽減技能］を自分のダメージに使っている（〈覚悟〉「自分に対して行なう」＝`reduction.self==1`、アデュタント「他者に使用する」＝`reduction.self==0`）
- `card.fromDeck`: 山札から行なった判定（〈スーパークール〉）
- 対象のスタイル・ワークスで決まるダメージ（`damage.vsStyle.*`・`damage.vsWorks.*`）にも、これらの条件を書ける（浄血＝`system.damage.vsStyle.ayakashi[weapon.flesh==1]`）

**数える条件と式**: 準備しているアイテム・取得している技能などの数を、条件（角括弧の中）と式の両方で同じ名前で読む。条件は `self.prepared.key.rock_palm>=2` のように数と比べ、式は `@prepared.key.rock_palm` のように数そのものを読む。
- `self.prepared.<絞り込み>`（式 `@prepared.<絞り込み>`）: この効果を持つキャラクターが準備しているアウトフィットのうち、絞り込みに合うものの数。準備の要らないものは数え、壊れたものは数えない。絞り込みが無ければ準備しているアウトフィットの数
- `self.skills.<絞り込み>`（式 `@skills.<絞り込み>`）: 取得している一般技能・スタイル技能のうち、絞り込みに合うものの数。絞り込みは `key`・`style` だけ（〈信念の剣〉＝フェイトのスタイル技能の数 `@skills.style.fate`）
- `self.partSlot.<部位キー>`（式 `@partSlot.<部位キー>`）: キャラクターの部位の数（効果込み）。部位キーか部位の名前で引く。無い部位は 0（〈アタックアーム〉＝片腕の数 `@partSlot.one-arm`）
- `cut.others.prepared.<絞り込み>`（式 `@cut.others.prepared.<絞り込み>`）: 今のカット進行に参加している、自分以外のキャラクターのうち、絞り込みに合うアイテムを準備している人数。自分が参加していなければ 0（護部）

- 式だけで読むもの: `@weapons.<絞り込み>`（この判定・攻撃に使った武器のうち、絞り込みに合うものの数。〈一器当千〉）・`@combined.<絞り込み>`（この判定・攻撃に組み合わせた技能のうち、絞り込みに合うものの数。〈竜の御子〉）・`@effect.<識別キー>`（その技能・アイテムの効果を受けていれば 1、いなければ 0。〈隠された殺意〉）・`@kind.<判定の種類>`（この判定がその種類なら 1。条件の `kind.*` と同じ種類）・`@cut.active`（カット進行に参加していれば 1）。〈曲芸式〉「情報収集判定とカット進行中は効果がない」＝判定修正 `@skill.acrobat_shiki.level * (1 - @kind.information) * (1 - @cut.active)`

絞り込みは、ドットで区切った名前と値の組か、1語のもの。並べると全部に合うものを数える。
- `key.<識別キー>`・`cat.<分類キー>`（大分類・小分類。副分類でも当たる）・`part.<部位キー>`・`style.<スタイルの識別キー>`（技能だけ）: この4つは `|` で区切るとどれか（条件だけ。式の @ 参照には `|` を書けないので、式では数を足す）
- `guard.<数>`・`hide.<数>`・`exp.<数>`・`hack.<数>`・`attack.<数>`・`penalty.<数>`: 受・隠匿値・常備化経験点・電制・攻撃力・危険値がその数以上。「－」の値は当たらない（〈重破撃〉「攻撃力が7以上の射撃武器」＝`weapon.ranged.attack.7==1`、鬼襲「「電制」が1以上の式神装備」＝`weapon.shiki.hack.1==1`、電制の欄が「－」でないもの＝`hack.0`）
- `part.<部位キー>` は、ほかのアウトフィットに準備するものなら、準備先の識別キーでも当たる（「部位：マスケンヴァル」＝`part.masquenval`）。`id.<アイテムの id>`: そのアイテム（選択項目で選んだもの）
- `melee`・`ranged`: 白兵武器・射撃武器（攻撃力の欄を持つアイテムの「白兵武器」「射撃武器」の欄。武器でない生体装備は、印が付いていても当たらない）。`defence`: 防御力を持つもの（防御力の欄が数値）
- `cycle.<数>`・`sf.<数>`: サイクル・SF がその数以上（シェムハザ＝サイクル3以上のタップ `self.prepared.cat.tap.cycle.3>=1`、ZERO＝SF3以上のヴィークル `self.prepared.cat.vehicle.sf.3>=1`）。`shikiType.<タイプ>`: 式神装備のタイプ（`drive`・`attack`・`defense`・`independent`。〈人魔一体〉＝`shikiType.drive`）
- `key` の識別キーには `*` を途中にも書ける（`designated_*`）

例: 連慶＝`system.check.physicalAttack[self.prepared.key.linked_blessing>=2]` に `min(@prepared.key.linked_blessing - 1, 3)`、岩掌＝`system.guard.value[self.prepared.key.rock_palm>=2]` に＋2、五針＝受が2以上の白兵武器をふたつ以上 `[self.prepared.melee.guard.2>=2]`、フォースピストル＝隠匿値12以上の片手持ちの白兵武器（武器のダメージ修正の条件） `[self.prepared.melee.part.one-hand.hide.12>=1]`、天の衣＝`[self.prepared.part.suit.exp.10>=1;self.prepared.part.coat.exp.10>=1]`、ステイマッスル＝防御力を持つ「部位：皮膚」のもの `[self.prepared.defence.part.skin>=1]`、SAオプティマイズ・ファッションリーダーの「防具」はボディアーマーとアーマーギア（ファッションと生体装備の防具は入れない）`cat.bodyArmor|armorGear`、勝負眼＝`min(floor((@prepared.cat.fashion + @prepared.cat.cosmetic) / 2), @skill.winning_eye.level)`。読めない絞り込みは、条件では当てはまらず、式では 0。実装: `countPreparedOutfits`・`countSkills`・`partSlotCount`・`countOthersInCut`（`scripts/data/item/helpers.mjs`）、式は `countReference`（`scripts/rules/tnx-formula.mjs`）

`effect.*`・`bs.*`・`self.*`・`cut.*`・`scene.*` はキャラクターの状態なので、判定・攻撃の文脈が無いところでも見る。これらは、アイテムの値を書き換えるキー（降魔刀・浄土の攻撃力）や、能力値・制御値などキャラクターの値のキーでも読む（アイテムの効果なら持ち主を見る。ブルーオウガ＝鬼血の効果中、すべての制御値に－2 `system.abilities.reason.control[effect.demon_blood_drug==1]` ほか、ノーライフライン＝解除していない間、すべての制御値に－2 `[effect.no_lifeline==0]`）。

キャラクターの防御力（`system.characterDefence.<S|P|I>`）に攻撃の条件（`weapon.*`・`combined.*` など）を書くと、シートの防御力には入れず、ダメージを受けるときにその攻撃が条件に合えば足す（バーチャルアーマー＝電制のある武器による攻撃に対してだけ `system.characterDefence.S[weapon.hack==1]` ほか＋2）。実装: `gatherContextCharacterDefence`（`scripts/data/item/helpers.mjs`）・`characterDefenceAgainst`（`scripts/flow/damage-flow.mjs`）。

**技能の効果の設定**（効果の設定シートの欄。アイテムの効果に出る）:
- この条件のとき、この技能・武器を使えない（`flags.unusableWhen`）: キーの角括弧の中と同じ書き方で、キャラクターの状態の条件を書く。当てはまる間は、その効果を持つ技能を判定にも宣言にも使えず、組み合わせにも足せない。武器の効果に書くと、その武器を攻撃・パリーに使う判定を始められない。攻撃・パリーだけを止めて、その武器自身の宣言の用途は使えるようにするときは、条件に `weapon.self==1` を加える（アーチェリーHC＝マイナーアクションで矢をつがえていなければ攻撃できない `weapon.self==1;effect.archery_hc==0;self.skill.quick_draw==0`。「矢をつがえる」宣言は使える）。武器の条件には、組み合わせた技能など、判定の条件も書ける（天魔刀「この武器は〈修羅〉を組み合わせた攻撃でしか使用できない」＝`weapon.self==1;combined.ikusagami==0`）。技能の条件にも、組み合わせた技能（`combined.*`）は書ける（〈帝王の庭〉と組み合わせれば、登場していても使える〈天災〉＝`self.appearing==1;combined.emperors_garden==0`）。組み合わせた技能を条件にしたものは、判定の画面で技能を足せば満たせるので、画面を開くときと技能を足すときは止めず、カードを出すときに見る（技能の条件は、足せば満たせる技能を持っていなければ、はじめから止める）。武器オプションの効果は、条件に `weapon.parent==1` を書いたものだけ、装備先の武器を攻撃・パリーに使うときに見る（封印指定「準備した武器はクライマックスフェイズのみ使用可能」＝`weapon.parent==1;scene.phase.climax==0`）（タイガーハウル＝「部位：片腕」のサイバーウェアを準備していない限り使用できない `self.prepared.cat.cyberware.part.one-arm==0`、SP21X＝ウェットは使用不可 `self.wet==1`。`weaponUseBlockNames`）。アウトフィットの効果に書くと、そのアウトフィットの用途を使えない（妖精の手袋＝ウェットのみ使用可能 `self.wet==0`、出前＝カット進行中は使えない `cut.active==1`。`activateItemCheck` が `weaponUseBlockNames` で止める）。シートの技能の行は灰色になるが押せて、押すと使えない理由を警告のダイアログ（「使用できません」）で知らせる。黙って使えなくはしない（〈八卦〉＝“ウェット”のみ使用できる `self.wet==0`、〈信念の剣〉＝バッドステータスを受けている間は使えない `bs.self>=1`、〈ヘヴィファイト〉など＝ヴィークルを準備している間のみ使用できる `self.prepared.cat.vehicle==0`）。実装: `gatherConditionalUseBlocks`。止めるのは `activateItemCheck`（用途を選ぶ前と、組み合わせが決まったあと）と `TnxCheckFlow` の判定の起動・技能の追加・カードを出すとき。ダイアログは `TnxCheckFlow.noticeBlocked`。神業を使うときに尋ねる「書き換え」で、使えない技能を選んだときも、同じダイアログを出して神業の使用を止める（`resolveMiracleRewrite`。使用回数は減らない）
- この効果を持つ間、使えなくする技能（`flags.blockedSkills`。技能の識別キーを「,」で区切る。辞典のデータは配列でもよい。末尾 `*` で始まりが同じ技能をまとめて指す＝デビルメイクライ `bloodline_*`。「.」を含むものは、選択項目の技能の絞り込みとして読む＝〈成駒〉「クグツのスタイル技能を使用できなくなる」`style.kugutsu`、〈多重人格〉「コモン以外のスタイル技能」`style;!style.common`、2MP「［ダメージ軽減技能］」`unique.damageReduction`）: この効果を持つ技能・アイテムではなく、ほかの技能を使えなくする。絞り込みは、使うときに持っている技能へ毎回当てはめる（`skillUseBlocks`。`scripts/rules/skill-use-blocks.mjs`）。用途で付ける元の効果（常には乗らないもの）に書いたものは、持ち主を止めない（付けた相手だけを止める）。上の「この条件のとき〜使えない」に条件を書けば、当てはまる間だけ使えなくする（カストラート＝クライマックスフェイズ以外は〈電脳〉判定が行なえない＝`blockedSkills` `cybertech`・条件 `scene.phase.climax==0`）。アウトフィットの効果は準備している間だけ。止め方とダイアログは上と同じ。実装: `blockedSkillKeys`・`gatherConditionalUseBlocks`
- バッドステータスとして数える（`flags.countsAsBadStatus`）: 受けている間、受けているバッドステータスの数（条件 `bs.self`）に足す。重ねて受けていれば重ねた数だけ数える（破砕剣）。実装: `countEffectBadStatuses`（`scripts/rules/conditions.mjs`）

- 指定技能への応じ方を足す（`flags.skillStandIn` = `{kinds, skill, as}`）: 判定の種類が `kinds` の判定で、指定技能 `skill` を求められたとき、技能 `as` でも応じられる。RL の判定要求の応答のダイアログ（指定技能・代用技能・代用判定を並べるもの）に、指定充足として並ぶ（ミステリアスNo.1＝`{kinds: ["identityHide"], skill: "stealth", as: "cybertech"}`＝変装のための〈隠密〉判定を〈電脳〉で行なえる）。準備していないアウトフィットの効果・無効の効果からは集めない。実装: `gatherSkillStandIns`・`buildDesignationOptions`

**用途で付ける効果の設定**（効果の設定シートの欄）:
- 付ける条件（`flags.grantConditions`）: キーの角括弧の中と同じ書き方で、攻撃の記録で見る条件（例 `weapon.flesh==1`）。合わないと、攻撃・ダメージのカードの効果の欄に出さず、付けない。空ならいつでも付ける（〈雷電〉＝“生身”の攻撃だけ［BS：電子妨害］）。`self.*` は攻撃した人の状態を見る（〈亜空間殺法〉＝〈フロム：アウタースペース〉を持っていなければ自分に［BS：酩酊（小）］）
- 攻撃を対決：不可として扱う（`flags.forcesUnopposable`）: 受けているキャラクターのリアクションでは、攻撃の対決欄に「不可」を足す。対決不可へのリアクションを許す効果・技能（〈運命の輪Ⅱ〉など）は効く（〈天命尽きる時〉。持続はメインプロセス）。実装: `rules/reaction-qualification.mjs` `reactionRowsFor`

`uses.free.<識別キー>`: その技能の使用回数を消費しない。消費の行から外すので、使用回数が0でも使える。技能を組み合わせて働くもの（〈霞斬りⅡ〉）は、効果では書かない。用途の消費先から、その技能の使用回数の行を外す。続いている間ずっと消費しないものは、その技能の常時の効果で書く（〈殺戮の天使〉「〈トランス〉の効果中」＝`system.uses.free.angel_of_slaughter[effect.trance==1]`、〈タキオン必殺剣〉「〈フロム：アウタースペース〉を取得している場合」）。

同一AEの重複と式の参照重複は別の照合。式の重複は [Formula_Reference.md](Formula_Reference.md) を参照。

**「重複可」の規則**:
- 原則: 1つの技能やアウトフィットの効果から、1回の判定が受ける修正は1回分。効果の対象は技能ではなく、その技能で行う判定であり、技能を組み合わせても1回の判定である。ダメージの算出も同じ。
- 「重複可」の無い AE: 1回の判定（またはダメージの算出）で当たった行のうち、最も効果の大きい1行だけを採る（例: 銭蜘蛛＝〈知覚〉〈隠密〉〈電脳〉各 +1 で〈知覚〉と〈電脳〉を組み合わせても +1）。マイナスの修正は重いほうが「効果の大きい」1行（例: 〈知覚〉-1・〈電脳〉-2 の効果で両方を組み合わせれば -2）。同じ効果のインスタンスが複数あれば、最も効果の大きい1つ（攻撃側＝最大・受けるダメージ＝最小）。
- 「重複可」のある AE: 当たった行を全て足す。同じ AE の重ねがけも足す。
- 重ねたときの上限（効果の設定「重ねたときの上限」＝`flags.stackMax`。数字か式）: 同じ効果の修正の合計の大きさを上限で止める。マイナスの修正も大きさで止める。用途で付けるときの置き換えがあれば、上限の式もそのときの値で数字になる（電心聖歌＝6、ウォーレイジ＝5（同じアウトフィットを複数準備）、〈エアトリック〉＝`@skill.air_trick.level + 1`、破砕剣＝`@skill.shattering_sword.level * 2`（－2を［レベル］回））。
- 数える単位は AE 1つ。辞典では1つの効果は AE 1つで表している。
- 重複しない群（`flags.stackGroup`）: 別のアイテムの効果でも、同じ群の名前を持つものは、ひとつの効果として扱う（その中で最も効果の大きい1つだけ）（クロームアイ・ノクトナチュラル・アイオブザタイガー＝`visual_perception`「この効果は重複しない」、ホルダーマグ＝`holder_mag`）
- 旧フラグ `noComboStack` は読まない。ワールドの AE からは移行（データ版 11・`scripts/core/no-combo-stack-migration.mjs`）で取り除く。

効果時間 `nextCheck`（判定1回）は使用時に付与された実体を対象とし、通常判定は完了処理後、攻撃はダメージ解決後に失効する。パッシブ定義・転送コピーを消費しない。中止では消費せず、シーンをまたいで保持し、アクト終了で失効する。

効果時間 `damageTreated`（与えたダメージを治療するまで）は、その攻撃で与えたダメージに付いて回る。用途の「適用される効果（ダメージ時）」に入れ、ダメージのカードのボタンで付ける。そのダメージ（負傷）が治療されたとき・無くなったときに一緒に消える（〈封印〉の重圧）。実装: `planTreatedDamageExpiry`（`scripts/rules/conditions.mjs`）

「次の判定まで」の効果の行に判定の文脈の条件（`kind.*`・`purchase.cat.*`・`combined.*` など）があれば、その判定の文脈で確かめ、合わない判定では消えない（大盛りの目標値＋5 は、フーズの購入判定まで残る）。実装: `nextCheckConditionsMet`・`matchNextCheckEffects`

「フーズの効果に『アクトの間、受ける精神ダメージに－1する』を追加する」（大盛り・特盛り・イワト盛り）のように、購入したほかのアイテムの効果に足すものは、買ったアイテムを書き換えず、宣言の用途を分けて入れる。大盛り＝「購入判定の直前」（目標値＋5。次のフーズの購入判定まで）と「大盛りにしたフーズを使用したとき」（食べたときの効果を自分に付ける）。

## 選択項目（取得したとき・プレアクト・使うときに選ぶ効果）

辞典の「取得時に能力値をひとつ選択する」「プレアクトに〈白兵〉か〈射撃〉を選択する」「使用時に携帯している武器をひとつ選択する」のように、選んだものによって効く先が変わる効果を表す。実装: `scripts/rules/item-choices.mjs`（欄の読み・候補・行の書き換え）・`scripts/flow/item-choices-flow.mjs`（尋ねるダイアログ・シートの欄）。

**欄**（アイテムのフラグ `choices`。`[{key, label, kind, filter, options, timing, count, optional, value}]`）:
- 選ぶとき（`timing`）: `acquire`＝取得したとき、`preact`＝プレアクト、`use`＝使うとき。取得したとき・プレアクトの欄は、アイテムをキャラクターに足したときにまだ選んでいなければ尋ねる。使うときの欄は、用途を使う前（用途に組み合わせてあるベース技能・組み合わせた技能の欄も）と、判定ダイアログで技能を組み合わせたときに尋ねる（〈全弾集中〉〈三刀流〉〈歪曲〉〈破壊魔術〉）。選ぶのをやめれば、使わない。どの欄も、共通シートの説明タブの先頭「選択項目」で選び直せる
- 選ぶ種類（`kind`）: `ability`（能力値）・`skill`（取得している技能）・`item`（持っているアウトフィット。値はアイテムの id）・`style`（持っているスタイル）・`suit`（スート）・`option`（`options` に並べた決まった選択肢）
- 数（`count`）: 数か、`level`（その技能のレベル）・`skill.<識別キー>`（その技能のレベル）・数を `+`・`-` でつないだもの（〈リーサルウェポン〉＝`1+skill.secret_weapon`）。最低 1
- `optional`: 使うときに選ばなくてもよい（アイノウの追加のスート）
- `setsPart`: 選んだ部位を、このアイテムの部位の欄の1行目に書く（テンタクルウィップ・シックルクロウ）
- `consumesOnUse`: 判定のあとで、選んだアウトフィットをひとつ消費する（個数を1減らす。残っていなければ警告を出す。グラスBEE）
- 武器の「使うとき」の欄は、その武器で攻撃するときにも尋ねる（グラスBEE）

**絞り込み**（`filter`。`;` で区切ると全部に合うもの、`!` を前に付けると否定、`|` で区切るとどれか）:
- 技能: `general`（一般技能）・`style`（スタイル技能）・`style.<スタイル>`・`key.<識別キー>`（`*` を書ける）・`category.<special|secret|mystery|performance>`（特技・秘技・奥義・演出特技）・`timing.<値>`（「タイミング」欄の値か、アクション・プロセスの名前。〈オートバリア〉「「タイミング：解説参照」のスタイル技能」＝`timing.explanation`）・`unique.<値>`（「特殊」欄。`damageReduction`＝［ダメージ軽減技能］、`damageIncrease`＝［ダメージ増加技能］、`miracleChange`＝［神業変更技能］、`troopAcquire`＝トループ取得技能）・`uses.<cut|scene|act>`（その単位で使用回数の制限がある）・`society[.<分類>]`・`contact`・`onomastic`（固有名詞技能）。自分自身を選んでも意味のない技能は `!key.<自分>` で外す（〈常套句〉〈スタンドアローン〉ほか）
- アイテム: 下の「数える条件と式」の絞り込み（`cat.mounted`・`melee` など）と、`prepared`（準備している）・`!prepared`（準備していない。〈即時換装〉）・`!consumption`（消耗品でない。アイテムの絞り込みで `!` を付けられるのはこの2つだけ。ほかを外したいときは、当たるものを `|` で並べる。〈複数属性〉「タイプ：攻撃」を足す式神装備＝`shiki;shikiType.defense|drive|independent`）・`damageType.<S|P|I…>`（刃研石）・`carried`（携帯している。グラスBEE）・`buyMax.<数|level*N>`（購入目標値がその値以下。購入できないものは選べない。〈宴の味〉＝`buyMax.level*7`）
- 能力値: `!<能力値>` で外す（`!mundane`）。スタイル: `!<スタイル>` で外す（`!common`）

**効果の行のひな形**（効果のフラグ `choiceTemplate`）: 選んだ値を入れる前の行。行のキーと値の `{choice.<欄>}` を選んだ値に置き換えた行を、効果の行（changes）に書く。効果の行には実際の値が入るので、AE の表記のまま確かめられる。選んでいない欄を使う行は入れない。いくつも選べば行を増やす。`{choice.<欄>=<値>}` はその値を選んだときだけ行を入れる（継承武器＝攻撃力か受け値）。効果の設定画面に、ひな形を読み取り専用で出す。
- 効果のフラグのひな形（`choiceFlags`）: フラグの値に `{choice.<欄>}` を書く。いくつも選べば「,」でつなぐ（禁固術式・〈上帝〉＝`blockedSkills`、ロングチューニング＝`blockedItems`、〈スマグラー〉＝`assumeSkills`、夜の住処＝`unusableWhen`）。入れ子のフラグにも書ける（スクールデイズ＝`{skillStandIn: {skill: "{choice.b}", as: "{choice.a}"}}`）
- 効果の状態のひな形（`choiceStatuses`）: 選んだバッドステータスを、効果の状態にする（生体武器：麻酔針）

**付ける相手から選ぶ**（用途で付ける効果のフラグ `targetChoice`＝`{label, kind, filter}`）: 効果を付けるときに、付ける相手の技能・アイテムから選び、行の `{choice.t}` を置き換えて付ける（〈結縁〉「対象が取得している〈コネ〉ひとつ」・〈アジャスト〉「対象が取得している武器ひとつ」・〈血脈Ⅱ⑦〉〈未来に約束〉〈グループサポート〉・〈魔改造〉）。選べるものが無ければ付けない。

**選んだもので指すキーと条件**:
- `item.#<アイテムの id>.system.<欄>`: その id のアイテムの値を変える（愛車・ハブオン＝選んだヴィークル・防具の「制」）。`system.skill.{choice.a}.level` のように、選んだ技能は今の書き方 `system.skill.<識別キー>.<欄>` で指す（`item.<識別キー>.system.<欄>` は古い書き方で、辞典から取り込むときに警告が出る）
- `self.prepared.id.<id>`・`weapon.id.<id>`・`scene.stage.item.<id>`: 選んだアイテムを準備している / 選んだ武器での攻撃 / 選んだ住宅施設が舞台
- `weapon.chosenBy.<識別キー>`: 攻撃に使った武器が、その識別キーの技能・アイテムの選ぶ欄で選んだもの（〈暗器Ⅱ〉＝〈暗器〉で選んだ武器）
- `self.persona.<スタイル>`: ペルソナのスタイル（高給取り）
- `self.owned.<絞り込み>`・`self.intact.<絞り込み>`（式も同じ名前）: 持っているアウトフィットの数 / そのうち［故障］［破壊］していないものの数（夜の住処＝選んだ住居を持っている、ダミーオフィス）
- `timing.{choice.a}`（〈天の恩寵〉）・`combined.{choice.a}`（〈常套句〉）のように、ほかの条件にも選んだ値を入れられる

**選んだアイテムの値を式で読む**:
- `@chosen.<欄>.*`: その技能・アイテムの選ぶ欄で選んだアウトフィット（いくつも選べば1つ目）の値。`attack.value`（攻撃力）・`guard.value`（受け値）・`defence.S|P|I`（防御力）は、無ければ 0。`appearancePenaltySum` は、選んだもの全部の危険値の合計（「なし」は 0。〈即時換装〉）。技能の修正の欄（判定・ダメージ）では、その欄の技能の選ぶ欄を読む（〈全弾集中〉を組み合わせた攻撃のダメージ＝`@chosen.a.attack.value`）
- `@outfitId.<id>.*`: その id のアウトフィットの今の値（〈シンクロアタック〉＝`@outfitId.{choice.a}.attack.value`）
- `@tap.cycle`: 準備しているタップのサイクル（いくつもあれば大きいもの。無ければ 0）（ブーストコード）
- ヴィークルを準備していないときの `@vehicle.*`: SF・攻撃力・防御力は 0（〈スマグラー〉「「SF」などヴィークルの値が必要な場合、0とする」）

**ほかの技能での扱いを変える**（アイテムの効果の設定の欄）:
- この効果を持つ間、使えなくするアイテム（`flags.blockedItems`。アイテムの id か、「.」を含むアウトフィットの絞り込みを「,」で区切る。絞り込みの書き方は「選択項目」と同じ。〈血脈⑧：巨人の一族（魔性）〉「防具を準備できない。またヴィークルも準備できない」＝`cat.armor,cat.vehicle`）: 使えなくする技能（`blockedSkills`）のアイテム版。使うときのほか、準備したときにも警告を出す（どちらも止めない。レンタルハウス＝選んだ住宅施設をアクト終了まで）。実装: `preparationWarnings`・`weaponUseBlockNames`。「この条件のとき、この技能・武器を使えない」（`unusableWhen`）があれば、当てはまる間だけ（ロングチューニング＝選んだ武器をクライマックスフェイズまで）。この効果を持つアイテム自身は使えなくしない
- この効果を持つ間、次の技能では状態をあるものとして扱う（`flags.assumeSkills`＝技能の識別キーを「,」で区切る、`flags.assumeFacts`＝`<条件の名前>=<値>` を「;」で区切る）: その技能の使えない条件・効果の条件で、キャラクターの状態（`self.*`・`cut.*`・`scene.*`）を読むとき、書いた値を使う（〈スマグラー〉＝`self.prepared.cat.vehicle=1`、〈サイバーアデプト〉＝`self.wet=1`、〈逆境の灯〉「〈信念の剣〉をバッドステータスを受けていても使用できる」＝`sword_of_conviction`・`bs.self=0`）。技能に `@styleSkill` と書くとすべてのスタイル技能。状態に `target.bs=1` と書くと、その技能の効果の条件 `target.bs`（対象が受けている BS の数）を、少なくともその値として読む（対象がいなくても当てはまる。〈ナイトロード〉＝宣言で自分に付ける効果に `@styleSkill`・`target.bs=1`。特定の BS を求める条件には効かない）。キャラクター本人に付いた効果も読む。技能・アイテムに置いた、用途で付ける元の効果（常には乗らないもの）は読まない

**ほかの B-6 で足したキー・条件**:
- `check.extraSuit`: 値のスートを、この判定が成立するスートに足す（エクシードジーン）
- `card.suit.<スート>`: ダメージを決めるときに出したカードのスート（`|` で区切るとどれか）。カードを出したあとで見直す（活法衣）
- `uses.bountyCost.<識別キー>`: その技能の使用で消費する報酬点への修正（〈調停者〉＝－1、アップグレード 1 で最低 1。〈裏帳簿〉＝上書き 0）
- `damage.replaceEntry.<チャート>.<番号>` の値 `none`: その項目を「無傷 行動に支障なし」にする（エリミネイター）
- シーンに登場している他のキャラクターにも適用する（`flags.sharedToScene`）: 自分が登場しているシーンに登場している、ほかのキャラクターにも効く。条件と式は持ち主のもので読む（〈秘密基地〉・トロフィー・〈一国一城〉）。舞台に選んだ住宅施設の持ち主が登場していないときは、舞台の条件（`scene.stage.*==1`）を書いた行だけが、登場しているキャラクターに効く（ライブラリ「準備した住宅施設が舞台の場合、登場しているキャラクターが行なう情報収集判定」）。住宅施設とそのオプションの効果（`scene.stage.self`・`scene.stage.parent`）は、持ち主にも、登場している間だけ効く。持ち主の登場が要る効果には `self.appearing==1` も書く（〈秘密基地〉「指定した住居に登場して行なう判定」）。「チームを組んでいるキャラクター」（値 `team`）を選ぶと、同じチームのキャラクターだけに効く（スタジアム・ヒーリングフロア）。まだ登場していないキャラクターには、登場判定の行（`system.check.<技能>.appearance` か、条件 `kind.appearance==1`）だけが効く（エルヴィス・サーベイランス）
- アイテムの条件 `shikiType.<タイプ>`: 式神タイプ（〈疾き盾〉＝準備している式神装備に防御タイプが無ければ使えない）

## 技能の上限

スタイル技能の上限の欄（`maxLevel`）は「数字」「SL」「解説参照」「その他」の文字で持つ。キャラクターが持つ技能では、素の上限を数にして `maxLevelTotal` に置く（`maxLevelKnown`＝数にできたか）。「数字」はその数、「SL」はその技能のスタイルのレベル（スタイルを持っていなければ分からない）、「その他」の「SL＋N」は SL＋N、数だけならその数。「-」「解説参照」と読めない「その他」は分からない。実装: `scripts/rules/skill-level-cap.mjs`。

- キー `system.skill.<識別キー>.maxLevel`: その技能の上限を変える（〈二刀流Ⅱ〉＝`system.skill.dual_wield.maxLevel` に `@skill.dual_wield_2.level`）。末尾 `*` で前方一致（〈純血統〉＝`system.skill.bloodline_*.maxLevel[key.bloodline_*_2==0]`。条件 `key.*` にも `*` を書ける）。「（最低1）」はアップグレード 1 の行を並べる（〈上級特権〉〈忍術〉）
- 上限と比べるのは素のレベル。効果で上げたレベル（`levelTotal`）は比べない（「「上限」を超えてよい」）
- シートの上限の欄: 効果で変わっていれば「4（6）」、「SL」なら「SL（3）」のように、効果込みの上限を並べる。素のレベルが上限を越えていれば、欄を赤くし、「レベルが上限（N）を越えています」と出す。レベルを変えて上限を越えたときは、変えた人に警告を出す（変更は止めない。レベルを上げる効果や RL の許可があるため）
- アイテムの条件 `capKnown`（上限が数で分かる）・`capSL`（上限が「SL」）: 値を変える技能の上限で絞る（〈士気高揚〉＝分かるものは上限で止める、〈クルードシーカー〉＝「SL」のものだけ＋1）
- 判定の条件 `combined.atMax`・`combined.atMax.major`: この判定・攻撃に、レベルを上限まで取得しているスタイル技能を組み合わせた / そのうち〈タイミング：メジャー〉（イニシアチブ（メジャー）を含む）のもの（ニューロストーン）
- 式で上限を読むときは `@item.<識別キー>.system.maxLevelTotal`（〈士気高揚〉）

## 相手の判定への修正

自分の効果で、相手の判定の達成値や、相手の判定の目標値になる自分の制御値を変える書き方。

- 攻撃した武器・技能の欄「パリー・ガードへの修正」「対象の防御力への修正」と、武器の欄「ドッジへの修正」: その武器・技能で攻撃したとき、相手のリアクションに効く。使用武器に準備した武器オプションの欄も効く（迷彩処理＝ドッジへの修正 −2、オービットレイ＝−1）
- キー `system.check.reactionAgainst`: あなたの判定（攻撃に限らない）に対して相手が行なうリアクションの達成値への修正。リアクションする人が判定ダイアログを開いたとき、元の判定をした人の効果から集めて、リアクションの修正に足す。条件は**リアクションする人の判定**の条件として読む（メンタリスト＝`system.check.reactionAgainst[combined.stealth==1]` −3＝相手がリアクションに〈隠密〉を組み合わせたとき）。実装: `gatherReactionAgainstSources`（`scripts/data/item/helpers.mjs`）・`TnxCheckFlow._reactionAgainstSources`
- キー `system.controlAgainst.<系統>` の条件 `against.combined.<識別キー>`・`against.style.<スタイル>`: 攻撃した人がその攻撃に組み合わせた技能・スタイル技能のスタイル。攻撃の対象の行を作るときに、攻撃の記録から読む（ブラックリボルバー＝`system.controlAgainst.mental[against.combined.cybertech==1]` と `[against.style.neuro==1]` を同じ効果に並べる。同じ効果の行は一度しか乗らないので「または」になる）

## BS の強度と、付けるときに決まる値

用途で付ける BS（効果の設定画面の「ステータス」）は、詳細の欄の下に BS ごとの欄を持つ。値は `flags.tokyo-nova-axleration.conditions.<種別>` に入る。

- 「強度 n」「効果量」（`magnitude`）: 決まった数（［BS：電子妨害（20）］＝20）
- 「強度の式」「効果量の式」（`magnitudeFormula`）: 付けるときに、使う人の値と付けたカードの判定結果で数にする。式で読める値は置き換えと同じ（`@skill.<識別キー>.level`、`@abilities.passion.value`、`@consumed.<消費の行>`、`@card` など）。〈猛毒の金貨〉＝`@consumed.0`（消費した報酬点）、〈守りの強酸〉＝`@skill.protective_acid.level + 3`、〈ノイズウェーブ〉＝`10 + @abilities.passion.value`。実装: `replaceConditionMagnitudeFormulas`（`scripts/rules/grant-replacement.mjs`）
- 「判定のカードで決める」（`cardFrom: "check"`。衰弱・重圧）: 付けたカードの判定のスートで制御値、衰弱は数字で強度（〈大音声〉）。判定のカードが分からなければ山札から引く。判定の結果には判定したカードのスート（`suit`）が残る
- 「付ける人が制御値を指定する」（`abilityChoice`）と「指定してよい条件」（`abilityChoiceWhen`。キーの [ ] の中と同じ書き方で、付ける人の状態と、その攻撃に使った武器を読む）: 付けるときに制御値を選ぶダイアログが出る。衰弱は数字を山札から引く（〈剣気放出〉＝`self.prepared.shikiType.attack|independent>=1`、〈ショックアタック〉＝ショックブースターを準備した武器で攻撃したときの `weapon.option.key.shock_booster==1`、〈ダーティファイト〉＝いつでも）。選ばなければスートも山札で決める
- 「回復」（`durationNote`）: 「ふつうに回復する」（空）・「与えたダメージを治療するまで回復しない」（`"治療まで"`）・「この効果が終わるまで回復しない」（`"効果の終了まで"`）から選ぶ
  - 与えたダメージを治療するまで: ダメージのカードから付けると、そのカードを記録する（`untreatedDamage`）。そのカードから生じた負傷が残っている間は、回復のタイミングが来ても回復しない（アクトの終わりには回復する。〈凶刃〉）
  - この効果が終わるまで: 回復のタイミングが来ても回復せず、付けた効果が終わったときに一緒に消える（〈侵蝕暴走〉の［恐慌］、〈クローズブレイン〉の［電子妨害］、ブラックプレートの［重圧］）
  - どちらも、アクションを支払っても残る（「「重圧」は、この効果が終わるまで回復しないため、アクションを支払っても残ります。」のように理由を知らせる）。治療の「回復対象の選択」には、理由を添えて出す（選ぶことはできる。回復できるかどうかは卓が決める）
  - 実装: `recoveryHold`・`planActionRecovery`（`scripts/rules/time-boundary.mjs`）
- 実装: `applyConditionGrantContext`・`conditionAbilityChoices`・`setConditionAbility`（`scripts/rules/conditions.mjs`）、付ける処理は `grantUsageEffect`（`scripts/flow/usage-effects.mjs`）

与える・受ける BS の強度への修正（`system.condition.dealt|taken.<種別>`）の行には、付けた攻撃の武器の条件（`weapon.flesh`・`weapon.cat.<分類>` など。攻撃した人の持ち物で読む）と、`grant.styleSkill`（BS を付けた効果がスタイル技能のもの）を書ける。Lポイズン＝`system.condition.dealt.poison[grant.styleSkill==1]`・`[weapon.flesh==1]`・`[weapon.cat.biotech==1]` を同じ効果に並べて ＋1。

用途で付ける効果の「付ける条件」（`grantConditions`）は `||` で区切ると「または」になる（〈核酸毒〉＝`weapon.flesh==1 || weapon.cat.biotech==1`）。武器の分類の条件は攻撃した人の持ち物で読む（〈生命喰らい〉＝`weapon.shiki==1`）。

## 付けるときに山札から1枚引く

効果の設定画面の「付けるときに山札から1枚引く」（`flags.tokyo-nova-axleration.drawOnGrant`）を入れた効果は、用途で付けるときに山札から1枚引いて捨て札に置き、引いたカードで行を決める。

- 行の条件 `draw.suit.<スート>==1`: 引いたカードがそのスートの行だけが付く（条件は外れる）。`draw.suit.spade|club==1` のように並べられる。`==0` は「そのスートでない」
- 値の `@draw.value`: 引いたカードの数字（N◎VA 値。絵札10・A11）
- 引いたカードはチャットに出し、付いた効果に `drawnCard` として残る。ジョーカーはワイルドカードとしてスートと数字を指定するか、引き直す。引けなかったときは付けない
- ニンギョウ焼き＝`system.control.reason[draw.suit.spade==1]`・`system.control.passion[draw.suit.club==1]`・`system.control.life[draw.suit.heart==1]`・`system.control.mundane[draw.suit.diamond==1]` に＋2、自分に付ける・アクトの間
- 実装: `applyDrawnCard`（`scripts/rules/drawn-card.mjs`）・`drawCardWithJoker`（`scripts/flow/condition-resolution.mjs`）

## 式の値に足す

キー `system.formula.<式の値の名前>` は、式を計算するときに読む値に足す。キャラクターの能力値や表示は変えず、式の中で読むときだけ値が変わる。

- 式の値の名前は、式で `@` の後ろに書く名前（`card`・`abilities.life.value`・`abilities.passion.value` など）。`card` に足すと、判定の［カードの数字］（`@check.card`）にも足す
- 行の条件 `formula.styleSkill==1`: 今計算している式がスタイル技能のもの（技能の効果の式・ダメージ増加・受け値の修正など）のときだけ足す
- 判定・ダメージ・受け・パリーの式では、組み合わせた技能の条件（`combined.<識別キー>`）も読める
- 〈ロックンロール〉＝`system.formula.card[combined.rock_and_roll==1;formula.styleSkill==1]` に `@abilities.passion.value`（〈乾坤一擲〉と組み合わせると「＋［カードの数字］」が＋［カードの数字］＋【感情】になる）
- アームドスカル＝`system.formula.abilities.life.value[formula.styleSkill==1]` に＋2（重ねて効く。〈不破の盾〉〈牙の門〉の【生命】が増える）
- 実装: `gatherFormulaValueSources`（`scripts/data/item/helpers.mjs`）・`applyFormulaValueMods`（`scripts/rules/tnx-formula.mjs`）

## ダメージの扱いを変える

攻撃する人の効果は、ダメージのカードを出すときにこの攻撃の文脈（組み合わせた技能・使った武器・対象）で読み、カードに書く（台帳の下に何が起きるかを出す）。受ける人の効果は、ダメージの適用のダイアログで選ぶ。値は数でなく系統や印を書くものがある。

| キー | 値 | 意味 | 例 |
|---|---|---|---|
| `system.damage.dealtApplyAs.<系統>` | 系統 | その系統のダメージを、値の系統のダメージチャートで適用する（「別のダメージとして適用」と同じ） | 黒死の書＝`dealtApplyAs.social` に `physical` |
| `system.damage.dealtFinal` | 数 | 攻撃のダメージ（最終）をその値に変える | 着色弾＝`dealtFinal[weapon.parent==1]` に 0 |
| `system.damage.dealtNoReductionSkill` | 1 | 攻撃のダメージに［ダメージ軽減技能］を使えない（使おうとすると警告のダイアログ） | ノベンバーレイン＝`[weapon.self==1;self.skill.ranged>=4]` |
| `system.damage.dealtNoReduction` | 1 | 攻撃のダメージを軽減、減少できない | 〈スーサイドアタック〉（メインプロセスの間）＝`[attack.category.physical|mental==1]` |
| `system.damage.keepReductionSkill` | 1 | 自分が使う［ダメージ軽減技能］は、上の2つのダメージにも使える（「無効にされない」）。1回の使用だけなら、技能の「ダメージ修正」に `@override.damage.keepReductionSkill` を書く | 〈アイアンヒーロー〉・〈フラッシュガード〉＝`[attack.category.physical==1]` |
| `system.damage.takenType.<種別>` | 種別 | その種別の肉体ダメージを、値の種別の防御力でも受けられる。高いほうの防御力を使い、ダメージのカードに、使った種別を出す | 〈超硬質ボディ〉「レーザー武器による攻撃を受けた時、ダメージの種別をXではなくPとして防御力を使用できる」＝`takenType.X[weapon.laser==1]` に `P` |
| `system.check.unopposable` | 1 | 自分の判定・攻撃を「対決：不可」にする | 〈ジェノサイドモード〉（使ったあと続く効果） |
| `system.controlCheck.autoFail.<能力値>` | 1 | その能力値の制御判定に自動的に失敗する（カードは使わない）。自動成功の効果もあるときは、自動成功を優先する | クロックアッパー（次の判定まで） |
| `system.damage.dealtAsCondition.<BS>` | 強度 | ダメージの代わりにその BS を与える。強度 `@damage` は軽減した後の最終ダメージ。ダメージ 0 なら与えない。対象ごとに条件を読む。`dealtAsConditionOption.<状態>` は「与えることを選べる」書き方で、値は、選べるようになる最終ダメージ（1なら、1点でも与えたとき）。「ダメージ適用」の画面の「ダメージを変える」で選ぶ（鳥物＝`dealtAsConditionOption.capture[weapon.origin==1]` に 1） | パルサー＝`dealtAsCondition.interference` に `@damage`、煙々羅＝`dealtAsCondition.doped-minor[weapon.self==1;target.wet==0;target.prepared.cat.vehicle.hack.0>=1]` |
| `system.damage.takenAsOption.<系統>` | 系統 | 受けるその系統のダメージを、値の系統として受けることを選べる。選ぶと元のアイテムの使用回数を使う | トランプ＝`takenAsOption.mental` に `social` |
| `system.damage.takenChartShiftOption.<系統>` | 1 | 受けるその系統のダメージの、チャートで参照する値をひとつ上か下にずらすことを選べる | ハピネス＝`takenChartShiftOption.mental` |

技能の欄（「ダメージ修正」の中）:

- 対象が受けるダメージを、使った人が代わりに受ける（`takesDamageFor`）: 選んだ対象の行の算出済みの値を、使った人に適用する。系統は「適用系統」。〈セルフサクリファイス〉
- 判定に使ったカードを、対象が効果に使ったカードと入れ替える（`swapsCard`）: ダメージカードか、ダメージを修正した判定のカードを選んで入れ替える。判定のカードは、そのカードで修正を計算し直す。〈ショウアップ〉
- 式の `@check.fumble` は判定がファンブルなら 1。これを読む修正はファンブルでも積む。〈ラッキーストライク〉＝`@card * (1 - 2 * @check.fumble)`
- 実装: `scripts/rules/damage-handling.mjs`、`scripts/flow/damage-flow.mjs`・`scripts/flow/damage-skill-use.mjs`

## ほかの技能の効果に連動して付ける

「〈ギガセキュリティ〉の効果を与えた場合、さらに［BS：電子妨害18］を与える」のように、ほかの技能・アイテムの効果に連動して付ける効果。判定を行なったときに、判定した人の効果のキーを、この判定の文脈（組み合わせた技能・スタイル技能の分類・対象）で読み、結果のカードの「効果」の欄に行を足す。足した行は元の効果と同じ「効果を適用」で付ける（付けるかどうかは、ほかの効果と同じく卓で決める）。再判定では足し直す。

| キー | 値 | 意味 | 例 |
|---|---|---|---|
| `system.grant.with.<BS>` | 強度 | この判定で付ける効果に、その BS を足す。強度の無い BS・強度を書いていない BS は 0（衰弱は付けたあとで山札から決める） | ヘビィアクセル01＝`grant.with.interference[combined.giga_security==1]` に 18、〈空ろなる中心Ⅱ〉＝`grant.with.panic[combined.hollow_center==1]` に 0、メイクバディ＝`grant.with.weakness[style.mannequin.special==1;target.self==0]` に 0 |
| `system.grant.withItem.<self\|target>` | アイテムの id | そのアイテムを使ったのと同じ効果（効果を持つ最初の用途の「適用される効果」）を、自分（self）か対象（target）に足す。選択項目のひな形 `{choice.<欄>}` も入れられる | デビルメイクライ＝`grant.withItem.target.onDamage[weapon.self==1]` に `@self` |
| `system.damage.dealtAsItem` | アイテムの id | ダメージの代わりに、そのアイテムを使ったのと同じ効果を対象に与える（ダメージ 0 なら与えない。「ダメージの扱いを変える」の `dealtAsCondition` のアイテム版） | グラスBEE＝`dealtAsItem[weapon.self==1]` に `{choice.a}` |

- キーの末尾に `.onDamage` を付けると、攻撃ではダメージのカードの効果の欄に足す（付けないと攻撃のカード）
- `grant.withItem` の値に `@self` と書くと、この効果を持つアイテム自身。用途の無いアイテムは、アイテムに置いた付ける元の効果（transfer が false のもの）を付ける（デビルメイクライ＝`system.grant.withItem.target.onDamage[weapon.self==1]` に `@self`。この武器でダメージを与えたら、付ける元の効果「《血脈》を使用できない」を対象に付ける）
- 付ける先: 攻撃・対決の判定は対象、ほかの判定は効果の欄の対象（無ければ判定を開いたときにターゲットしていたキャラクター）、リアクションは攻撃・判定した人
- 対象の条件（`target.*`）を持つ行は対象ごとに読み、合う対象にだけ付ける（メイクバディ＝自分を対象にしたときは付けない）
- 元の効果（自分に付けるものを除く）がすべて「ウェットの対象には効果がない」なら、足した行も“ウェット”の対象には付けない（ヘビィアクセル01）
- 条件 `style.<スタイル>.<分類>`: この判定に、そのスタイルの特技（special）・秘技（secret）・奥義（mystery）を組み合わせた。条件 `attack.category.<系統>`: この攻撃の系統（`|` で区切るとどれか）
- 実装: `scripts/rules/linked-grants.mjs`・`gatherLinkedGrantRows`（`scripts/data/item/helpers.mjs`）・`TnxCheckFlow._applyLinkedGrants`（`scripts/flow/tnx-check-flow.mjs`）、ダメージの代わりは `scripts/rules/damage-handling.mjs`・`grantItemUsageEffectsTo`（`scripts/flow/usage-effects.mjs`）

## 効果では書かず、技能・用途の欄で書くもの

最初に「その効果は、使ったあとも続くか」を本文で決める。続かないなら、同じ働きのキーがあっても効果（ActiveEffect）では書かない。
スタイル技能を組み合わせた1回の判定・攻撃だけに働くものは、技能と用途の欄に書く。
ただし、技能を持っている間いつも「この技能を使う○○判定」に掛かる修正は、使って終わるものではないので効果で書く。キーには必ずその技能の識別キーを入れる（〈メニーフレンズ〉「情報収集判定の場合、判定の達成値に－3する」＝`system.check.many_friends.information` に －3。`system.check.all.information` や `system.check.contact_*.information` と書くと、〈メニーフレンズ〉を使わない判定にも掛かる）。

| 働き | 書くところ | 例 |
|---|---|---|
| 達成値・ダメージの増減 | 技能の「判定修正」「ダメージ修正」。カバーの用途では、「ダメージ修正」が代わりに受けるダメージの軽減になる。ダメージ修正の式と対象の条件では、選択項目を使える（`@chosen.<欄>.value`・`{choice.<欄>}`） | 〈女神の慈愛〉＝`-(@skill.goddess_compassion.level + 2)` |
| 判定・ダメージの扱いを変える（軽減できない、バッドステータスの影響を受けない、カードの数字を変える、与える状態を変えるなど） | 同じ欄の式に、上書き `@override.…` で書く（[Formula_Reference.md](Formula_Reference.md)「上書き」） | 〈霞斬り〉・〈ベイルアウト〉・〈ブルズアイ〉・〈洗脳〉 |
| リアクションに組み合わせられない技能、「対決：不可」 | 技能の「対決」欄（「組み合わせ不可の技能」「不可」） | 〈プレッシャー〉・〈オープンドア〉 |
| 組み合わせた技能の【AR】・使用回数を消費しない、射程を変える、相手によって「対決：不可」になる | 用途を作るときに、消費先・射程・対決欄へ反映する。技能には何も書かない | 〈挑発Ⅲ〉・〈霞斬りⅡ〉・〈念動手〉・〈バックドア〉 |
| 武器を2本使う（攻撃力や受け値を合計する） | 用途の使用武器に2本入れる。ふだんは1つの用途に2本以上入れず、これらの技能を組み合わせた用途でだけ入れる | 〈八重垣〉・〈二刀流〉・〈双獣使い〉 |

同じ技能でも、神業のように組み合わせずに働く分は、持っている間いつも働く効果で書く（〈洗脳〉の《神の御言葉》＝`system.damage.dealtReplaceTag.stupor[kind.miracle==1;combined.gospel==1]` に `dominated`。神業を使った1回では、その神業自身を `combined.<神業の識別キー>` で指す）。
〈宴の味〉（攻撃でダメージを与えたら、選んだフーズを使ったのと同じ効果を得る）は、攻撃のあとに、選んだフーズを使う。

使うときに消費・獲得する【AR】と報酬点は、用途の消費先に書く。

## アウトフィットの切り替えと転送

- `system.bracket.attack` をオンにすると、その装備の「括弧内の値」に登録した攻撃力を使う。オフはその行では切り替えない。値の式は0以外でオン。隠匿値は表示専用。1回の攻撃については[式の上書き](Formula_Reference.md)を参照。
- `child.` はその装備に準備されているものを数える。`not.` は直後の絞り込みを反転する。例は[ヴァイパー](../../02_System/Bracket_Values_Design.md)を参照。
- 準備先へ効果を転送するときも、重複可、重ねたときの上限、重複しない群を引き継ぐ。ハイドアウェイは同じ住宅の登場目標値に1個につき＋2、合計＋6まで。個数制限やアドレスを知る人の除外は卓で確認する。
- サイバーシールは付与先の装備を選び、`choiceFlags.blockedItems` の `{choice.t}` にそのIDを入れる。取り外したら効果を消す。

## 効果では書かず「1回だけ行う処理」で書くもの

効果（ActiveEffect）で書くのは、短くても**続いている間だけ働くもの**だけ。使ったその場で終わり、結果だけが残るものは、技能・アウトフィットの「エフェクト」タブにある**「1回だけ行う処理」**（`system.processes`）で書く。

| | 例 | 書き方 |
|---|---|---|
| 続いている間だけ働く | 「メインプロセス中、達成値＋2」「［故障］しない」「［BS］を受ける」「【CSカレント】が0になる」 | 効果 |
| その場で終わる | 「［故障］する」「【AR】を－1する」「報酬点を獲得する」「自分も肉体ダメージを受ける」「判定のカードのスートを変える」「そのダメージに－5する」 | 1回だけ行う処理 |
| 受けているものを治す・直す | 「［BS］を回復する」「そのダメージを無効にする」「［故障］を回復する」 | 治療・修理の用途 |

［故障］を例にすると、修理は「［故障］している」という結果を直すのであって、「［故障］させる」効果を解除するのではない。［故障］させる効果は、［故障］した時点で仕事が終わっている。だから効果として残さない。

**対象ごとの条件**　対象に行う処理の `target.*` は、カバー後の対象を1人ずつ調べる。ボタンを押した時点で選んでいる対象のうち、条件に合う人だけが処理を受ける。対象行がなければ押した人のターゲットを調べる。対決の勝利後に、通常の「効果を適用」と別にある処理名のボタンを押す。〈狩りの庭〉は `target.troopClass==1`、〈ストッパー〉に組み合わせる〈ストッパーⅡ〉は `target.troop==1`。

**処理の種類**（1つの技能・アウトフィットに、いくつでも足せる）:

| 種類 | 決めること |
|---|---|
| アウトフィットを［故障］［破壊］にする | 相手（対象／自分）・［故障］か［破壊］か。自分のアウトフィットなら、どれか（使うときに一覧から選ぶ／このアウトフィット／使った武器／選択項目で選んだアウトフィット） |
| 【AR】・報酬点を増減する | 相手・どちらか・値（式。減らすときは負の数）。【AR】はカット進行に参加している間だけ変えられる |
| ダメージを与える | 相手・系統・値（式）・山札から引く枚数・「軽減、減少できない」 |
| 直前の判定のカードのスートを変える | なし（宣言したときに、そのまま行う。フォーリングスター） |
| そのダメージだけを増減する | 系統・値（式）。ダメージのカードの「このダメージを修正する技能・アイテムを使う」から行う（鎧皮＝肉体に `-5`） |
| 今のシーンの登場目標値を増減する | 値（式。減らすときは負の数）。相手は無い。シーンの間、だれの登場判定にも効く（結界石＝`3`、〈誘いの扉〉＝`-@skill.inviting_door.level`。[Appearance_Check.md](../Game_Rules/Appearance_Check.md)「登場判定に影響する効果」） |
| 技能の使用回数を1回分回復する | 相手・回復できる技能の絞り込み。使用回数を使った技能だけが一覧に出る（絞り込みの `uses.cut`・`uses.scene`・`uses.act` は、回復する時機ごとの使用回数がある技能）。「1カットに1回、1シーンに［レベル］回」のように制限を2つ持つ技能は、どちらかが合えば出て、使用したときと同じく両方が1回分戻る（〈スケルトンキー〉） |

- **使うかどうかは用途が決める**: 用途の「適用される効果」「適用される効果（ダメージ時）」に、効果と同じように入れる。チャットのカードの「効果」の欄に、処理ごとのボタンが出る。自動では行わない。もう一度押すと、「もう一度行いますか？」と確かめる
- **式**: ふつうの式に加えて、`@damage`＝その対象に与えたダメージ（自分への処理では、カードの対象全員に与えたダメージの合計）。〈営業〉＝報酬点を `min(20, @damage)`、〈カミカゼ〉＝自分に `@card` 点
- **条件**: 付ける条件（`grantConditions`）と同じ書き方。満たさない処理は、カードの「効果」の欄に出ない。「そのダメージだけを増減する」は、条件（肉弾護＝`attack.damageType.I==1`、封傷符＝`style.vasara|mayakashi|ayakashi==1`）や系統が合わないダメージに使おうとすると、理由をダイアログで出す
- **名前**: 空なら設定から自動で付く。式が数字でないときや、行う時機を書きたいとき（「シーン終了時に［故障］」）は名前を付ける
- 相手のアウトフィットは、押した人が何個でも選ぶ。どれを選んでよいかは制限しない。大分類がサービスのものは候補に出ない
- 相手を書き換える権限が無い人が押したときは、RL が代行する
- 効果の行に［故障］［破壊］のオンや、【AR】・報酬点・残弾・使用回数・個数・人数の増減を書いても働かない。設定の画面にそう出る（`isOneTimeChange`）。オフの行（「［故障］しない」）と、上限（`system.ar.max` など）を変える行は、ふつうの効果として働く
- 自分の【AR】・報酬点・残弾・使用回数が、使うたびに必ず変わるものは、用途の「消費」に書く（負の数で回復）
- 実装: 決まり＝`scripts/rules/once-process.mjs`、実行＝`scripts/flow/once-process.mjs`、画面＝`scripts/ui/once-process-editor.mjs`、カードの欄＝`scripts/flow/usage-effects.mjs`、スート＝`scripts/flow/suit-replay.mjs`、ダメージの増減＝`scripts/flow/damage-skill-use.mjs`

### 使ったときに自分へ付ける効果と、いつも働く効果

- 用途で付ける効果（自動で適用しない設定のもの）は、**付けるまでは何も働かない**。射程・武器の種別のような選択肢で決まる欄も同じ（ペンドラゴンの深化は、使うまで「至近」のまま）
- 用途で付けて、そのアウトフィット自身の値を変える効果（モルフェウス「ダメージ種別をPかIに変更できる」）は、種類を「付与効果」にして、「このアイテム自身に適用」にチェックを入れる。いつも働く効果で自分自身の値を変えるときは、「付与効果」にせず、ふつうの効果のままにする（いつも働く付与効果は、準備先・対象・装備しているもののどれか1つに写すためのもので、どれも選んでいないと設定を保存できない）
- アウトフィット自身のいつも働く効果（付与でない効果）でも、射程・攻撃範囲・武器の種別・値の方式などの欄を変えられる（`isStructuralEffectKey`）。準備していないアウトフィットの効果は働かない

## そのほかの小さな足し（B-14）

**キー**:

| キー | 値 | 意味 | 例 |
|---|---|---|---|
| `system.controlCheck.autoSuccess.<能力値>` | （値不要） | その能力値の制御判定に、カードを使わずに自動成功する。判定のダイアログは開かず、知らせのダイアログを出してから結果のカード（「カードを使用しない／自動成功」）を出す。判定の要求への返答・ダメージで受けた状態を消す処理・次の判定まで効く効果の消去は、カードを出した判定と同じ | ブラックシープ（シーンの間・【感情】）、スタミナシード（次の判定・【生命】）、ハードパッション（次の判定・【感情】）、ギガントバトル（〈血脈：巨人の一族〉の効果中、肉体・精神ダメージで受けた状態を消す【理性】【生命】の制御判定 `[effect.giant_blood==1;control.fromDamage==1]`） |
| `system.usageRange.stepUpTo.<上限の射程>` | 延ばす段階数 | 判定・攻撃の射程を段階で延ばす（上限まで）。物理攻撃の射程「武器」は、攻撃に使う武器の射程にしてから延ばす（生身と、射程の無いヴィークルは至近。一般技能〈白兵〉〈射撃〉の攻撃も「武器」）。判定のダイアログと結果のカードに射程を出す（延ばしたときは「（〈狙撃体勢〉で延長）」） | 〈念動手〉＝`[combined.invisible_hand==1;attack.category.physical==1]`、〈狙撃体勢〉＝`[combined.ranged==1]`、プロジェクトボール＝`[attack.category.mental==1]`（どれも `long`） |
| `system.npcAcquire.heads` | 足す数 | NPC 取得で取得したトループの人数・エニグマのエニグマポイントに足す。条件は取得の判定に組み合わせた技能 | 幽鬼の灯火＝`[combined.enigma|multi_enigma==1]` に 5 |

**条件**:
- `control.fromDamage`: 肉体・精神ダメージで受けた状態（負傷か、負傷が付けた状態）を消すための制御判定（ギガントバトル）
- `self.troop`: この効果を持つキャラクターがトループ（蟻心「トループのみ準備可能」）
- `partChosen.<部位>`（アイテムの条件）: 「または」の候補から選んで準備した部位（撃滅バット「「部位：両手持ち」としても準備でき、その場合「攻：I+2」」＝`system.attack.value[partChosen.two-hands==1]` に＋1）。`part.<部位>` は候補のどれかに当たる

**効果の設定の欄**（アイテムの効果に出る）:
- この効果を持つ間、効果を受けないアイテム（`flags.ignoredItemEffects`。識別キーか、「.」を含むアウトフィットの絞り込みを「,」で区切る。識別キーは末尾 `*` で始まりが同じもの）: そのアイテム・技能の効果を受けない。そのアイテムを使って付けた効果も止まり、「受けている効果」の数にも入らない。キャラクター本人に付いた効果にも書ける（ディスポーザル＝`nik_license`、デビルメイクライで付ける効果＝`bloodline_*`。常時の《血脈》の効果も、そのシーンの間は受けない。〈血脈③：妖精の一族（魔性）〉＝`cat.cyberware`、〈血脈⑤：鬼の一族（魔性）〉＝`part.heart`）。前に `!` を付けたものは、ほかの指定に当たっていても効果を受ける（〈血脈Ⅱ③：妖精の一族〉＝取得時に選択したサイバーウェア `!id.{choice.a}`）。うしろに `[条件]` を付けると、当てはまる間だけになる（書き方はキーの `[ ]` の中と同じ。〈黄昏の君〉「〈血脈〉の「弱点」を無視できる」＝弱点の側に `cat.cyberware[effect.lord_of_twilight==0]`）。バッドステータスは、当たるアイテムから受けたものでも残る。実装: `effectSourceIsIgnored`・`normalEffectSourceIsAvailable`
- 制御判定に自動成功したとき、そのたびに受けるBS（`flags.autoSuccessStatus`）: `controlCheck.autoSuccess.*` で自動成功するたびに、その BS を受ける（ブラックシープ＝`weakness`）
- この条件のとき、このアイテムを準備できない（`flags.unpreparableWhen`）: 当てはまるときに準備すると警告を出す（止めない。蟻心「トループのみ準備可能」＝`self.troop==0`）。ほかのアウトフィットの準備を見る条件（`self.prepared.` を含むもの）は、相手のほうを後から準備したときも警告を出す（戦鬼「ATスレイヤーと同時に準備できない」＝`self.prepared.key.at_slayer>=1`）。「複数準備できない」は、自分の識別キーで2つ以上と書く（セカンドスキン＝`self.prepared.key.second_skin>=2`）。**警告には、条件の書き方ではなく効果の名前を出す**ので、効果の名前に理由を書く（「ドライロック（準備にはDAKが必要）」→「「ドライロック（準備にはDAKが必要）」により、「ドライロック」は準備できません。」）。実装: `preparationWarnings`

**武器・用途の欄**:
- 武器「この武器の攻撃を“生身”の攻撃として扱う」（`attackAsFlesh`）: 条件 `weapon.flesh` が当てはまる（ジャイロボーラー）
- 銃座（「攻撃の達成値は12、「攻：P＋5」でダメージを算出する」）は、攻撃力 P+5 の武器（分類は住宅オプションのまま）として入れる。攻撃は銃座の物理攻撃の用途で行う。武器が持つ攻撃の用途は、戦闘タブの「攻撃で使用」の武器ではなく、その武器自身で攻撃する（[Usage_System.md](Usage_System.md) の使用武器）。達成値 12 は用途の「固定達成値」（`fixedResult`。エキストラの固定値判定と同じ欄）で、攻撃の用途では攻撃の項目の中に出る（空欄＝カードで判定）。設定すると、判定のダイアログを開かず、カードも出さずに、その達成値で攻撃のカードを出す。リアクションの無い対象には当たる。技能を使わないので、用途の不備（ベース技能・共通スート）は見ない。実装: `TnxCheckFlow._executeFixedAchievement`・`firstAttackWeapon`（`scripts/rules/attack-weapons.mjs`）
- スタイル技能の欄「シーンにいないキャラクターも対象に選べる」（`targetAbsent`）: その技能を使うときに、ワールドのキャラクター（自分・ヴィークルを除く）の一覧から選ぶ。何人でも選べるが、「選べる人数の上限」（`targetAbsentMax`。式）を書くと、その人数までになる（〈差し入れ〉「［レベル］以下の…キャラクターを対象として選択する」＝`@skill.care_package.level`）。ターゲット中の人は選んだ状態で出す。誰のアドレスを知っているかはシステムでは分からないので、使う人が選ぶ（〈非合法セクション〉「あなたがアドレスを知っている任意の数のキャラクターを対象にできる」）。消費の式の `@targets` は選んだ対象の数（〈非合法セクション〉＝報酬点 `@targets * 5`）。実装: `planUsageTargets`・`absentTargetOptions`（`scripts/rules/usage-target-plan.mjs`）・`promptAbsentTargets`（`scripts/flow/target-resolution.mjs`）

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
