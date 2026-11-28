# 海外TRPG紙シートにおける戦闘値・資源・装備・防御の見せ方（実例調査）

調査日: 2026-11-28／調査者: Claude Code（調査サブエージェント）

凡例:
- **【閲覧】** = 公式または配布元の PDF を実際にダウンロードし、PyMuPDF でページ画像に描画して目視で確かめた事例（26 件）。記述は自分が見たものに限る。
- **【記憶・未閲覧】** = 今回は現物を描画できず、既知の知識による記述。URL は配布ページまたは検索で確認できた所在であり、**記述内容は現物で検証していない**。設計判断の根拠に使う前に現物確認が要る。
- ルールブック本文は転記していない。レイアウトの記述はすべて自分の言葉による。
- 各事例の「見立て」は、シート全体が何に見立てられているか、またその見立てから戦闘値・装備の欄がどう導かれているかを一言で添えたもの。

---

## 問1 各シートの事例（番号付きカタログ・102件）

### Takeaway
26 枚を実際に描画して確かめた。共通する傾向は二つあり、**(1) 戦闘中に変わる値（HP・状態・防御）は、図像つきの大きな枠に入れて上段か中央の一帯にまとめる**こと、**(2) 通貨・経験点は、装備欄の付属か別ページの隅に小さく置く**こと。武器は、「1 行 1 武器の表（列＝命中・ダメージ・射程・弾）」と、「1 武器 1 ブロック（武器ごとに独立した小さな枠の積み重ね）」の二通りに分かれる。

### Cited Findings

#### A. 実際に閲覧した事例（26件）

