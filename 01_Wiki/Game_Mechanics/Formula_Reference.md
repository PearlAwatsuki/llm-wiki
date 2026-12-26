# Formula 参照キーリファレンス

`buildFormulaData`（`scripts/rules/tnx-formula.mjs`）が供給する参照の一覧。Formulaは「値を読む式」で、参照には `@` を付ける。AEの変更先は [Active_Effects.md](Active_Effects.md) を参照。

## 公開名前空間

| 参照 | 内容 | 例 |
|---|---|---|
| `@abilities.<能力>.*` | 行為者の能力値・制御値 | `@abilities.life.value` |
| `@skill.<key>.*` | 所持する一般技能・スタイル技能 | `@skill.melee.level` |
| `@outfit.<key>.*` | 所持アウトフィット | `@outfit.weapon_key.attack.value` |
| `@item.*` | 式の保持元アウトフィット自身（bearer） | `@item.attack.value` |
| `@parent.*` | 保持元の準備先（parentItemId） | `@parent.attack.value` |
| `@achievement` / `@diff` / `@card` | 評価時に渡された判定結果 | `@diff` |
| `@target.*` | 対象が渡されるダメージ式の対象情報 | `@target.abilities.life.value` |
| `@system.*` | 専用別名のないActorデータ等 | `@system.combatSpeed.displayTotal` |

`<key>` は `system.identificationKey`。名前・Document IDではない。一意な識別キーを使い、例の `weapon_key` 等は実際のキーに置き換える。FormulaではAEの前方一致 `*` を使わない。

短縮形 `@item` はアウトフィット用。技能自身のレベルは `@skill.<key>.level` で参照する。識別キーがない技能の旧相対参照 `@item.self.system.levelTotal` は互換経路として残るが、`@item.level` への単純置換はできない。

## 能力値・技能

`<能力>` は `reason`、`passion`、`life`、`mundane`。

| 参照キー | 意味 |
|---|---|
| `@abilities.<能力>.value` | 能力値の実効値 |
| `@abilities.<能力>.base` | 能力値の素値 |
| `@abilities.<能力>.control` | 制御値の実効値 |
| `@skill.<key>.level` | 技能の実効レベル（levelTotal、未生成ならlevel） |
| `@skill.<key>.base` | 技能の素のレベル（level） |
| `@skill.<key>.uses.maxTotal` / `.spent` | 使用回数の実効最大値／消費済み回数（対応する技能のみ） |
| `@skill.<key>.suits.spade` / `.spadeTotal` | スートの素値／生成済みの実効値（heart、diamond、clubも同様） |
| `@style.<key>.level` | スタイルレベル（［SL］）。技能と同じく Item の保存構造（`@item.<key>.system.level`）は使わない。旧形は取り込み時の移行で `@style` へ変換する |

その他のsystemフィールドも供給するが、すべてが実効値に置換されるわけではない。AE変更先 `system.abilities.life.value` とFormula `@abilities.life.value` の対応も、保存スキーマのパスが同じという意味ではない。

## アウトフィット

下表の `@outfit.<key>` は、保持元アウトフィットなら `@item`、準備先なら `@parent` に置き換えられる。保持元・準備先が渡されていない場面では相対参照を使わない。

| 参照キー | 意味 |
|---|---|
| `@outfit.<key>.attack.value` / `.base` | 攻撃力の実効値／素値 |
| `@outfit.<key>.guard.value` / `.base` | 受け値の実効値／素値 |
| `@outfit.<key>.defence.S` / `.P` / `.I` | 防御力の実効値 |
| `@outfit.<key>.slot.capacity` | 通常スロット容量の実効値 |
| `@outfit.<key>.slot.<種別>.capacity` | 名前付きスロット容量の実効値 |
| `@outfit.<key>.buy.total` / `.hide.total` / `.preserveExp.total` | 購入値／隠匿値／常備化経験点 |
| `@outfit.<key>.appearancePenalty.total` / `.hack.total` | 危険値／電脳制御値 |
| `@outfit.<key>.controlMod.total` / `.combatSpeedMod.total` | 制御値修正／CS修正 |
| `@outfit.<key>.speedFactor.total` / `.passenger.total` / `.cycle.total` | 移動力／乗員／サイクル |
| `@outfit.<key>.FAValueTotal` | フルオート値の実効値 |
| `@outfit.<key>.uses.maxTotal` / `.spent` | 使用回数の実効最大値／消費済み回数 |
| `@outfit.<key>.ammo.maxTotal` / `.spent` | 装弾数の実効最大値／消費済み弾数 |
| `@outfit.<key>.quantity.value` / `.max` | 数量 |

