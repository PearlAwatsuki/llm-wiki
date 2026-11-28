# 他VTTとオンラインシート（Foundry VTT 以外）における戦闘値・装備の見せ方

調査日: 2026-11-28。対象は Roll20 のシート集（公式 GitHub リポジトリのプレビュー画像）、Owlbear Rodeo の拡張、ココフォリア、ユドナリウム、キャラクター保管所、Profile DataBase（character-sheets.appspot.com）、Shard Tabletop、Let's Role、DiceCloud、D&D Beyond、Demiplane。

凡例:
- **［画像確認］** は、スクリーンショットやプレビュー画像を実際に開いて見たもの。**［文書のみ］** は、公式文書や記事の文章だけを根拠にしたもの。
- 各事例の「見立て」は、画面全体が何に見立てられているかと、その見立てから戦闘値・装備の部品がどう導かれているかを一言で書いたもの。これは画像を見たうえでの**調査者の解釈**であり、制作者が明言したものではない。
- 寸法などの細かい数値は測っていない（指示どおり）。
- Roll20 のプレビュー画像は `https://raw.githubusercontent.com/Roll20/roll20-character-sheets/master/<フォルダ>/<ファイル>` にある。フォルダとファイル名は各フォルダの `sheet.json` の `preview` 欄から取得した。

---

## 問い1: 戦闘中に変わる値（イニシアティブ・移動・行動数/AP・手番の状態）を、通貨や資源とどう区別して見せているか

### 要点
戦闘中に変わる値は、次のどれかの形で通貨・資源と**場所を分けて**置かれることがほとんどだった。(1) シート上部の「戦闘の帯」に寄せる、(2) 戦闘用のタブや戦闘トラッカーに分ける、(3) マップ上のトークンの吹き出し・バーに出す。通貨は所持品の欄の末尾か別パネルに置かれ、戦闘の帯に入ることはほぼない。手番の状態（いま誰の番か・何ラウンド目か）はシートではなく、トラッカー側の「行のハイライト」と「Round: n」表示で示すのが標準だった。

### 根拠となる事例（番号付き）

**Roll20 — 公式・コミュニティ製シート**