**1. Dungeons & Dragons 2024年版（5.5e）公式シート — Wizards of the Coast【閲覧】** [PDF](https://media.dndbeyond.com/compendium-images/free-rules/ph/character-sheet.pdf)
- 見立て: 劇場の幕（各枠の上部に左右のカーテンが垂れる意匠）。各値を、舞台に掛かる一つの演目のように見せる。
- 戦闘値: 最上段のヘッダー帯の右半分に、防御と生存の値を固めている。AC は盾の形の枠で、盾の下端に「SHIELD」のチェックがある。その右は、HIT POINTS（大きい CURRENT 欄と、TEMP・MAX の小欄）、HIT DICE（SPENT/MAX）、DEATH SAVES（成功・失敗の菱形各 3）。ロゴ帯の下には、INITIATIVE・SPEED・SIZE・PASSIVE PERCEPTION の 4 つが**同じ形の幕付き箱で横一列**に並ぶ。イニシアチブと速度は、戦闘外の値（サイズ・受動知覚）と同じ部品で、区別されていない。
- 資源との区別: XP は、名前欄の横にある卵形のバッジ（LEVEL と XP の二段）に入る。通貨（CP/SP/EP/GP/PP）は 2 ページ目の装備欄の下に小箱 5 つで置かれ、戦闘値と同じ面にない。英雄的インスピレーションは、左列に星形の 1 箱。
- 武器・防御: 「WEAPONS & DAMAGE CANTRIPS」の表は、列が名前・Atk Bonus/DC・Damage & Type・Notes、行が 6。防具は数値表を持たず、「Armor Training」の菱形チェック（Light/Medium/Heavy/Shields）と AC の盾 1 つで表す。防御の合計は AC の盾 1 箇所だけ。

**2. D&D 第5版（2014）公式シート — Wizards of the Coast【閲覧】** [PDF](https://media.wizards.com/2016/dnd/downloads/5E_CharacterSheet_Fillable.pdf)
- 見立て: 羊皮紙の巻物の見出しと、装飾枠の帳面。
- 戦闘値: 中央列を灰色の地のパネルで囲い、その中に「AC 盾・INITIATIVE 箱・SPEED 箱」の 3 つを並べる。その下に Hit Point Maximum（細い行）と、CURRENT HIT POINTS の大箱、TEMPORARY HIT POINTS の大箱、HIT DICE、DEATH SAVES（丸 3×2）。**灰色の地で「戦闘パネル」を一塊にくくる**のが要点。
- 資源との区別: EXPERIENCE POINTS はヘッダーの文字欄の一つで、名前・種族と同列の扱い。CP/SP/EP/GP/PP は、EQUIPMENT 枠の左端から突き出たタブ状の 5 枠で、所持品の付属として見せる。
- 武器・防御: ATTACKS & SPELLCASTING の枠は、先頭 3 行だけが灰色の地の入力欄（NAME/ATK BONUS/DAMAGE/TYPE）で、残りは自由記述。防具の表はなく、AC 1 値に集約する。

**3. Pathfinder 2e リマスター（Player Core）公式シート — Paizo【閲覧】** [PDF](https://downloads.paizo.com/RemasterPlayerCoreCharacterSheet.pdf)
- 見立て: 図像つきの計器盤（値ごとに専用のアイコンがある）。
- 戦闘値: 「DEFENSES」帯に、AC（シャツのアイコン、内訳「10＋Dex＋Prof＋Item」と TEML の熟練チェック）、盾（Hardness・Max HP・BT・HP の 4 小枠）、Fortitude/Reflex/Will の楕円を並べる。「HIT POINTS」は、Maximum（ハートのアイコン）、Current HP の大枠、Temporary HP、Dying の丸 4 つ、Wounded の箱。Perception（虫眼鏡のアイコン）と Speed（太い矢印の図形に「feet」）は独立した帯。イニシアチブ専用の欄はない（知覚で代用するルールのため）。
- 資源との区別: Hero Points は右上の六角形 3 つで、使い方の短文が添えてある。XP は Level の星形の中の横長枠。通貨は 2 ページ目の右下「WEALTH」に CP/SP/GP/PP の丸 4 つ（GP だけ金色の縁）で、宝石・美術品の表が付く。
- 武器・防御: 「STRIKES」は 1 武器 1 ブロック方式。近接は 3 ブロック、遠隔は 2 ブロック（命中欄の図像は、近接が兜型・遠隔が上向きの矢）。各ブロックは、武器名、命中総計（Str/Dex＋Prof＋Item の内訳）、Damage、B/P/S の丸、「Traits and Notes」行。防御は AC 1 箇所に合計し、盾は別枠でハードネスと HP を管理する。

**4. Starfinder 2e 公式シート — Paizo【閲覧】** [PDF](https://downloads.paizo.com/StarfinderSecondEdition_CharacterSheet.pdf)
- 見立て: PF2 リマスターと同じ計器盤を、紫と宇宙の配色に置き換えたもの。
- 戦闘値: PF2 リマスターとほぼ同じ配置（AC のシャツ、盾、セーヴ 3 つ、HP、Perception、Speed）。
- 武器: 遠隔の各ブロックに「Range (ft.)」と「Mag/Exp」（斜線入りの小枠＝装弾数の現在値と最大値）が加わる。**弾倉を、武器ブロックの中で分数の形で管理する**。
- 資源: 2 ページ目の所持品欄に「Weapons（Mag/Bulk 列）」の小表がある。通貨は「Credits」（電池か延べ棒のような横長の図形）と UPB 欄。

**5. Pathfinder 1e コアシート — Paizo【閲覧】** [ZIP 内 PZO1110-CharacterSheet.pdf](https://downloads.paizo.com/PZOCUP009E_PathfinderRPG_RecordSheets.zip)
- 見立て: 計算式の書式（各値が「合計＝基本＋修正＋…」という足し算の行になっている）。
- 戦闘値: 左列の能力値の下に、黒地に白抜きのラベル帯で INITIATIVE、AC、TOUCH、FLAT-FOOTED、FORTITUDE/REFLEX/WILL、BASE ATTACK BONUS、CMB、CMD を縦に並べる。各値の右には「TOTAL ＝ 要素 ＋ 要素…」の小枠が横に連なる（AC は 10＋鎧＋盾＋敏捷＋サイズ＋外皮＋反発＋その他）。HP は Total と DR、その下に WOUNDS/CURRENT HP の大枠と NONLETHAL DAMAGE。SPEED は右上の帯（基本・鎧着用時・飛行・水泳・登攀・穴掘り）。
- 資源との区別: 1 ページ目に通貨と XP は一切ない。2 ページ目に MONEY（CP/SP/GP/PP）と EXPERIENCE POINTS／NEXT LEVEL を置く。
- 武器・防御: 1 武器 1 ブロックで 5 段。各ブロックは黒帯の「WEAPON」見出しに、ATTACK BONUS・CRITICAL・TYPE・RANGE・AMMUNITION・DAMAGE の小枠が付く。2 ページ目の「AC ITEMS」表（Bonus/Type/Check Penalty/Spell Failure/Weight/Properties）には**黒帯の「TOTALS」行**があり、防具の効果を列ごとに合計する。

**6. Pathfinder 1e 神話シート（補助シート） — Paizo【閲覧】** [同ZIP内 PZO1126](https://downloads.paizo.com/PZOCUP009E_PathfinderRPG_RecordSheets.zip)
- 見立て: 段位の昇級表。
- 内容: MYTHIC POWER（1 日の使用回数／使用済み）と SURGE DIE。段位の表は 10 行で、能力値上昇の段を灰色の地にしている。戦闘値は持たず、**消耗資源（使用回数）だけを別紙に切り出した**例。

**7. Starfinder 1e アイコニック作成済みキャラクター（Iseph Lv1） — Paizo【閲覧】** [ZIP](https://downloads.paizo.com/PZOCUP015E_IconicHeroesPregeneratedCharacters_SF1E.zip)
- 見立て: 敵のデータ（ステータスブロック）と同じ書式の人物ファイル。
- 戦闘値: 先頭行に Init と Perception。「DEFENSE」見出しの右端に SP・HP・RP（スタミナ・HP・リゾルヴの 3 資源）を並べ、その下に EAC と KAC（エネルギー用と運動用の 2 種類の AC）。「OFFENSE」見出しに Speed と、近接・遠隔の攻撃行（武器名、命中、ダメージ、種別）。
- 特記: シートではなく**見出し語付きの文章ブロック**で、戦闘値は DEFENSE/OFFENSE の見出しで区切られる。

**8. Traveller（Mongoose 2e・2021年版）公式シート — Mongoose Publishing【閲覧】** [PDF](https://cdn.shopify.com/s/files/1/0609/6139/0839/files/travcharsheet.pdf?v=1642023989)
- 見立て: 軍・宇宙港の端末画面（斜めに切った角、灰色とオレンジの帯見出し、背景の六角形の網目）。
- 戦闘値: イニシアチブ欄はない。能力値（STR/DEX/END/INT/EDU/SOC）は、六角形の枠に DM のタブが付いた形。ダメージは能力値を直接減らすルールのため、**この六角形がそのまま体力計を兼ねる**。
- 資源との区別: 「FINANCES」の枠（Pension/Debt/Cash on hand/Monthly ship payments/Living cost、各行の先頭に「Cr」）は、防具と同じ上段にある。ただし戦闘値の六角形とは帯の色も形も違う。
- 武器・防御: ARMOUR の表（Type/Rad/Protection/KG/Options）。WEAPONS の表（Weapon/TL/Range/Damage/KG/Magazine/Traits）。AUGMENTS の表。EQUIPMENT の欄は Mass 列と、「TOTAL CARRIED MASS」の帯（合計行）を持つ。防御の合計欄はない（Protection を鎧ごとに書く）。

**9. 2300AD（Mongoose）公式シート — Mongoose Publishing【閲覧】** [PDF](https://cdn.shopify.com/s/files/1/0609/6139/0839/files/2300adcharsheet_-_13-10-26.pdf?v=1791883268)
- 見立て: 「PERSONAL DATA FILE」と銘打った身上調書（金色の帯の見出し、各枠の右上に丸い印）。
- 戦闘値: 左端の縦帯に CORE CHARACTERISTICS の六角形 6 つと、OTHER CHARACTERISTICS（MORALE/LUCK/SANITY/CHARM/OTHER）の六角形。
- 資源: FINANCES（Pension/Debt/Cash on hand/Living cost/Monthly ship payments、単位「Lv.」）を右上に置く。
- 武器・防御: ARMOUR（Type/Rad/Protection/KG/Options）、WEAPONS（Weapon/TL/Range/Damage/KG/Magazine）、AUGMENTS、EQUIPMENT（Type/Mass×2 列、TOTAL MASS CARRIED）。2 ページ目の WOUNDS 表（Type/Location/Recovery Period/Notes）は、**負傷を「記録簿の行」として書く**形。

**10. Paranoia（Mongoose 新版）公式シート — Mongoose Publishing【閲覧】** [PDF](https://cdn.shopify.com/s/files/1/0609/6139/0839/files/ParanoiaCharSheet.pdf?v=1695638015)
- 見立て: 役所の書式（官僚的な「PART 1」「PART TOO」などの章立て、PII 欄、表面と裏面）。表面が公開用、裏面「NAUGHTY SIDE」が秘密用。
- 戦闘値: 「THIRD PART: WELLNESS」に、WOUNDS（Fine/Hurt/Injured/Maimed/Dead のチェック 5 段）と FLAGS（Loyal…Wanted）。XP POINTS と MOXIE は同じ段に並ぶ赤い見出しの箱。
- 武器: 「ASSIGNED GEAR」（支給品）の自由記述欄。裏面に「Treasonous Gear (DO NOT USE OPENLY!)」がある。**装備を「支給品／違法品」に分けて面を変える**のが特徴。

**11. Shield Maidens（Mongoose）公式シート — Mongoose Publishing【閲覧】** [PDF](https://cdn.shopify.com/s/files/1/0609/6139/0839/files/Shield_Maidens_Character_Sheet.pdf?v=1689602107)
- 見立て: **紙全体が盾の形**。上辺の弧の上に、VITALITY（ハート）、DEFENCE（六角形）、LUM・REKKR（円）、中央の SHIELD HUB を配置する。
- 武器・防御: ARMOUR（RES 列）、WEAPONS（LEFT/RIGHT/TWO HANDED＝**手ごとの装備スロット**）、CHROME（EYES/SKIN/HANDS/LEGS/HEART＝体の部位ごとの改造スロット）。盾の下端の尖りに「SHIELD DAMAGE」を置く。
- 2 ページ目: 盾の内側を、技能ツリーの配線図にしている。

**12. Mothership 1e「Character Profile」 — Tuesday Knight Games【閲覧】** [PDF](https://cdn.shopify.com/s/files/1/0022/2727/3817/files/Mothership-Character-Sheet.pdf)
- 見立て: 作成手順のフローチャート（1〜8 の番号付きの段を矢印でつなぐ）と、技能の系統樹。
- 戦闘値: STATS の大きな円 4 つ（Strength/Speed/Intellect/Combat）と SAVES の円 3 つ（Sanity/Fear/Body）。HEALTH と WOUNDS は、**斜線で二分した横長の楕円（Current / Maximum）**。STRESS も同じ部品（Current / Minimum）。
- 資源との区別: ARMOR POINTS は左下に単独の楕円。CREDITS は右下の小さな黒い札（「2d10x10」の文字入り）。資源は**紙の最下段の端**に寄せている。
- 武器: 専用の表はなく、「LOADOUT, TRINKET & PATCH」の自由記述欄。

**13. Shadowdark RPG 公式シート — The Arcane Library【閲覧】** [配布ページ](https://www.thearcanelibrary.com/blogs/shadowdark-blog/shadowdark-rpg-character-sheet)
- 見立て: 汚れた手帳か索引カード（判型は横長で小さく、見出しにインクの飛沫の装飾）。
- 戦闘値: HP と AC は、**インク飛沫のラベルが付いた同じ大きさの正方形 2 つ**で、能力値の箱の直下に置く。ATTACKS は自由記述の枠。
- 資源との区別: XP は「__/__」（現在値／次レベル）で LEVEL の隣。GP/SP/CP は GEAR 枠の見出し行に小さく書き込む形。GEAR は 1〜20 の**番号付きスロット**で、FREE TO CARRY 欄が別にある。

**14. Fate Core 公式シート — Evil Hat Productions【閲覧】** [PDF](https://evilhat.com/wp-content/uploads/2022/04/Fate-Core-Character-Sheet.pdf)
- 見立て: 黒い帯の見出しが付いた ID カード。
- 戦闘値: 「STRESS AND CONSEQUENCES」に、PHYSICAL STRESS と MENTAL STRESS の番号入りの箱 1〜4（3・4 は灰色の未解放）。CONSEQUENCES は 2/4/6 の大きな数字の箱と、灰色の追加枠。
- 資源: Fate ポイントは ID 枠の右端に重ねた円（CURRENT FATE / REFRESH の上下二分）。
- 武器・防御: 欄はない（STUNTS AND EXTRAS に含める）。

**15. Venture City（Fate 系）公式シート — Evil Hat Productions【閲覧】** [PDF](https://evilhat.com/wp-content/uploads/2023/08/Venture-City-Character-Sheet.pdf)
- 見立て: アメコミの青い帯の見出し。
- 戦闘値: PHYSICAL STRESS（PHYSIQUE）と MENTAL STRESS（WILL）の番号箱。CONSEQUENCES の 2/4/6。REFRESH は独立した箱。POWERS の大きな枠。Fate Core と同じ骨格に、能力枠を足したもの。

**16. RuneQuest: Roleplaying in Glorantha 公式シート — Chaosium【閲覧】** [PDF](https://www.chaosium.com/content/FreePDFs/RuneQuest/Character%20Sheets/RQG%20Adventurer%20Sheets%201.0.1.pdf)
- 見立て: 装飾写本（石の装飾枠、仮面の浮彫、ルーン文字の帯）と人体図。
- 戦闘値: 「ARMOR AND HIT LOCATIONS」に**人体のシルエット**を描き、頭（19-20）・左右の腕・胸（12）・腹（9-11）・左右の脚に、それぞれ AP と HP の小枠を付ける。SHIELD の枠（SKILL/HP/DMG）も人体図の横にある。Damage Bonus、SIZ SR・DEX SR（行動順に効く）、Healing Rate は能力値の下の一行。
- 資源との区別: HIT POINTS と MAGIC POINTS は、**数字を並べた格子（DEAD 0 1 2 3 4…24、UNC 0…24）を線で消していく**形で、下段に左右対称に置く。ルーンポイントは 0〜12 の数字列を消す形。通貨（Wheels/Lunars/Clacks/Bolgs/Goods）は 2 ページ目の最下行に小さく置く。
- 武器: WEAPONS は、近接（%/DMG/ENC/HP/SR）と飛び道具（%/DMG/ENC/HP/Range/Rate）の二表。各行の末尾に経験チェックの□。**武器自体の HP 列がある**（武器の破損を扱うため）。

**17. Call of Cthulhu 7版「1920s Era Investigator」（Standard・自動計算）— Chaosium【閲覧】** [PDF](https://downloads.chaosium.com/call-of-cthulhu/cha2300-investigator-sheets/CoC7_Investigator_Sheet_Standard_autocalc.pdf)
- 見立て: 時代の身分証や調書（顔写真の枠、氏名・出生地・職業の行）。
- 戦闘値: Hit Points（Maximum/Current）、Magic Points、Luck（Starting/Current）、Sanity（Starting/Current/Insane）は**右上に縦に並ぶ二分か三分の横長の枠**。その下に状態のチェック（Temporary Insanity/Indefinite Insanity/Major Wound/Unconscious/Dying）が一行に並ぶ。
- 武器・防御: 最下段の「COMBAT」帯の表は Weapon/Skill（Regular/Hard/Extreme の 3 小枠）/Damage/# of Attacks/Range/Ammo/Malf. で、Brawl が印字済み。その右に Move・Build・Dodge（3 小枠）・Damage Bonus を縦に置く。防具の欄はない。
- 資源: 通貨（Spending Level/Cash/Assets）は 2 ページ目（今回の描画では 1 ページ目のみ確認、2 ページ目の配置は記憶による）。

**18. Call of Cthulhu「Reign of Terror」（フランス革命期）シート — Chaosium【閲覧】** [PDF](https://www.chaosium.com/content/FreePDFs/CoC/Character%20Sheets/Reign%20of%20Terror/Reign%20of%20Terror_PC_Sheet_Version_A_Color_AUTOCALC.pdf)
- 見立て: 革命期のビラ（髑髏と三色旗の装飾、古紙の地）。
- 戦闘値と資源: **Luck Points と Sanity Points を、紙の左右の余白いっぱいに 99→0 の数字の丸の縦列として配置**し、消し込んで使う。HP と MP は小さな数字の丸の格子。Move/Build/Damage Bonus/Dodge は ATTRIBUTES 枠に入る。
- 武器: 下段に CoC 標準の武器表（Brawl は印字済み）。

**19. Blades in the Dark「Cutter」プレイブック — One Seven Design / Evil Hat【閲覧】** [PDF](https://bladesinthedark.com/sites/default/files/sheets/blades_sheets_v8_2_Cutter.pdf)
- 見立て: 盗賊団の帳簿・台帳（灰色の帯の見出し、チェック欄の列）。
- 戦闘値: 左ページに、STRESS の 9 箱と TRAUMA の灰色 4 箱を一本の**目盛りの帯**として置く。HARM は 3 段の表（3＝NEED HELP、2＝-1D が 2 枠、1＝LESS EFFECT が 2 枠）で、ペナルティを各段の右端に印字している。HEALING は円を 4 分割した時計。ARMOR USES は ARMOR/HEAVY/SPECIAL の□。
- 資源との区別: STASH（40 枠）と COIN（4 枠）は、右上の隅に小さな灰色の四角の列として置く。XP は PLAYBOOK・INSIGHT・PROWESS・RESOLVE の各見出しに付く斜めの目盛りの帯。
- 武器: 数値の表はない。ITEMS のチェック一覧で、重い品は□が鎖のように 2〜3 個連結して**負荷の重さを箱の数で表す**。「LOAD 3 light / 5 normal / 6 heavy」は菱形の選択。

**20. Blades in the Dark 汎用キャラクターシート（空欄版）— One Seven Design【閲覧】** [PDF](https://bladesinthedark.com/sites/default/files/sheets/blades_sheets_v8_2_Blank_Character_Sheet.pdf)
- 見立て: 同じ台帳の、記入前の版。
- 特記: 19 と同じ骨格で、特殊能力と所持品の行を空にしたもの。**ストレス・負傷・鎧の使用を左ページに、資源（Coin/Stash）を右上の隅に置く配置は、空欄版でも同じ**。

**21. Cyberpunk RED コアシート — R. Talsorian Games【閲覧】** [PDF](https://rtalsoriangames.com/wp-content/uploads/2020/11/RTG-CPR-CharacterSheet.pdf)
- 見立て: 赤い HUD（サイバーウェアの画面の縁取り、斜めの角、下端の数字ノイズの帯）。
- 戦闘値: 左下の一塊に、Hit Points（縦書きの「OUT OF」付き）、Seriously Wounded、Death Save。赤い地に白抜きで「-2 TO ALL ACTIONS WHEN SERIOUSLY WOUNDED」と**ペナルティ文を枠の中に焼き込む**。Critical Injuries と Addictions は隣の枠。能力値の列に MOVE、LUCK（OUT OF）、EMP（OUT OF）。HUMANITY は左の独立枠。
- 武器・防御: 「WEAPONS AND ARMOR」帯。ARMOR 表（Head/Body/Shield の 3 行 × SP/Penalty）の下端に「PENALTY APPLIES TO REF, DEX & MOVE」の白抜き文字。WEAPON 表（Weapon/DMG/Ammo/ROF/Notes、5 行）。**部位別の SP**（頭と胴）で、合計値は持たない。
- 資源: 2 ページ目に Improvement Points（OUT OF）と Reputation。GEAR 表の最下段に、黒帯で「Ammunition」「Cash」の 2 行。Housing/Rent/Lifestyle。**弾薬と現金を所持品表の末尾の行に並べる**。

**22. Cyberpunk RED「Data Pack」シート — R. Talsorian Games【閲覧】** [PDF](https://rtalsoriangames.com/wp-content/uploads/2021/09/RTG-CPR-DataPack-Charsheet-CLC.pdf)
- 見立て: 同じ HUD の簡略版。
- 戦闘値: 能力値（INT…EMP）の箱から下へ**矢印を引き、BODY/WILL→Hits・Seriously Wounded・Death Save、EMP→Humanity の派生関係を図で示す**。技能の表の列見出しは「STAT + LVL + BONUS = TOTAL」で、式そのもの。
- 武器・防御: コア版と同じ WEAPONS & ARMOR（Armor/SP/Penalty と Weapon/DMG/Ammo/ROF/Notes）。右列は CYBERWARE（Name/Category/Notes の繰り返し）。

**23. Cyberpunk RED「Hardened Mooks」NPC シート — R. Talsorian Games【閲覧】** [PDF](https://rtalsoriangames.com/wp-content/uploads/2021/10/RTG-CPR-MooksSheetFormFillable.pdf)
- 見立て: 手配書・敵データのカード（1 ページに 2 体）。
- 内容: 能力値 10 箱、Hit Points/Seriously Wounded/Death Save の 1 行、Weapons の小表と Armor（Head/Body）、Skill Bases、Cyberware。**PC 用の戦闘関連の帯を、そのまま 1 体分に圧縮したもの**。

**24. Daggerheart クラス別シート（Bard）— Darrington Press【閲覧】** [PDF（全クラス同梱）](https://www.daggerheart.com/wp-content/uploads/2025/05/Character-Sheets-and-Guides-Daggerheart-Aug252026.pdf)
- 見立て: カードゲームの装備スロット（「ACTIVE WEAPONS」「ACTIVE ARMOR」と「INVENTORY WEAPON」の区別、両手のアイコン）。
- 戦闘値: 左上に EVASION（アーチ形の枠、「Start at 10」）と ARMOR（盾形）のバッジを並べ、横に**盾のアイコンを 3×4 に並べた鎧スロット**（消費して埋める）。「DAMAGE & HEALTH」には、MINOR→MAJOR→SEVERE の閾値の矢印帯（各段に Mark 1/2/3 HP）、HP 箱（実線 6 と破線の拡張分）、STRESS 箱（同じ構成）。HOPE は菱形 6 つの帯。
- 資源との区別: GOLD は**絵で数える**（HANDFULS＝小袋の丸 10、BAGS＝袋 10、CHEST＝宝箱 1）。数字の欄を持たない。
- 武器・防御: ACTIVE WEAPONS の見出しの下に PROFICIENCY の丸 6 つ。PRIMARY と SECONDARY の各ブロック（Name/Trait & Range/Damage Dice & Type/Feature）。ACTIVE ARMOR（Name/Base Thresholds/Base Score/Feature）。INVENTORY WEAPON の 2 枠（Primary/Secondary の□付き）。**「いま装備しているもの」と「持っているだけのもの」を枠の名前で分ける**。

**25. Warhammer Fantasy Roleplay 2e（コミュニティ製・Esoteric Order of Gamers）— Peter "Universal Head"【閲覧】** [PDF](https://www.orderofgamers.com/downloads/WFRP2_CharacterSheet_v1.1.pdf)
- 見立て: 古びた羊皮紙の記録簿。
- 戦闘値: 「COMBAT REFERENCE」の大見出しの下に、近接武器の表（Group/Damage/Qualities）と、WOUNDS・PERMANENT INJURIES・DISORDERS の枠が並ぶ。射撃武器の表（Group/Damage/Ranges/Reload/Qualities）。COMBAT ACTIONS の早見表（行動名・効果・1/2 か full）。MOVEMENT（Move/Charge/Run）は上段。
- 防御: ARMOUR の表（Location/AP）と、**部位図の表（01-15 HEAD、16-35 R.ARM…）の各部位に「AP ＋ TB ＝」の合計欄**。Armour Movement Modifiers の□。Fate Pts/Fortune Pts は防御の枠の隣。
- 資源: 通貨（Gold Crowns/Silver Shillings/Brass Pennies）は名前ブロックの直下の 1 行。EXPERIENCE は上段の右。

**26. Blades in the Dark「Core Playsheets」（参照用の行動シート）— One Seven Design【閲覧】** [PDF](https://bladesinthedark.com/sites/default/files/sheets/blades_core_playsheets.pdf)
- 見立て: 黒い帯の見出しに図像を添えた、手札の早見表。
- 内容: キャラクターシートではなく、「プッシュ」「抵抗」「フラッシュバック」などの手番の操作を 1 枚の札にまとめた参照用シート。各札は、黒帯の見出しと右端のアイコン（盾・星・剣）を持つ。**戦闘中に払うコスト（ストレス）を、手順の札の側に書く**例として採録した。

#### B. 記憶に基づく事例（未閲覧・要現物確認）

以下は今回描画していない。URL は配布の所在。記述は既知の知識による要約で、検証していない。

**27. D&D 第4版 公式シート — WotC【記憶・未閲覧】** URL 未取得（`media.wizards.com/downloads/dnd/4E_CharacterSheet.pdf` は 404）
- 見立て: 帳票の計算欄。防御 4 種（AC/Fort/Ref/Will）を縦の列にし、各値に「10＋½Lv＋能力＋…」の内訳の枠を付ける。Initiative と Speed も内訳付き。Action Points、Healing Surges（回数と値）、Second Wind は HP の近くにある独立枠。武器は「Basic Attacks」の小表。

**28. D&D 3.5版 公式シート — WotC【記憶・未閲覧】** URL 未取得
- 見立て: PF1（5）の原型。AC の足し算の列、Touch/Flat-footed、黒帯ラベル、1 武器 1 ブロックの武器枠という構成は、PF1 にほぼ引き継がれた。

**29. AD&D 第2版 シート（TSR）【記憶・未閲覧】** 所在の参考: [Dragonsfoot 収蔵](https://www.dragonsfoot.org/cs/)
- 見立て: 帳簿。THAC0、AC（防具別の小表付き）、HP。武器の表は「#AT・命中修正・ダメージ修正・THAC0・ダメージ（S-M/L）・射程・種別・速度係数」と列が多い。

**30. AD&D 第1版「Permanent Character Folder」（TSR）【記憶・未閲覧】** 所在の参考: [Dragonsfoot](https://www.dragonsfoot.org/cs/)
- 見立て: 折り畳み式のフォルダー（綴じ込みの書類）。戦闘値は表紙の内側、所持品と財宝は別の面。

**31. D&D B/X（Moldvay/Cook）付属シート（TSR）【記憶・未閲覧】** URL 未取得
- 見立て: 学校の成績表のような簡素な帳票。AC・HP と並んで、**命中表を「相手の AC 9〜-3 に対する必要値」の数字の行としてシートに焼き込む**。

**32. Old-School Essentials 系 キャラクター記録シート（コミュニティ製）【記憶・未閲覧】** [itch.io](https://williamobraidislee.itch.io/old-school-essentials-advanced-fantasy-character-record-sheet)
- 見立て: B/X 風の記録帳。AC・HP・命中値（Attack bonus か THAC0）を上部の枠に置き、セーヴ 5 種を列にする（現物は未確認）。

**33. MPMB's Character Record Sheet（D&D 5e コミュニティ製・自動計算 PDF）【記憶・未閲覧】** 所在の参考: flapkan.com（未確認）
- 見立て: 自動計算の帳票。AC の内訳（Armor/Shield/Dex/Magic/Misc）、攻撃の表の「To Hit / Damage / Damage Type」の自動算出。弾薬の残数を管理する小表（Ammunition）が攻撃の表の近くにある。

**34. D&D Beyond の PDF 書き出し — Wizards/D&D Beyond【記憶・未閲覧】** URL 未取得
- 見立て: 公式シートの体裁に値を流し込んだもの。攻撃の表は、命中とダメージを計算済みで行ごとに出す。

**35. Pathfinder 2e 初版（2019）公式シート — Paizo【記憶・未閲覧】** [配布告知](https://paizo.com/community/blog/v5748dyo6sgsn)
- 見立て: リマスター版（3）の前身。AC（盾のハードネス付き）・セーヴ・HP・Strikes のブロックは同系統。属性（Alignment）の欄があった。

**36. Starfinder 1e 公式シート（空欄版）— Paizo【記憶・未閲覧】** [配布告知](https://paizo.com/blog/free-starfinder-character-sheets-download)
- 見立て: 宇宙船のコンソール。**EAC と KAC の 2 つの AC 枠を並べる**。Stamina/HP/Resolve の 3 資源を現在値と最大値で並べる。武器の表は Level/Attack Bonus/Damage/Critical/Range/Type/Ammo-Usage。

**37. Pathfinder for Savage Worlds シート — Pinnacle【記憶・未閲覧】** [配布](https://shop.peginc.com/products/pathfinder-for-savage-worlds-character-sheet-free-pdfs-form-fillable-and-non-form-fillable)
- 見立て: SWADE の骨格（38）に Pathfinder の意匠をかぶせたもの。

**38. Savage Worlds Adventure Edition（SWADE）公式シート — Pinnacle【記憶・未閲覧】** [配布](https://peginc.com/product/savage-worlds-character-sheet-pdf-swade/)
- 見立て: 冒険者の手帳。Pace・Parry・Toughness（括弧で鎧分を併記）を派生値として目立つ枠に並べる。Wounds（-1/-2/-3/Inc）と Fatigue は段の付いた追跡帯。Bennies は別枠。武器の表は Range/Damage/AP/ROF/Weight。

**39. SWADE コミュニティ製シート（Bearnadette）【記憶・未閲覧】** [itch.io](https://bearnadette.itch.io/swadesheet)
- 見立て: カード型（2022 年版）と記入式（2023 年版）。公式の派生値の枠を、手書きしやすく組み直したもの（詳細は未確認）。

**40. GURPS 第4版 キャラクターシート — Steve Jackson Games【記憶・未閲覧】** 所在の参考: Warehouse 23 で無料配布（URL 未確認）
- 見立て: 工学の仕様書。Basic Speed・Basic Move・Dodge・Parry・Block・DR を小枠に並べ、**荷重段階（None〜X-Heavy）ごとの Move と Dodge を表にする**（荷重が戦闘値を直接変えるため）。近接武器の表（Weapon/Damage/Reach/Parry/Notes）と遠隔武器の表（Acc/Range/RoF/Shots/ST/Bulk/Rcl）を分ける。

**41. Hero System（第6版）/ Champions シート — Hero Games【記憶・未閲覧】** URL 未取得
- 見立て: 時刻表。**SPD に対応した 1〜12 のフェーズ表（行動する Segment に印）**を持つ。OCV/DCV/OMCV/DMCV、PD/ED（rPD/rED）、BODY/STUN/END の現在値の欄。

**42. Mutants & Masterminds 第3版 シート — Green Ronin【記憶・未閲覧】** URL 未取得
- 見立て: ヒーローの資料ファイル。Defenses（Dodge/Parry/Fortitude/Toughness/Will）を縦の列に、Initiative は単独の枠、Offense は攻撃の表。Hero Points は丸のトークン欄。Power Points は作成用の集計欄で、戦闘欄とは離れている。

**43. Shadowrun 第5版 公式シート — Catalyst Game Labs【記憶・未閲覧】** 参考: [コミュニティ製 HTML 版](https://people.wku.edu/charles.plemons/shadowrun/bob/template_character_sheet.html)
- 見立て: マトリックスの端末やデッカーの画面（灰色と黄色の帯）。
- 戦闘値: **Condition Monitor**（肉体とスタン）を 3 マスごとの格子にし、3 マスごとに「-1」「-2」…の修正値を印字する。Initiative（Reaction＋Intuition＋1D6、Astral/Matrix 別）、Limits（Physical/Mental/Social）、Edge の丸。
- 資源: Nuyen と Karma（Total/Current）は Personal Data の枠に並ぶ。
- 武器・防御: 遠隔の表（Weapon/DV/AP/Mode/RC/Ammo）、近接の表（Reach/DV/AP）、Armor の表（Rating/Notes）。

**44. Shadowrun 第6版（Sixth World）— Catalyst Game Labs【記憶・未閲覧】** 参考: [公式ドシエ例](https://www.shadowrunsixthworld.com/wp-content/uploads/Dossier_Emu.pdf)（取得失敗）
- 見立て: 傭兵の個人ファイル（ドシエ）。Attack Rating（射程帯 Close/Near/Medium/Far/Extreme の 5 列）と Defense Rating、Edge の枠、Initiative、Condition Monitor。

**45. Shadowrun 第3版 シート — FASA【記憶・未閲覧】** URL 未取得
- 見立て: 端末画面。Condition Monitor は、L/M/S/D（軽傷/中傷/重傷/致命傷）の段に対応するマスの帯。Combat Pool、Initiative、Reaction。

**46. Shadowrun 第1・2版 シート — FASA【記憶・未閲覧】** URL 未取得
- 見立て: 同じ系譜の古い形。肉体・精神の Condition Monitor を縦の列にする（詳細は未確認）。

**47. Shadowrun: Anarchy シート — Catalyst【記憶・未閲覧】** URL 未取得
- 見立て: カード風の簡易ファイル。Armor と Condition Monitor をマスの帯にし、Edge と Shadow Amps を同じ面に置く。

**48. Cyberpunk 2020 公式シート — R. Talsorian Games【記憶・未閲覧】** URL 未取得
- 見立て: 企業書類。**部位別の SP 表（Location 欄に命中のダイス目 1・2-4・5・6・7-8・9-0）**、SAVE/BTM の枠、負傷の帯（Light/Serious/Critical/Mortal0-6 の 4 マス区切りと、各段の Stun 値）。武器の表は列が多い（Name/Type/WA/Conc/Avail/Dmg/#Shots/ROF/Rel）。

**49. The Witcher TRPG シート — R. Talsorian Games【記憶・未閲覧】** URL 未取得
- 見立て: 傭兵の帳面。部位別の SP、Vigor・Stamina・HP の追跡、武器の表（Acc/Dmg/Rel/Hands/Rng/Effect）（未確認）。

**50. Lancer パイロット/メック シート — Massif Press【記憶・未閲覧】** [配布（Core Book 無料版に同梱）](https://massif-press.itch.io/corebook-pdf-free)
- 見立て: 機体の仕様書と兵装のマウント図。メックの面は HP/Structure・Heat/Stress を並べた帯、Evasion・E-Defense・Armor・Speed・Size・Save・Sensors・Tech Attack の値の列。武器は**マウントのスロット（Main/Flex/Heavy）ごとの枠**に入れる。パイロットの面は別紙。

**51. Alien RPG 公式シート — Free League【記憶・未閲覧】** 配布告知: [Free League](https://freeleaguepublishing.com/?p=2933)／[ファン製の記入式版](https://jezgordon.itch.io/alien-rpg-custom-character-sheet)
- 見立て: 植民地の人員記録。HEALTH の箱、STRESS LEVEL（10 箱）、状態のチェック（Starving/Dehydrated/Exhausted/Freezing）、RADIATION。消耗品（Air/Power/Food/Water）は**サプライの数値（＝振るダイスの数）**として持つ。武器の表は Bonus/Damage/Range。

**52. Mutant: Year Zero シート — Free League【記憶・未閲覧】** URL 未取得
- 見立て: 荒廃地の記録帳。**各能力値の横に、ダメージの箱（Trauma）を同じ行で並べる**（能力値が体力を兼ねる）。武器（Bonus/Damage/Range）と Armor Rating。消耗品（Grub/Water/Bullets）の数値の枠。

**53. Forbidden Lands シート — Free League【記憶・未閲覧】** URL 未取得
- 見立て: 旅人の手帳。能力値とダメージの箱を同じ行に置くのは MYZ と同じ。**消耗品（Food/Water/Arrows/Torches）を、資源ダイス（D6〜D12）の欄で管理する**。武器（Bonus/Damage/Range/Comment）、Armor、Helmet、Shield。

**54. Twilight: 2000（第4版）シート — Free League【記憶・未閲覧】** URL 未取得
- 見立て: 兵士の装備記録。Hit Capacity と Stress Capacity、Coolness Under Fire、Radiation。弾薬は武器の欄の中にある（未確認）。

**55. Coriolis: The Third Horizon シート — Free League【記憶・未閲覧】** URL 未取得
- 見立て: 宇宙商人の航海日誌。HP・MP（心）、Radiation、武器（Bonus/Init/Damage/Crit/Range）、Armor、Birr（通貨）（未確認）。

**56. Vaesen シート — Free League【記憶・未閲覧】** URL 未取得
- 見立て: 19 世紀の調査手帳。Physical/Mental の Condition チェック（負傷を状態名で記録する）、武器の欄は小さい（未確認）。

**57. Dragonbane シート — Free League【記憶・未閲覧】** URL 未取得
- 見立て: 冒険の手帳。HP・WP の丸の帯、Armor・Helmet の値、武器の表（Grip/Range/Damage/Durability/Features）、**Damage Bonus（STR/AGL）を独立した欄に置く**（未確認）。

**58. The One Ring 第2版 シート — Free League【記憶・未閲覧】** URL 未取得
- 見立て: 中つ国の旅人の帳面。Endurance と Hope（現在値／最大値）、Load・Fatigue、Parry・Armour・Shield、武器（Damage/Injury/Load）。**Load（荷重）が Endurance と直接比べられる配置**が特徴（未確認）。

**59. Blade Runner RPG シート — Free League【記憶・未閲覧】** URL 未取得
- 見立て: 捜査官の身分証と事件ファイル。Health と Resolve の箱、武器の表（未確認）。

**60. Star Wars: Edge of the Empire シート — Fantasy Flight Games【記憶・未閲覧】** [FFG 告知](https://www.fantasyflightgames.com/en/news/2013/3/18/bound-for-adventure-part-one/)
- 見立て: 宇宙船の計器盤（上段に円と盾の計器が並ぶ）。**Soak・Wounds（Threshold/Current）・Strain（Threshold/Current）・Defense（Ranged/Melee）を最上段に横一列**で並べ、各計器を二分する。XP（Total/Available）はヘッダーの側。武器の表は Weapon/Skill/Range/Damage/Crit/Special。

**61. Genesys シート — Fantasy Flight Games / Edge Studio【記憶・未閲覧】** URL 未取得
- 見立て: EotE（60）と同じ計器盤の汎用版。Soak・Wounds・Strain・Defense の上段の列を継承する。

**62. Star Wars RPG（West End Games D6）シート【記憶・未閲覧】** URL 未取得
- 見立て: 帝国の人事記録風。負傷を Stunned/Wounded/Incapacitated/Mortally Wounded のチェックで記録。Force Points と Character Points は別枠。

**63. Star Wars Saga Edition シート — WotC【記憶・未閲覧】** URL 未取得
- 見立て: d20 の帳票。**Condition Track（-1/-2/-5/-10/無力化 の段の帯）**を独立させ、防御 3 種（Reflex/Fortitude/Will）と Damage Threshold を置く。

**64. Call of Cthulhu 7版 Pulp シート — Chaosium【記憶・未閲覧】**（ダウンロード済み・未描画） [PDF](https://downloads.chaosium.com/call-of-cthulhu/cha2300-investigator-sheets/CoC7_Investigator_Sheet_Pulp_autocalc.pdf)
- 見立て: 17 と同じ調書の型に Pulp Talents の欄を足したもの（PDF のメタデータでも 17 と同じ原型の名称）。

**65. Call of Cthulhu 7版 旧公式シート（2014）— Chaosium【記憶・未閲覧】** URL 未取得
- 見立て: 古い調書。HP・MP・Sanity・Luck を**数字を消していく格子**で持つ（Reign of Terror（18）と同じ発想）。

**66. Call of Cthulhu 第6版以前 シート — Chaosium【記憶・未閲覧】** URL 未取得
- 見立て: 古い調書。Sanity の 0〜99 の数字を消していく帯、HP と MP の格子、武器の表（Weapon/%/Damage/Range/Attacks/Hand/HP）。

**67. Basic Roleplaying 汎用シート — Chaosium【記憶・未閲覧】** [配布告知](https://chaosium.com/blogbasic-roleplaying-free-character-sheets-pack)
- 見立て: CoC と RQ に共通する BRP の帳票。HP・MP・Fatigue、武器の表に Parry 列、Armor の値（部位制は選択式）（未確認）。

**68. Mythras（RuneQuest 6）シート — The Design Mechanism【記憶・未閲覧】** URL 未取得
- 見立て: 人体図の帳面。**Action Points と Initiative（Strike Rank）を独立枠**にし、部位の表（1d20 の範囲/AP/HP）を置く。武器の表に Size/Reach/Damage/AP/HP/Traits。

**69. Warhammer Fantasy Roleplay 第4版 公式シート — Cubicle 7【記憶・未閲覧】** [無料資料ページ](https://cubicle7games.com/wfrp-free-resources/)
- 見立て: 帝国の羊皮紙文書。Characteristics の横の列、Movement、Fate/Fortune・Resilience/Resolve の対、Wounds。部位の Armour 表、武器の表（Group/Enc/Range-Reach/Damage/Qualities）、Wealth（Brass/Silver/Gold）（未確認）。

**70. Warhammer 40K: Wrath & Glory シート — Cubicle 7【記憶・未閲覧】** URL 未取得
- 見立て: 帝国の兵員記録。Defence・Resilience・Shock・Wounds・Speed、Wealth と Influence（未確認）。

**71. Dark Heresy 第2版 シート — FFG【記憶・未閲覧】** URL 未取得
- 見立て: 異端審問所の書類。**部位別の装甲表を人体図で表示**し、Wounds・Fatigue・Fate を置く。武器の表（Class/Range/RoF/Dam/Pen/Clip/Rld）。

**72. Vampire: The Masquerade 第5版 シート — Renegade Game Studios【記憶・未閲覧】** [配布ページ](https://renegadegamestudios.com/vampire-the-masquerade-5th-edition-roleplaying-game-pdf-fillable-character-sheet)
- 見立て: ゴシックの手記。Health と Willpower を、**同じ箱の帯に「/」（表層のダメージ）と「×」（深刻なダメージ）の記号を書き分けて**記録する。Hunger は別のダイスの欄。武器の欄は小さいか、ない（未確認）。

**73. Vampire: The Masquerade 改訂版/V20 シート — White Wolf/Onyx Path【記憶・未閲覧】** URL 未取得
- 見立て: 古典的なゴシックの台帳。**Health の段の列（Bruised〜Incapacitated、各段にダイスのペナルティを印字）**。Willpower と Blood Pool の丸や四角。2 ページ目の Combat 表（Weapon/Diff/Damage/Range/Rate/Clip/Conceal）と Armor（Class/Rating/Penalty）。

**74. Hunter: The Reckoning 第5版 シート — Renegade【記憶・未閲覧】** [配布ページ](https://renegadegamestudios.com/hunter-the-reckoning-5th-edition-roleplaying-game-fillable-pdf-character-sheet/)
- 見立て: V5（72）と同じ骨格。Desperation と Danger は卓の値として別枠（未確認）。

**75. Chronicles of Darkness 第2版 シート — Onyx Path【記憶・未閲覧】** URL 未取得
- 見立て: 黒い表紙の手帳。**Size/Speed/Defense/Armor/Initiative Mod を「その他の特徴」の短い行の列に並べる**。Health の箱と Willpower の丸と四角。

**76. Exalted 第3版 シート — Onyx Path【記憶・未閲覧】** URL 未取得
- 見立て: 天上の書簡。Health の段（-0/-1/-2/-4/Incap）、Parry・Evasion・Soak・Hardness、Motes のプール。武器の表（Accuracy/Damage/Defense/Overwhelming）（未確認）。

**77. Classic Traveller（GDW）シート【記憶・未閲覧】** URL 未取得
- 見立て: 軍の除隊書類。**UPP（能力値 6 つを 16 進数でつないだ文字列）**を 1 行で書く。武器と防具は所持品の行。

**78. Cepheus Engine 系シート【記憶・未閲覧】** URL 未取得
- 見立て: Classic Traveller の帳票を継承したもの。

**79. Stars Without Number（改訂版）シート — Sine Nomine【記憶・未閲覧】** URL 未取得
- 見立て: 宇宙船乗りの記録。AC・Attack Bonus・HP・System Strain・Effort。武器の表（Damage/Range/Mag/Attr）（未確認）。

**80. Mörk Borg シート — Free League / Stockholm Kartell【記憶・未閲覧】** URL 未取得
- 見立て: 黙示録のパンク誌（黒と黄の殴り書き）。HP・Omens・Powers を大きな手書き風の枠に。装備は数行の自由記述。

**81. Dungeon Crawl Classics シート — Goodman Games【記憶・未閲覧】** [配布告知](https://goodman-games.com/?p=2138)
- 見立て: 0 レベルの葬送の帳面（4 人分の名簿）。Init・AC・HP・Speed・Luck の小枠。武器は 1 行（未確認）。

**82. Dungeon World プレイブック — Sage Kobold【記憶・未閲覧】** URL 未取得
- 見立て: クラス別の冊子。Damage（クラスのダメージダイス）・Armor・HP（Max）を上段に、**所持品をあらかじめ印字したチェック一覧＋Load の上限**で持つ。イニシアチブはない。

**83. Apocalypse World（第2版）プレイブック — Lumpley Games【記憶・未閲覧】** URL 未取得
- 見立て: 終末の手紙。**Harm の時計（12 時方向から 6 分割で塗る円）**と、Gear の欄の武器（harm 値と距離のタグ）。Armor はタグで書く。

**84. Monster of the Week プレイブック — Evil Hat【記憶・未閲覧】** URL 未取得
- 見立て: 怪物狩りの手帳。Harm の 8 箱（4 番目以降は Unstable）、Luck の 7 箱、武器（harm とタグ）。

**85. Torchbearer 第2版 シート — Burning Wheel HQ【記憶・未閲覧】** URL 未取得
- 見立て: 地下探索の持ち物チェック表。**Conditions の帯（Fresh/Hungry & Thirsty/Angry/Afraid/Exhausted/Injured/Sick/Dead）**と、**身体の部位スロットの所持品欄**（頭・首・手（装備/携行）・胴・ベルト・足・背嚢）。手に持つことが「装備中」になる。

**86. Mouse Guard（第2版）シート — Burning Wheel HQ【記憶・未閲覧】** URL 未取得
- 見立て: 衛兵隊の記録。Conditions のチェック帯（Healthy/Hungry & Thirsty/Angry/Tired/Injured/Sick）。武器は Gear の行（未確認）。

**87. Burning Wheel シート — Burning Wheel HQ【記憶・未閲覧】** URL 未取得
- 見立て: 測量の表。**Physical Tolerances（Su/Li/Mi/Se/Tr/Mo の傷の閾値の目盛り）**と、武器（Pow/Add/VA/WS/Length）、部位別の鎧ダイス。

**88. HackMaster（第5版）シート — Kenzer & Company【記憶・未閲覧】** URL 未取得
- 見立て: 帳簿。**HP を番号付きの箱の行で消す**、武器の表に Speed（秒数）・Reach・Damage・Defense の列、Top（気絶の閾値）（未確認）。

**89. Palladium / Rifts シート — Palladium Books【記憶・未閲覧】** [character-sheets ページ](https://palladiumbooks.com/character-sheets/)（内容未確認）
- 見立て: 傭兵の記録。**Hit Points・S.D.C.・M.D.C. を別々の欄**にし、Combat の欄に「近接ラウンドあたりの攻撃回数・Strike・Parry・Dodge・Roll with Punch・Initiative」のボーナスを列挙する。防具は A.R. と S.D.C./M.D.C.。

**90. Eclipse Phase 第2版 シート — Posthuman Studios【記憶・未閲覧】** URL 未取得
- 見立て: 義体の仕様書と人格の記録。Durability・Wound Threshold・Death Rating（義体側）と Lucidity・Trauma（精神側）を分け、Armor を Energy/Kinetic の 2 値で持つ。Pools（Insight/Moxie/Vigor/Flex）。

**91. Infinity RPG（2d20）シート — Modiphius【記憶・未閲覧】** URL 未取得
- 見立て: 軍の作戦端末。Firewall/Resolve/Vigour の 3 系統の Soak（Armour/Interference/Morale）とダメージの段（Breaches/Harms/Wounds/Metanoia）（未確認）。

**92. Conan: Adventures in an Age Undreamed Of シート — Modiphius【記憶・未閲覧】** URL 未取得
- 見立て: 古代の巻物。Vigor/Resolve、Harms（Wounds/Trauma の 5 箱）、Soak（Armor/Courage）、Gold。

**93. Star Trek Adventures 第1版 シート — Modiphius【記憶・未閲覧】** [配布](https://modiphius.net/products/star-trek-adventures-character-sheets-free-pdf)
- 見立て: **LCARS（艦内コンソール画面）**の丸い角の色帯。Stress の箱の帯、Determination、Resistance、武器（Damage/Qualities）。

**94. Star Trek Adventures 第2版（Quickstart 付属シート）— Modiphius【記憶・未閲覧】** [Quickstart](https://modiphius.us/products/star-trek-adventures-the-roleplaying-game-second-edition-quickstart-guide-pdf)
- 見立て: LCARS の継承。詳細は未確認。

**95. Dune: Adventures in the Imperium シート — Modiphius【記憶・未閲覧】** URL 未取得
- 見立て: 家門の紋章付き書簡。**HP も武器の表もなく**、Assets（武器も資産の一つ）、Determination で表す（未確認）。

**96. Cypher System シート — Monte Cook Games【記憶・未閲覧】** URL 未取得
- 見立て: 3 つのタンク（Might/Speed/Intellect の Pool/Edge）。**Damage Track（Hale→Impaired→Debilitated→Dead）**、Recovery Rolls（1 Action/10 min/1 hour/10 hours のチェック）、Armor の単独枠、Attacks の欄、Cyphers の上限。

**97. Numenera Discovery/Destiny シート — Monte Cook Games【記憶・未閲覧】** URL 未取得
- 見立て: Cypher（96）と同じ。Shins（通貨）と Oddities は別の小枠。

**98. 13th Age シート — Pelgrane Press【記憶・未閲覧】** URL 未取得
- 見立て: 英雄譚の帳面。**AC/PD/MD の 3 防御を並べる**、HP と Recoveries（回数と回復ダイス）。Basic Attacks は近接と遠隔の各 1 行（命中/ダメージ/ミス時）。Escalation Die は卓の値なので、シートにない（未確認）。

**99. Marvel Multiverse RPG シート — Marvel【記憶・未閲覧】** URL 未取得
- 見立て: ヒーローのファイル。能力値ごとの Defense スコア、Health/Focus の現在値の帯、Karma、Initiative 修正、移動の各速度（Run/Climb/Swim/Jump）（未確認）。

**100. Legend of the Five Rings 第5版（FFG）シート — FFG【記憶・未閲覧】** URL 未取得
- 見立て: 和紙の巻物（海外製の和風）。Endurance/Composure/Focus/Vigilance の 4 値と、Fatigue/Strife の現在値。武器の表（Skill/Range/Damage/Deadliness/Grips）。

**101. 7th Sea 第2版 シート — John Wick Presents / Chaosium【記憶・未閲覧】** URL 未取得
- 見立て: 海賊の航海日誌。**Death Spiral（Wounds の帯の要所に Dramatic Wound の印）**（未確認）。

**102. Ars Magica 第5版 シート — Atlas Games【記憶・未閲覧】** URL 未取得
- 見立て: 魔道院の記録。Combat の表（Init/Atk/Dfn/Dam を武器ごとに 1 行）、Soak、Wound の段（Light/Medium/Heavy/Incapacitated）、Fatigue の段。

**103. Fate Accelerated 大判版（Large Type）— Evil Hat【記憶・未閲覧】** [PDF](https://evilhat.com/wp-content/uploads/2022/04/FAcT-Large-Type-Character-Sheet-1.pdf)
- 見立て: Fate Core（14）と同じ ID カードを、大きな文字に組み直したもの。

**104. Unbound シート — Rowan, Rook and Decard【記憶・未閲覧】** [itch.io](https://rowanrookanddecard.itch.io/unbound-character-sheet)
- 見立て: 簡素な記録カード（詳細は未確認）。

### Inferences
- 閲覧した 26 枚では、「戦闘中に変わる値」を他と区別する手段は、**形（盾・ハート・矢印・六角形）、地の色（灰色の帯・黒帯）、配置（上段か中央に固める）**の 3 つの組み合わせだった。罫線の太さの違いだけで分けている例は見当たらなかった。
- 資源（通貨・XP）は、多くの例で**装備欄の付属か、2 ページ目の隅**にある（D&D 2014 の通貨タブ、D&D 2024・PF2R・PF1・CPR は 2 ページ目、Blades は右上の隅、Mothership は最下段の端）。
- イニシアチブ・速度は、HP や AC ほど強く囲われない例が多い（D&D 2024 ではサイズ・受動知覚と同じ部品、Traveller・CoC には専用欄すらない）。

### Gaps
- B 群（27〜104）は描画していない。記述は検証前の知識であり、とくに列名と配置の細部には誤りがありうる。根拠に使う前に現物の確認が要る。
- Free League 各社のサイトと peginc の配布ページは自動取得を拒否（403/404）し、GURPS・Shadowrun・Lancer の公式 PDF も直接の URL を確定できなかった。

---

## 問2 戦闘中に変わる値（イニシアチブ・速度・行動・HP・状態）と資源（通貨・XP・弾）をどう見分けさせているか

### Takeaway
閲覧した実例では、**戦闘中に変わる値は「図像の枠」または「消し込む帯（箱の列・数字の列）」で表し、資源は「装備の付属欄」か「別の面の隅」に置く**という分け方がはっきりしていた。同じ「数を減らしていく」ものでも、HP やストレスは大きな帯で紙の中央か上段に、通貨は小さな欄か絵で隅に、と大きさと位置で分けている。

### Cited Findings
- D&D 2024 は、AC（盾）・HP（Current/Temp/Max）・Hit Dice・Death Saves をヘッダーの右半分に集め、通貨は 2 ページ目の Coins の小箱 5 つ、XP は名前の横の卵形バッジに入れる — [D&D 2024 シート](https://media.dndbeyond.com/compendium-images/free-rules/ph/character-sheet.pdf)
- D&D 2014 は、AC・Initiative・Speed・HP・Hit Dice・Death Saves を一枚の灰色の地のパネルにまとめ、通貨は装備枠の左端のタブにする — [D&D 5e 2014 シート](https://media.wizards.com/2016/dnd/downloads/5E_CharacterSheet_Fillable.pdf)
- PF2 リマスターは、値ごとにアイコン（シャツ＝AC、ハート＝HP、虫眼鏡＝知覚、矢印＝速度）を与え、Hero Points は右上の六角形 3 つ、通貨は 2 ページ目の丸 4 つにする — [PF2R シート](https://downloads.paizo.com/RemasterPlayerCoreCharacterSheet.pdf)
- PF1 は、1 ページ目に通貨と XP を置かず、2 ページ目の MONEY と EXPERIENCE POINTS に分ける — [PF1 記録シート ZIP](https://downloads.paizo.com/PZOCUP009E_PathfinderRPG_RecordSheets.zip)
- Mothership 1e は、HEALTH・WOUNDS・STRESS を同じ「斜線で二分した楕円」で揃え、ARMOR POINTS と CREDITS は最下段の左右の端に置く — [Mothership シート](https://cdn.shopify.com/s/files/1/0022/2727/3817/files/Mothership-Character-Sheet.pdf)
- Blades in the Dark は、STRESS と TRAUMA を目盛りの帯、HARM を 3 段のペナルティ付きの表にして左ページに置き、COIN・STASH は右上の隅の小さな四角の列にする — [Cutter プレイブック](https://bladesinthedark.com/sites/default/files/sheets/blades_sheets_v8_2_Cutter.pdf)
- Daggerheart は、HP と Stress を「実線の箱＋破線の拡張箱」の帯に、Hope を菱形の帯にし、Gold は数字でなく小袋・袋・宝箱の絵で数える — [Daggerheart シート](https://www.daggerheart.com/wp-content/uploads/2025/05/Character-Sheets-and-Guides-Daggerheart-Aug252026.pdf)
- Cyberpunk RED は、HP・Seriously Wounded・Death Save を左下の一塊にし、重傷時のペナルティ文を赤地の白抜きで枠の中に印字する。現金と弾薬は 2 ページ目の所持品表の末尾の 2 行に置く — [CPR コアシート](https://rtalsoriangames.com/wp-content/uploads/2020/11/RTG-CPR-CharacterSheet.pdf)
- Cyberpunk RED Data Pack は、能力値から HP・重傷閾値・死亡セーヴ・人間性への矢印で、派生関係を図示する — [CPR Data Pack](https://rtalsoriangames.com/wp-content/uploads/2021/09/RTG-CPR-DataPack-Charsheet-CLC.pdf)
- RuneQuest は、HP と MP を「数字の格子を消す」形で左右対称に置き、通貨は 2 ページ目の最下行の小さな一行にする — [RQG シート](https://www.chaosium.com/content/FreePDFs/RuneQuest/Character%20Sheets/RQG%20Adventurer%20Sheets%201.0.1.pdf)
- CoC Reign of Terror は、Luck と Sanity を紙の左右の余白いっぱいに 99→0 の丸の縦列として置く — [CoC Reign of Terror シート](https://www.chaosium.com/content/FreePDFs/CoC/Character%20Sheets/Reign%20of%20Terror/Reign%20of%20Terror_PC_Sheet_Version_A_Color_AUTOCALC.pdf)
- CoC 7版 Standard は、HP・MP・Luck・Sanity を右上に「最大／現在」で縦に並べ、状態のチェック（重傷・気絶・瀕死）を一行で横に並べる — [CoC7 Standard](https://downloads.chaosium.com/call-of-cthulhu/cha2300-investigator-sheets/CoC7_Investigator_Sheet_Standard_autocalc.pdf)
- Traveller 2e は、能力値の六角形が体力を兼ね、FINANCES は防具と同じ上段にあるが、帯の色と形が違う — [Traveller シート](https://cdn.shopify.com/s/files/1/0609/6139/0839/files/travcharsheet.pdf?v=1642023989)
- Fate Core は、Fate ポイントを ID 枠に重ねた円（現在／リフレッシュ）とし、ストレスは番号入りの箱で、未解放の箱を灰色にする — [Fate Core シート](https://evilhat.com/wp-content/uploads/2022/04/Fate-Core-Character-Sheet.pdf)

### Inferences
- 区別の主な軸は、次の 3 つと読める。
  1. **形**: 戦闘の値には固有の図形（盾・ハート・六角形・楕円）を与え、資源には数字の小箱か絵を与える。
  2. **位置**: 戦闘の値は上段か中央の一塊に、資源は装備の付属欄・2 ページ目・隅に置く。
  3. **記入のしかた**: 戦闘の値は「現在値／最大値」の二分の枠か、消し込む帯（箱・数字の列）。資源は合計の数字を書き換える欄。
- 弾薬の扱いは二つに分かれる。一つは武器の行の中に置くもの（SF2 の Mag/Exp、CoC の Ammo 列、CPR の Ammo 列、Traveller の Magazine 列）で、もう一つは資源として所持品の末尾に置くもの（CPR 2 ページ目の Ammunition 行）。**同じ CPR が両方を持っている**ので、「装填数（武器の状態）」と「予備弾（資源）」を分けて扱っていると読める。
- 「戦闘中に変わる値」のうち、**HP・状態・防御は強く囲われる一方、イニシアチブ・速度は弱く扱われる**傾向がある（D&D 2024 ではサイズと同じ部品、PF2R は知覚で代用、Traveller・CoC・Mothership には専用欄がない）。紙のシートでは、イニシアチブは「書き換えない値」とみなされやすいと読める。

### Gaps
- 行動ポイントやラウンドごとの行動回数をシート上で追跡する例（Mythras の Action Points、Hero System のフェーズ表、Palladium の攻撃回数）は、すべて B 群（未閲覧）で、現物の見せ方を確かめていない。
- Shadowrun の Edge と Condition Monitor の現物の見せ方は、公式 PDF を取得できず確かめていない。

---

## 問3 装備中の武器（攻撃・受け）と防御・装甲の合計の見せ方

### Takeaway
武器の見せ方は **(a) 1 行 1 武器の表**（D&D・CoC・CPR・Traveller・RQ・WFRP）と、**(b) 1 武器 1 ブロック**（PF1・PF2R・SF2・Daggerheart）に分かれる。(b) は武器ごとに命中の内訳とダメージの枠を持つので、「いま構えている武器」が一目で分かる。防御の合計は、**単一の値に集約する型**（D&D の AC 盾、PF の AC）と、**部位ごとに持つ型**（RQ の人体図、WFRP の部位表、CPR の Head/Body）に分かれる。合計の行や欄を明示する例（PF1 の AC ITEMS の TOTALS 行、WFRP2 の「AP＋TB＝」、Traveller の TOTAL CARRIED MASS）は少数だった。

### Cited Findings
- PF2 リマスターは、近接 3・遠隔 2 の武器ブロックを持ち、各ブロックに武器名・命中の総計（能力＋熟練＋アイテムの内訳）・ダメージ・B/P/S の丸・特性の行を備える — [PF2R シート](https://downloads.paizo.com/RemasterPlayerCoreCharacterSheet.pdf)
- SF2 は、遠隔の武器ブロックに Range と、分数の形の Mag/Exp 欄を加える — [SF2 シート](https://downloads.paizo.com/StarfinderSecondEdition_CharacterSheet.pdf)
- PF1 は、黒帯の WEAPON 見出しの 1 武器 1 ブロックを 5 段積み、AC は「10＋鎧＋盾＋敏捷＋サイズ＋外皮＋反発＋その他」の足し算の列、2 ページ目の AC ITEMS 表に TOTALS 行を持つ — [PF1 ZIP](https://downloads.paizo.com/PZOCUP009E_PathfinderRPG_RecordSheets.zip)
- Daggerheart は、ACTIVE WEAPONS（Primary/Secondary）・ACTIVE ARMOR と、INVENTORY WEAPON を枠の名前で分け、鎧スロットを盾のアイコンの格子にする — [Daggerheart シート](https://www.daggerheart.com/wp-content/uploads/2025/05/Character-Sheets-and-Guides-Daggerheart-Aug252026.pdf)
- Shield Maidens は、武器欄を LEFT/RIGHT/TWO HANDED の手ごとのスロットにする — [Shield Maidens シート](https://cdn.shopify.com/s/files/1/0609/6139/0839/files/Shield_Maidens_Character_Sheet.pdf?v=1689602107)
- RuneQuest は、人体図の各部位に AP と HP を置き、武器の表には武器自体の HP 列と行動順（SR）列を持つ — [RQG シート](https://www.chaosium.com/content/FreePDFs/RuneQuest/Character%20Sheets/RQG%20Adventurer%20Sheets%201.0.1.pdf)
- WFRP2（コミュニティ製）は、部位の範囲表の各部位に「AP＋TB＝」の合計欄を持ち、近接と射撃の武器表を COMBAT REFERENCE の見出しの下にまとめる — [WFRP2 EOG シート](https://www.orderofgamers.com/downloads/WFRP2_CharacterSheet_v1.1.pdf)
- Cyberpunk RED は、Armor 表（Head/Body/Shield × SP/Penalty）にペナルティの適用先を白抜き文字で添え、Weapon 表（DMG/Ammo/ROF/Notes）と横に並べる — [CPR コアシート](https://rtalsoriangames.com/wp-content/uploads/2020/11/RTG-CPR-CharacterSheet.pdf)
- CoC 7版は、最下段の COMBAT 帯に武器表（技能の 3 段階・ダメージ・攻撃回数・射程・弾・故障）を置き、その横に Move・Build・Dodge・Damage Bonus を縦に並べる。防具の欄はない — [CoC7 Standard](https://downloads.chaosium.com/call-of-cthulhu/cha2300-investigator-sheets/CoC7_Investigator_Sheet_Standard_autocalc.pdf)
- Traveller 2e は、ARMOUR（Type/Rad/Protection/KG/Options）と WEAPONS（Weapon/TL/Range/Damage/KG/Magazine/Traits）を別の表にし、所持品に TOTAL CARRIED MASS の帯を持つ — [Traveller シート](https://cdn.shopify.com/s/files/1/0609/6139/0839/files/travcharsheet.pdf?v=1642023989)
- Blades in the Dark は武器の数値を持たず、ITEMS のチェック一覧で、重い品は□を連結して負荷の重さを示す。鎧は ARMOR/HEAVY/SPECIAL の使用チェック — [Cutter プレイブック](https://bladesinthedark.com/sites/default/files/sheets/blades_sheets_v8_2_Cutter.pdf)
- D&D 2024 と 2014 は、どちらも防具の表を持たず、AC の盾 1 箇所に集約する。武器表は名前・命中・ダメージ・備考 — [D&D 2024](https://media.dndbeyond.com/compendium-images/free-rules/ph/character-sheet.pdf)／[D&D 2014](https://media.wizards.com/2016/dnd/downloads/5E_CharacterSheet_Fillable.pdf)

### Inferences
- **受け（パリー・ブロック）を武器の欄に置く例**は、閲覧した範囲では RQ の盾の枠（SKILL/HP/DMG）と PF2R/SF2 の盾の枠（Hardness/Max HP/BT/HP）だけだった。受けを武器の行の列として持つ GURPS（Parry 列）は未閲覧。
- 「いま装備しているもの」と「所持品」の区別は、**枠の名前で分ける**（Daggerheart の Active と Inventory、PF2R/SF2 2 ページ目の Held/Worn/Consumables）か、**身体の部位のスロットで分ける**（Shield Maidens の手ごと、Torchbearer の部位スロット[未閲覧]）か、の二通りがある。
- 防御の合計を一つの値で書く型（D&D・PF）は、内訳を足し算の列で添えることが多い（PF1 の AC、PF2R の AC の内訳）。部位制の型（RQ・WFRP・CPR）は、合計の欄を持たないか、部位ごとに合計を書く。

### Gaps
- GURPS・Hero・Shadowrun・Lancer の現物（受けの列、マウント図、射程帯の命中列）は未閲覧。
- 二刀流や武器の持ち替えを、紙の上でどう示すか（「手に持っている」の印）は、Daggerheart の手のアイコンと Shield Maidens の LEFT/RIGHT 以外では確かめていない。

---

## 問4 シート全体の見立てと、そこから戦闘値・装備欄がどう導かれているか

### Takeaway
閲覧した 26 枚の見立ては、おおむね **(1) 身分証・調書型**（CoC・2300AD・Paranoia・Traveller）、**(2) 計器盤・端末型**（PF2R/SF2・Cyberpunk RED・Traveller）、**(3) 台帳・帳簿型**（Blades・PF1・D&D 2014）、**(4) 物の形をそのまま紙にする型**（Shield Maidens の盾、RuneQuest の人体図）、**(5) 手帳・カード型**（Shadowdark・Fate・Daggerheart）に分かれる。見立てごとに、戦闘値の欄の形が導かれている。たとえば、計器盤なら値ごとのアイコンと計器、調書なら「最大／現在」の二分の欄、台帳ならチェックの列と消し込む帯、物の形なら部位ごとのスロット。

### Cited Findings
- 調書型: CoC 7版は、写真の枠・氏名・出生地・職業の行を持つ「時代の調査員ファイル」で、戦闘値は「最大／現在」の帳票の欄になる — [CoC7 Standard](https://downloads.chaosium.com/call-of-cthulhu/cha2300-investigator-sheets/CoC7_Investigator_Sheet_Standard_autocalc.pdf)
- 調書型: 2300AD は「PERSONAL DATA FILE」と銘打ち、負傷を WOUNDS の表（種類・部位・回復期間）の記録の行として書く — [2300AD シート](https://cdn.shopify.com/s/files/1/0609/6139/0839/files/2300adcharsheet_-_13-10-26.pdf?v=1791883268)
- 役所の書式: Paranoia は、PART 1〜4 の章立ての役所の書式で、負傷を「Fine→Dead」の段のチェックで書き、装備を支給品（表面）と違法品（裏面）に分ける — [Paranoia シート](https://cdn.shopify.com/s/files/1/0609/6139/0839/files/ParanoiaCharSheet.pdf?v=1695638015)
- 計器盤型: PF2R と SF2 は、値ごとに専用の図像（シャツ・ハート・虫眼鏡・矢印・武器の型）を与える — [PF2R](https://downloads.paizo.com/RemasterPlayerCoreCharacterSheet.pdf)／[SF2](https://downloads.paizo.com/StarfinderSecondEdition_CharacterSheet.pdf)
- 端末型: Cyberpunk RED は、赤い HUD の縁取りとデータのノイズの帯を持ち、ペナルティの文言を画面上の警告のように枠に焼き込む — [CPR コアシート](https://rtalsoriangames.com/wp-content/uploads/2020/11/RTG-CPR-CharacterSheet.pdf)
- 端末型: Traveller 2e は、斜めの角・帯の見出し・六角形の網目の背景を持つ船内端末の意匠で、能力値を六角形の計器にする — [Traveller シート](https://cdn.shopify.com/s/files/1/0609/6139/0839/files/travcharsheet.pdf?v=1642023989)
- 台帳型: Blades は、ストレスや XP を目盛りの帯、所持品をチェックの列にした盗賊団の台帳で、武器の数値の表は持たない — [Cutter プレイブック](https://bladesinthedark.com/sites/default/files/sheets/blades_sheets_v8_2_Cutter.pdf)
- 計算書式型: PF1 は、各戦闘値を「合計＝要素の和」の行にする — [PF1 ZIP](https://downloads.paizo.com/PZOCUP009E_PathfinderRPG_RecordSheets.zip)
- 物の形型: Shield Maidens は紙全体を盾の形にし、上辺に体力と防御の図形、内側に手ごとの武器スロットと部位ごとの改造スロットを置く — [Shield Maidens シート](https://cdn.shopify.com/s/files/1/0609/6139/0839/files/Shield_Maidens_Character_Sheet.pdf?v=1689602107)
- 物の形型: RuneQuest は人体のシルエットを描き、部位ごとに AP と HP を書かせる — [RQG シート](https://www.chaosium.com/content/FreePDFs/RuneQuest/Character%20Sheets/RQG%20Adventurer%20Sheets%201.0.1.pdf)
- 作成手順型: Mothership 1e は、作成手順 1〜8 を矢印でつないだフローチャートを、そのままシートにしている — [Mothership シート](https://cdn.shopify.com/s/files/1/0022/2727/3817/files/Mothership-Character-Sheet.pdf)
- カード・装備スロット型: Daggerheart は、Active と Inventory の区別と両手のアイコンで、カードゲームの装備の場を見立てている — [Daggerheart シート](https://www.daggerheart.com/wp-content/uploads/2025/05/Character-Sheets-and-Guides-Daggerheart-Aug252026.pdf)
- 手帳型: Shadowdark は小判型で、インクの飛沫のラベルと番号付きの所持品スロットを持つ — [Shadowdark 配布ページ](https://www.thearcanelibrary.com/blogs/shadowdark-blog/shadowdark-rpg-character-sheet)
- 劇場型: D&D 2024 は、各枠に幕の意匠を付ける — [D&D 2024](https://media.dndbeyond.com/compendium-images/free-rules/ph/character-sheet.pdf)

### Inferences
- 見立てが具体的なほど、欄の形がそこから自然に決まっている。
  - 盾の見立てなら、防御は盾の上辺に置かれ、武器は手ごとに分かれる。
  - 人体図の見立てなら、防具は部位の欄になる。
  - 端末の見立てなら、ペナルティは警告文として出る。
  - 台帳の見立てなら、消耗はチェックの列になる。

  逆に、D&D 2024 の幕の意匠は装飾として全枠に共通で、戦闘値と戦闘外の値（サイズ・受動知覚）を区別する役には立っていない。
- 「軍の端末・身分証」型（Traveller・2300AD・CPR）では、**通貨や財務（FINANCES）が戦闘値と同じ面に出やすい**。調書の一項目として、資金も「記録された事実」と見なされるためと読める。一方、計器盤型（PF2R/SF2）は、通貨を別の面に追い出している。
- （TNX への示唆・推測）TNX のサイドバーは、戦闘中に変わる値（CS・AR）と装備（使用武器・防御力）を扱う。「見立てから欄の形を導く」という観点では、まず一つの見立てを決め、その語彙（計器なら計器、調書なら最大／現在の欄、台帳ならチェックの列）で戦闘値と装備を表すという順序が、閲覧した事例と整合する。ただし、どの見立てを採るかは本調査の範囲外で、設計判断はユーザーに委ねる。

### Gaps
- B 群（未閲覧）の「見立て」は記憶に基づく一言で、現物で確かめていない。
- 意匠の作者がどの見立てを意図したかを示す一次資料（デザイナーの解説記事など）は、今回探していない。見立ての判定はすべて、閲覧者（本調査）の解釈である。