短縮時に組み替えるのは `attack`・`guard`・`defence`・`slot`。その他は元のsystemの形を引き継ぐ。たとえば `.hack.value` は素値で、実効値は `.hack.total`。`uses.max` は式文字列を含み得るため、数値参照には `uses.maxTotal` を使う。

## アウトフィットタブで選んだ武器・準備しているヴィークル

| 参照キー | 意味 |
|---|---|
| `@weapon.*` | アウトフィットタブの「攻撃で使用」の武器。形は `@outfit.<key>` と同じ（`@weapon.attack.value`・`@weapon.guard.value` は数値）。選んでいなければ生身（アウトフィットタブの表示と同じ値＝素の攻撃力・受け値＋修正） |
| `@weapon-parry.*` | アウトフィットタブの「パリーで使用」の武器。扱いは `@weapon` と同じ |
| `@vehicle.*` | 準備しているヴィークル。形は `@outfit.<key>` と同じ。準備していなければ `@vehicle.defence.S/P/I` は0 |

装備している武器・ヴィークルの値を使う技能の値を、辞典に初期値として入れるための参照（〈堅牢なる盾〉「準備している武器ひとつの受け値」・〈アイアンジャック〉「操縦するヴィークルの防御力」）。辞典の例: 〈羅刹刃〉`@weapon.attack.value`、〈パリングショット〉`@weapon-parry.attack.value - @weapon-parry.guard.value`。

用途の式の `@item` は用途を持つアウトフィット、AEの値では評価に渡される保持元アウトフィット。付与・移設で保持元が変わる場合、元アイテムを読み続けたい式は一意な `@outfit.<key>` で指定する。

## 判定結果と評価時点

| 参照キー | 意味 | 有効な時点 |
|---|---|---|
| `@card` | 判定に用いたカードの数値 | カードプレイ後の判定補正・判定結果を渡すダメージ式 |
| `@achievement` | 達成値 | 判定確定後 |
| `@diff` | 差分値 | 判定確定後 |
| `@damage` | その対象に与えたダメージ。自分に行う処理では、カードの対象全員に与えたダメージの合計 | ダメージのカードから行う「1回だけ行う処理」の式（〈営業〉＝`min(20, @damage)`）・「ダメージの代わりに BS を与える」の強度 |
| `@consumed.<行番号>` | 用途の消費行（配列番号、0から）で解決前に実際に消費した点数。消費しなかった行は0。使用武器ごとに開いた行は合計 | 判定の実行時から（判定ボーナス・結果・ダメージ式・効果） |

用途の消費行の消費数だけで使える `@any` は、用途を使うときに入力する任意の点数。例: `min(@any, 6)` に 9 を入れると 6 を消費する。

この3つは判定結果が渡されるときに供給される。結果が渡されても未確定の項目は0になるため、0が存在しても、その場面で結果を参照できるという意味ではない。恒常AE・使用回数の式に確定後の値を使わない。判定ボーナスでは達成値・差分値は未確定。

目標値「その他」の回復判定では、呼出側が `@condition.magnitude`（状態の強度）・`@condition.woundValue`（負傷のダメージ値）を補う。全Formulaに常設される参照ではない。

用途の目標値「その他」「解説参照」の式では、今のシーンの舞台に選んだ住宅施設のセキュリティも読める。これも、ほかの式には無い（住宅エリアの修正を辞典から引くため）。

| 参照キー | 意味 |
|---|---|
| `@scene.stage.cyberSecurity` / `@scene.stage.analogSecurity` | 舞台の住宅施設の電脳セキュリティ／アナログセキュリティの実効値（効果・改造・住宅エリアの修正込み）。舞台に住宅施設を選んでいない・「－」「解説参照」なら 0 |
| `@scene.stage.noSecurity` | どちらのセキュリティも設定されていなければ 1、設定されていれば 0（〈誘いの扉〉「目標値はその場所のセキュリティレートとなる。特に設定されてない場所では「目標値：10」となる」＝`max(@scene.stage.cyberSecurity, @scene.stage.analogSecurity) + 10 * @scene.stage.noSecurity`） |