1. **D&D 5E Legacy（Roll20）**［画像確認］— [プレビュー](https://raw.githubusercontent.com/Roll20/roll20-character-sheets/master/DnD_5e/DnD_5e.png)。右上に黒い帯の見出し「Hit Points and Speed」があり、Current/Max/Temp HP/Speed が並ぶ。その下に「Initiative」（Bonus/Total と Initiative ロールボタン）と「Armour Class」（AC と、鎧なしの AC）が左右に並ぶ。数値の入った箱は薄緑（計算値）と白（入力値）で塗り分けられている。通貨は上部タブの「Inventory」に分けられ、戦闘の帯には入らない。見立て: 黒い帯で区切った**事務書類**。戦闘値は「帯の見出し＋値の箱」という書類の一区画として導かれている。
2. **D&D 5E Legacy — ヒットダイス表**［画像確認］— 同じプレビュー。右下に「Hit Dice」表があり、ダイスの種類ごとに Current/Max と「Use」ボタンが付く。消費される資源を「表の1行＋使用ボタン」で表しており、戦闘の帯（HP・速度）とは別の区画になっている。見立て: 帳簿。資源は「残量の欄と使用操作が一体になった行」として導かれている。
3. **D&D 5E Legacy — Active Bonuses/Penalties**［画像確認］— 同じプレビュー。左下に、近接攻撃・ダメージ・呪文 DC などへ全体修正を入れる白い入力箱が並ぶ。戦闘中の一時修正を、一か所にまとめた「修正の欄」として見せている。見立て: 書類の補記欄。
4. **Pathfinder Second Edition by Roll20 — Hit Points**［画像確認］— [プレビュー](https://raw.githubusercontent.com/Roll20/roll20-character-sheets/master/Pathfinder%20Second%20Edition%20by%20Roll20/preview.png)。右列の紺の見出しの下で、MAX を大きな丸、CURRENT と TEMPORARY を入力箱で示す。DYING と WOUNDED は小さな箱。全体は赤茶の地に紺の見出しで統一されている。見立て: 色を揃えた**冒険者の記録帳**。値の重みは「丸＝主値、箱＝付随値」で導かれている。
5. **PF2e by Roll20 — Speed と Perception/Initiative**［画像確認］— 同じプレビュー。左列に「SPEED」の帯（数値と FEET）があり、移動タイプのメモ欄が付く。右列の Perception ブロックには、イニシアティブに使う技能を選ぶドロップダウン（PERCEPTION/INITIATIVE）がある。イニシアティブを独立した数値として持たず、「どの技能で振るか」の選択として扱っている。見立て: 記録帳の各欄。
6. **PF2e by Roll20 — ヘッダの凡例**［画像確認］— 同じプレビュー。左上に、熟練度の段階（Untrained +0 など）と、行動の種類（Single Action/Two-Action/Reaction など）の凡例が常に表示されている。行動数をシート上の数値としては持たず、記号の凡例で表している。見立て: 記録帳の表紙裏の早見表。
7. **Cyberpunk RED（Roll20）— Roll initiative**［画像確認］— [プレビュー](https://raw.githubusercontent.com/Roll20/roll20-character-sheets/master/Cyberpunk%20Red/CyberpunkRed_preview.png)。左上のタイトル枠の中に「Roll initiative:」とダイスボタンだけが置かれ、イニシアティブ値の欄はない。MOVE は能力値の行（INT…EMP）に混ざっている。全体は赤い面に角を欠いた枠を並べたもの。見立て: 赤い**警告パネル**を並べた端末。戦闘開始の操作はタイトル直下のボタンとして導かれている。
8. **Cyberpunk RED — HP の帯**［画像確認］— 同じプレビュー。Starting HP/Seriously Wounded/Death Save/Current HP の4つの数値欄が横一列の赤い帯に並ぶ。通貨の欄はプレビューの範囲には見えない。見立て: 警告パネルの一枚。
9. **Shadowrun Sixth World — ヘッダのトグル**［画像確認］— [プレビュー](https://raw.githubusercontent.com/Roll20/roll20-character-sheets/master/Shadowrun%20Sixth%20World/preview.png)。名前の下に、「/W GM」「Wounds」「Modifiers」「Edge」「Wild Die」の紫のスライドスイッチが並ぶ。負傷修正を判定に含めるかどうかを、シート全体の状態スイッチとして見せている。見立て: **紫の端末の設定ランプ**。戦闘時の状態は「オン/オフのスイッチ」として導かれている。
10. **Shadowrun 6 — イニシアティブの複数系統**［画像確認］— 同じプレビュー。ATTRIBUTES の右列に Initiative/Matrix AR Init/Cold Sim Init/Hot Sim Init が並び、それぞれ「0 + 0 = 8 + 1d6」のように基本値と修正値、結果の式が一行で書かれている。Edge は黒い六角形の点（7個中2個が黒）。見立て: 端末の計算行。値は「入力＋修正＝結果」の式として導かれている。
11. **Shadowrun 6 — Condition Monitor**［画像確認］— 同じプレビュー。Physical と Stun の2つの格子（3列で、3マスごとに右端に −1, −2, −3）と、それぞれのリセットボタンがあり、下に Overflow の欄が付く。資源ではなく傷のマスとして見せている。見立て: 端末の**損傷表示盤**。
12. **Shadowrun 6 — Personal Data の通貨**［画像確認］— 同じプレビュー。所持金（¥記号、13560）は PERSONAL DATA の中で Reputation・Heat と並んでおり、右側の CORE COMBAT INFO とは別の区画になっている。見立て: 端末の**身分証の欄**。通貨は人物情報の一部として導かれている。
13. **Call of Cthulhu 7th Ed — Initiative と Move**［画像確認］— [プレビュー](https://raw.githubusercontent.com/Roll20/roll20-character-sheets/master/Call_of_Cthulhu_7th_Ed/coc_7th_ed.png)。中央の段に、Damage Bonus（ドロップダウン）・Build・Initiative (Fixed)・Initiative (Rolled) の小さな黒見出しの箱が並ぶ。Move rate は能力値の格子の右下にある。全体は灰色地に黒見出しの区画。見立て: **探索者の調書**。戦闘値は調書の小さな一区画。
14. **CoC 7th — Cash and Assets**［画像確認］— 同じプレビュー。右半分の2ページ目で、Gear and Possessions の隣に「Cash and Assets」（Spending Level/Cash/Assets）が独立した区画として置かれている。Combat の区画とは見出しの段が異なる。見立て: 調書の財産欄。
15. **CoC 7th — HP/MP/Luck/Sanity**［画像確認］— 同じプレビュー。左上で、Hit Points と Magic Points が「current / 10」の形、Luck は1欄、Sanity は current/99/start の形。Dying と HP Temporary はチェックボックス。資源と状態（Dying）が同じ区画にある。
16. **Savage Worlds（Official）— Pace/Parry/Toughness**［画像確認］— [プレビュー](https://raw.githubusercontent.com/Roll20/roll20-character-sheets/master/Official%20Savage%20Worlds/OfficialSavageWorldsCharacterSheet.jpg)。名前の下に、手描き風の赤い丸で囲んだ数値が3つ並ぶ（Pace 5・Parry 8・Toughness「10 (3)」）。Toughness の括弧内は鎧の分。見立て: 赤ペンで**丸をつけた紙のシート**。戦闘値は「赤丸で囲まれた数字」として導かれている。
17. **Savage Worlds — Wounds/Fatigue/状態アイコン**［画像確認］— 同じプレビュー。右上に Distracted・Vulnerable・Stunned のトランプ風アイコン、Wounds「0 ‖ 3」、Shaken（警告三角）、Fatigue「0 ‖ 2」、Unshake/Soak のロールボタンがある。状態はアイコン、負傷は「現在 ‖ 上限」の小さな対で示している。見立て: 紙のシートに貼ったシール。
18. **Savage Worlds — Gear の Money**［画像確認］— 同じプレビュー。中央の Gear 見出しの下の先頭行に「Money 695」があり、その下に Item/Qty/Wt/Carried の表と、Total Gear Weight Carried が続く。通貨は所持品の先頭行という扱い。見立て: 紙のシートの所持品欄。
19. **Alien RPG — Stress/Health のマス**［画像確認］— [プレビュー](https://raw.githubusercontent.com/Roll20/roll20-character-sheets/master/Alien%20Roleplaying%20Game/Alien-Roleplaying-Game.png)。左上で、STRESS LEVEL が 1〜10 のマスの行（埋まった分は黄色）、HEALTH も同じ形（埋まった分は赤）、RADIATION は 2行×5マスの格子（埋まった分は緑）。全体は黒地に薄緑のパネルと等幅フォント。見立て: **ウェイランド・ユタニ社の船内端末**。資源は「点灯するマスの列」として導かれている。
20. **Alien RPG — INITIATIVE: CARD / DICE**［画像確認］— 同じプレビュー。中央上の ROLL BUTTONS に「INITIATIVE: CARD」「INITIATIVE: DICE」の2ボタンがあり、PANIC・STRESS DICE と並ぶ。イニシアティブは値ではなく、引く操作。見立て: 端末の操作ボタン群。
21. **Alien RPG — Consumables**［画像確認］— 同じプレビュー。左下の CONSUMABLES に、AIR/FOOD/POWER/WATER の4つのラベルボタンと白い丸の数値が並ぶ。戦闘の資源（Health）とは別の区画で、補給品として見せている。見立て: 端末の補給残量計。
22. **Mothership（Official）— Stress/Resolve/Health**［画像確認］— [プレビュー](https://raw.githubusercontent.com/Roll20/roll20-character-sheets/master/Mothership%20Official/mothership.png)。上段に STRESS と RESOLVE の黒縁の丸（下に「STARTS AT 2」「STARTS AT 0」の黒い札）があり、HEALTH は「106 MAX ｜ 106 CURRENT」の横長のカプセル。全体は白黒で太い角丸。見立て: 白黒の**ゾーン式の作業票**。値は丸とカプセルの形の違いで種類が分けられている。
23. **LANCER — Structure/Core Stress/Overcharge**［画像確認］— [プレビュー](https://raw.githubusercontent.com/Roll20/roll20-character-sheets/master/LANCER%20RPG/LANCER.png)。STRUCTURE は 4・3・2・1・CRIT の緑のセル、CORE STRESS は 0〜3・BREACH（0 だけ緑、他は灰）、OVERCHARGE は 1・d3・d6・d6+3 の橙のセルで、横に区切られたトラックになっている。見立て: メックの**計器盤**。耐久は「区切られたトラックのどこまで点灯しているか」として導かれている。
24. **LANCER — HP/HEAT/REPAIRS**［画像確認］— 同じプレビュー。トラックの下に、HP・HEAT・REPAIRS が「現在 / 最大（太枠）＋ BONUS」の形で並ぶ。熱（戦闘中に増える）と修理（資源）が同じ形をしている。
25. **LANCER — Accuracy/Difficulty の上部バー**［画像確認］— 同じプレビュー。最上段に ACCURACY（薄赤）・DIFFICULTY・NONE のボタンと数値欄があり、次の判定の修正を一時的な状態として持つ。見立て: 計器盤のモード切替。
26. **DoubleCross 3rd（Roll20、韓国語）— 行動値・移動**［画像確認］— [プレビュー](https://raw.githubusercontent.com/Roll20/roll20-character-sheets/master/DoubleCross3rd/DoubleCross3rd.png)。右上に黒い札「HP」と「0 / 0 + 0 = 0」の式があり、その下に 행동치（行動値）・전투이동（戦闘移動）・전력이동（全力移動）の黒い見出しの3列。全体は白地の斜めに切った黒い帯で、DX3 のロゴの意匠に合わせている。見立て: **ルールブックの紙面**。戦闘値は黒帯の見出しの小さな表として導かれている。
27. **DoubleCross 3rd（Roll20）— 侵蝕率**［画像確認］— 同じプレビュー。左の黒い矢印札「침식치」（侵蝕率）の右に「0 + 0 = 0 / 200」の大きな数字と細いバーがあり、EA/コア/起源種の選択がある。戦闘中に上がり続ける値を、HP とは別の太い帯として見せている。
28. **Mongoose Traveller 2e — 設定バーと Combat タブ**［画像確認］— [プレビュー](https://raw.githubusercontent.com/Roll20/roll20-character-sheets/master/Mongoose%20Traveller%202e%20Official/Official%20Mongoose%20Publishing%20Traveller%202nd%20Edition.png)。上部の Settings に「Initiative Effect」「Wounds」「Show Current Characteristic Values」のチェックがあり、Roll Type（Boon/Normal/Bane）を黒く反転するボタンで選ぶ。下段のタブは Prime/Skills/Inventory/Combat/Psionics/Notes で、Movement（6 m）は Prime タブにある。見立て: 角を斜めに切った橙の枠の**船内端末**。戦闘は専用タブに分離されている。
29. **Forbidden Lands — Coins 表**［画像確認］— [プレビュー](https://raw.githubusercontent.com/Roll20/roll20-character-sheets/master/Forbidden_Lands/Forbidden_Lands.jpg)。下段中央の COINS 表は、Gold/Silver/Copper の列と、Carried/Mount/Cart/Other/Total の行の格子。通貨を「置き場所ごと」に分けている。見立て: 羊皮紙と飾り罫の**冒険者の手帳**。通貨は帳簿の表として導かれている。
30. **Forbidden Lands — Consumables（資源のダイス）**［画像確認］— 同じプレビュー。右の CONSUMABLES に Food/Water/Arrows/Torches の絵入りボタンがあり、量を d6/d10/d12 の「資源ダイス」で表し、Carr チェックと Wt が付く。資源を数値でなくダイスの大きさとして見せている。
31. **Forbidden Lands — Willpower**［画像確認］— 同じプレビュー。WILLPOWER は丸い点の列（✕＝使用済み）と「= 4」の合計。点の列という形で資源を見せている。
32. **Starfinder by Roll20 — Initiative と Health**［画像確認］— [プレビュー](https://raw.githubusercontent.com/Roll20/roll20-character-sheets/master/Starfinder%20by%20Roll20/StarfinderOfficialPreview.PNG)。中央の青い斜めのタブ「INITIATIVE」の右に「2 = DEX」。HEALTH は TEMPORARY HIT POINTS/STAMINA POINTS/HIT POINTS/RESOLVE POINTS の列と、TOTAL/CURRENT の2行の表。見立て: 青い斜めのタブの**宇宙船コンソール**。
33. **Starfinder by Roll20 — Equipment の中の通貨**［画像確認］— 同じプレビュー。EQUIPMENT タブの上部に、CARRIED/ENCUMBER/OVER（重量）と CREDITS/WEALTH/UPBs（通貨）が太枠の箱2段で並び、その下が品目の表。通貨は装備パネルの頭に置かれている。
34. **Starfinder HUD**［画像確認］— [プレビュー](https://raw.githubusercontent.com/Roll20/roll20-character-sheets/master/Starfinder%20HUD/starfinderhudpreview.png)。上の公式シートと同じ項目を、黒地・青い発光の縁・ネオン文字にしたもの。HEALTH は SP/HP/RP/TMP を「現在 / 最大」で縦に並べる。見立て: 完全な**HUD（ヘッドアップディスプレイ）**。同じデータでも見立てだけで外観が全く変わる例。
35. **Warhammer Fantasy Roleplay 4e（Official）— Movement**［画像確認］— [プレビュー](https://raw.githubusercontent.com/Roll20/roll20-character-sheets/master/Warhammer%20Fantasy%20Roleplay%204e%20Official/preview.png)。中段の MOVEMENT 区画に Movement 4・Walk 8・Run 16 の表。隣は RESILIENCE（Resilience/Resolve/Motivation）、FATE（Fate/Fortune）、EXPERIENCE（Current/Spent/Total）。上部のタブは MAIN/CAREERS/COMBAT/SPELLS で、戦闘は専用タブにある。見立て: 鉄の飾り枠の**羊皮紙の公文書**。
36. **GURPS — Speed/Move/Dodge と Encumbrance**［画像確認］— [プレビュー](https://raw.githubusercontent.com/Roll20/roll20-character-sheets/master/GURPS/gurps.png)。左列の下に Speed（時計アイコンでイニシアティブ）・Move・Enhncd・Dodge。中央の下に ENCUMBRANCE 行（LOAD/MOVE/ENH MOVE/AIR/WATER/DODGE）と「Current (0)」の灰色のセル。移動と回避が荷重で変わることを、表の1行として見せている。見立て: **表計算ソフト**。
37. **Genesys — Wounds/Strain/Defense/Encum の配管図**［画像確認］— [プレビュー](https://raw.githubusercontent.com/Roll20/roll20-character-sheets/master/Genesys-RPG/Preview.png)。Stats の区画で、Wounds・Strain・Soak・Defense・Encum の赤い札（Threshold/Current の対）を、太い灰色の配管のような線でつないでいる。Defense は Range/Melee の2値。見立て: 機械の**配管図・制御盤**。値どうしの関係が「線でつながった札」として導かれている。
38. **Genesys — Story Point Pool**［画像確認］— 同じプレビュー。Players と GM の2つの札と、「← Use Player Story Point」ボタンがある。卓全体で共有する資源を、キャラクターの値とは別の段に置いている。
39. **Fallout 2d20 — Combat の帯**［画像確認］— [プレビュー](https://raw.githubusercontent.com/Roll20/roll20-character-sheets/master/Fallout%202d20/sheet.png)。黄色い見出し「COMBAT」の下に、MELEE・DEFENSE・INITIATIVE の黒い帯があり、それぞれ「0 + 1 = 1」の式の形。HEALTH POINTS は MAXIMUM/CURRENT/RADIATION。S.P.E.C.I.A.L. は色付きの台形の札。見立て: Vault-Tec の**パステル調の取扱説明書**。
40. **Dragonbane — Willpower/Hit Points**［画像確認］— [プレビュー](https://raw.githubusercontent.com/Roll20/roll20-character-sheets/master/dragonbane/dragonbane.jpg)。右下に、緑の金属板「WILLPOWER POINTS」と赤い金属板「HIT POINTS」があり、どちらも「6/10」の数字の札と、点灯/消灯の丸い点（10個）。その下に DEATH ROLLS の◇（成功3・失敗3）。左側には GOLD/SILVER/COPPER の緑の飾り札。見立て: 竜の装飾の**金属と羊皮紙の工芸品**。資源は「金属板に埋め込んだ宝石の点」として導かれている。
41. **Dragonbane — Movement/Damage Bonus**［画像確認］— 同じプレビュー。能力値の竜の装飾の下に、DAMAGE BON. STR/AGL と MOVEMENT の緑の札（値の窓付き）、さらに ROUND REST/STRETCH REST の◇チェック。休息の使用状態を小さなチェックで見せている。
42. **Log Horizon TRPG — HP のハート**［画像確認］— [プレビュー](https://raw.githubusercontent.com/Roll20/roll20-character-sheets/master/Log%20Horizon%20TRPG/LHpreview.png)。大きなハート型の中に「60 / 60」、下に Barrier と Temp の小さな値。隣に Hate（炎の形）・Fatigue・Fate Points 4/4・Speed 2 Sq. の角丸の箱。見立て: **ゲームの UI（MMO の画面）**。値の種類はアイコンの形（ハート・炎）として導かれている。
43. **Log Horizon — 戦闘の状態チェック**［画像確認］— 同じプレビュー。Regen/Decay/Cancel/Pursuit の小さな入力欄と、Dazed/Staggered/Rigor/Afflicted/Confused/Overconfident のチェックボックスが2列に並ぶ。
44. **Shinobigami（Roll20、韓国語）— 場面の種類の切替**［画像確認］— [プレビュー](https://raw.githubusercontent.com/Roll20/roll20-character-sheets/master/Shinobigami/shinobigami.png)。忍法リストの上に「장면（場面）」の行があり、「드라마 장면（ドラマシーン）」が赤く反転し、「전투 중（戦闘中）」と並ぶ。その右にプロット値 0〜7 の箱、戦場（平地・水中など）の選択がある。**戦闘中かどうかをシート上の2択スイッチとして見せる**珍しい例。見立て: 黒と赤の**忍者の巻物・帳面**。
45. **Shinobigami — 生命力と状態異常**［画像確認］— 同じプレビュー。右上の黒い面に「생명력 5 / 6」と赤い四角6つ（5つが点灯、1つが消灯）。状態異常（故障・麻痺・重傷…）は、灰色の札が「마비 1」のように赤く反転して数値を持つ。
46. **D&D 4E — Initiative・Movement・Action Points**［画像確認］— [プレビュー](https://raw.githubusercontent.com/Roll20/roll20-character-sheets/master/D%26D_4E/D%26D_4E.png)。黒い帯の見出しが続く書式で、Initiative は「Score | Dex + 1/2 | Feat | Item | Misc」の行、Movement（Speed）は「Score | Base | Armor | Item | Misc」の行、Action Points は1欄。どの値も「合計＝内訳の加算」の横の行で見せている。見立て: **帳票（集計表）**。
47. **Cypher System / Numenera / The Strange — Pool と Damage Track**［画像確認］— [プレビュー](https://raw.githubusercontent.com/Roll20/roll20-character-sheets/master/Cypher%20Systems%20Official/cypher_systems_by_roll20.jpg)。MIGHT/SPEED/INTELLECT の上に、大きな数字の CURRENT、下に POOL と EDGE。DAMAGE TRACK は HALE/IMPAIRED/DEBILITATED/DEAD のラジオボタン。RECOVERY は丸い大きな数字と 1 ACTION/10 MINS/1 HOUR/10 HOURS のチェック。資源（Pool）は戦闘中に直接減るので、能力値そのものが資源の形をしている。見立て: ゲームごとに別の装丁を被せた**同一の書式**（Cypher は黒と赤、Numenera は茶色、Strange は青）。
48. **Cypher — Money**［画像確認］— 同じプレビュー。所持金（MONEY「5 shins」）は EQUIPMENT 区画の中で ARMOR SPEED COST の横に置かれ、Pool とは別の区画にある。
49. **Pathfinder by Roll20（1e）— Init と Speed**［画像確認］— [プレビュー](https://raw.githubusercontent.com/Roll20/roll20-character-sheets/master/Pathfinder%20by%20Roll20/Pathfinder%20Official.png)。黒い札「INIT」の横に Total/Temp の箱。下段の SPEED は Land/Temp/Run/Swim/Climb/Fly/Other が横に並ぶ。どの値にも「Temp」欄が付き、一時修正を常に並べて見せている。見立て: 黒い札と白い箱の**ルールブック付属の紙シート**。
50. **Blades in the Dark — Stress/Coin/Stash**［画像確認］— [プレビュー](https://raw.githubusercontent.com/Roll20/roll20-character-sheets/master/Blades%20in%20the%20Dark/blades.png)。STRESS はタブ状のマスの横の列、COIN は4マス、STASH は黒い四角の格子で、資源はすべて「塗るマス」。HARM は 3/2/1 段の表で、右に「−1D」「LESS EFFECT」などの効果がつく。見立て: **新聞の紙面のような活版の書式**。
51. **BattleTech: A Time of War — タブでの分離**［画像確認］— [プレビュー](https://raw.githubusercontent.com/Roll20/roll20-character-sheets/master/BattleTech-A-Time-of-War/battletech.png)。タブは Personal Data/Combat Data/Skills/Inventory。通貨（C-Bills）は Personal Data タブにあり、戦闘データとはタブで切り離されている。見立て: 灰色の札を並べた**人事書類**。

**Owlbear Rodeo の拡張（シートの外で戦闘の状態を扱う例）**

52. **Initiative Tracker（Owlbear 公式）**［画像確認］— [拡張ページ](https://extensions.owlbear.rodeo/initiative-tracker)、[画像](https://raw.githubusercontent.com/owlbear-rodeo/initiative-tracker/main/docs/header.jpg)。左上の半透明の暗いパネルに「Initiative」と次の番へ進むボタン。名前と値の行が並び、今の手番の行（Ranger 5）が薄紫にハイライトされる。見立て: マップに浮かぶ**半透明のゲーム内オーバーレイ**。手番の状態は「行のハイライト」で導かれている。
53. **SIT（Simple Initiative Tracker）**［画像確認］— [拡張ページ](https://extensions.owlbear.rodeo/sit)、[画像](https://raw.githubusercontent.com/manuelpoell/sit/main/screenshots/display_initiative.png)。パネルの見出しが「Round 1」で、☰ と ▶ のボタンが付く。先頭行（Fighter 18）が明るい灰色にハイライトされる。ラウンド数を見出しとして見せている。
54. **Clash!**［画像確認］— [拡張ページ](https://extensions.owlbear.rodeo/clash)、[画像](https://battle-system.com/owlbear/clash-docs/clash-main-preview.png)。表の列見出しはアイコンで、イニシアティブ・ダイス・NAME・HP（心電図のアイコン）・AC（盾のアイコン）・高度（山のアイコン）・効果（きらめき）・情報。HP は「112 / 112」の2つの箱。下に「Previous ｜ Round: 1 ｜ Next」と Show Log/Settings。現在の行は紫に塗られる。トークンの下に5分割の HP バーと % が出る。HP が 50% 前後で名前が黄色、25% 前後で赤になる（文書による）。見立て: 紫を基調にした**戦術パネル**。
55. **Battle Board**［画像確認］— [拡張ページ](https://extensions.owlbear.rodeo/battle-board)、[画像](https://battle-board.missinglinkdev.com/screenshots/initiative-order.png)。INIT/NAME/AC/HP/TP の表。INIT は入力箱で、隠れたキャラは目に斜線のアイコン。下に赤い「■ END」ボタンと「‹ Round: 2 ›」。戦闘の開始・終了を赤いボタンで見せている。
56. **Chivalry & Sorcery 5e Action Points Tracker**［画像確認］— [拡張ページ](https://extensions.owlbear.rodeo/cs5-ap-tracker)、[画像](https://raw.githubusercontent.com/pumbers/owlbear-cs5-ap-tracker/main/static/screenshot_popover.webp)。「Action Points」パネルで、AP（現在）/Name/BAP（基本 AP）/Mod（アイコン）/Held（拳のアイコン）の列。**AP を手番順の値として、そのまま並べ替えの鍵にしている**。見立て: 素っ気ない一覧表。
57. **Stat Bubbles for D&D**［画像確認］— [拡張ページ](https://extensions.owlbear.rodeo/bubble-tracker)、[画像](https://github.com/SeamusFinlayson/Bubbles-for-Owlbear-Rodeo/assets/77430559/6e2bcd42-d59e-4482-8fc9-c514bfd3a1c5)。トークンの下に赤い HP バー（「44/71」）、右下に青い丸（AC）、その左に緑の丸（一時 HP、値が 0 より大きいときだけ出る）。見立て: トークンに貼る**ゲームの体力バー**。
58. **Owl Trackers**［画像確認］— [拡張ページ](https://extensions.owlbear.rodeo/owl-trackers)、[画像](https://github.com/user-attachments/assets/03a5a0db-0ba1-4a8a-acf1-4fdae8e572aa)。右クリックメニューの中で、Health「5 / 27」（赤いカプセル）、Energy「5 / 6」（青緑）、Fear「− 2 +」（赤紫、増減ボタン付き）、Defence「5」（緑の丸）。トークン上には同じ色の丸とバーが出る。値の種類を色だけで区別している。
59. **Daggerheart Stats Tracker**［画像確認］— [拡張ページ](https://extensions.owlbear.rodeo/daggerheart-stats-tracker)、[画像](https://raw.githubusercontent.com/arrowedisgaming/Daggerheart-Stats-Tracker-for-OBR/main/docs/images/PCs-hero.png)。トークンの上に、ハート・稲妻・盾・星のアイコンを載せた暗い丸が4つ並び、数値が入る。1体では稲妻の値に赤い斜線が引かれている（意味は文書で確認できなかった）。見立て: 頭上に浮かぶ**ゲームのステータスアイコン**。
60. **Game Master's Grimoire**［画像確認］— [拡張ページ](https://extensions.owlbear.rodeo/hp-tracker)、[画像](https://raw.githubusercontent.com/kamejosh/owlbear-hp-tracker/master/docs/GameMastersGrimoire.png)。PC と Enemy のグループごとに、ハート（HP 現在/最大）、盾（AC）、交差した剣（イニシアティブとボーナス）、炎のアイコンの short/long（休息）が並ぶ。上部に Back・ラウンド数の赤い「1」・Next・Stop battle。マップでは、トークンの右に盾の形の AC 札、下に「27/27」の HP バー（一時 HP は青いバーと括弧の数値）。見立て: 魔導書の名を持つ**表計算の管理画面**。

**国内サービス**

61. **ココフォリア — 盤面キャラクター一覧**［画像確認］— [文書](https://docs.ccfolia.com/setup/show-screen.md)、[画像](https://2319285159-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F-M9lYsmTykUgy7jyYWCy%2Fuploads%2FS0febsrUm0vZo63xzr8t%2F01_setup_06_roomfunction_modify.png?alt=media&token=0fb333b9-54f5-4947-b36e-aac54e75606f)。画面左上に、立ち絵のアイコン、左上に丸いバッジ（数値「10」。並び順の値と思われるが文書では未確認）、その右に「HP 10/10」の白いゲージと「MP 0」の灰色のゲージ。見立て: ゲーム画面の**パーティー表示**。
62. **ココフォリア — ステータスとパラメータの区別**［文書のみ］— [文書](https://docs.ccfolia.com/pl-tutorial/character-edit/status-setting.md)。最大値を持って増減する「ステータス」（HP/MP など）と、ほぼ変わらない「パラメータ」（POW/CON など）を分ける。盤面の一覧に出るのはステータスで、最大8つまで。現在値が最大値の 80% を下回ると数値が赤くなり、白いゲージをドラッグして現在値を変えられる。複数の駒は「イニシアティブ」の高い順に上から並び、同値の順序はランダム。**戦闘中に変わる値をゲージとして目立たせ、変わらない値は隠す**という区別。
63. **ユドナリウム — インベントリ**［画像確認］— [README](https://github.com/TK11235/udonarium)、[画像](https://github.com/TK11235/udonarium/raw/master/docs/images/ss.jpg)。右の「インベントリ」窓で、並び順の鍵（敏捷度・降順）と表示項目（HP MP 敏捷度 生命力 精神力）を指定でき、各キャラクターの行に HP/MP のスライダーと数値が並ぶ。行動順を、専用のトラッカーではなく「並び替えの鍵になる値」で実現している。見立て: 木の卓と羊皮紙の窓の**卓上ゲームの盤**。

**その他の VTT**

64. **Shard Tabletop — 上部の帯**［画像確認］— [画像](https://images.squarespace-cdn.com/content/v1/5e3843beb37a0716cf512998/1626825105279-LFKUQP51BUDSZWSTWREJ/player+%28desktop%29.png)、[サイト](https://www.shardtabletop.com/)。名前の下に縦線で区切られた横一列の帯があり、AC 14・Initiative「19 (+3)」（ダイスのアイコン付き）・Hit Dice・Hit Points「9 / 9」・Temp HP・Rest（寝台のアイコン）が並ぶ。現在のイニシアティブ値と修正値が併記されている。見立て: クリーム色の**紙の本の一頁**（セリフ体の見出し）。
65. **Shard Tabletop — マップ上の手番**［画像確認］— 同じ画像。トークンの名前の前に「(3)」「(5)」の順番が付き、手番のトークンは黄色の四角い枠で囲まれる。名前は黄色の文字。手番の状態はマップ側で見せている。
66. **Let's Role — Turn order パネル**［画像確認］— [サイト](https://lets-role.com/)（トップページの画面例）。右上に「Turn order」のパネルがあり、名前と値（Meleveur 12 など）が並ぶ。選んだトークンの上に、武器名（GREATSWORD）と値「16」の小さな札が出る。見立て: 木のテーブルを見下ろす**酒場の卓**。

### 推論
- 通貨は、ほぼすべての例で (a) 所持品の表の先頭か末尾（18・33・48）、(b) 人物情報の欄（12・51）、(c) 独立した財産の区画（14・29）のどれかに置かれ、戦闘の帯に置かれた例はなかった。
- 戦闘中に変わる資源を「マス・点の列」で表すシート（19・31・40・45・50）は、通貨を必ず数値の欄にしていた。形の違いが、そのまま「戦闘で減るもの」と「財産」の区別になっている。
- 手番の状態（誰の番か・何ラウンド目か）をシートに持つ例はわずかだった（Shinobigami の場面の切替＝44 くらい）。大半はトラッカーの行のハイライトと「Round: n」で表している（52〜56・60）。
- イニシアティブを「値の欄」でなく「振る・引くボタン」だけで持つシート（7・20）や、選んだ技能で振るシート（5）もある。値を持つか操作を持つかは、ルールでイニシアティブが固定値か振るものかで分かれている。

### 未解決
- D&D Beyond・Pathbuilder 2e・Demiplane・Fight Club 5e・Hero Lab Online・Alchemy・TaleSpire・Astral・Quoridorn・どどんとふ・TRPGスタジオ・いあきゃらは、ログインが必要だったり 403 で取得できなかったりして、戦闘の帯の画像を確認できなかった（Hero Lab Online はログイン画面だけ、Alchemy はトップのイメージ画像だけ、いあきゃらはトップページだけを確認）。
- ココフォリアのアイコンの左上の数値バッジが何を表すかは、文書では確認できなかった。

---

## 問い2: 装備中の武器（攻撃・受け）と、防御・装甲の合計をどう見せているか（「装備中」の見せ方を含む）

### 要点
装備中かどうかは、(1) 行の左端のチェック/アイコン（Worn・Carried・装備）、(2) 部位ごとの固定の枠（右手/左手/頭/胴…）、(3) 「装備中のものだけが合計や行動一覧に出る」という暗黙の扱い、の3通りで示されていた。防御の合計は「合計＝基本＋鎧＋盾＋…」の横の式（Starfinder・D&D 4E・PF2e）か、表の最下行の「合計」行（キャラクター保管所・Profile DataBase）で示すのが標準。武器は「名前＋命中＋ダメージ」の行が基本で、弾数・射撃モードなど戦闘中に変わるものは武器の行の中に入れる。

### 根拠となる事例（番号付き）

**Roll20**

67. **PF2e by Roll20 — Armor Class の式**［画像確認］— [プレビュー](https://raw.githubusercontent.com/Roll20/roll20-character-sheets/master/Pathfinder%20Second%20Edition%20by%20Roll20/preview.png)。紺の見出しの下に、大きな丸「AC 10」＝「DC BASE 10」＋ MOD・CAP・PROF・ITEM・TEMP の小さな箱。合計を丸、内訳を箱の列で見せる。見立て: 記録帳の計算欄。
68. **PF2e by Roll20 — Shield の行**［画像確認］— 同じプレビュー。AC の真下に「Shield 10」の丸と、BONUS・TEMP・HARDNESS・BT・HP「6 / MAX 6」の箱。盾を、耐久力を持つ独立した物として AC の直下に置いている。上げているかどうかのトグルは画像では確認できなかった。
69. **PF2e by Roll20 — Melee/Ranged Strikes**［画像確認］— 同じプレビュー。左列の「MELEE STRIKES」「RANGED STRIKES」の見出しの下に、紺の地の武器名（「+2 GREATSWORD OF FIRE」）、その下に ATK「+11 (VERSATILE P)」と DAMAGE「1D12+7 S PLUS…」の札。左下に＋（追加）、右下に鍵（編集の固定）。
70. **D&D 5E Legacy — Weapons タブ**［画像確認］— 同じく DnD_5e のプレビュー。上部のボタン列に「Weapons」と「Inventory」が別々のタブとして並ぶ（中身はプレビューには写っていない）。AC は「AC」と「AC (no armour)」の2値で、鎧を脱いだときの値を並べている。
71. **Cyberpunk RED — Armor**［画像確認］— [プレビュー](https://raw.githubusercontent.com/Roll20/roll20-character-sheets/master/Cyberpunk%20Red/CyberpunkRed_preview.png)。赤い角欠けパネル「Armor」に、防具名（Heavy Armorjack）と Head: 15・Body: 15 の2部位の SP、「+Add」と「Modify」。部位ごとの装甲を、名前の下の2つの数値として見せる。
72. **Cyberpunk RED — Weapons**［画像確認］— 同じプレビュー。「Weapons」パネルに、Name と Damage（5d6）＋ダイスボタンの組が縦に繰り返される（Assault Rifle/CyberArm/Knife）。命中の欄はなく、武器はダメージのロールの起点。
73. **Shadowrun 6 — Core Combat Info**［画像確認］— [プレビュー](https://raw.githubusercontent.com/Roll20/roll20-character-sheets/master/Shadowrun%20Sixth%20World/preview.png)。紫の見出し「CORE COMBAT INFO」に、DR 8（防御値）・Defense・Soak Damage・Direct/Indirect Magic Defense のボタン、Resists（Chem/Cold/Elec/Fire のアイコン付き数値）。防御を「振るボタン」の集まりとして見せている。
74. **Shadowrun 6 — Primary Ranged Weapon の行**［画像確認］— 同じプレビュー。Primary Ranged Weapon（Ares Predator VI）の行に、Pool 8・Dam 3P・攻撃値 C/N/M/F/E（距離帯ごと）、射撃モードのドロップダウン（Single Shot (SS)）、◀ ▶ と銃のアイコン「x1」、残弾「15 / 15」、リロードのボタン。**戦闘中に変わる弾数と射撃モードを、装備中の武器の行に埋め込んでいる**。見立て: 端末の火器管制の欄。
75. **Shadowrun 6 — Primary Melee Weapon**［画像確認］— 同じプレビュー。Primary Melee Weapon（Unarmed）の行に Pool/Dam（1S）/C。「Primary」という語で、いま手にしている武器を1つだけ戦闘情報に引き上げている。
76. **Call of Cthulhu 7th — Combat 区画**［画像確認］— [プレビュー](https://raw.githubusercontent.com/Roll20/roll20-character-sheets/master/Call_of_Cthulhu_7th_Ed/coc_7th_ed.png)。2ページ目の「Combat」に、武器の種類のタブ（Hand-to-Hand・Handguns・Rifles・Shotgun・Automatic・Explosives/Heavy・Miscellaneous）、Unarmed の行（Fighting(Brawl)、1d3 +db）、Weapon/Skill（ドロップダウン）/Damage/Range/Uses/Ammo（Curr＋チェック＋Max）/Malf の表。弾数の現在値と最大値を武器の行に持つ。
77. **Savage Worlds — Weapons 表の Carried**［画像確認］— [プレビュー](https://raw.githubusercontent.com/Roll20/roll20-character-sheets/master/Official%20Savage%20Worlds/OfficialSavageWorldsCharacterSheet.jpg)。Weapon/Range/Damage/AP/ROF/Shots「0 of 0」/Wt/Carried（黒丸のチェック）の表。各行の左に「Damage」のロールボタン、下に注記の行。最下行に「Total Weapon Weight Carried」。
78. **Savage Worlds — Armor 表の Worn と Carried**［画像確認］— 同じプレビュー。Armor 表は左端に「Worn」、右端に「Carried」の2つのチェックを持つ（Chain Hood or Helm・Chain Shirt）。列は Min. Str./Area Protected（Head・Torso+Arms）/Protection/Stacks/Weight。**着ている／持っているの2つの状態を、行の両端で区別している**。合計の防御は Toughness の括弧（16 の「10 (3)」）に反映される。
79. **Alien RPG — Weapons と Armor**［画像確認］— [プレビュー](https://raw.githubusercontent.com/Roll20/roll20-character-sheets/master/Alien%20Roleplaying%20Game/Alien-Roleplaying-Game.png)。WEAPONS パネルに I〜VI の切替の札、武器名（Armat M41A Pulse Rifle）、ATTACK ボタン、Bonus/Damage/Range（Long）、CC/RC（近接/射撃）の切替、特性の注記。ARMOR と ENCUMBRANCE は能力値の円の下の白い丸。武器の切替札で「いま構えている武器」を選ばせている。
80. **Mothership — Armor の札**［画像確認］— [プレビュー](https://raw.githubusercontent.com/Roll20/roll20-character-sheets/master/Mothership%20Official/mothership.png)。右側の黒い縦長カプセルの中に SANITY/FEAR/BODY/ARMOR が積まれ、ARMOR 40 も「セーブ値」と同じ白い四角の数字で示される。装甲を防具の表でなく、セーブの1つとして見せる。
81. **LANCER — 武器カードとマウント**［画像確認］— [プレビュー](https://raw.githubusercontent.com/Roll20/roll20-character-sheets/master/LANCER%20RPG/LANCER.png)。中段に MOUNT 1〜3（AUXILIARY/FLEXIBLE）、下段に角丸の枠の WEAPON カード（名前・TYPE「Aux CQB」・RANGE・DMG「0 FLAT + 2 ERG」・TAGS・NOTE）が2列に並ぶ。右列は SYSTEM カード（TAGS・SP・EFFECT）。防御系（HULL/EVASION/E-DEFENSE/ARMOR/SPEED/SENSORS）は太枠の数字の格子。見立て: 計器盤と**装備カードのラック**。武器は差し込む「カード」として導かれている。
82. **DoubleCross 3rd（Roll20）— 아이템の表**［画像確認］— [プレビュー](https://raw.githubusercontent.com/Roll20/roll20-character-sheets/master/DoubleCross3rd/DoubleCross3rd.png)。「아이템」の見出しの下に、무기（武器: 명칭/종별/기능/명중/공격력/가드치/사정거리/상비화/경험점/해설）、방어구（防具: 닷지/행동/장갑치/상비화/경험점）、비클（ヴィークル: 공격력/행동/장갑치/전력이동）、일회성 아이템 の黒い見出し行の表が続く。装備のフラグの列はなく、表に載っていることが装備の扱い。
83. **Forbidden Lands — Weapons 表**［画像確認］— [プレビュー](https://raw.githubusercontent.com/Roll20/roll20-character-sheets/master/Forbidden_Lands/Forbidden_Lands.jpg)。Action（Stab/Slash/Shoot）/Name/Type/Base/Skill/Misc/Tot/Bonus・Max/Gear/Tot/D8・D10・D12 の丸/Dmg/Misc/Tot。行の左にロールのアイコン。武器の「Bonus/Max」は消耗する装備のボーナス（破損で減る）を、現在値と最大値で持つ。
84. **Forbidden Lands — Armor/Helmet と Armor Rating**［画像確認］— 同じプレビュー。ARMOR/HELMET 表（Type/AR・Max/Misc/Tot/ダイスの丸）の下に、黒い札「ARMOR RATING」と白い箱「4」、盾のアイコン付きの「Armor」ロールボタン。**合計の装甲値を表の下の独立した黒札で示す**。
85. **Forbidden Lands — Shield の行**［画像確認］— 同じプレビュー。SHIELD 表の左に「SHOVE」「PARRY」の2つのロールのアイコン（列見出しが斜め）。盾を、受け（Parry）の操作の起点として見せている。
86. **Starfinder by Roll20 — Armor Class の式**［画像確認］— [プレビュー](https://raw.githubusercontent.com/Roll20/roll20-character-sheets/master/Starfinder%20by%20Roll20/StarfinderOfficialPreview.PNG)。ARMOR CLASS の区画で、EAC「13 = 10 + 1 + DEX」・KAC「14 = 10 + 2 + DEX」・CMD 22。盾のアイコンの列が鎧の分。DR/RESIST は「5/- Fire 5」。合計＝10＋鎧＋能力の横の式で見せる。
87. **Starfinder by Roll20 — Equipment/Attacks タブ**［画像確認］— 同じプレビュー。下段のタブは EQUIPMENT/ATTACKS/ABILITIES/SPELLS。EQUIPMENT の表は NAME/LEVEL/QUANTITY/BULK/COST で、装備中のフラグは見えない。攻撃は別のタブ。
88. **Warhammer 4e — Combat タブへの分離**［画像確認］— [プレビュー](https://raw.githubusercontent.com/Roll20/roll20-character-sheets/master/Warhammer%20Fantasy%20Roleplay%204e%20Official/preview.png)。MAIN タブには武器・防具がなく、上部の「COMBAT」タブに分けている（中身はプレビューに写っていない）。
89. **GURPS — Striking（Thrust/Swing）**［画像確認］— [プレビュー](https://raw.githubusercontent.com/Roll20/roll20-character-sheets/master/GURPS/gurps.png)。左列の下に Striking ST、Thrust「1d6-2」、Swing「1d6」と赤い爆発のアイコン（ロール）。武器そのものは Combat タブ（灰色の未選択タブ）にある。基本のダメージを能力値の延長として見せる。
90. **Genesys — Soak と Defense**［画像確認］— [プレビュー](https://raw.githubusercontent.com/Roll20/roll20-character-sheets/master/Genesys-RPG/Preview.png)。Soak（単一の値）と Defense（Range/Melee の2値）が配管図でつながり、武器は「Weapons, Talents, & Powers」タブに分かれている。
91. **Fallout 2d20 — 部位ごとの DR を描いた人体図**［画像確認］— [プレビュー](https://raw.githubusercontent.com/Roll20/roll20-character-sheets/master/Fallout%202d20/sheet.png)。Mister Handy（ロボット）の絵の周りに、OPTICS (1-2)・ARM 1 (9-11)・ARM 2 (12-14)・MAIN BODY (3-8)・ARM 3 (15-17)・THRUSTER (18-20) の枠があり、それぞれ物理・エネルギー・放射線の DR と HP が入る。上には BASE DAMAGE RESISTANCE。**防御を体の部位の図として見せる**。見立て: 取扱説明書の部品図。
92. **Fallout 2d20 — Weapons 表**［画像確認］— 同じプレビュー。NAME/SKILL（Unarmed のドロップダウン）/DAMAGE（3＋ダイスのアイコン）/EFFECTS/TYPE（Physical）/RATE/RANGE/QUALITIES/AMMO/LBS の黒い見出しの表。
93. **Dragonbane — Armor Rating と防具の絵**［画像確認］— [プレビュー](https://raw.githubusercontent.com/Roll20/roll20-character-sheets/master/dragonbane/dragonbane.jpg)。左下に緑の札「ARMOR RATING」。その下に鎧の胴の絵と兜の絵が並び、それぞれ名前の欄と「BANES ON」（Sneaking/Evade/Acrobatics、Awareness/Ranged Attacks）のチェック。**装備中の防具を部位の絵として描き、その不利をチェックで添える**。その下に緑の帯「WEAPONS」。
94. **Log Horizon — 割れた盾の形の防御**［画像確認］— [プレビュー](https://raw.githubusercontent.com/Roll20/roll20-character-sheets/master/Log%20Horizon%20TRPG/LHpreview.png)。縦に2分割した盾の形の中に、物理防御 17（剣の絵）と魔法防御 14（杖の絵）。その右に攻撃力（剣）3・魔力（杖）6・回復力（ハート）0 の小さな箱。**防御の2種を1つの盾の左右として見せる**。
95. **Log Horizon — 装備スロット**［画像確認］— 同じプレビュー。左下の暗い灰色の帯の列で、Right Hand（Elm Wand、Close (Sq.) ▶）/Left Hand（Small Shield）/Armor（Breastplate）/Accessory×3/Bag（Backpack）。スロットの名前が小さな見出し、装備名が太字、右端の ▶ で詳細を開く。**装備中かどうかはスロットに入っていることで示す**。右に Gold と Inventory「0 / 7」（枠数）。見立て: MMO の**装備画面**。
96. **Arianrhod 2E（Roll20）— 能力値の段階表**［画像確認］— [プレビュー](https://raw.githubusercontent.com/Roll20/roll20-character-sheets/master/Arianrhod2/Arianrhod2.png)。Base Attribute/Attribute Bonus（灰）/Main Class/Support Class/Extra Mod/Attribute（灰）/Skill Bonus/Total Mod（灰）/Total Dice/Attribute Roll の列。計算値の列を灰色にして入力値と区別する。タブは Attribute/Skill/Equipment/Combat/Special Roll/Item で、装備と戦闘が別タブ。
97. **D&D 4E — Defenses 表**［画像確認］— [プレビュー](https://raw.githubusercontent.com/Roll20/roll20-character-sheets/master/D%26D_4E/D%26D_4E.png)。AC/Fort/Ref/Will の行が「Score｜10 + 1/2｜Ability｜Armor｜Class｜Feat｜ENH｜Misc」の横の内訳を持ち、左端の Score が合計。各行の名前の部分は黒地。
98. **Pathfinder 1e by Roll20 — AC/Touch/Flat-Footed と Weapons/Attacks**［画像確認］— [プレビュー](https://raw.githubusercontent.com/Roll20/roll20-character-sheets/master/Pathfinder%20by%20Roll20/Pathfinder%20Official.png)。黒い札の AC・TOUCH・FLAT-FOOTED に灰色の合計の箱と Temp。下の WEAPONS / ATTACKS 表は、武器名、ATK「+8」と括弧の注記「(Melee vs AC)」、DMG「1d6+3」と「+2」、AMMO の列。
99. **Cypher — Armor と Weapons**［画像確認］— [プレビュー](https://raw.githubusercontent.com/Roll20/roll20-character-sheets/master/Cypher%20Systems%20Official/cypher_systems_by_roll20.jpg)。EQUIPMENT の左上の丸い札に ARMOR「2」（Numenera）・「3」（Cypher）があり、ARMOR SPEED COST の欄。WEAPONS 区画は武器名と「0 • 4」（修正・ダメージ）。装甲は装備区画の角の札。
100. **Blades in the Dark — Load と装備のチェック**［画像確認］— [プレビュー](https://raw.githubusercontent.com/Roll20/roll20-character-sheets/master/Blades%20in%20the%20Dark/blades.png)。「LOAD ◇3 light ◇5 normal ◇6 heavy」で、この仕事にどれだけ持って行くかを宣言し、ITEMS の各品目の左に四角（使ったら赤く塗る、重い品は二連の四角）。ARMOR USES は Armor/+Heavy/Special のチェック（赤＝使用済み）。**装備は「宣言した上限の範囲で、使った時点で塗る」**という独特の扱い。見立て: 活版の紙面に赤い印を付ける。

**Owlbear Rodeo の拡張**

101. **Clash! — AC の列とステータスブロック**［画像確認］— [画像](https://battle-system.com/owlbear/clash-docs/clash-main-preview.png)。表の盾のアイコンの列に AC（16 など）、右の紫の枠のステータスブロックに「Hit Points 127 / Armor Class 16 / Speed」（速度はアイコン付きで歩行・水泳・登攀・掘削など）。AC は数値だけで、装備の情報は持たない。
102. **Dragonbane Sheet（Owlbear）**［画像確認］— [拡張ページ](https://extensions.owlbear.rodeo/dragonbane-sheet)、[画像](https://nboughton.uk/apps/obr-dragonbane-sheet/image.png)。上部に HP「11/11」（桃色のバー）と WP「3/8」、能力値の6枚のカードは状態（Exhausted など、ドクロのアイコン）が付くと紫に塗られる。タブは SKILLS/COMBAT/ABILITIES/GEAR/LOG で、武器・防具は COMBAT タブ（中身は未確認）。

**国内サービス**

103. **キャラクター保管所 — ソード・ワールド2.0「武器・防具」**［画像確認］— [シート例](https://charasheet.vampire-blood.net/3969083)。「武器・防具」区画に、武器の表（装備のチェック/価格/用法/必筋/専用/命中力 修・技能・計/威力/C値/追加ダメージ 修・計/参照/カテゴリ/ランク）と、その下に「合計金額」。防具の表は 鎧/盾/他 の固定3行（専用/必筋/回避/防護/価格/備考）で、下に「戦闘特技（防具習熟）」「その他の修正」「合計値 / 回避 技能」の行。**合計は表の最下行の濃い灰色の行**。見立て: 灰色の罫線の**帳票（集計表）**。
104. **キャラクター保管所 — SW2.0「装飾品」**［画像確認］— 同じシート例。頭/耳/顔/首/背中/右手/左手/腰/足/他 の部位の行に、専用化のドロップダウン（装備など）・名称・価格・効果・「指輪＆腕輪用」の能力選択と増減。最下行の「合計」の横に「チェック付きの項目のみ反映」とある。**部位の行＋チェックで、装備中のものだけを合計に流す**。
105. **キャラクター保管所 — SW2.0「所持品・所持金」**［画像確認］— 同じシート例。品目の表のあとに「所持品合計」「武器・防具・装飾品の価格合計」「価格総計」の3段の合計と、「アイテム入手・破棄時の所持金変化」（なし/行う/半額還元）の選択、「現在の所持金」「預金・借金」。通貨は装備とは別の区画で、装備の価格が所持金の計算に流れ込む。
106. **キャラクター保管所 — アリアンロッド2E「戦闘・武器・防具」**［画像確認］— [シート例](https://charasheet.vampire-blood.net/5209478)。左端に縦書きの「武器・盾」「防具」、行は 右/左/頭/胴/補/装 の6部位で、各行にチェック（✓）と装備名のドロップダウン。列は 命中判定/攻撃力/回避判定/物理防御/魔法防御/行動値/移動力/射程/種別/Lv。その下に「装備小計（右・左）」「能力値」「スキル」「他（ギルド）」「合計（右・左）」「ダイス数」の行が続き、合計の行は黒地に白抜き。**戦闘値の表と装備の表が一枚になっており、合計まで縦に積み上がる**。見立て: 帳票（集計表）。
107. **キャラクター保管所 — AR2E「装備（価格・重量など）」**［画像確認］— 同じシート例。戦闘の表とは別の区画で、同じ部位の行に重量/価格/クラス制限/効果・備考、最下行に「重量制限 修正/上限」と価格の合計（G）。戦闘値と財産・重量を、同じ部位の行の2つの表に分けている。
108. **キャラクター保管所 — ダブルクロス3「戦闘・武器・防具」**［画像確認］— [シート例](https://charasheet.vampire-blood.net/5584777)。武器の表（武器・コンボ名/値段/技能/能力置換/補正/命中値 計/G値/攻撃力/射程/その他）と、防具の表（防具/価格/装甲/回避/行動/その他）。防具の表の下に「能力値/修正値」と「合計」の行（装甲・回避・行動）。行動値は防具で下がるので、防具の表の「合計」が行動値を出す場所になっている。
109. **キャラクター保管所 — DX3「所持品・所持金」**［画像確認］— 同じシート例。所持品の表のあとに「所持品合計」「武器・防具・装飾品の価格合計」「価格総計」（単位 pt）と、「初期財産ポイント」「現在の財産ポイント」。装備の調達と財産点を別区画で扱う。
110. **Profile DataBase（character-sheets.appspot.com）— ダブルクロス3**［画像確認］— [システムのページ](https://character-sheets.appspot.com/dx3/)。上段の「副能力値」表に HP最大/常備化/精算/財産P/行動値/戦闘移動/全力移動 の列と、修正値/合計の2行。中段に「侵蝕率効果表」（侵蝕率の段階ごとのエフェクト Lv とダイスの修正）。下段に「武器」（種別/技能/命中/攻撃力/ガード/射程/常備/EXP）と「防具」（種別/ドッジ/行動/装甲値/常備/EXP）の表と、「アイテム・武器分の小計」「合計」の行。黒地の見出しに白い入力欄の、ほぼ装飾のない書式。見立て: 素の**HTML の帳票**。
111. **Profile DataBase — トーキョーN◎VA THE AXLERATION**［画像確認］— [システムのページ](https://character-sheets.appspot.com/tnx/)、[シート例](https://character-sheets.appspot.com/tnx/edit.html?key=ahVzfmNoYXJhY3Rlci1zaGVldHMtbXByGgsSDUNoYXJhY3RlckRhdGEYgIDQweHyzwsM)。「能力」は理性・感情・生命・外界の4つの箱（各「能力値/制御値」、下に「上昇」「装備」の行）と CS の箱（修正・装備の行）。**装備による能力値・制御値・CS の修正を、能力の箱の中の「装備」行として持つ**。「武器」の表は 名称/購/隠/攻/受/射/電制/部位/解説/参照P、「防具」の表は 名称/購/隠/S/P/I/制/電制/部位/解説/参照P で、最下行に「防御値合計」（S/P/I/制 の4つ）。続いて「装備（サイバーウェア＆トロン、その他）」「ヴィークル」（攻/SF/S/P/I/制/乗員/ス）「住居」の表。右上に「CCFOLIA向けにコピー」のボタンと、切り札・クルードのチェック。黒地の見出しの帳票。見立て: 素の HTML の帳票。武器の攻撃と受け（攻/受）が同じ行の隣り合う列。
112. **ココフォリア — パラメータとしての装備**［文書のみ］— [文書](https://docs.ccfolia.com/pl-tutorial/character-edit/status-setting.md)。装甲や攻撃力のような変わらない値は「パラメータ」として持ち、盤面には目立たせない。値の欄には文字も入る。装備中かどうかを示す専用の仕組みはない（文書には記載がない）。上の 111 の「CCFOLIA向けにコピー」は、Profile DataBase の帳票の値を、このステータス/パラメータに流し込むためのもの（ボタン名からの推定）。

**その他の VTT・Web シート**

113. **Shard Tabletop — Weapons, Armor & Tools の「equip」列**［画像確認］— [画像](https://images.squarespace-cdn.com/content/v1/5e3843beb37a0716cf512998/1626825105279-LFKUQP51BUDSZWSTWREJ/player+%28desktop%29.png)。表の先頭に「equip」の列があり、Dagger には白い丸（未装備）、Rapier には「PH」、Leather Armor には「A」の文字が入る（PH は主手 primary hand、A は鎧の略と思われるが未確認）。列は range/hit/damage/notes。**装備の位置を1〜2文字の符号で示す**。見立て: 紙の本の一頁。
114. **Shard Tabletop — 上部の帯の AC**［画像確認］— 同じ画像。帯の先頭が「AC 14」で、内訳はない。武器は帯でなく、下の表の「hit」（+5）と「damage」（1d8+3）の列で見せる。
115. **DiceCloud — Auditable stats**［画像確認］— [サイト](https://dicecloud.com/)。トップページの機能紹介カード「Auditable stats」に、Armor Class 21 の画面があり、その下に寄与の一覧（基礎の Armor Class、Plate Armor の 18、+2 の行など）が並ぶ（画像は淡く重ねられていて細部までは読めない）。サイトの説明文は「キャラクターは装備・特徴・バフから実時間で計算される」。**合計の値を開くと、どの装備が足したかの一覧が出る**。見立て: 監査できる**台帳**。
116. **DiceCloud — Drag and drop inventory manager**［画像確認］— 同じページ。機能カードに、Crowbar・50 Feet of Hempen Rope・Acid (vial) などの品目の一覧と、右端の小さなアイコンが見える。装備中のフラグの見せ方は、画像の解像度では確認できなかった。
117. **D&D Beyond — AC の盾と装備**［文書のみ］— [フォーラム](https://www.dndbeyond.com/forums/d-d-beyond-general/d-d-beyond-feedback/51752-unarmored-defense-not-working-properly-while-a)、[フォーラム](https://www.dndbeyond.com/forums/d-d-beyond-general/general-discussion/97972-how-to-override-ac)。AC は盾の形の枠で表示され、クリックして「Customize」から上書きや修正値を入れられる。盾は、インベントリで「装備」に印を付けたときだけ AC に加わり、外すと鎧だけの値に戻る（利用者の報告）。
118. **D&D Beyond — Actions に出る装備中の武器**［文書のみ］— [サポート記事 Sheet Sections](https://dndbeyond-support.wizards.com/hc/en-us/articles/7747193946388-Sheet-Sections)（検索結果の要約からの引用。本文は 403 で取得できなかった）。Actions の一覧には装備中の武器と呪文攻撃が入り、個々の行の「Customize」で調整できる。インベントリ（My Inventory/Party Inventory）で、品目の装備・同調（attune）を行う。[2018-07-16 の変更履歴](https://www.dndbeyond.com/changelog/273-changes-for-july-16th-2018)には、同調も装備もしていない品目の呪文は表示されなくなった、とある。**装備中かどうかが「行動一覧に出るかどうか」に直結する**。
119. **Demiplane（Pathfinder Nexus）— 装備の段階**［文書のみ］— [アルファ版の告知](https://www.demiplane.com/blog/the-pathfinder-nexus-character-tools-alpha-is-here)。武器・防具・品目の装備ができ、武器は複数の攻撃とダメージの種類を持てる。新しく装備した鎧はシートを更新するまで反映されない既知の不具合があり、投資（invest）はまだつながっていない、とある（アルファ時点の記述）。

### 推論
- 「装備中」の示し方は3つに分かれる。(a) 行のフラグ（Savage Worlds の Worn/Carried＝78、保管所 SW2.0/AR2E のチェック＝104・106、Shard の符号＝113）、(b) 部位の固定スロット（Log Horizon＝95、AR2E＝106、SW2.0 の装飾品＝104、Dragonbane の絵＝93）、(c) 一覧に出るかどうか（D&D Beyond＝118、Shadowrun の Primary＝75、Alien の切替札＝79）。日本のシートは (b) の部位の行が強く、海外の Web シートは (a)(c) が多い。
- 防御の合計は、海外では「合計＝内訳」の横の式（67・86・97）、国内の帳票では表の最下行の「合計」（103・106・108・111）が支配的だった。どちらも、合計の位置を入力値と色で分けている（計算値＝灰・薄緑・黒地の白抜き）。
- 攻撃と受け（パリー）を同じ武器の行に並べる例は、TNX の Profile DataBase（111 の 攻/受）と Forbidden Lands の盾（85）くらいで、多くのシートでは受けを防御の区画（AC や Parry の丸＝16）に置いている。
- 弾数・射撃モードなど戦闘中に変わる値は、装備中の武器の行の中に入れる（74・76・77）のが一般的で、資源の区画には出さない。
- 「見立て」がはっきりしたシート（端末＝19・73、計器盤＝23・81、工芸品＝40・93、MMO の画面＝42・95）ほど、部品の形（マスの列・トラック・スロット・盾の形）が見立てから直接決まっている。帳票型（103〜111）は見立てが弱いぶん、すべてを表の行と合計の行で表している。

### 未解決
- D&D Beyond・Pathbuilder 2e・Demiplane・Fight Club 5e・Hero Lab Online・Alchemy・TaleSpire・Astral の装備画面は、ログインの壁や 403 のため画像で確認できなかった。D&D Beyond の項（117・118）は、サポート記事の検索要約と利用者のフォーラム投稿だけが根拠。
- Shard の「PH」「A」の意味は、公式の説明を見つけられず未確認。
- PF2e by Roll20 の盾の「上げている」状態のトグルは、プレビュー画像には写っていなかった。
- いあきゃら（クトゥルフ神話TRPG）は、トップページしか取得できず、戦闘・武器の欄は未確認。
- どどんとふ・Quoridorn・TRPGスタジオは、今回の調査時間内に情報を取得できなかった。

---

## 補足: 調べた方法

- Roll20 の公式リポジトリ（Roll20/roll20-character-sheets）の目録を GitHub API で取得し、28 のシートの `sheet.json` から `preview` 画像を取り出して、すべて実際に表示して確認した（画像の一覧は各事例の URL を参照）。
- Owlbear Rodeo の拡張ストア（[extensions.owlbear.rodeo](https://extensions.owlbear.rodeo/)）の各ページから掲載画像の URL を取り出し、11 枚を表示して確認した。
- キャラクター保管所・Profile DataBase・いあきゃら・Alchemy・Let's Role・Hero Lab Online・DiceCloud は、ヘッドレスのブラウザでページを描画したスクリーンショットを撮って確認した。
- D&D Beyond の公式サイトとサポート記事、Fantasy Grounds の文書ページは、403 やページの消失で本文を取得できなかった。
