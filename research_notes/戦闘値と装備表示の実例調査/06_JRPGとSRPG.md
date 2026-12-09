# JRPG・SRPG の UI 実例：戦闘中に変動する値と、装備・総防御の見せ方

調査日: 2026-11-28。調査者: Claude Code（リサーチ担当サブエージェント）。

凡例:
- 番号は通し番号で、全 3 節で 1〜127 まで。1 例 = 1 つの画面要素（同じ作品の別要素は別番号）。
- 出典の種類: 〔公〕=公式サイト・公式マニュアル、〔W〕=ファン wiki、〔G〕=攻略サイト・ガイド、〔記〕=報道・評論記事、〔LP〕=Let's Play Archive（プレイ記録。画面写真付き）。
- 「（検索要約経由）」は、検索結果の抜粋だけで本文を開いていないもの。帰属が完全には確かでないので、引用するときは原文を開いて確かめること。
- **画面写真そのものは見ていない**（WebFetch は画像を描画しない。いくつかのサイトは 403 で拒否）。形・位置の記述はすべて、出典本文の文章による。詳細は §3 の Gaps。

---

## 1. 戦闘中に変動する値（手番順・タイムライン・速度・行動数・BP/AP・ATB ゲージ）を、通貨や資源（所持金・EXP・HP/MP/SP）とどう分けて見せているか

### Takeaway
手番順は、ほぼ例外なく**画面の一辺に沿った帯（縦か横のタイムライン）または共有ゲージ**として、HP/MP の数値ブロックとは**別の場所**に置かれる。行動数・行動資源（BP・TP・CP・ATB セグメント・プレスターン）は、**数えられる粒（アイコン・菱形・点・区切り）**で示され、連続量である HP バーと形で区別されている。さらに、コマンドにカーソルを合わせた時点で手番順の変化を**先に見せる**仕組みが、FFX・軌跡・オクトパス・トライアングルストラテジー・FE で繰り返し使われている。

### Cited Findings