## ダメージ式の対象情報

| 参照キー | 意味 |
|---|---|
| `@target.abilities.<能力>.value` / `.base` / `.control` | 対象の能力値・制御値 |
| `@target.style.<key>` | 対象が指定スタイルを持てば1、なければ0 |
| `@target.works.<key>` | 対象が指定組織のワークスを持てば1、なければ0 |
| `@target.isWet` | 対象がウェットなら1、そうでなければ0 |
| `@target.damage.<系統>` | 対象が受けているダメージ（`physical`・`mental`・`social`）。エグゼキューター＝`min(floor(@target.damage.social / 2), 10)` |
| `@target.condition.<種類>.magnitude` | 対象が受けているバッドステータスの強度。受けていなければ 0（〈毒術〉「対象に［BS：邪毒］によるダメージを与える」＝「1回だけ行う処理」の値に `@target.condition.poison.magnitude`） |

対象を渡す呼出側でのみ利用できる。`@target.skill` / `@target.outfit` を一括公開する処理はない。対象条件による修正行の有効／無効も用途側で設定できる。

## 数える参照

| 参照キー | 意味 |
|---|---|
| `@prepared.<絞り込み>` | 準備しているアウトフィットのうち、絞り込みに合うものの数（連慶＝`min(@prepared.key.linked_blessing - 1, 3)`、ジョイントシールド＝`@prepared.key.joint_shield`） |
| `@skills.<絞り込み>` | 取得している技能のうち、絞り込み（`key`・`style`）に合うものの数（〈信念の剣〉＝`min(@skills.style.fate + 3, @skill.sword_of_conviction.level * 5)`） |
| `@partSlot.<部位キー>` | キャラクターの部位の数（効果込み。〈アタックアーム〉＝`@partSlot.one-arm`） |
| `@cut.others.prepared.<絞り込み>` | カット進行に参加する、自分以外のキャラクターのうち、絞り込みに合うアイテムを準備している人数（護部＝`@cut.others.prepared.key.guardian_unit + 1`） |
| `@weapons.<絞り込み>` | この判定・攻撃に使った武器のうち、絞り込みに合うものの数。判定・攻撃の外では 0（〈一器当千〉「「タイプ：攻撃」の式神装備を使用していた場合、さらにその攻撃の達成値に＋1」＝`min(1, @weapons.shikiType.attack)`） |
| `@combined.<絞り込み>` | この判定・攻撃に組み合わせた技能のうち、絞り込み（`key`・`style`）に合うものの数。この式を持つ技能自身も数える（〈竜の御子〉「他のハイランダーのスタイル技能と組み合わせている場合のみ」＝`min(1, max(0, @combined.style.highlander - 1))` を掛ける） |
| `@kind.<判定の種類>` | この判定がその種類なら 1、違えば 0。種類は条件の `kind.*` と同じ（`information`＝情報収集判定、`appearance`＝登場判定、`purchase`＝購入判定 ほか）。判定の外では 0（〈曲芸式〉「情報収集判定とカット進行中は効果がない」＝`@skill.acrobat_shiki.level * (1 - @kind.information) * (1 - @cut.active)`） |
| `@cut.active` | カット進行に参加していれば 1、いなければ 0 |
| `@effect.<識別キー>` | その技能・アイテムの効果を受けていれば 1、いなければ 0（〈隠された殺意〉「〈トランス〉の効果を受けている場合、代わりに…＋［レベル×2］」＝`@skill.hidden_killing_intent.level * (1 + @effect.trance)`） |

絞り込みと、条件の `self.prepared.*` などとの対応は [Active_Effects.md](Active_Effects.md) の「数える条件と式」。どの式でも使える（効果の値・判定の修正・ダメージの修正・使用回数）。式の @ 参照には `|` を書けないので、分類のどれかを数えるときは数を足す（勝負眼＝`@prepared.cat.fashion + @prepared.cat.cosmetic`）。読めない絞り込みは 0。

## 選択項目で選んだもの

