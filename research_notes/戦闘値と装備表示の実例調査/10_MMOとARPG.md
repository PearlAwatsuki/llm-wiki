# MMORPG・アクションRPG のキャラクター/装備/ステータス画面の実例調査

調査方法の注記: 2026-11-28 実施。大半の所見は、各 URL のページを Web 検索要約経由で読んだもの（全文を直接取得できたのは Elden Ring / Dark Souls の Fextralife Stats、Warcraft Wiki の Character info、FFXIV Wiki の Attributes、Gamepressure の Diablo IV Interface、Interface In Game の各ゲーム一覧の一部のみ）。スクリーンショット画像そのものは取得ツールが画像を解釈できないため**目視していない**（下記 Gaps 参照）。色・枠などの見た目の記述は、出典テキストが明言したものに限った。番号は 2 問を通しで振る（計 127 例）。

## (a) 戦闘値（攻撃速度・行動資源・クールダウン・戦闘状態）を通貨・資源（ゴールド・トークン・HP/MP）とどう区別して見せているか

### Takeaway
多くのタイトルは通貨を**別タブ・画面の隅・ステータスの最上段の独立グループ**へ逃がし、戦闘値は「攻撃系/防御系/汎用」などの名前付きグループに分ける（WoW の Currency タブ、Elden Ring の「レベル＋ルーン」の独立グループ、Diablo 4 の Stats & Materials、Destiny 2 の右上の通貨列）。一方、FFXI・Skyrim・Oblivion のように通貨を戦闘合計値と同じ帯に並べる例もある。行動資源（スタミナ・回避回数・スピリットエンブレム等）は、ステータス表より**HUD 上のバー・区切りゲージ・個数**で表すのが主流。

### Cited Findings