**ファイナルファンタジー X（CTB ＝ カウントタイムバトル）**
1. 画面右側の CTB ウィンドウに、敵味方すべての手番が縦の並びで出る。一番上の絵が次に動くキャラクター。 — 〔G〕[GamerGuides FFX HD Battle System](https://www.gamerguides.com/final-fantasy-x-hd/guide/introduction/gameplay/battle-system)、〔G〕[Jegged: CTB Window](https://jegged.com/Games/Final-Fantasy-X/Tips-and-Tricks/CTB-Window.html)
2. メニューで行動（アイテム・魔法など）にカーソルを合わせるだけで、その行動を選んだ後の手番順に CTB ウィンドウが書き換わる＝確定前のプレビュー。コマンドによって、次の手番が列の上にも下にも動く。 — 〔G〕[GamerGuides FFX HD Gameplay](https://www.gamerguides.com/final-fantasy-x-hd/guide/introduction/gameplay)（検索要約経由）
3. フィールドの敵には名前の横にアルファベットが付き、CTB ウィンドウ側の同じアルファベットと対応する（同名の敵が複数いても見分けられる）。 — 〔G〕[Jegged: CTB Window](https://jegged.com/Games/Final-Fantasy-X/Tips-and-Tricks/CTB-Window.html)
4. ヘイスト／ヘイスガは、そのキャラクターの手番をウィンドウ上で前へ詰める。素早さが高いほど手番が多い。 — 〔G〕[Jegged: CTB Window](https://jegged.com/Games/Final-Fantasy-X/Tips-and-Tricks/CTB-Window.html)
5. 内部では、素早さが高いほど小さい「基礎 CTB」を持ち、行動後の次の値は「基礎 CTB × 行動ランク」になる。表示される順番は、この内部値から作られている。 — 〔W〕[FFX-Info: CTB](https://grayfox96.github.io/FFX-Info/game-mechanics/ctb)
6. 何もプレビューしていないときの並びは、「全員が次も『たたかう』を選ぶ」と仮定して組まれている。 — 〔G〕[GamerGuides FFX HD Battle System](https://www.gamerguides.com/final-fantasy-x-hd/guide/introduction/gameplay/battle-system)（検索要約経由）

**英雄伝説 軌跡シリーズ（AT バトル）**
7. 画面左側の AT バーに、敵味方の手番順が縦に並ぶ。 — 〔公〕[Trails of Cold Steel III 公式 System](https://thelegendofheroes.com/tocs3/system)（検索要約経由）
8. 手番の枠そのものに「AT ボーナス」（HP 回復・連続行動〈Rush〉・ガード・必殺など）が付く。 — 〔W〕[Kiseki Wiki: Battle order bonus](https://kiseki.fandom.com/wiki/Battle_order_bonus)
9. ボーナスは、その枠の手番を取ったユニットに効く。敵が取れば敵に効く＝順番の奪い合いが起きる。 — 〔W〕[Kiseki Wiki: Combat mechanics/Cold Steel III](https://kiseki.fandom.com/wiki/Combat_mechanics/Cold_Steel_III_-_Reverie)
10. 閃の軌跡 IV: キャラクター名の隣のボーナスは、アーツや S クラフトなどで手番前に動かせる。 — 〔G〕[Samurai Gamers: CS IV AT Bonuses](https://samurai-gamers.com/the-legend-of-heroes-trails-of-cold-steel-iv/at-bonuses/)
11. 閃の軌跡 III では、AT バトルを「シリーズで最も快適で直感的」にすると公式が打ち出した。 — 〔記〕[Gematsu 2017-05](https://www.gematsu.com/2017/05/legend-heroes-trails-cold-steel-iii-details-new-battle-system-elements)
12. クロスベル編の HP 回復ボーナスは、専用アイコン画像として wiki に収録されている（ボーナス種別ごとにアイコンがある）。 — 〔W〕[Kiseki Wiki: File:HP (Crossbell Bonus Active).png](https://kiseki.fandom.com/wiki/File:HP_(Crossbell_Bonus_Active).png)

**グランディア（IP ゲージ）**
13. 画面右下に、全員が乗る 1 本の横長ゲージ（IP ゲージ）がある。ATB と違い、キャラクターごとにバーを持たない。 — 〔LP〕[LP Archive: Grandia Update 07](https://lparchive.org/Grandia/Update%2007)
14. 全員が左端から出発し、ACT 値に応じた速さで「COM」の目印へ進む。COM に着いたらコマンドを入力する。 — 〔LP〕[同上](https://lparchive.org/Grandia/Update%2007)
15. コマンド後は「ACT」の目印へ進む。速さは技ごと・技の星の数で変わり、ACT に着いたら実行してアイコンが始点へ戻る。 — 〔LP〕[同上](https://lparchive.org/Grandia/Update%2007)
16. クリティカルは敵アイコンをゲージ上で押し戻し、COM〜ACT の間なら行動を取り消す（キャンセル）。カウンターでは小さなアイコンが出て、被弾側のアイコンがしばらく止まる。溜め中の技はきらめきで示す。 — 〔LP〕[同上](https://lparchive.org/Grandia/Update%2007)
17. 敵味方の HP は画面上部、手番は右下のゲージ。手番と残量を別の場所に置いている。 — 〔LP〕[同上](https://lparchive.org/Grandia/Update%2007)
18. グランディア II の IP ゲージは、FF6 の ATB の変形として説明されている。 — 〔記〕[Giant Bomb ブログ: Grandia 2 and Better Combat Basics](https://www.giantbomb.com/profile/mikelemmer/blog/grandia-2-and-better-combat-basics/111090/)（検索要約経由）
19. グランディア III は直線でなく円形のゲージ（グランディア エクストリームの Turn Dial と同じ系統）とされる。IP の正式名は「Initiative Point」と「Integrated Points」の二説があり、出典が食い違う。 — [Grandia III 紹介ブログ](https://sersemim.blogspot.com/2007/09/asdasdsa.html)（検索要約経由・信頼度は低め）

**オクトパストラベラー 1/2/0（BP・シールド）**
20. 画面上部に手番順のバーがある。OT2 では「今のターンの順番」と「次のターンの順番」の 2 列を並べる。 — 〔G〕[Vulkk: How Combat Works in OT2](https://vulkk.com/2023/02/24/how-combat-works-in-octopath-traveler-2-beginners-guide/)（検索要約経由）
21. 敵ごとのシールドポイントは、青い盾の上に数字で出る。弱点で殴るたびに減り、0 でブレイク。 — 〔G〕[GamerGuides OT Battle System](https://www.gamerguides.com/octopath-traveler/guide/introduction/game-mechanics/battle-system)、〔記〕[Destructoid OT2 Break/Boost](https://www.destructoid.com/break-and-boost-system-guide-octopath-traveler-2/)
22. 弱点アイコンは盾の横に並び、未判明の枠は伏せたまま。試した属性で判明する。アイコンの並び順は固定で、そこから推測できる。 — 〔記〕[TheGamer OT2 Pro Tips](https://www.thegamer.com/octopath-traveler-2-pro-combat-tips-tricks/)（検索要約経由）
23. OT1: BP は HP 欄の点の列で、点灯したオレンジの点が現在量。 — 〔G〕[GamerGuides OT Battle System](https://www.gamerguides.com/octopath-traveler/guide/the-basics/game-mechanics/battle-system)（検索要約経由）
24. OT0: 溜まった BP は、HP バーの上に光る赤い玉で出る。 — 〔G〕[Game8: Octopath Traveler 0](https://game8.co/games/Octopath-Traveler-0/archives/569510)（検索要約経由）
25. ブレイクした敵は、今のターンの手番順から外れ、次のターンも失う（手番バーから消える）。 — 〔記〕[Destructoid OT2](https://www.destructoid.com/break-and-boost-system-guide-octopath-traveler-2/)
26. 「防御」を選ぶと、次のターンの手番順で先頭へ移る。 — 〔記〕[Twinfinite OT2 Break and Boost](https://twinfinite.net/guides/break-and-boost-system-octopath-traveler-2-explained/)（検索要約経由）
27. BP は毎ターン +1（ブーストしなかったとき）、上限 5、最大ブーストは 3 消費。戦闘をまたいで持ち越さない。 — 〔記〕[iMore: OT Battle System](https://www.imore.com/how-master-octopath-traveler-battle-system)、〔G〕[Switchaboo: Boost Points](https://www.switchaboo.com/octopath-traveler-basics-boost-points)（検索要約経由）
28. OT2 の戦闘 HUD の構成要素: 今の手番順・次の手番順・キャラクター状態・ブースト表示・コマンド一覧・敵のシールドと弱点・速度設定。 — 〔G〕[Vulkk OT2](https://vulkk.com/2023/02/24/how-combat-works-in-octopath-traveler-2-beginners-guide/)（検索要約経由）
29. サイラスの「ものしり」系の技は、戦闘開始時に全敵の弱点を 1 つ開示する（伏せ枠が表で開く）。 — 〔記〕[TheGamer OT2](https://www.thegamer.com/octopath-traveler-2-pro-combat-tips-tricks/)（検索要約経由）

**真・女神転生 / メタファー（プレスターン）**
30. 真・女神転生 V: 画面右上のターンアイコンの個数が、そのターンに行える行動数。 — 〔G〕[Game8 SMT V](https://game8.co/games/Shin-Megami-Tensei-V/archives/348265)（検索要約経由）
31. 弱点や会心で行動すると、アイコンは消えずに点滅し（半ターン）、その点滅分で追加行動できる。 — 〔G〕[Ludo.guide: SMT III HD flashing icons](https://www.ludo.guide/guide/shin-megami-tensei-iii-nocturne-hd-remaster/flashing-press-turn-icons)、[Press Turn 解説ページ](https://sites.google.com/view/anirudhdargar/press-turn)
32. 半ターンの定義（プレスターン 1 つを半ターンに変え、相手へ渡す前に 1 回余分に動ける）。 — 〔W〕[MegaTen Wiki: Press Turn System](https://megatenwiki.com/wiki/Press_Turn_System)
33. メタファー: リファンタジオもターンアイコン制。アイコン数はパーティ人数で決まり、吸収・反射されると全アイコンを失う。 — 〔G〕[Game8 Metaphor](https://game8.co/games/Metaphor-ReFantazio/archives/476415)（検索要約経由）
34. メタファー: 戦闘中に手番順の入れ替え・メンバー交代・前列/後列の移動ができる。 — 〔記〕[Gematsu 2024-05](https://www.gematsu.com/2024/05/metaphor-refantazio-details-fast-squad-battle-system-party-formation-gauntlet-runner-facilities-more)（検索要約経由）
35. メタファー: フィールドのリアルタイム戦闘とコマンド戦闘を切り替える。橋野ディレクターは「真III のプレスターンの名残はある」と述べる。 — 〔記〕[GamesRadar](https://gamesradar.com/games/jrpg/metaphor-refantazio-combines-real-time-and-turn-based-battles-because-its-director-wanted-to-integrate-the-idea-of-manga-and-movie-style-combat)、〔記〕[Final Weapon](https://finalweapon.net/2024/06/07/metaphor-refantazio-smt-press-turn-system/)（検索要約経由）

**ペルソナ 5（演出と情報の両立）**
36. P5 は赤を主色にし、HP/MP の要素以外では二次色を避けた（赤の個性を保つため）。数値ゲージだけが別の色を持つ。 — 〔記〕[Siliconera: CEDEC+KYUSHU 2017 の講演報告](https://www.siliconera.com/what-makes-the-ui-and-menus-in-persona-games-so-good/)
37. メニュー担当と戦闘 UI 担当は別のデザイナー。戦闘担当が仕様をプログラマーへ渡す。 — 〔記〕[同上](https://www.siliconera.com/what-makes-the-ui-and-menus-in-persona-games-so-good/)
38. 戦闘コマンドは、キャラクターの周りにボタン配置と対応させて並ぶ。それが戦闘 UI の中核、という分析。 — [itch.io: Making UI come to life — study of Persona 5](https://itch.io/blog/533534/making-ui-come-to-life-study-of-persona-5)（検索要約経由）
39. 橋野氏「ショップでもメインメニューでも、開くたびに別のプログラムと別のデザインが動いている」。作るのは本当に大変だという。 — 〔記〕[PC Gamer](https://www.pcgamer.com/games/rpg/persona-series-director-says-atluss-flashy-menus-are-actually-really-annoying-to-design)
40. 反論: 華やかさのせいで読み取りにくい、という評価もある。 — [Medium: Can Persona 5's UI be justified by its style](https://medium.com/theuglymonster/can-persona-5s-ui-be-justified-by-its-style-076c3c6c530b)（検索要約経由）

**ファイナルファンタジー ATB 系**
41. FFIV（1991）で ATB が初登場。敵味方それぞれが素早さで決まる内部時計を持ち、ヘイストで速まる。 — 〔W〕[Wikipedia: Active Time Battle](https://en.wikipedia.org/wiki/Active_Time_Battle)
42. アクティブモードではメニュー中もバーが止まらない（ウェイトモードとの対比）。 — 〔W〕[同上](https://en.wikipedia.org/wiki/Active_Time_Battle)
43. FFVI: ATB バーは画面右下で、パーティ欄の各行に付く（Wikipedia の画面写真のキャプション）。 — 〔W〕[同上](https://en.wikipedia.org/wiki/Active_Time_Battle)
44. 着想は F1 の周回遅れ＝速いキャラクターは 1 巡のあいだに複数回動ける、という意図。 — 〔W〕[同上](https://en.wikipedia.org/wiki/Active_Time_Battle)
45. FFX-2 で ATB が復活（FFX は CTB）。 — 〔W〕[同上](https://en.wikipedia.org/wiki/Active_Time_Battle)
46. FFXIII: ATB は画面左下の区切り付きバー。左から右へ溜まり、最初は 2 区切り。コマンド一覧はその上。 — 〔G〕[GamerGuides FFXIII Tutorials](https://www.gamerguides.com/final-fantasy-xiii/guide/introduction/tutorials)
47. FFXIII: 多くのコマンドは 1 区切りを使い、2・3・全区切りを使うものもある。区切りは最大 6 まで増える。 — 〔W〕[FF Wiki: Command Synergy Battle](https://finalfantasy.fandom.com/wiki/Command_Synergy_Battle)（検索要約経由）
48. FFXIII: HP は右下に名前・数値・緑のバー。対象の敵のブレイクゲージは右上。 — 〔G〕[GamerGuides FFXIII Tutorials](https://www.gamerguides.com/final-fantasy-xiii/guide/introduction/tutorials)
49. FFVII リメイク: ATB は右下の各キャラクターの HP 表示の下にある 2 区切りのバー。武器での通常攻撃で溜まる。 — 〔G〕[Samurai Gamers FF7R ATB Gauge](https://samurai-gamers.com/?p=178272)、〔W〕[Fextralife FF7R Combat](https://finalfantasy7remake.wiki.fextralife.com/Combat)（検索要約経由）
50. FFVII リメイク: ATB が溜まると、時間をほぼ止めて技を選べる（タクティカルモード）。 — 〔W〕[FF Wiki: Tactical Mode](https://finalfantasy.fandom.com/wiki/Tactical_Mode)、[Wikipedia ATB](https://en.wikipedia.org/wiki/Active_Time_Battle)
51. FFXVI: ボスの HP バーの下にウィル（ブレイク）ゲージがあり、被弾で減る。 — 〔W〕[TV Tropes: Break Meter](https://tvtropes.org/pmwiki/pmwiki.php/Main/BreakMeter)（検索要約経由）
52. FFXII: 直接のコマンド入力を、仲間ごとの条件付き行動（ガンビット）に置き換えた。 — 〔記〕[PC Gamer: FF12 gambit](https://www.pcgamer.com/games/final-fantasy/turn-based-rpgs-are-officially-back-in-fashion-but-i-want-more-its-time-for-modern-developers-to-take-another-pass-at-ff12s-gambit-system)（検索要約経由）

**ブレイブリーデフォルト（BP）**
53. BP は負の値まで前借りでき、1 ターンに最大 4 回行動できる。負の間は 0 に戻るまで行動できない。 — 〔W〕[Wikipedia: Bravely Default](https://en.wikipedia.com/wiki/Bravely_Default)、〔W〕[StrategyWiki: Bravely Default/Battles](https://strategywiki.org/wiki/Bravely_Default/Battles)（検索要約経由）
54. 下限は -4。デフォルト（防御）で貯められるのは通常 3 まで（サポートアビリティで 4）。 — 〔W〕[Bravely Default Wiki](https://bravelydefault.fandom.com/wiki/Bravely_Default)、〔G〕[GamerGuides Brave and Default](https://gamerguides.com/bravely-default/guide/gameplay/battle-system/brave-and-default)（検索要約経由・下限の値は出典間で揺れ）
55. ブレイブリーデフォルト II: BP が 0 未満だと、そのキャラクターの手番は強制的に飛ばされ、BP の回復に充てられる。 — 〔G〕[Game8 BD2](https://game8.co/games/BravelyDefault2/archives/318316)（検索要約経由）
56. ブレイブリーセカンド: SP（スリープポイント）は、下画面右下のカウンターで確認する。手番資源の BP とは別の場所。 — 〔G〕[GamerGuides Bravely Second](https://earth.gamerguides.com/bravely-default/guide/gameplay/battle-system/bravely-second)（検索要約経由）

**ファイナルファンタジータクティクス / タクティクスオウガ / トライアングルストラテジー**
57. FFT: 各ユニットの CT が 100 に達すると手番。表示は 100 で頭打ちだが、内部値は 100 を超え、超過分は持ち越される。 — 〔G〕[Game8 FFT（イヴァリースクロニクルズ）](https://game8.co/games/Final-Fantasy-Tactics/archives/543470)（検索要約経由）
58. FFT: 行動後の CT は「移動＋行動 100／片方だけ 80／待機 60」だけ減る。 — 〔W〕[Caves of Narshe: FFT Newbie](https://www.cavesofnarshe.com/fft/newbie.php)（検索要約経由）
59. FFT（新版）: 強化モードで手番順を確認できる。 — 〔G〕[アルテマ: FFT 戦闘システム](https://altema.jp/fft/battlesystem)（検索要約経由）
60. タクティクスオウガ（原作）: WT（ウェイトターン）制。行動の量と種類で WT が変わり、装備重量と素早さで WT の伸びが変わる＝重い装備は手番を遅らせる。 — 〔W〕[Wikipedia: Tactics Ogre](https://www.wikipedia.org/wiki/Tactics_Ogre)（検索要約経由）
61. タクティクスオウガ リボーン: 敵味方の別なく、素早さと装備などで行動順が決まる（公式は RT＝リカバリータイム制と説明）。 — 〔公〕[Square Enix: Take a new look at Tactics Ogre: Reborn](https://www.square-enix-games.com/news/tactics-ogre-reborn-preview)（検索要約経由）
62. リボーン: 画面下部に手番順があり、先の手を読める。 — 〔記〕[RPGamer レビュー](https://rpgamer.com/review/tactics-ogre-reborn-review/)（検索要約経由）
63. リボーン: 国内記事は WT 制・手番を「AT」と呼ぶと説明し、システム画面を載せている（公式英語版の RT 表記と食い違う）。 — 〔記〕[GAME Watch: タクティクスオウガ リボーンのシステム基本要素](https://game.watch.impress.co.jp/img/gmw/docs/1434/503/html/26.jpg.html)（検索要約経由）
64. トライアングルストラテジー: 画面下部に手番順の AT バーがある。 — 〔G〕[Game8 Triangle Strategy](https://game8.co/games/Triangle-Strategy/archives/368789)（検索要約経由）
65. トライアングルストラテジー: 空きマスで Y を押すと、マップ上の各ユニットの頭上に「何番目に動くか」の数字が出る（帯を見ずに盤面上で順番が読める）。 — 〔G〕[Game8](https://game8.co/games/Triangle-Strategy/archives/368789)、〔記〕[Digital Trends Beginner Guide](https://digitaltrends.com/?p=3017292)（検索要約経由）
66. トライアングルストラテジー: TP は黄色い菱形で示す。最初は 1、手番ごとに +1、低ランクでは上限 3。 — 〔記〕[Nintendo Life Triangle Strategy Guide](https://nintendolife.com/guides/triangle-strategy-tips-and-battle-tactics-walkthrough-tactical-points-phases-kudos-quietuses-guide)、〔記〕[Twinfinite: Ability Points Instead of Mana](https://twinfinite.net/features/5-things-you-need-to-know-about-project-triangle-strategy/3/)（検索要約経由）

**戦場のヴァルキュリア（CP・AP）**
67. 1 ターンに陣営ごとの CP（コマンドポイント）が配られ、使い切ると敵のターン。 — 〔W〕[Valkyria Wiki: Command Point](https://valkyria.fandom.com/wiki/Command_Point)
68. CP 1 でユニット 1 体を動かし、その移動量は AP（アクションポイント）の範囲内。 — 〔W〕[Valkyria Wiki: Action Points](https://valkyria.fandom.com/wiki/Action_Points)
69. 歩兵は CP 1、戦車は CP 2。 — 〔W〕[Valkyria Wiki: Command Point](https://valkyria.fandom.com/wiki/Command_Point)
70. 戦場にいる隊長は CP を増やすが、倒れると失われる。持ち越しの上限は 20。 — 〔W〕[同上](https://valkyria.fandom.com/wiki/Command_Point)

**ゼノブレイド（1 DE / 3）**
71. XC1 DE: 左にパーティ欄。大きな HP バー（青・黄・赤）＋数値の下に、細い薄黄の EXP バーがある（同じ欄でも戦闘量と育成量を太さで区別）。 — 〔記〕[Kotaku: How to Decipher XC DE's HUD](https://kotaku.com/how-to-decipher-xenoblade-chronicles-definitive-editio-1843709453)
72. XC1 DE: パーティ欄の上に 3 区切りの青いパーティゲージ。1 区切りで蘇生、3 区切りでチェインアタック。 — 〔記〕[同上](https://kotaku.com/how-to-decipher-xenoblade-chronicles-definitive-editio-1843709453)
73. XC1 DE: 下部のアーツ欄は状態で描き分ける（灰色＝使えない、オレンジの輪＝再使用待ち、白地＝使える）。 — 〔記〕[同上](https://kotaku.com/how-to-decipher-xenoblade-chronicles-definitive-editio-1843709453)
74. XC1 DE: アーツは系統で色分けする（赤＝物理、青＝エーテル、紫＝弱体、橙＝オーラ、桃＝ブレイク、緑＝転倒、黄＝気絶）。 — 〔記〕[同上](https://kotaku.com/how-to-decipher-xenoblade-chronicles-definitive-editio-1843709453)
75. XC1 DE: 中央にタレントアーツ（オレンジのゲージ）。好機には青い「！」（Chance!）が出る。パーティゲージが満ちるとチェインアタックボタンが青く光る。 — 〔記〕[同上](https://kotaku.com/how-to-decipher-xenoblade-chronicles-definitive-editio-1843709453)
76. XC1 DE: 敵の HP バーの上に、状態異常の丸アイコンと減っていく白い残り時間の環。 — 〔記〕[同上](https://kotaku.com/how-to-decipher-xenoblade-chronicles-definitive-editio-1843709453)
77. XC1 DE への批判: HUD が「ひどく散らかっている」、強化/弱体の通知が洪水、黄色が見分けにくい。 — 〔記〕[同上](https://kotaku.com/how-to-decipher-xenoblade-chronicles-definitive-editio-1843709453)
78. XC3: アーツアイコンの形で回復方法を示す（丸＝時間で回復＝ケヴェス系、菱形＝通常攻撃とキャンセルで回復＝アグヌス系）。 — 〔W〕[Xeno Series Wiki: Combat (XC3)](http://www.xenoserieswiki.org/wiki/Combat_(XC3))
79. XC3: HP バーの横に、強化＝青い五角形、弱体＝赤い五角形、構え＝濃紺の六角形。 — 〔W〕[同上](http://www.xenoserieswiki.org/wiki/Combat_(XC3))
80. XC3: インタリンク中は、左の HP ゲージの位置がヒートゲージに置き換わる（同じ位置で量の意味が替わる）。 — 〔W〕[同上](http://www.xenoserieswiki.org/wiki/Combat_(XC3))
81. XC3: 通常攻撃の射程内では、クラスアーツの上に剣アイコンが出る。 — 〔W〕[同上](http://www.xenoserieswiki.org/wiki/Combat_(XC3))
82. XC3: 怒り状態の敵は HP バーに炎のアイコン・炎のエフェクト。 — 〔W〕[同上](http://www.xenoserieswiki.org/wiki/Combat_(XC3))
83. XC3: タレントアーツはロールアクションで溜まる円形ゲージで、満ちると光る。 — 〔記〕[Twinfinite: Talent Arts XC3](https://twinfinite.net/guides/how-use-talent-arts-xenoblade-chronicles-3/)（検索要約経由）
84. XC3: アーツ欄は画面右下。 — 〔G〕[Game8 XC3](https://game8.co/games/Xenoblade-Chronicles-3/archives/383882)（検索要約経由）

**ライザのアトリエ 3（コーエーテクモ公式マニュアル）**
85. 狙っている敵の情報欄に、HP バー（赤）・スタンゲージ（橙）・待ち時間ゲージ（黄色の円）を並べる。 — 〔公〕[公式 Web マニュアル: 戦闘画面の見方](https://www.koeitecmoamerica.com/manual/71cYx2DZ/en/6200.html)
86. 味方一覧は各人の HP バー（青）。操作キャラクターだけスタンゲージも出す。 — 〔公〕[同上](https://www.koeitecmoamerica.com/manual/71cYx2DZ/en/6200.html)
87. AP（0 から始まる数値）と、操作キャラクターの円形の待ち時間ゲージを、コマンド欄にまとめる。 — 〔公〕[同上](https://www.koeitecmoamerica.com/manual/71cYx2DZ/en/6200.html)、〔公〕[DX 版マニュアル](https://www.gamecity.ne.jp/manual/seDXP8C/rcs3/eng/6200.html)
88. CC（コアチャージ）は現在値で示し、アイテムごとの消費 CC をアイテムの横に出す（コストをコマンドの隣に書く）。 — 〔公〕[同上](https://www.koeitecmoamerica.com/manual/71cYx2DZ/en/6200.html)
89. タクティクスレベル 1〜5 の段階表示。オーダードライブに必要なオーダーカウントは、操作キャラクターの横のアイコン。 — 〔公〕[同上](https://www.koeitecmoamerica.com/manual/71cYx2DZ/en/6200.html)
90. スタンゲージが尽きると、ブレイクダウンゲージが新たに出て、その間は待ち時間ゲージが止まる。 — 〔公〕[DX 版マニュアル](https://www.gamecity.ne.jp/manual/seDXP8C/rcs3/eng/6200.html)

**スーパーロボット大戦**
91. 命中率は、パイロットと機体の命中、地形適応（S〜C）、武器の命中補正などから組まれ、戦闘前の予測に出る。精神コマンド（集中・かく乱）が予測値を動かす。 — 〔LP〕[LP Archive: SRW Z Update 35](https://lparchive.org/Super-Robot-Wars-Z/Update%2035)（検索要約経由）
92. 気力は、与ダメージ・被ダメージ・使える武器に効く、戦闘中に変わる値（資源ではない）。 — [Steam コミュニティ: SRW30](https://steamcommunity.com/app/898750/discussions/0/5625567756219676240)（検索要約経由）

### Inferences
- 「手番・行動数」は、**粒で数える**（プレスターンのアイコン、TP の菱形、BP の点・玉、ATB の区切り、XC のパーティゲージ 3 区切り）か、**帯の上の位置で示す**（CTB・AT バー・IP ゲージ）かの二択に収まっている。HP のような連続バーで行動数を示す例は、今回の範囲には無かった（例 13〜17, 20, 23, 24, 30, 46, 66, 72）。
- 資源（HP/MP/EXP）と戦闘中に変わる値を分ける手段は、**色**（P5 は HP/MP だけに二次色・例 36）、**太さ**（XC1 DE の EXP バーは細い・例 71）、**置き場所**（グランディアは HP が上・手番が右下・例 17）の 3 つ。
- プレビューは「結果を確定前に同じ部品の上で見せる」形が主流（FFX の CTB の書き換え・例 2、トライアングルストラテジーの盤上番号・例 65、FE の戦闘予測・§2）。別ウィンドウで説明する例は見当たらない。
- 枠にボーナスが付く（軌跡・例 8〜10）、枠から消える（オクトパスのブレイク・例 25）、先頭に移る（防御・例 26）など、帯の上の**枠そのもの**が状態を持つ設計が多い。

### Gaps
- 画面写真を見ての位置・色の確認はしていない（§3）。
- ドラゴンクエスト（DQ XI・DQ III HD-2D の手番表示）、ディスガイア、サクラ大戦（ARMS の行動ゲージ）、ラングリッサー、フロントミッション（AP）、クロノ・トリガー／クロノ・クロス（スタミナ）、テイルズ、スターオーシャン、龍が如く 7、ロストオデッセイ、ニーア、サガ、世界樹の迷宮、ルフランの地下迷宮、Sea of Stars（海外製・JRPG 風）は、検索しても UI を具体的に書いた資料に届かなかった。
- 軌跡の AT バーのボーナス枠の描き方（アイコン形状）は、公式ページ（Zero の AT バトル）がタイトルしか返さず確かめられなかった。
- FFT の AT リスト（手番一覧）ウィンドウの画面上の形は、資料が見つからなかった。

---

## 2. 装備武器（メイン/サブ、攻撃用と防御用）と総防御（DEF・防具の合計）の見せ方、装備状態とステータス変化のプレビュー

### Takeaway
JRPG/SRPG の資料で最も厚いのは**ファイアーエムブレムの戦闘予測**で、「生の能力値を並べる」から「算出済みのダメージ・追撃・戦闘後 HP を見せる」へ、作品ごとに段階的に移っている（FE6 以降）。予測画面から直接武器を持ち替えられるのも定着した（FE11 以降）。装備画面の「上がる/下がる」のプレビュー（色付きの矢印・差分の数値）は、JRPG 個別作品の一次資料では確認できなかった。一般的な慣習としての資料しか得られていない。

### Cited Findings

**ファイアーエムブレム 戦闘予測の変遷（〔W〕[Fire Emblem Wiki: Combat forecast](https://www.fireemblemwiki.org/wiki/Combat_forecast)）**
93. 紋章の謎: 予測の前身。敵の能力値だけを出す（名前・クラス・武器・HP・攻撃・命中・回避・必殺・攻速・守備・魔防）。
94. 聖戦の系譜: 敵の名前・クラス・武器・レベルに加え、双方の攻撃・守備/魔防・命中を出す。
95. トラキア 776: 自軍ユニットの名前とレベル、双方の攻速と必殺を加え、見た目も刷新。
96. 封印の剣: 攻撃・守備・攻速の生の値をやめ、**算出したダメージと追撃の可否**を出す。「詳細」「簡易」の 2 表示がある。
97. 烈火の剣: 戦略用（簡易）と詳細の 2 種の予測画面。
98. 蒼炎・暁: 簡易と詳細の 2 種。蒼炎では、ラグズの盾による半減が予測に反映されない（予測と結果のずれ）。
99. 新・暗黒竜: 予測画面のまま X/Y で武器を切り替え、左右で対象を替えられる（武器選択の画面を省略）。
100. 新・紋章の謎: 武器選択を残す「クラシック」と省く「エボリューション」を選べる。
101. 覚醒・if: 簡易予測は、戦闘後に各ユニットに残りうる HP を出す（「何を引けば何が残るか」の形）。
102. Echoes: 標準予測はダメージでなく攻撃と守備、HP メーター、地形・支援の補正を出す。黒魔法の HP 消費は反映しない。
103. 風花雪月: スキルアイコンと武器の耐久を出す。地形補正は出さない。ZL/ZR で戦技を切り替え、連携攻撃の発生中は「命中」ラベルが光る。
104. エンゲージ: 矢印で攻撃の順番・チェイン攻撃・ブレイクを示し、1 撃ごとのダメージを並べる。倒されうる値には赤い×。地形とスキルの効果はユニットの頭上に出る。+ でエンゲージ状態を切り替えた予測に替わる。
105. 風花雪月の予測内容は、威力・相手へのダメージ・命中・必殺・双方の残り HP、という整理もある。 — 〔G〕[SuperCheats: What is Combat Forecast (FE3H)](https://www.supercheats.com/fire-emblem-three-houses/walkthrough/what-is-combat-forecast)（検索要約経由）
106. 武器の三すくみ（剣＞斧＞槍＞剣）。紋章系では、武器レベルによって命中や攻撃の補正が段階的に変わる。 — 〔W〕[Fire Emblem Wiki: Weapon triangle](https://fireemblemwiki.org/wiki/Weapon_Triangle)
107. FE ヒーローズ: 予測で、与えるダメージと受けるダメージを要約する。 — 〔公〕[FEH 公式ガイド](https://new-guide.fire-emblem-heroes.com/en-GB/feh-3460.html)（検索要約経由）

**二ノ国 II（レベルファイブ公式マニュアル）**
108. 装備/スキル一覧は「各キャラクターが今使っている装備とスキル」を示し、LB/RB で武器・防具・スキルを切り替えて見る。 — 〔公〕[二ノ国 II 公式マニュアル: Equipment & Skills Menu](https://ssl.level5.co.jp/game/ninokuni2/pc/manual/en/menu02.html)
109. 1 人あたりの枠: 近接武器 3（戦闘中に持ち替え）・遠隔武器 1・服/鎧・足・指輪・首飾り各 1。メイン/サブの武器を枠の数で示す。 — 〔公〕[同上](https://ssl.level5.co.jp/game/ninokuni2/pc/manual/en/menu02.html)
110. 装備の名前の色で品質を示す（白→青→赤→紫）。星でレア度、数値で品質を示す。 — 〔公〕[同上](https://ssl.level5.co.jp/game/ninokuni2/pc/manual/en/menu02.html)
111. 装備の能力値には、キャラクターの能力値と同じアイコンを使う（装備側と本人側で記号をそろえ、加算関係を読ませる）。 — 〔公〕[同上](https://ssl.level5.co.jp/game/ninokuni2/pc/manual/en/menu02.html)
112. 武器ごとの「チャージ」の速さを F〜S の格付けで示す（数値でなく等級）。 — 〔公〕[同上](https://ssl.level5.co.jp/game/ninokuni2/pc/manual/en/menu02.html)
113. 同じ画面にキャラクターの状態（レベル・HP・MP など）と、回転できる外見を並べる。マニュアルは、装備前の差分表示には触れていない。 — 〔公〕[同上](https://ssl.level5.co.jp/game/ninokuni2/pc/manual/en/menu02.html)

**ブレイブリー系（装備の実効値）**
114. ジョブごとの装備適性 E〜S が、武器の物理攻撃と防具の物理防御を上下させる（同じ装備でもジョブによって実効値が違う）。 — 〔G〕[GamerGuides Bravely Default: Maximizing Equipment](https://gamerguides.com/bravely-default/guide/gameplay/character-customization/maximizing-equipment)（検索要約経由）
115. ブレイブリーセカンド: ステータス画面から見ると、ジョブと装備の影響を受けない素の値が括弧内に出る（実効値と素の値を並記）。 — 〔G〕[GamerGuides Bravely Second: Stats and Attributes](https://www.gamerguides.com/bravely-second/introduction/stats-and-attributes)（検索要約経由）

**ファイナルファンタジー（装備）**
116. FF シリーズの装備は、武器・防具・アクセサリの 3 分類が基本。FFVI と FFX-2 はアクセサリ枠が 2 つ。 — 〔W〕[Final Fantasy Wiki](https://finalfantasy.fandom.com/wiki/Final_Fantasy_stats)（検索要約経由。要約は「装備ページ」として引いており、正確なページは未確定）
117. FFIII（DS）の装備メニューの画面写真は、wiki にファイルとして収録されている（見ていない）。 — 〔W〕[FF Wiki: File:FFIIIDS Equipment Menu.png](https://finalfantasy.fandom.com/wiki/File:FFIIIDS_Equipment_Menu.png)
118. FFVII リメイク: 攻撃力などは「ちから」の能力値と装備で決まる（総和で表示）。 — 〔G〕[Game8 FF7R](https://game8.co/games/FF7-Remake/archives/281368)（検索要約経由）

**ドラゴンクエスト XI**
119. アクセサリは「+3」などの強化段階ごとに守備力の加算値が上がる（例: スライムピアスは守備 +2/3/4/5）。装備品の加算値はアイテム単位の固定値で示される。 — 〔W〕[Dragon Quest Wiki: List of accessories in DQ XI](https://dragon-quest.org/wiki/List_of_accessories_in_Dragon_Quest_XI)

**タクティクスオウガ（装備と速度の連動）**
120. 装備重量が WT（手番の遅れ）を左右する＝装備は防御の合計だけでなく、戦闘中の手番値にも効く。 — 〔W〕[Wikipedia: Tactics Ogre](https://www.wikipedia.org/wiki/Tactics_Ogre)（検索要約経由。例 60 と同じ出典）

**一般慣習（JRPG 以外の参照点。比較用）**
121. 装備比較で、上がる値を緑、下がる値を赤の矢印で示す慣習（Brighter Shores）。 — [Pro Game Guides](https://progameguides.com/brighter-shores/what-do-the-red-and-green-arrows-mean-in-brighter-shores/)
122. ディアブロ IV は上がる値を緑に光らせる。ウィッチャー 3 は数値を出さず緑/赤の上下矢印だけ、という証言もある。 — [GamePressure: Diablo 4 compare](https://www.gamepressure.com/diablo-iv/how-to-compare-items/z4109c7)、[Beamdog フォーラム](https://forums.beamdog.com/discussion/comment/808235)（検索要約経由）
123. 色と矢印は控えめに、切り替え可能に、という利用者の議論（増やしすぎると邪魔）。 — [Beamdog フォーラム](https://forums.beamdog.com/discussion/comment/808228)（検索要約経由）
124. 「選んだ能力値が上がる/下がる装備」に、所持品一覧の右上へ ＋/− を付ける小規模作品の例。 — [itch.io: Equipment Explained](https://cliffordius.itch.io/equipment-explained)（検索要約経由）
125. 候補をクリックすると装備後の能力値と使えるスキルが出て、「決定」を押すまで装備しない（仮適用によるプレビュー）。 — [Polka Fantasy 公式ガイド](https://polkafantasy.gitbook.io/official/jp/in-game-instructions/equipment)（検索要約経由）
126. 矢印は必ずしも増減ではない。モンハン Now の緑矢印は「強化できる」の意味（記号の多義性に注意）。 — [Monster Hunter Now コミュニティ](https://community.monsterhunternow.com/t/topic/90)（検索要約経由）
127. RPG ツクール MV/MZ 向けの装備画面プラグインには、能力値の表示に矢印記号を選ぶ設定がある（JRPG 系の制作ツールで、矢印比較が標準的な部品になっている傍証）。 — [itch.io: UI Custom Equip（aerosys）](https://aerosys.itch.io/ui-custom-equip)（検索要約経由）

### Inferences
- FE の変遷（例 93→96→101→104）は、「材料（攻撃・守備・攻速）を見せる」から「結果（ダメージ・追撃・戦闘後 HP・致死の×）を見せる」への一方向の流れ。ただし Echoes（例 102）は意図的に攻撃と守備に戻しており、算出結果か材料かは作品ごとの選択になっている。
- 「攻撃用の武器」と「防御側の値」を 1 枚に並べる場面は、JRPG では装備画面より**戦闘予測**（攻撃側と防御側の対照表）に多い。総防御の合計値は、FE では守備・魔防の生の値か、それを引いた後のダメージとして現れる。
- 装備の実効値が本人の条件で変わる場合（ブレイブリーの適性・例 114）、素の値を括弧で並べる（例 115）、装備の記号を本人の能力値の記号とそろえる（二ノ国 II・例 111）、といった「合計の内訳を読ませる」工夫がある。
- 装備が手番値にも効く例（タクティクスオウガの重量・例 60/120）があり、「装備」と「戦闘中に変わる値」は完全には分かれていない。

### Gaps
- **JRPG 個別作品の装備画面の差分プレビュー（色・矢印・数値の差分）の一次資料は得られなかった**。DQ XI、ペルソナ 5、FF 各作、世界樹の迷宮、ゼノブレイド、テイルズのどれでも、検索結果に該当記述が無かった。§2 の比較慣習（例 121〜127）は JRPG 以外の資料で、代わりにはならない。
- 両手持ち・盾（攻撃用と防御用の持ち手）を UI でどう描き分けるかは、二ノ国 II の枠構成（例 109）以外に資料が無い。
- FE の武器の三すくみの、予測画面での矢印表示（旧作の上下矢印）は、検索要約では確認できなかった（wiki 本文は三すくみの規則のみ）。
- スパロボの戦闘予測画面（命中率・ダメージ・反撃の並べ方）の画面構成そのものは、計算式の資料しか得られなかった。

---

## 3. 画面写真の確認状況と、各作品の視覚言語との整合

### Takeaway
画面写真を目で確かめることはできなかった（画像を描画できない＋一部サイトが 403）。ただ、写真付きで確認しに行ける先（LP Archive の画像名、FE Wiki の画像ファイル名、GAME Watch の画像ページ、FF Wiki の画像ファイル）は特定できた。視覚言語との整合では、P5（赤 1 色＋HP/MP だけ別の色）と XC1 DE（色の多さが散らかりとして批判された）が両極の参照点になる。

### Cited Findings
- 例 13〜17 のグランディアの IP ゲージは、LP Archive の該当ページにある `8-combat1.jpg`（戦闘画面全体）、`25-skillstars.jpg`（技選択で ACT へ進む）、`27-counter.jpg`、`28-cancel.jpg` で確かめられる（画像名は本文から。どの写真がゲージかの対応は本文からの推定）。 — [LP Archive: Grandia Update 07](https://lparchive.org/Grandia/Update%2007)
- FE 戦闘予測の各作品の画像ファイル名: `Ss_fe03_combat_forecast.png`、`Ss_fe05_combat_forecast.png`、`Ss_fe07_strategic/detailed_combat_forecast.png`、`Ss_fe13_advanced/simplified_combat_forecast.png`、`Ss_fe15_standard/simplified_combat_forecast.png`、`Ss_fe16_combat_forecast.jpg`、`Ss_fe17_unit_type_example_04.jpg` など。 — [Fire Emblem Wiki: Combat forecast](https://www.fireemblemwiki.org/wiki/Combat_forecast)
- タクティクスオウガ リボーンのシステム画面は、GAME Watch の画像ページ（19/25・23/25 など）にある。 — [GAME Watch 画像 26](https://game.watch.impress.co.jp/img/gmw/docs/1434/503/html/26.jpg.html)、[画像 30](https://game.watch.impress.co.jp/img/gmw/docs/1434/503/html/30.jpg.html)
- P5 は赤を主色にし、HP/MP 以外で二次色を避けた（例 36）＝数値ゲージだけが作品全体の色の規則の例外として、目立つように扱われている。 — [Siliconera](https://www.siliconera.com/what-makes-the-ui-and-menus-in-persona-games-so-good/)
- XC1 DE の HUD は、7 色のアーツ色分けと大量の通知で「散らかっている」と批判された（例 74・77）。 — [Kotaku](https://kotaku.com/how-to-decipher-xenoblade-chronicles-definitive-editio-1843709453)
- ペルソナ系の UI は、どの階層のメニューも作品の様式に従い、同ジャンルの他作より情報と色が多い、という評価。 — [Siliconera](https://www.siliconera.com/what-makes-the-ui-and-menus-in-persona-games-so-good/)
- Game UI Database（Edd Coates）は、5 万 5000 件超の画面写真・動画を、画面の種類や画風で絞り込める無料のデータベース。今回は個別の画面ページに到達していない。 — [Aftermath: Game UI Database](https://aftermath.site/game-ui-database.md)、[80.lv](https://80.lv/articles/game-ui-database-collecting-references-to-inspire-designers/)
- ゼノブレイド 3 は、回復の種類を**アイコンの外形**（丸/菱形）で、強化/弱体/構えを**多角形の角数と色**（五角形の青・赤、六角形の濃紺）で区別する（例 78・79）。色だけに頼らず、形にも意味を持たせている。 — [Xeno Series Wiki](http://www.xenoserieswiki.org/wiki/Combat_(XC3))
- ライザのアトリエ 3 は、量の種類ごとに色を固定している（HP＝赤〈敵〉/青〈味方〉、スタン＝橙、待ち時間＝黄の円）（例 85・86）。 — [コーエーテクモ公式マニュアル](https://www.koeitecmoamerica.com/manual/71cYx2DZ/en/6200.html)

### Inferences
- 作品の様式に合わせて部品の見た目を変えても、「手番＝帯」「行動数＝粒」「残量＝連続バー」という**形の役割分担**はほぼ保たれている。様式が強い P5 でも、HP/MP のゲージだけは色の規則を破ってまで、ゲージとして読めるようにしている。
- 状態の描き分けは、色だけでなく**外形・輪・点滅**を併用するのが主流（XC1 DE の輪、XC3 の多角形、SMT の点滅）。色だけで分けた XC1 DE は可読性で批判された。

### Gaps
- 画面写真をこの目で確かめた記録は 0 件。上記の画像は、次の調査者が開いて位置・色・大きさを確認する必要がある。
- Game UI Database と Interface In Game の、個別作品の画面ページへの直接アクセスは試せなかった（検索で個別ページが出なかった）。
- 日本語の UI 分析記事（ブログ・CEDEC 資料）は、P5 の CEDEC 講演の英語報告（Siliconera）以外は、装備画面・手番表示のどちらでも見つからなかった。