`@chosen.<欄>.*` は、その式を持つ技能・アイテムの選択項目（[Active_Effects.md](Active_Effects.md)「選択項目」）で選んだものを読む。

| 選ぶ種類 | 参照キー |
|---|---|
| アウトフィット | `@chosen.<欄>.attack.value`・`.guard.value`・`.defence.S` など。無い値は 0（〈歪曲〉＝`-(@chosen.a.attack.value)`） |
| 能力値 | `@chosen.<欄>.value`＝その能力値（〈離れ業〉「＋［あなたの選択した能力値］」） |
| 技能 | `@chosen.<欄>.level`＝その技能のレベル |
| 決まった選択肢 | `@chosen.<欄>.value`＝選んだ選択肢の値が数なら、その数（〈伝命〉「選択したものと同じダメージ」） |

## その他のActor参照

| 参照キー | 内容 |
|---|---|
| `@system.combatSpeed.displayTotal` | 表示CS |
| `@system.combatSpeed.baseTotal` / `.valueTotal` / `.currentTotal` | CS各層の実効値 |
| `@system.actionRank.maxTotal` / `.value` | 付与ARの実効値／現在AR |
| `@system.physicalDamage.value` / `@system.mentalDamage.value` / `@system.socialDamage.value` | ダメージ値 |
| `@system.bounty` / `@system.bountyBase` | 現在／基本報酬点 |
| `@system.appearanceModifier` / `@system.handMaxSizeMod` | 危険値の集計／手札上限修正 |
| `@appearances` | このアクトの間に、このキャラクターがシーンに登場した回数（進行の状態の登場の記録。無ければ 0）。怪盗＝`min(5, @appearances)` |
| `@targets` | 用途の消費の式だけで読める、その用途の対象の数（〈非合法セクション〉＝報酬点 `@targets * 5`） |

AE変更キーに機械的に `@` を付けない。CSの変更先は `system.cs.value`、参照先は `@system.combatSpeed.valueTotal`。

## 使用回数の最大値

`uses.max` 欄と追加の制限（`uses.extraLimits[].max`）は数値または式を受け付ける。技能レベル回なら `@skill.<key>.level`、［SL］回なら `@style.<スタイルの識別キー>.level`。

この式はAE適用前に評価され、AEで増えたレベルを使用回数へ加算しない。その後、最大値へのAEが `uses.maxTotal` に適用される。端数は切り捨て、負値・評価不能は0。神業の母数はスタイルレベル連動で機械維持されるため、一般の式入力と同じ運用にはしない。

## 式の例と重複

| 目的 | 式 |
|---|---|
| 生命の実効値を加える | `@abilities.life.value` |
| 保持元武器の攻撃力を加える | `@item.attack.value` |
| 指定武器の攻撃力を加える | `@outfit.weapon_key.attack.value` |
| 指定技能のレベルに2を加える | `@skill.skill_key.level + 2` |
| 差分値の10分の1を切り捨てる | `floor(@diff / 10)` |
| ウェット以外の対象に5を加える | `5 * (1 - @target.isWet)` |

数値・算術式・参照を決定的に評価する。ダイス・自由文・構文エラーなど評価不能な式は数値として適用しない。どこにも無い参照は 0 として計算する（Foundry の決まり）ので、参照を書き間違えても式は止まらない。持っているアウトフィットの数を式で読む参照（`@owned.*`）は無い。条件 `self.owned.<絞り込み>` を使う。追加行の「供給元」は表示上の帰属であり、参照アイテムを自動で切り替えない。

判定・ダメージの合流処理では直接参照キーの重複を照合する。基礎能力値・カード等の基礎値を優先し、競合する修正欄は有利なものを採用。不採用欄は式全体を0にして理由を残す。新旧キー・相対参照は同じ参照先へ揃え、別Actorの値は区別する。「重複可」は指定した欄／効果にだけ適用する。差分値・達成値の内部依存を展開したり、同じ欄の中の繰り返し参照を禁止したりする処理ではない。

判定結果の正式な入力表記は `@achievement`・`@diff`・`@card`。実装には別名 `@check.achievement`・`@check.margin`・`@check.card` も残るが、この3つを置き換える必要はない。