#### 通貨・資源を戦闘値から切り離す配置
1. **WoW（Retail）/ Character info の Currency タブ** — 通貨・トークン（Honor を含む）は Character タブ（paper doll・スロット・耐性・ステータス）とは別のタブ。Currency タブは 3.0.2 で追加。Reputation も別タブ（U キー）— [Warcraft Wiki: Character info](https://warcraft.wiki.gg/wiki/Character_info)
2. **WoW / Pets タブ** — 戦闘用ペットの情報は Shift-P の別タブ（4.0.1 以降は戦闘ペットのみ）。キャラクター本体の戦闘値と、付随ユニットの値を混ぜない — [Warcraft Wiki: Character info](https://warcraft.wiki.gg/wiki/Character_info)
3. **Elden Ring / Status 画面の最上段** — 「Level・Runes Held・Runes Needed」を独立グループに置く。Runes は通貨兼経験値で、死亡時にその場に落とす。戦闘値（Attack・Defense 等）はその下の別グループ — [Fextralife: Elden Ring Stats](https://eldenring.wiki.fextralife.com/Stats)
4. **Elden Ring / Status の汎用値グループ** — HP・FP・Stamina・Equip Load・Poise・Discovery・Memory Slots を「General stats」にまとめ、攻撃系（物理・魔力・炎・雷・聖・致命）と防御系（打撃/斬撃/刺突・魔力・炎・雷・聖）の各グループと分ける — [Fextralife: Elden Ring Stats](https://eldenring.wiki.fextralife.com/Stats)
5. **Elden Ring / 状態異常耐性の別グループ** — Immunity・Robustness・Focus・Vitality を防御力・カット率とは別の耐性グループで表示 — [Fextralife: Elden Ring Stats](https://eldenring.wiki.fextralife.com/Stats)
6. **Dark Souls 1 / Status 画面** — Level と Souls（通貨）を冒頭に置き、Attributes・Base Power（HP・スタミナ・装備重量・アイテム発見・記憶スロット）・Defense・Resistances（出血・毒・呪い・強靭）の 4 群に分ける — [Fextralife: Dark Souls Stats](https://darksouls.wiki.fextralife.com/Stats)
7. **Bloodborne / Blood Echoes** — 通貨兼経験値で、死亡時にその場に落ちる（近くの敵が拾うことがあり、その敵を倒すと取り戻せる）。Insight も独立した値として表示 — [Bloodborne Wiki (Fandom): Stat](https://bloodborne.fandom.com/wiki/Stat)
8. **Bloodborne / Beasthood と Insight** — 両者は逆相関の値として並べて表示（Insight が高いほど Beasthood は低い）。現行で無効化されているとする資料もあり、資料間で食い違う — [Fextralife: Beasthood](https://bloodborne.wiki.fextralife.com/Beasthood)
9. **Sekiro / メニュー下部の帯** — Vitality バー、回生の力のチャージ数、冥助の % 、Vitality と攻め力のレベル、スキルポイントと次のポイントまでの経験、Spirit Emblems の数、sen（通貨）を下部に並べる。Posture が載るかは出典で確認できず — [Activision Support: Sekiro Equipment and Inventory](https://support.activision.com/ko/sekiro/articles/sekiro-shadows-die-twice-equipment-and-inventory)
10. **Sekiro / Spirit Emblems と sen の区別** — 形代（Spirit Emblems）は義手忍具・流派技・忍殺忍術の発動に消費する戦闘資源（流派技は 2〜3 個）で、sen は商人で使う通貨。sen で形代を買う関係にある — [Gamepressure: Sekiro Character Development](https://www.gamepressure.com/sekiro-shadows-die-twice/character-development/z8c1a3)
11. **Diablo IV / Stats & Materials タブ** — 詳細ステータス・各種通貨・持ち運ぶ素材数の設定を、装備画面から開く 1 枚の別タブにまとめる — [Gamepressure: Diablo IV Interface](https://www.gamepressure.com/diablo-iv/interface/z0109a5)
12. **Diablo IV / インベントリの通貨欄** — Gold・Obols・Red Dust をインベントリ窓の通貨情報として表示 — [Gamepressure: Diablo IV Interface](https://www.gamepressure.com/diablo-iv/interface/z0109a5)
13. **Diablo IV / 装備画面左側の要約** — Attack・Armor・Life の 3 値を、装備スロットとは別に左側へ要約表示 — [Gamepressure: Diablo IV Interface](https://www.gamepressure.com/diablo-iv/interface/z0109a5)
14. **Diablo II / Gold の移動** — キャラクター画面に Gold を表示しなくなり、インベントリへ移したとされる（版の特定は出典で未確認）— [Diablo Wiki (Fandom): Character Screen](https://diablo.fandom.com/wiki/Character_Screen)
15. **Destiny 2 / 右上の通貨列** — 右上に左から Glimmer・Legendary Shards・Silver・Bright Dust を並べる。Power と 6 ステータスはキャラクター横に置き、通貨とは別の場所 — [Gamepressure: Destiny 2 Inventory screen](https://www.gamepressure.com/destiny-2/inventory-screen/z5e484)
16. **Fallout 4 / Pip-Boy の STAT 画面** — STATUS に HP と AP、画面の下端左に Carry Weight、下端中央に Caps — [Prima Games: Fallout 4 eGuide, The Pip-Boy](https://primagames.com/eguides/fallout-4-eguide/stat/status/the-pip-boy-a-robco-industries-technological-wonder)
17. **Fallout シリーズ / 重量の位置** — ITEMS 画面では所持重量と上限を表示の上部に出すとする記述があり、Fallout 4 の下端配置と食い違う（作品差の可能性）— [Fallout Wiki: Weight](https://fallout.fandom.com/wiki/Weight)
18. **Fallout 3/NV / Pip-Boy 3000 の DR** — DR は防具・衣服・Perk・薬などから得たダメージ耐性の合計値として表示 — [Fallout Wiki: Pip-Boy 3000](https://fallout.fandom.com/wiki/Pip-Boy_3000)
19. **Skyrim / Items メニューの帯** — Carry Weight・Gold・Armor Rating・Damage を 1 本の帯に並べる。通貨と戦闘合計値が同居する例。Armor Rating は防具・魔法の防御効果・Perk の合算、Damage は装備中の武器（複数可）の合算 — [Fextralife: Skyrim Combat](https://skyrim.wiki.fextralife.com/Combat)
20. **Skyrim Survival Mode / 帯への追加** — Survival Mode では下部の帯に Warmth が加わる（Mod 解説ページの記述）— [Nexus Mods: Skyrim SE mod 17601](https://nexusmods.com/skyrimspecialedition/mods/17601)
21. **Oblivion / インベントリ各タブの上部** — Encumbrance・総 Armor Rating（防具＋魔法のシールド効果）・Gold を全タブ共通で表示。通貨と防御合計が同じ帯。Armor Rating は表示では切り捨てるが、計算には端数込みの値を使う — [UESP: Oblivion:Journal](https://content1.uesp.net/wiki/Oblivion:Journal)
22. **Oblivion / ソートアイコン** — 金貨アイコン＝価値順、重りアイコン＝重量順、短剣アイコン＝武器ダメージ順。表示ダメージは状態と技能を反映した値 — [UESP: Oblivion:Journal](https://content1.uesp.net/wiki/Oblivion:Journal)
23. **FFXI / 装備メニュー（Ctrl+E）** — 装備・基本ステータス・攻撃力・防御力・属性耐性・ギル（通貨）を 1 画面に同居させる — [BG Wiki: Main Menu](https://www.bg-wiki.com/ffxi/Main_Menu)
24. **FFXIV / キャラクター窓の群分け** — Attributes（STR/DEX/VIT/INT/MND）と Points（HP・MP・CP・GP）を、Offensive / Defensive / Physical / Mental / Role / Gear（平均アイテムレベル）の各「Properties」群と分ける。HP/MP は戦闘性能値でなく「ポイント」群 — [FFXIV Wiki: Attributes](https://ffxiv.consolegameswiki.com/wiki/Attributes)
25. **FFXIV / Physical Properties の Skill Speed** — 攻撃速度系の値（ウェポンスキルとオートアタックの詠唱・リキャスト短縮＝GCD 短縮）を Attack Power と同じ Physical 群に置く。スペル側は Mental 群の Spell Speed — [FFXIV Wiki: Skill Speed](https://ffxiv.consolegameswiki.com/wiki/Skill_speed)
26. **FFXIV / Role 群・採集製作群** — Tenacity・Piety を Role 群、製作（作業精度・加工精度・CP）と採集（獲得力・識質力・GP）を別群に分ける — [FFXIV Wiki: Attributes](https://ffxiv.consolegameswiki.com/wiki/Attributes)
27. **Black Desert / 隠し AP の位置** — 装備窓の「シート AP/DP」とは別に、隠し AP は Inventory → My Stats で確認する — [Grumpy Green: BDO AP Cap Chart](https://grumpygreen.cricket/?p=7462)
28. **Ragnarok Online / 重量と通貨** — 重量上限は STR に連動（1 点あたり 30 とする資料）。所持重量が上限の 90% を超えると攻撃・スキル使用ができなくなる。Zeny は売買で自動増減する通貨 — [Ragnarok Wiki (Fandom): Stats (RO)](https://ragnarok.fandom.com/wiki/Stats_(RO))

#### 行動資源・回避・クールダウンの見せ方（HUD 側）
29. **Guild Wars 2 / Endurance バー** — 体力オーブのすぐ上の黄色いバー。上限 100、回避 1 回 50 で、回避可能回数を区切られた区画の充填で示す — [GW2 Wiki: Endurance](https://wiki.guildwars2.com/wiki/Endurance)
30. **GW2 Daredevil / 拡張バー** — エリート特性で Endurance バーが 1 本増え、合計 150 — [GW2 公式: Meet the Daredevil](https://guildwars2.com/en/news/meet-the-daredevil-thiefs-elite-specialization)
31. **GW2 / Vigor** — Endurance の回復速度 +50% のバフ（効果時間でスタック）として、資源バーとは別にバフアイコンで示す — [GW2 Wiki: Vigor](https://wiki.guildwars2.com/wiki/Vigor)
32. **Nioh 2 / Ki バー** — 体力の下の緑のバーが Ki（他ソウルライクのスタミナ相当）。紛らわしいことに Stamina 能力値は Ki バーに影響せず、Life と装備重量上限を上げる — [Fextralife: Nioh 2 Ki](https://nioh2.wiki.fextralife.com/Ki)
33. **Nioh 2 / 装備重量 %** — 装備重量を上限比の % で表示し、高いほど攻撃・回避の Ki 消費が増え移動速度にも響く — [Fextralife: Nioh 2 Stats](https://nioh2.wiki.fextralife.com/Stats)
34. **Diablo IV / 体力オーブと資源オーブ** — 体力オーブと職ごとの資源オーブ（Barbarian は Fury、他は Mana など）を左右に置く — [Gamepressure: Diablo IV Interface](https://www.gamepressure.com/diablo-iv/interface/z0109a5)
35. **Diablo IV / 回復薬の個数** — 現在数と上限（既定 4）を併記 — [Gamepressure: Diablo IV Interface](https://www.gamepressure.com/diablo-iv/interface/z0109a5)
36. **Diablo IV / Evade・Teleport とスキルアイコン** — 各アイコンがクールダウン終了を知らせる（終了時に表示が変わる）— [Gamepressure: Diablo IV Interface](https://www.gamepressure.com/diablo-iv/interface/z0109a5)
37. **Path of Exile 2 / Energy Shield のオーブ表示** — ES 装備を着けると Life オーブの一部を青い区画が覆う（資源の重なりを 1 つのオーブで表す）— [Mobalytics: PoE 2 Equipment Guide](https://mobalytics.gg/poe-2/guides/equipment-guide)
38. **FFXIV / Parameter Bar** — HP・MP/CP/GP・経験値バーを 1 要素にまとめる（HUD Layout で移動可）— [FFXIV 公式 UI ガイド: HUD 名称](https://na.finalfantasyxiv.com/uiguide/know/know-hud/hud-name.html)
39. **FFXIV / Job Gauge** — ジョブ固有の状態・資源を追う専用ゲージ。UI 設定で「シンプルモード」に切り替え可 — [FFXIV Wiki: User interface](https://ffxiv.consolegameswiki.com/wiki/UI)
40. **FFXIV / Progress Bar（詠唱バー）** — 詠唱バーを独立した HUD 要素として配置 — [FFXIV 公式 UI ガイド: HUD 名称](https://na.finalfantasyxiv.com/uiguide/know/know-hud/hud-name.html)
41. **Lost Ark / Swiftness** — 攻撃速度・移動速度・クールダウン短縮を 1 つの戦闘ステータスにまとめる。Crit・Specialization・Domination・Endurance・Expertise と並ぶ 6 値の 1 つ。Details ボタンで詳細展開 — [Pro Game Guides: Lost Ark combat stats](https://progameguides.com/lost-ark/all-combat-stats-in-lost-ark-and-what-they-mean-explained/)
42. **MapleStory / 攻撃速度の上限** — （Idle 版の資料）攻撃速度は 150% 上限で、残り幅に乗算で効く — [MapleStory Idle Wiki: Character Stats](https://idle.maplestorywiki.net/w/Character_Stats)
43. **OSRS / 武器の攻撃速度** — Equipment 画面に、装備武器と選択中の攻撃スタイルでの攻撃速度を「基礎値」と「実際の値」で表示（例: 2.4 秒 → Rapid で 1.8 秒）— [OSRS Wiki: Equipment Stats](https://oldschool.runescape.wiki/w/Combat_stats)
44. **OSRS / Prayer ボーナス** — 祈りの強さでなく消耗速度に効く値として、装備ステータス表の「その他」欄に出す — [OSRS Wiki: Equipment Stats](https://oldschool.runescape.wiki/w/Combat_stats)
45. **FFXI / 武器持ち替えと TP** — メイン・サブ・遠隔の着脱で TP が 0 に戻り、矢弾の交換では戻らない（装備操作が戦闘資源に影響する例）— [Allakhazam: Equip (FFXI Command)](https://everquest.allakhazam.com/wiki/Equip_(FFXI_Command))

#### 戦闘状態・敵対の表示
46. **WoW / 戦闘中アイコン** — 攻撃した／された時点で「戦闘中」になり、ポートレート横に交差した 2 本の剣のアイコンを出す — [Warcraft Wiki: In combat](https://warcraft.wiki.gg/wiki/In_combat)
47. **WoW / Resting アイコン** — ポートレート右上に休息エリアの表示（「ZZZ」とするアドオン記述あり）— [Warcraft Wiki: Unit frame](https://warcraft.wiki.gg/wiki/Unit_frame)
48. **FFXIV / Enemy List（敵対リスト）** — 交戦中の敵ごとの敵対度。自分を攻撃する敵の名前横に赤いアイコン — [FFXIV 公式 UI ガイド: HUD 名称](https://na.finalfantasyxiv.com/uiguide/know/know-hud/hud-name.html)
49. **FFXIV / Party List** — 交戦時はメンバーの敵対度とバフ・デバフも表示 — [FFXIV 公式 UI ガイド: HUD 名称](https://na.finalfantasyxiv.com/uiguide/know/know-hud/hud-name.html)
50. **FFXIV / Target Info の分割** — 「ターゲット情報を独立表示」で HP・状態・詠唱バーに分割し、それぞれ大きさと透明度を調整できる — [FFXIV 公式 UI ガイド: HUD Layout](https://na.finalfantasyxiv.com/uiguide/know/know-hud/hud-layout.html)
51. **FFXIV / Status Info の 3 分割** — 自分の状態を強化・弱体・その他の 3 要素に分けて配置できる — [FFXIV 公式 UI ガイド: バフ分離](https://na.finalfantasyxiv.com/uiguide/battle/battle-buff/battle_buff_separate.html)
52. **Lies of P / Guard Regain** — ガード後に攻撃すると HP を取り戻せる、時間で消える回復分を Common Abilities 群の値として扱う — [Fextralife: Lies of P Combat](https://liesofp.wiki.fextralife.com/Combat)
53. **Lies of P / ステータスの 4 群** — 基本能力値・共通能力・武器攻撃/リージョンアーム攻撃・防御/ダメージ軽減率/耐性 — [Fextralife: Lies of P Stats](https://liesofp.wiki.fextralife.com/Stats)（検索要約経由、帰属は同ページか [TryHardGuides](https://tryhardguides.com/all-stats-in-lies-of-p/) のいずれか）
54. **Grim Dawn / OA と DA** — 命中・クリティカルを自分の Offensive Ability と相手の Defensive Ability の比較で決める 2 値を、キャラクターシートに対で置く。Build 18 で OA/DA のロールオーバー（ツールチップ）を作り直した — [Grim Dawn 公式: Combat](https://www.grimdawn.com/guide/gameplay/combat/)、[GameBanshee: Grim Misadventures #42](https://gamebanshee.com/cfdd)
55. **Diablo III / Details パネル** — paper doll 横の小窓に要約、「Details」ボタンで数十項目の詳細一覧に展開 — [Diablo Wiki: Character window](https://diablowiki.net/Character_window)
56. **Diablo III / 3 大要約値** — Damage（基本攻撃の加重平均 DPS）・Toughness・Recovery（毎秒回復する Toughness）を要約として出す — [Diablo Wiki (Fandom): Blizzcon2015 panel](https://diablo.fandom.com/wiki/File:Blizzcon2015diablopanel-2015-nov-7-051.jpg)
57. **Last Epoch / キャラクターシート（C）** — 全体の攻撃・防御の主要値に加え、ミニオン・状態異常など別群の値をまとめて表示 — [Maxroll: Last Epoch Beginner's Guide](https://maxroll.gg/last-epoch/getting-started/beginners-guide)
58. **ESO / Character Sheet の攻撃値** — Weapon Damage と Spell Damage の高い方が全能力のダメージを決め、クリティカルも高い方で決まる（2 系統を並べて表示）— [ESO Forum: The Character Sheet 101](https://forums.elderscrollsonline.com/en/discussion/comment/7915092)
59. **MapleStory / ステータス窓** — 既定で [S] キーで開く。Boss Damage など対ボス専用の値を一般の Damage と分けて表示 — [MapleStory 公式 Glossary](https://maplestory.nexon.net/micro-site/58044)
60. **MapleStory / 表示の不足への要望** — 公式フォーラムで、ボスへの実ダメージ幅や攻撃速度上限をマウスオーバーで示してほしいという要望（既定窓はそれらを示さないことの傍証）— [MapleStory Forums: Improve the character stat window](https://forums.maplestory.nexon.net/discussion/16559/improve-the-character-stat-window)

### Inferences
- 通貨の扱いは大きく 3 型: ①専用タブ・専用窓へ隔離（WoW #1、Diablo IV #11–12、Diablo II #14）、②同じ画面の隅や最上段へ独立グループ化（Elden Ring #3、Destiny 2 #15、Fallout 4 #16、Sekiro #9）、③合計戦闘値と同じ帯へ並置（Skyrim #19、Oblivion #21、FFXI #23）。③は「帯の各値の単位が違う」ことをアイコンで補っている（#22）。
- HP/MP を「戦闘性能値」と区別して別群に置く例がある（FFXIV の Points 群 #24、Elden Ring の General 群 #4）。HP/MP は性能値（攻撃力・防御力）ではなく「現在量と上限を持つ資源」として扱われている。
- 行動資源（回避回数・形代・Ki）は、ステータス表の数値ではなく、HUD のバー・区切り・個数で示すのが主流（#29, #32, #9–10）。区切りの数＝使える回数、という表現（GW2 #29）が明快。
- クールダウンは「残り時間」より「使える状態に戻った」ことの表示が中心（Diablo IV #36）。
- 戦闘状態は小さな記号の付与（WoW の交差した剣 #46）で示し、レイアウトは変えない。

### Gaps
- スクリーンショットの目視ができなかった: WebFetch は画像を解釈できず、Game UI Database（gameuidatabase.com）は 403、Diablo Wiki (Fandom)・Fallout Wiki は 402、PoE Wiki は bot 対策で拒否、Medium の Destiny 2 UI 分析記事は 403。色・枠線・選択状態などの見た目は、テキスト出典が明言したもの以外は未確認。
- Interface In Game には該当画面の個別ページがある（Elden Ring の [Equipment](https://interfaceingame.com/screenshots/elden-ring-equipment/) と [Status](https://interfaceingame.com/screenshots/elden-ring-status/)、Destiny 2 の [Character](https://interfaceingame.com/screenshots/destiny-2-character/)・[Armor set](https://interfaceingame.com/screenshots/destiny-2-armor-set/)、Witcher 3 の [Inventory](https://interfaceingame.com/screenshots/the-witcher-3-wild-hunt-inventory/)・[Character](https://interfaceingame.com/screenshots/the-witcher-3-wild-hunt-character/)、Cyberpunk 2077 の [Inventory](https://interfaceingame.com/screenshots/cyberpunk-2077-inventory/)）が、一覧ページの alt テキストは汎用文で、配置の記述は無かった。レポート作成時は人手で画像を確認する必要がある。
- WoW のクールダウンのスイープ（放射状ワイプ）表示、GW2 の Thief の Initiative・Warrior の Adrenaline の HUD 表示、FFXIV のリキャストタイマー要素は、出典を見つけられなかった。
- Sekiro のメニューに Posture が載るか、Diablo 4 のステータス群の数（4 群とする資料と、Currency・PvP を含む 6 タブとする資料がある）は未確定。
- 大半の所見は検索要約経由（全文未読）。特に数値（上限 75% 等）は版差がありうる。

## (b) 装備武器（メイン/オフハンド・ブロック/パリィ）と合計防御値をキャラクター画面でどう見せているか（paper doll・装備スロットの意匠・合計値の要約）

### Takeaway
武器は「手ごとのスロット列」（Elden Ring の各手 3 枠、Dark Souls の左右の手）か「武器セットの切替」（GW1 の F1–F4、GW2・PoE2・Titan Quest・Diablo II の 2 セット）で表され、合計値は「単一の総合値」（Destiny 2 の Power、ToF の CS、PSO2 NGS の BP、FFXIV の平均 iLv、Albion の平均 IP）か、「基礎値＋装備による増分の 2 数併記」（Ragnarok Online、Elden Ring の防御、DS3 の青い +X）で示される。ブロック率はしばしば防御値のツールチップ側に入る（Diablo II）。

### Cited Findings

#### paper doll・スロット配置
61. **WoW / paper doll** — キャラクター窓の既定表示が paper doll で、装備中アイテムと能力値・ステータスを同時に表示（C キー）— [Warcraft Wiki: Character info](https://warcraft.wiki.gg/wiki/Character_info)
62. **WoW / 用語の区別** — 窓全体は「character sheet」、paper doll は厳密には中央の 3D 描画だけを指す、という整理 — [Warcraft Wiki: Talk:Character info](https://warcraft.wiki.gg/wiki/Talk:Character_info)
63. **WoW / 右側パネルの切替** — 右側パネルをステータス・称号・Equipment Manager のタブで切り替え（4.1.0 でタブ化、7.0.3 で折りたたみ不可に）— [Warcraft Wiki: Character info](https://warcraft.wiki.gg/wiki/Character_info)
64. **WoW / アイテムレベルの色** — 8.0.1 で、アイテムレベル表示を常に白に統一（品質色と切り離す）— [Warcraft Wiki: Character info](https://warcraft.wiki.gg/wiki/Character_info)
65. **WoW（旧 paper doll）/ 基本ステータス** — 旧レイアウトは Strength・Agility・Stamina・Intellect・Spirit・Armor と耐性を並べた — [Warcraft Wiki: Character info](https://warcraft.wiki.gg/wiki/Character_window)
66. **WoW Classic 系 / 攻撃・防御の 2 群** — 攻撃側に Attack Power・Attack Speed・Weapon DPS、防御側に Armor・Dodge・Parry・Block・Defense（アドオンの群分け。既定 UI の正確なドロップダウンは未確認）— [CurseForge: DejaClassicStats](https://www.curseforge.com/wow/addons/dejaclassicstats)
67. **WoW Classic / 武器速度の読み方** — 武器速度は数値が小さいほど速い（秒あたり間隔の表示）— [RankedBoost: WoW Classic Stats](https://rankedboost.com/world-of-warcraft/classic-stats/)
68. **FFXI / 16 スロット** — Main・Sub・Range・Ammo・Head・Neck・Ear×2・Body・Hands・Ring×2・Back・Waist・Legs・Feet。武器 4 枠が先頭 — [Allakhazam: Equip (FFXI Command)](https://everquest.allakhazam.com/wiki/Equip_(FFXI_Command))
69. **FFXIV / Gear 群** — 装備の総合値を「平均アイテムレベル」1 つで要約 — [FFXIV Wiki: Attributes](https://ffxiv.consolegameswiki.com/wiki/Attributes)
70. **FFXIV / Defensive Properties** — Defense・Magic Defense・Parry を防御群にまとめる（パリィ率を防御側の値として置く）— [FFXIV Wiki: Attributes](https://ffxiv.consolegameswiki.com/wiki/Attributes)
71. **Guild Wars 2 / Hero panel の Equipment タブ** — 中央にキャラクターモデル、左に職業が使える装備のインベントリ、メイン/オフハンドの 2 組の武器スロット、現在の全属性値を装備と一時効果に応じて即時更新 — [GW2 Wiki: Hero panel](https://wiki.guildwars2.com/wiki/Hero_panel)
72. **GW2（初期案）/ 属性と派生値の上下配置** — Power・Precision・Toughness・Vitality の下に、派生値 Attack・Critical Chance・Armor・Health（2011 年の記述）— [GW2 Wiki: Talk:Hero panel](https://wiki.guildwars2.com:443/wiki/Talk:Hero_panel)
73. **GW2 / 武器スワップ** — 既定キー `~` で 2 つの武器セットを切替（武器スキルが入れ替わる）。Elementalist・Engineer は例外扱いだったが、2019 年更新でレベル 10 から戦闘外スワップと追加の武器枠が Hero panel に付いた — [GW2 Wiki: Weapon swap](https://wiki.guildwars2.com/wiki/Weapon_swap)、[GW2 Wiki: Game updates/2019-12-03](https://wiki.guildwars2.com/wiki/Game_updates/2019-12-03)
74. **GW2 / Fashion タブの分離** — 2026 年の更新で見た目の選択（wardrobe・採集道具の外見）を Equipment タブから新設の Fashion タブへ分ける — [GW2 公式: Coming soon Fashion Templates](https://www.guildwars2.com/news/coming-soon-fashion-templates)
75. **Guild Wars 1 / 武器セット F1–F4** — 武器と焦点具/盾の組み合わせを F1〜F4 で切替。既定で有効なのは 2 セットで、インベントリのポートレート下の Weapon Sets ボタンで追加セットを有効化 — [Guild Wars Wiki: Weapon set](https://wiki.guildwars.com/wiki/Weapon_Set)
76. **Elder Scrolls Online / 防具種別** — 中装 1 部位は重装の 3/4 の軽減を与える、など防具種別を物理耐性の合計に反映 — [Fextralife: ESO Stats](https://elderscrollsonline.wiki.fextralife.com/Stats)
77. **ESO / 耐性の換算** — Physical Resistance と Spell Resistance を並べ、660 点で 1% 軽減として表示値を読む — [ESO Forum: The Character Sheet 101](https://forums.elderscrollsonline.com/en/discussion/comment/7915092)
78. **Diablo IV / アクティブスロット** — 武器・防具・アミュレット・リングを入れるアクティブスロット群。Equipment・Consumables・Quests・Aspects のタブ — [Gamepressure: Diablo IV Interface](https://www.gamepressure.com/diablo-iv/interface/z0109a5)
79. **Diablo II / Attack Rating と Defense** — キャラクター画面にダメージと Attack Rating、その下の枠に Defense。Defense にマウスを乗せると直前に戦った敵種への被命中率を表示 — [Maxroll: D2 Hit Chance Mechanics](https://maxroll.gg/d2/resources/hit-chance-mechanics)
80. **Diablo II / ブロック率の置き場** — 盾装備時のブロック率は、Defense 値へのマウスオーバーで見る（独立欄でなくツールチップ）。上限 75%、走行中は 1/3 に下がる — [PureDiablo D2 Wiki: Block](https://purediablo.com/d2wiki/Block)、[Median XL Docs: Defense and Block](https://docs.median-xl.com/doc/concepts/defense)
81. **Diablo II / 表示の近似性** — キャラクター窓の Defense は近似値で、全状況で正確とは限らない — [Diablo2 Wiki: Defense](https://diablo2.diablowiki.net/Defense)
82. **Path of Exile 2 / Armour の表示** — Armour と並べて、受ける物理ヒットに対する推定軽減率を表示 — [Mobalytics: PoE 2 Character Sheet](https://mobalytics.gg/poe-2/guides/character-sheet)
83. **PoE2 / 防御 3 系統と属性** — 装備の基礎防御は要求属性で決まる（DEX＝Evasion、STR＝Armour、INT＝Energy Shield、混成あり）— [Mobalytics: PoE 2 Character Sheet](https://mobalytics.gg/poe-2/guides/character-sheet)
84. **PoE2 / 武器セットとパッシブ** — 2 つの武器セットを持ち、パッシブポイントをどちらのセットに振るか切替表示。セット有効時のみそのノードが有効。スキルごとに使う武器セットを指定可 — [Maxroll: PoE 2 Weapon Swap Mechanics](https://maxroll.gg/poe2/resources/weapon-swap-mechanics)、[VideoGamer: PoE 2 weapon sets](https://www.videogamer.com/guides/path-of-exile-2-weapon-sets-and-weapon-swap-system)
85. **Titan Quest / 9 枠＋代替 2 枠** — 武器・盾（または副武器）・胴・腕・脛・首飾り・指輪 2・兜の 9 枠に、W キーで切り替える代替の武器/盾 2 枠。両手武器は盾を不可にする — [Almar's Guides: Titan Quest Beginner's Tips](https://almarsguides.com/computer/games/titanquest/misc/beginnersguide/tips/)
86. **Titan Quest / OA・DA → TQ2 での廃止** — 1 作目の OA（命中・クリティカル）と DA（回避・被クリティカル低減）は、Titan Quest 2 では表示されず、無敵時間付きの Dodge に置き換わる — [Icy Veins: Titan Quest 2 Game Mechanics](https://www.icy-veins.com/titan-quest-2/news/titan-quest-2-game-mechanics/)
87. **Grim Dawn / Armor Absorption** — 装備でなく主に部品（components）で上がる値。基礎 70%（30% は防具を貫通）として表示を読む — [Crate Forum: Grim Dawn Mechanics 101](https://forums.crateentertainment.com/t/grim-dawn-mechanics-101-aka-please-pity-the-noob-and-help-w-basic-questions-about-building/35376)
88. **Last Epoch / 装備欄とアイドル格子** — インベントリ（I）で装備画面の右に専用のアイドル格子（20 マス、大小を詰める）。Maxroll の図解では通常装備を黄、アイドルを赤で囲み分け、1×1 アイドルなら最大 41 の装備枠 — [Maxroll: Last Epoch Gear Walkthrough](https://maxroll.gg/last-epoch/resources/gear-walkthrough)、[Icy Veins: Unlocking Idols](https://icy-veins.com/last-epoch/unlocking-idols)
89. **Last Epoch / Idol Altar** — 格子の上に Idol Altar を装備すると格子の形が変わる — [Icy Veins: Unlocking Idols](https://icy-veins.com/last-epoch/unlocking-idols)
90. **Torchlight II / ブロック・回避の上限** — ブロック率・回避率の上限を各 75% とする非公式資料。Vitality は体力と盾のブロック、DEX はクリティカルと回避 — [UrGameTips: Torchlight II](https://urgametips.com/torchlight-ii-tips-tricks-game-help-and/)
91. **Ragnarok Online / 2 数併記** — Status 窓の ATK・MATK・DEF は「基礎分＋装備分」の 2 数で表示し、計算に使う合計値そのものは出さない。装備由来の DEF は % 軽減、VIT 由来は固定値軽減で、性質の違う 2 数 — [Ragnarok Wiki (Fandom): Stats (RO)](https://ragnarok.fandom.com/wiki/Stats_(RO))
92. **Ragnarok Online / 派生値** — AGI→Flee・ASPD、DEX→HIT・ASPD、LUK→クリティカル・Flee。ASPD への AGI の効き方は資料で食い違う — [iRO Wiki: Hit](https://irowiki.org/wiki/Hit)、[Ragnarok Wiki (Fandom): Stats (RO)](https://ragnarok.fandom.com/wiki/Stats_(RO))
93. **OSRS / Equipment Stats の表** — 攻撃スタイル別（突/斬/打/魔/遠）の攻撃ボーナス、同スタイル別の防御ボーナス（正＝その系統に強い、負＝弱い）、その他（筋力・祈り）を 1 表に並べる — [OSRS Wiki: Equipment Stats](https://oldschool.runescape.wiki/w/Combat_stats)
94. **OSRS / Equipment Effects** — 旧 Set Bonus メニューを Equipment Effects に改名し、防具以外の装備の常時効果も表示（2026-10-20 更新とされる）— [OSRS Wiki: Equipment Stats](https://oldschool.runescape.wiki/w/Combat_stats)
95. **Albion Online / 平均 Item Power** — 6 つの戦闘スロットの IP から装備全体の平均 IP を出す（第三者ツールの説明）— [Albion Free Market: Understanding Item Power](https://albionfreemarket.com/articles/view/understanding-item-power-in-albion-online)
96. **Albion Online / ビルドカードの統一条件** — 比較を揃えるため、平均 IP を Normal 品質・熟練 0 で計算して表示（第三者ツール）— [Albion Free Market: Builds](https://albionfreemarket.com/builds)

#### 単一の総合値・2 数併記・手ごとの攻撃値
97. **Destiny 2 / Power** — 武器と防具のパワーの平均を Power として、キャラクターの右側に表示 — [Maxroll: Destiny 2 First Steps](https://maxroll.gg/destiny-2/getting-started/first-steps-in-destiny-2)、[GameSpot: Destiny 2 Power Level](https://www.gamespot.com/articles/destiny-2-guide-how-leveling-up-and-power-level-nu/1100-6453135)
98. **Destiny 2 / 6 ステータス** — Mobility・Resilience・Recovery・Discipline・Intellect・Strength を防具から得る値として Power の下に並べる — [Gamepressure: Destiny 2 Inventory screen](https://www.gamepressure.com/destiny-2/inventory-screen/z5e484)
99. **Destiny 2 / 装備ハブ** — サブクラス・武器ロードアウト・防具・外見を 1 つのキャラクターハブで変更 — [Bungie Help: Your Guardian](https://help.bungie.net/hc/en-us/articles/45080200239892)
100. **Tower of Fantasy / CS（Combat Score）** — 武器と装備の強さを 1 つの数値に集約。レベル 25 から表示 — [Gamepressure: Tower of Fantasy CS](https://gamepressure.com/tower-of-fantasy/cs-what-is-it/z11019f)
101. **Tower of Fantasy / 武器ごとの CS と 3 武器** — 3 武器を装備して切替。各武器にも個別の CS を表示し、Mind・Memory・Belief・Emotion の 4 つのマトリクス枠を持つ — [Sportskeeda: How to boost CS](https://www.sportskeeda.com/esports/how-boost-cs-tower-fantasy)、[HighGround Gaming: Best Matrices](https://www.highgroundgaming.com/best-matrices-tower-of-fantasy/)
102. **PSO2 NGS / Battle Power** — 能力・装備・スキルを 1 つにまとめた戦闘力。緊急クエストの参加条件に使う — [Attack of the Fanboy: Increase Battle Power](https://attackofthefanboy.com/guides/pso2-new-genesis-how-to-increase-battle-power/)、[Game8.jp PSO2NGS](https://game8.jp/PSO2NGS/390787)
103. **Black Desert / 装備窓の 3 数** — 主武器 AP・覚醒 AP・DP の 3 数。（?）マークにマウスを乗せると命中・回避・ダメージ軽減の合計を表示 — [Inven Global: Accuracy, Evasion, DR revealed](https://www.invenglobal.com/heroes/articles/3560/accuracy-evasion-and-dr-numbers-revealed-in-bdo-kr-hidden-options-will-be-revealed-later)
104. **Black Desert / シート値と区切り** — 装備窓に出る「シート AP/DP」だけが AP/DP の区切り（段階ボーナス）の判定に使われる — [Black Desert Foundry](https://www.blackdesertfoundry.com/2020/06/09/)
105. **Black Desert Mobile / My Info** — レベル・AP・DP 等を表示し、CP＝AP＋DP の総合値（モバイル版の公式 Wiki）— [Black Desert Mobile Wiki](https://www.world.blackdesertm.com/Ocean/Wiki?wikiNo=31)
106. **Lost Ark / 他者の Character Profile** — Ctrl＋右クリック→ Character Profile で他プレイヤーの装備・値を閲覧（paper doll を検査用にも使う）— [Windows Report: Lost Ark inspect](https://windowsreport.com/lost-ark-how-to-inspect-players/)
107. **Lost Ark / 装備の操作** — インベントリと Character Profile を並べ、アイテムを対応スロットへドラッグして装備（右クリック装備も可）— [Pro Game Guides: How to equip in Lost Ark](https://progameguides.com/lost-ark/how-to-equip-equipment-in-lost-ark/)
108. **Blue Protocol / Battle Imagine** — 基礎ステータス・パッシブ・戦闘中の能動スキルを持つ装備枠。アイテムレベルは総潜在ステータスの指標、レベル同期で VIT 以外が下がる — [Prydwen: Blue Protocol Gearing System](https://www.prydwen.gg/blue-protocol/guides/gearing-system)
109. **Elden Ring / 手ごとの 3 枠** — 右手・左手それぞれ 3 つの武器枠を持ち、右側パネルにそれぞれの攻撃力を表示 — [Dot Esports: Elden Ring weapon stats and status](https://dotesports.com/general/news/how-to-interpret-weapon-stats-and-character-status-in-elden-ring)
110. **Elden Ring / 防御の 2 数** — 防御欄の左の数は能力値由来、右の数は防具由来（資料の解釈。攻撃力の 2 数の意味は資料で食い違う）— [Dot Esports: Elden Ring weapon stats and status](https://dotesports.com/general/news/how-to-interpret-weapon-stats-and-character-status-in-elden-ring)
111. **Elden Ring / ガードカット率** — 盾で受けたときのダメージカット率を別欄で持つ。複数属性の攻撃では物理 100 でも削られる — [Dot Esports: Elden Ring weapon stats and status](https://dotesports.com/general/news/how-to-interpret-weapon-stats-and-character-status-in-elden-ring)
112. **Dark Souls III / 補正の青い +X** — 能力補正で加わる攻撃力を、装備画面で基礎値の横に青字の「+ X」で表示（色で増分を区別）— [Fextralife: DS3 Weapon Description](https://darksouls3.wiki.fextralife.com/Weapon+Description)
113. **Dark Souls III / 左右の手** — 武器は右手・左手に装備し、戦闘中にショートカットで切替 — [Gamer Guides: DS3 Weapons and Equipment](https://gamerguides.com/dark-souls-iii/guide/basics/gameplay-2824/weapons-and-equipment)
114. **Dark Souls III / Attack Power 欄** — インベントリで武器を選ぶと Attack Power 欄に基本攻撃のダメージ — [Prima Games: DS3 Using Equipment](https://primagames.com/eguides/dark-souls-iii-eguide-steam/gameplay/using-equipment)
115. **Dark Souls 1 / 右手 2・左手 2** — 左右の手に各 2 枠、耐久度（Durability）と重量（Weight）を表示 — [GameGrin: Dark Souls All Things Combat](https://gamegrin.com/articles/dark-souls-all-things-combat)
116. **Dark Souls II / 十字キーの割当** — 左右の手の武器を十字キーのショートカットで切り替える UI 説明 — [Fextralife: DS2 UI](https://darksouls2.wiki.fextralife.com/UI)
117. **Monster Hunter: World / Equipment Info の攻撃値** — 攻撃欄の値は武器種ごとの係数を掛けた「水増し値」（遅い武器種ほど係数が大きい）。会心率（Affinity）は正で会心、負でマイナス会心 — [Kiranico: MHW Status](https://mhworld.kiranico.com/en/guide/status)
118. **MHW / 防具の部位値** — 部位ごとに防御力と属性耐性（例: 火 -10・水 +10）を持ち、合計として状態画面に出る — [Gamepressure: MHW Armors Low Rank](https://www.gamepressure.com/monster-hunter-world/armors-low-rank/z1a970)
119. **Monster Hunter Wilds / スキル情報とお守り** — Equipment Info > Skill Info で発動スキルを確認（L1/R1 でページ送り）。お守りは防具の下の専用枠。武器にも防御ボーナス値がある — [Game8: MH Wilds](https://game8.co/games/Monster-Hunter-Wilds/archives/500406)
120. **Dragon's Dogma 2 / 4 基本値＋ふっとばし力** — Strength・Defense・Magick・Magick Defense に加え、Knockdown Power は主に装備武器で決まる（レベルでは上がらない）— [Fextralife: DD2 Knockdown Power](https://dragonsdogma2.wiki.fextralife.com/Knockdown+Power)
121. **Nioh 2 / 防具の重量級と要求** — 軽装＝Body＋Skill、中装＝Body＋Strength、重装＝Stamina＋Strength が特殊効果の要求 — [SegmentNext: Nioh 2 Armors Guide](https://segmentnext.com/2020/03/13/nioh-2-armors-guide)
122. **The Witcher 3 / 武器枠** — 装備画面に鋼の剣・銀の剣・クロスボウ・ボルト種別を並べ、小さな丸で強化可否・強化済みを示す — [Prima Games: Witcher 3 Items and Equipment](https://primagames.com/eguides/the-witcher-3-wild-hunt-the-complete-edition-eguide/training/items-and-equipment)
123. **Kingdom Come: Deliverance / 層状の防具** — 1 作目は武器・衣服・付属品の 20 枠と、各キャラ 4 層の衣服/防具。Defence は防具と衣服だけに表示 — [Gamer Guides: KCD Weapons and Armour](https://www.gamerguides.com/kingdom-come-deliverance/introduction/useful-gameplay-tips/weapons-and-armour)
124. **Kingdom Come: Deliverance II / 派生値** — Charisma は衣服・防具・身なりの手入れで変わる派生値、防具は戦闘、衣服は魅力と説得に効く — [Sportskeeda: KCD2 all stats explained](https://sportskeeda.com/esports/kingdom-come-deliverance-2-all-stats-explained)
125. **Mass Effect / 装備画面とバー表示** — 部隊員のロッカーから Equipment Screen を開く。ME3 は武器ステータスのバーに Mod による変化を緑の延長で示す。ME2 では Shield を先に削ってから Health（既定 Health 200・Shield 250）— [Fextralife: ME3 Weapon Stats](https://masseffect3.wiki.fextralife.com/Weapon+Stats)、[Prima Games: Mass Effect Combat](https://primagames.com/eguides/mass-effect-pc-eguide/essentials/combat/requesitions)、[Fextralife: ME2 Combat](https://masseffect2.wiki.fextralife.com/Combat)
126. **Warframe / Arsenal** — 中央に選択中の Warframe と装備中の全武器を立たせて表示。Primary・Secondary・Melee のうち 2 つまで外せるが最低 1 つは必須 — [Warframe Wiki: Arsenal](https://wiki.warframe.com/Arsenal)
127. **Warframe / Mod 枠と容量** — Primary/Secondary は汎用 8 枠＋Exilus、Melee はさらに Stance 枠。容量はランク依存で Orokin Catalyst で倍増 — [Warframe Wiki: Capacity](https://wiki.warframe.com/w/Capacity)

### Inferences
- 武器の見せ方は 2 系統: 「手（左右）ごとの縦列」（Elden Ring #109、DS1–3 #113–116、FFXI の Main/Sub #68）と「セット単位の切替」（GW1 #75、GW2 #73、PoE2 #84、Titan Quest #85）。後者はセット番号・切替キーが UI の一部になる。
- 合計値は「1 つの総合値」に集約する系（Destiny 2 #97、ToF #100、PSO2 NGS #102、FFXIV の平均 iLv #69、Albion #95）と、「基礎値＋増分」を並べる系（RO #91、Elden Ring #110、DS3 の青い +X #112）がある。後者は増分を色や位置で区別する。
- ブロック・パリィは、独立欄（FFXIV の Defensive 群の Parry #70、WoW Classic 系の防御群 #66）と、防御値のツールチップ内（Diablo II #80）に分かれる。条件で率が変わる値（走行中 1/3）ほどツールチップ側に入る傾向。
- 表示値が実計算と一致しないことを許容し、注記で補う例が多い（Diablo II の近似 #81、MHW の水増し #117、RO の合計非表示 #91、Oblivion の切り捨て表示 #21）。「見せる値」と「計算に使う値」を分ける設計が一般的。
- 見た目の分離（GW2 Fashion タブ #74）や、品質色とアイテムレベル色の分離（WoW #64）のように、「見た目・品質」と「性能値」を画面上で混ぜない方向の改修が見られる。

### Gaps
- paper doll の具体的なスロット配置（WoW の左列・右列・下段武器、Lost Ark のアクセサリ配置、Witcher 3 の人形配置、Diablo IV の各部位位置）は、出典テキストに記述が無く、画像も目視できなかったため未確認。
- 装備スロットの装飾（品質色の枠・装備中マークの形）は、WoW のアイテムレベル白化と Last Epoch（Maxroll の図解の色分け）以外、テキスト出典で確認できなかった。Fallout 4 の装備中マーク・DMG/DR アイコンも未確認。
- Monster Hunter Wilds のメイン/サブ武器の 2 武器表示、Lost Ark のアイテムレベル表示位置、Blue Protocol の総合戦闘力表示の有無、Cyberpunk 2077 の装備画面の配置は、出典が見つからなかった。
- Kiranico（MHW #117）は取得時 404 だったため、検索要約の記述に依拠。Black Desert の Gear Score 式（第三者計算サイト）は信頼性が低いため採用しなかった。
- Diablo III の「値が 0 の行は出さない」という記述は、出典（wikily.gg）が別作品のページに見えたため採用しなかった。