`@check.fumble` は判定がファンブルなら 1、そうでなければ 0。ダメージの修正の式でこれを読むと、ファンブルでも修正を積む（〈ラッキーストライク〉＝`@card * (1 - 2 * @check.fumble)`）。

## 対象の残り人数

「1回だけ行う処理」のダメージの式で `@target.heads.value` は対象の残り人数を読む。〈ストッパーⅡ〉はこの値、〈狩りの庭〉は `max(1, @target.heads.value)` を使う。対象の種類は処理の条件で絞り込む。

## 上書き（`@override`）

武器の「ダメージ修正」に `@override.bracket.attack[combined.element_*==1]` と書くと、〈元力〉を組み合わせた攻撃でだけ、その武器の攻撃力を括弧内に切り替える。オメガブレイドの `@override.bracket.attack[target.damage.social>=17]` は複数対象でも社会ダメージ17点以上の相手だけに働く。値の引数は不要。

「組み合わせて与える肉体ダメージは［ダメージ軽減技能］で軽減できない」のように、1回の判定・攻撃だけに働き、終わればあとに何も残らない効果の書き方。技能・武器・用途の「判定修正」「ダメージ修正」などの式に書くと、数を足す代わりに、その判定・ダメージの扱いを変える。

書き方: `@override.<効果のキーから system. を除いた名前>[条件](値)`

| 参照キー | 意味 | 例 |
|---|---|---|
| `@override.ignore.bs` / `.ignore.bs.<種別>` / `.ignore.damage.<系統>` / `.ignore.all` | 受けている状態の影響を受けない（達成値の修正だけでなく、使えなくする効果も） | 〈ベイルアウト〉「［BS：捕縛］された武器で攻撃したり…できる」 |
| `@override.ignore.check.bs` / `.ignore.check.styleSkill` / `.ignore.check.styleSkillMinus` / `.ignore.check.minus` | 達成値への修正だけを受けない（バッドステータスによるもの／スタイル技能によるもの／スタイル技能によるマイナス／マイナスすべて） | 〈悪辣〉「バッドステータスによる判定への修正を受けない」 |
| `@override.ignore.recovering` | 回復しようとしている状態の影響を受けない | 〈獅子心〉 |
| `@override.check.cardValue(A)` | 判定に使用したカードの数字を変える（A・2〜10・J・Q・K） | 〈ブルズアイ〉 |
| `@override.formula.<式の値>(変えたあとの数の式)` | スタイル技能の効果で参照する値を変える | 〈ロックンロール〉＝`@override.formula.card(@card + @abilities.passion.value)` |
| `@override.damage.dealtNoReductionSkill` / `.damage.dealtNoReduction` | ［ダメージ軽減技能］で軽減できない／軽減、減少できない | 〈霞斬り〉・〈覚醒者〉 |
| `@override.damage.keepReductionSkill` | この使用で使う［ダメージ軽減技能］は無効にされない（上の行のダメージにも使える） | 〈生還〉＝`-(@achievement) + @override.damage.keepReductionSkill` |
| `@override.damage.dealtApplyAs.<系統>(変えた系統)` | 与えるダメージを、別の系統のダメージチャートで見る | 〈精神爆破〉「ダメージ算出後、肉体ダメージチャートを参照する」＝`@override.damage.dealtApplyAs.mental(physical)` |
| `@override.damage.dealtAsConditionOption.<状態>(点数)` | 最終ダメージがその点数以上なら、ダメージの代わりにその状態を与えることを選べる（「ダメージ適用」の画面の「ダメージを変える」で選ぶ） | 〈点穴〉＝`@override.damage.dealtAsConditionOption.faint(20)` |
| `@override.check.meleeAsFlesh` | 白兵武器を使った物理攻撃とパリーを、“生身”を使ったものとしても扱う（スタイル技能の条件だけに働く） | 〈纏気〉 |
| `@override.check.vehicleAsWeapon` | 準備しているヴィークルを武器とした物理攻撃を行なう。攻撃力とダメージ種別はヴィークルのものになり、白兵武器を使用した攻撃として扱う（条件 `weapon.melee`）。「攻撃で使用」の武器と用途の使用武器は使わない。用途の「ダメージ種別」を選んであれば、そちらを使う | 〈ライドファイト〉・〈マシンインファイト〉。式神装備の荒咬も、〈白兵〉の攻撃の用途の「ダメージ修正」に書けば同じ攻撃になる |
| `@override.damage.dealtControlFail` | 対象の制御判定が自動的に失敗する | 〈乱気〉 |
| `@override.damage.dealtReplaceTag.<元の状態>(変えた状態)` / `.damage.dealtAddTag.<元の状態>(足す状態)` | 与える状態を変える／足す | 〈洗脳〉＝`@override.damage.dealtReplaceTag.stupor(dominated)` |
| `@override.damage.dealtReplaceTagOption.<元の状態>(変えた状態)` | 与える状態を「変更できる」（「ダメージ適用」の画面の「ダメージを変える」で選ぶ） | 〈急所外し〉＝`@override.damage.dealtReplaceTagOption.dead(faint) + @override.damage.dealtReplaceTagOption.coma(faint)` |

- 式の中では 0 として数えるので、数と一緒に書ける（〈幻想の爪〉＝`@skill.claws_of_illusion.level * 3 + @override.damage.dealtNoReductionSkill`）。いくつ並べてもよい
- `[条件]` の書き方は効果のキーと同じ。ダメージ修正の適用系統・対象条件と、武器の欄の「条件」は、数と同じく上書きにも働く
- 技能のシートでは、欄の下に内容が文で出る。キーの書き間違いなど読めない上書きは理由を赤い字で出し、用途シートの上にも出して、判定を止める
- 続く効果と同じところを変えるときは、この1回の上書きを優先する
- `check.vehicleAsWeapon` は、使う武器を攻撃を始める前に決めるため、条件・対象条件のある行には書けない。ヴィークルを準備していなければ、理由のダイアログを出して止める
- ダメージのカードから使う技能の「ダメージ修正」に書いた上書きも、そのダメージに働く（〈戦女神Ⅱ〉「〈戦女神〉の効果を受けた肉体ダメージは［ダメージ軽減技能］で軽減できなくなる」）。カバーの用途に組み合わせた［ダメージ軽減技能］の軽減も外れる
- 達成値・ダメージの増減、「対決」欄、消費先、射程のように、今ある欄で書けるものには使わない。書けないときも、上書きにするか欄を足すかは、効果ごとに比べて決める
- 実装: 読み取り＝`scripts/rules/formula-override-syntax.mjs`、働かせ方＝`scripts/rules/formula-overrides.mjs`（`check.vehicleAsWeapon` だけは、使用武器を決める `scripts/rules/attack-weapons.mjs`）。上書きのある行は判定の結果（`overrideRows`）に残り、判定のあとのダメージ・軽減・付ける効果の強度はそこから読む

## 旧表記との対応

旧参照も互換用に残るが、新規入力は上記を使う。素値と実効値を取り違えない。

| 旧Formula | 現在の表記 |
|---|---|
| `@system.life.total` / `.value` / `.totalControl` | `@abilities.life.value` / `.base` / `.control` |
| `@item.<技能キー>.system.levelTotal` / `.level` | `@skill.<技能キー>.level` / `.base` |
| `@item.<武器キー>.system.attack.total` / `.value` | `@outfit.<武器キー>.attack.value` / `.base` |
| `@item.<武器キー>.system.guardValue.total` | `@outfit.<武器キー>.guard.value` |
| `@item.<防具キー>.system.defence.S_total` | `@outfit.<防具キー>.defence.S` |
| `@item.self.system.attack.total` | `@item.attack.value` |
| `@item.parent.system.attack.total` | `@parent.attack.value` |

技能・アウトフィット以外の旧Item参照に新しい専用名前空間を仮定しない。識別キー重複・参照先不明・移設時の相対参照などがある式は、移行処理でも推測で変換しない。

## 実装の参照先

- データ構築・評価: `scripts/rules/tnx-formula.mjs`
- 能力値の公開データ: `scripts/rules/ae-public-keys.mjs`
- 重複照合: `scripts/rules/formula-duplicates.mjs`
- 旧式の変換計画: `scripts/core/formula-key-migration.mjs`
- 使用欄: [Usage_System.md](Usage_System.md)、[Check_Rules.md](../Game_Rules/Check_Rules.md)、[Damage_Rules.md](../Game_Rules/Damage_Rules.md)
