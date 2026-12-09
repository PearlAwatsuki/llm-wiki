# 国内TRPGの紙・PDFキャラクターシート — 戦闘値・資源・装備表示の実例調査

調査日: 2026-11-28。方法: 公式配布ページ（FEAR、富士見書房 TRPG Online、グループSNE、ログ・ホライズンTRPG公式）からブランクシートのPDFを取得し、1ページ目を画像にして**目視**で確認した（PDFの文字が拾えるものは、ラベル位置の抽出結果も使った）。冒険企画局（bouken.jp）は自動取得を拒否されたため調べられていない（Gaps 参照）。オンラインシートは画面を見ておらず、本文テキストから構造を読み取っただけ（該当事例に注記）。ルールブックの文面は写さず、レイアウトは自分の言葉で記述した。

表記の約束:
- 「戦闘値」= 戦闘中に参照・変動する値（行動値・CS・先制・イニシアチブ・HP/MP など）。
- 「資源」= 経験点・成長点・所持金・財産ポイント・報酬点など。
- 「見立て」= シート全体が何を模しているか。そこから戦闘値・装備の欄がどう配置されているかを「→」で一言添えた。
- 「近似重複」= 同じ骨格の版違い。番号は振ったが、独立した設計とはみなさない。

---

## 問1: 事例カタログ（番号付き、102件）

### Takeaway
国内の紙シートは、少数の「骨格」の派生でほぼ説明できる。FEAR には (A) アルシャード系「戦闘値表」（行=戦闘値、列=ベース→クラス→未装備小計→装備列→右端の太い合計列）、(B) アリアンロッド2E系「戦闘行列」（対角だけ白く残し、他を灰色で塗る）、(C) N◎VA系「身上書」（CS を能力値の横の独立枠に置き、武器・防具は台帳型の表で、防具だけに黒帯の合計行）がある。グループSNE／富士見のソード・ワールドは (D)「計算書」型（式と矢印で合計の太枠へ流す）である。このほか、戦闘値の欄自体を持たない物語系の骨格 (E) がある。

### Cited Findings

#### トーキョーN◎VA系（FEAR）
1. **トーキョーN◎VA THE AXLERATION「プロファイルシート」**（FEAR、横見開き）— [PDF](https://www.fear.co.jp/novax/download/nx_profile_sheet.pdf) / [配布元メニュー](https://www.fear.co.jp/novax/menu.htm)
   - 見立て: 人物ファイル（身上書）。→ CS は能力値・制御値の帯の右に独立した枠として置かれ、装備は右ページの「所持品台帳」の表になる。
   - 戦闘値: 「コンバットスピード」枠。見出しに算式を小さく添えている。4つの能力値枠（斜線で基本値と制御値に分割）の右隣にあり、形は能力値と同格の箱。
   - 資源: 消費経験点は氏名・所属の下にある身元欄の小枠。所持金欄はない。CS とは見開きの反対側にあり、枠の書式も身元欄の書式である。
   - 武器・防具: 武器表は名称／隠／攻／受／射／電制／部位／解説。防具表は隠／防S/P/I／制／電制／部位で、**最下行は黒地の「合計」行**（S/P/I と制だけに記入升）。サイバーウェア／トロン／ヴィークル／住居も同じ型の表を縦に積む。
2. **トーキョーN◎VA THE AXLERATION「CSシート」**（FEAR、A4縦、卓用の別紙）— [PDF](https://www.fear.co.jp/novax/download/nx_cs_sheet.pdf)
   - 見立て: 行動順の盤面（ボード）。→ CS をキャラクターシートから外し、卓上の升目に移している。
   - 「41以上」と 40〜1 の升目（数字は灰色のタブ）、最下段に「AR1以上かつCS0以下」（淡い灰）と「AR0かつCS0以下」（濃い灰）の帯がある。各升にキャラクター名やコマを置いて使う。
3. **トーキョーN◎VA CRUDE「プロファイルシート Ver4.1」**（FEAR、縦）— [PDF](https://www.fear.co.jp/novax/download/nx_tnc_profile_sheet41.pdf)
   - 見立て: 簡易な名刺カード。→ 能力値・CS・武器の欄そのものがない。スタイルと神業のチェック□、スートの記号付き技能、自由記入のダメージ欄だけ。
4. **トーキョーN◎VA CRUDE「プロファイルシート Ver3.0」**（FEAR）— [PDF](https://www.fear.co.jp/novax/download/cm_profile_sheet_003.pdf)
   - 見立て: 名刺と切り取り式の券。→ 経験点をチェックリスト＋合計で管理し、点線で切り取る「経験点チケット」（ルーラーの署名欄付き）として**報酬を物理的に切り離している**。
5. **トーキョー・ナイトメア キャラクターシート Ver1.1**（FEAR、2018、横見開き）— [PDF](https://www.fear.co.jp/tnm/dlc/tnm_tnm1_charactersheet.pdf)
   - 見立て: ストリートの端末ログ／ID。見出し帯はざらついた縞模様で、六角形を3つ並べた飾りと英字の副題（HANDLE/POST/EXP/ABILITY 等）が付く。→ CS は能力値帯の右の独立した箱で、算式を副題にしている。
   - 資源: 消費経験点は氏名・所属の直下に、同じ見出し帯の書式で並ぶ。
   - 武器表（携／攻／受／射／電制／部位）。防具表（携／防S/P/I／制／電制／部位）の最下行は黒帯の「合計」。所持金欄はない。
6. **同 Ver1.1a**— [PDF](https://www.fear.co.jp/tnm/dlc/tnm_tnm2_charactersheet_opa.pdf)。近似重複（武器・防具の行数を増やした版）。
7. **同 Ver1.1b**— [PDF](https://www.fear.co.jp/tnm/dlc/tnm_tnm2_charactersheet_opb.pdf)。右ページは武器→防具（合計行あり）→サイバーウェア→コンピュータ→ヴィークル（攻／SF／防／制／乗員／ス）→住宅→その他を積んだ**装備台帳**。CS 枠は Ver1.1 と同じ位置。
8. **同 Ver1.1c**— [PDF](https://www.fear.co.jp/tnm/dlc/tnm_tnm2_charactersheet_opc.pdf)。近似重複（武器6行、ヴィークル6行）。
9. **同 Ver1.1AS**— [PDF](https://www.fear.co.jp/tnm/dlc/tnm_charactersheet_opas1.pdf)。「防具＆ASベース」「ASオプション＆ASアクセサリ」（パワードスーツ）の表を追加し、防具表に「ス」（スピード）列が加わった。装甲服に移動速度の修正があり、それが防具の合計行に入る設計。

#### ダブルクロス The 3rd Edition（FEAR）
10. **DX3 ブランクキャラクターシート**（2009、横見開き）— [PDF](https://www.fear.co.jp/dbx3rd/download/dc3_charasheet.pdf) / [メニュー](https://www.fear.co.jp/dbx3rd/top_menu.htm)
    - 見立て: 版下（入稿原稿）。トンボ「＋」と、太い角括弧形の枠線を使う。→ 派生値は「式の小升＋太い L 字の括弧で囲んだ結果升」の2×3のグリッドになる。
    - 戦闘値: 左下のグリッドに HP最大値／常備化ポイント／財産ポイント／行動値／戦闘移動／全力移動。**財産ポイントの枠だけ、算式升も結果を囲む括弧もない素の枠**。同じ並びの中で、計算で出る値と財布を枠の形で区別している。
    - 資源: 消費経験点はプレイヤー名の下。
    - 武器表（種別／技能／命中／攻撃力／ガード値／射程／常備化）、防具表（種別／ドッジ／行動／装甲値／常備化）とも最下行は「合計」。合計しない列は斜線で潰す。一般アイテムにも常備化点の合計行がある。
11. **DX3 キャラクターシート Ver5**— [PDF](https://www.fear.co.jp/dbx3rd/download/dc3_lm_csv5.pdf)。同じ骨格に、武器・防具の必要経験点列、メモリー、侵蝕率基本値の欄を追加。
12. **DX3 FH用（ファルスハーツ）**— [PDF](https://www.fear.co.jp/dbx3rd/download/dc3_fh_charasheet_ver1.pdf)。近似重複（ライフパスに欲望の欄）。
13. **DX3 キャラクターシート（ccnc 版）**— [PDF](https://www.fear.co.jp/dbx3rd/download/dc3_ccnc_charasheet.pdf)。派生値グリッドの最下段が戦闘移動／全力移動／魔術ダイスの3つ。術式表を追加し、消費経験点はワークス横の縦長の枠に移った。
14. **DX3 キャラクターシート（crc 版）**— [PDF](https://www.fear.co.jp/dbx3rd/download/dc3_crc_charasheet.pdf)。13 の近似重複（消費経験点はプレイヤー名の下に戻る）。

#### アルシャード系「戦闘値表」（FEAR ほか）
15. **アルシャードセイヴァー キャラクターシート2.5**（2012）— [PDF](https://www.fear.co.jp/alshard/download/al2_character_sheet25.pdf)
    - 見立て: 帳簿／表計算。→ 右ページ全体を戦闘値表にしている。行=命中値／回避値／魔導値／抗魔値／**行動値**／耐久力／精神力／攻撃力／魔法攻撃力＋防御修正8属性＋代償・射程。列=戦闘値ベース（式）→クラス／レベル→未装備（小計）→武器右／武器左／魔法右／魔法左／防具／アクセサリー／その他→**右端の黒見出し列「戦闘値 現在値（合計）」**。装備は列として加算に流れ込み、右端の太い列に合計が出る。該当しない升は灰色に塗る。
    - 資源: 戦闘移動／全力移動は表の外の算式枠。その下に財産ポイント／ライフスタイル／住宅の素の枠（算式なし）。使用経験点はプレイヤー名の横。
16. **アルシャードセイヴァー キャラクターシート（無印）**— [PDF](https://www.fear.co.jp/alshard/download/al2_blanksheet.pdf)。防御修正は斬／刺／殴の3行。財産ポイント等は左ページの最下段にある（2.5 では右ページ側へ移動）。
17. **アルシャードセイヴァー キャラクターシート（MG）**— [PDF](https://www.fear.co.jp/alshard/download/al2_mid_blanksheet.pdf)。16 の近似重複。
18. **メタルヘッドエクストリーム**（FEAR、見開き）— [PDF](https://www.fear.co.jp/mhe/pdf/character.pdf)
    - 見立て: サイボーグの整備票。→ 部位別の耐久升（頭部／胴部／右腕部／左腕部／脚部／心理＋電子）を「SUV」の大見出しで身体の図式として並べる。
    - 資源: 左下のアイテム欄＋合計ENC。最下段に黒ラベル付きの「所持金」「借金」。荷物と同じ下段に置かれている。
    - 武器表（ENC／火力／発射方式／弾数／距離修正／アクシデント／電子SUV／限界火力）、防具表（効果箇所／ENC／電子SUV／装甲）。防御の合計行はない（部位ごとに装甲を持つため）。
19. **ガンメタル・ブレイズ**（FEAR、2009）— [PDF](https://www.fear.co.jp/gmb/pdff/character.pdf) / [配布ページ](https://www.fear.co.jp/gmb/dl_gb.htm)
    - 見立て: 金属板の計器パネル。左上は暗い金属の質感の帯。→ ポテンシャル（Brave/Action/Spirit）を筆記体風の大きな文字＋小升の「気力ゲージ」として表示する。
    - 右ページのアビリティ行列: 行=アビリティ／モーションエフェクト／未装備（小計）＋部位行（右手／左手／防具／ヴィークル／アクセサリー／その他）。列=命中／回避／魔術／抵抗／ダメージ／射程／パリィ／装甲値／**行動**／…。**最下段は黒地の帯「最終値（合計）」に白抜きの升**。
    - 資源: アイテム欄の右上に「固定化ポイント」、最下部に角丸の「所持金」枠。資源はアイテム欄の付属物として扱われる。
20. **サイキックハーツ系（ph2）キャラクターシート ver1.0**（FEAR、A4縦）— [PDF](https://www.fear.co.jp/ph2/dlc/ph2_rb_character_sheet.pdf) / [配布ページ](https://www.fear.co.jp/ph2/dlc.htm)
    - 見立て: 学生の生徒票。→ 中段に同じ形の黒見出しの箱を一列に並べる（能力値／HP＋負傷ゲージ／Fジェム総量／**行動値**／基本攻撃力）。資源（Fジェム）と行動値が同格の箱になっている。
    - 武器は部位行（手／手／胴／脚）×（破壊力／斬撃力／魔法力）で、黒地の最下行が「武器攻撃力（現在値）」。防具・装飾は名前だけの別表。
21. **神曲奏界ポリフォニカRPG**（FEAR）— [PDF](https://www.fear.co.jp/poly/d_data/charactersheet.pdf)。15 と同じ戦闘値表の構造で、ト音記号や唐草罫の音楽モチーフ。財産ポイント等はライフパスの横の小枠。

#### ソード・ワールド系（グループSNE／富士見書房／KADOKAWA）
22. **ソード・ワールド2.5 キャラクターシート Ver1.0**（2018、横見開き）— [PDF](https://fujimi-trpg-online.jp/img/download/sw25/character.pdf) / [配布ページ](https://fujimi-trpg-online.jp/download/)
    - 見立て: 計算書／フローチャート。→ 先制力は魔物知識・移動力と同じ「技能チェック□＋ボーナス＝結果升」の式の行に並ぶ（戦闘値としての特別扱いはない）。
    - 武器表: 用法／必筋／命中修正／**合計命中力（角丸の太枠）**／威力／2〜12 の威力表／C値／追加ダメージ／**合計追加ダメージ（角丸の太枠）**。上段の基本命中力欄から罫線と矢印で合計列につながる。
    - 防具: 鎧／盾／その他の3段→矢印で「合計回避力」「合計防護点」の角丸太枠へ。
    - 資源: HP/MP は横長の帯（左に最大値の角丸升、右は現在値メモの余白）。所持金は右下隅で、現金と預金・借金に分かれ、単位 G が付く。**結果は角丸の太枠、入力は細枠、金は単位付きの細線**と、線の種類で役割を分けている。
23. **ソード・ワールド2.0 キャラクターシート Ver1.5**（2013、GROUP SNE／富士見）— [PDF（富士見）](https://fujimi-trpg-online.jp/img/download/sw/ib_charasheet.pdf) / [同一様式（グループSNE）](https://www.groupsne.co.jp/products/sw/dl/SW2_sheet_ver1_5.pdf)
    - 22 の前身。防具を鎧／盾／その他の3段に分け、「＋」記号と矢印線で合計回避力・合計防護点へ流し込む**図解型**。所持金（現金G／預金・借金G）は HP/MP 帯の直下。
    - （参考・番号外）同じ様式の記入例: [km_character-sheet.pdf](https://fujimi-trpg-online.jp/img/download/sw/km_character-sheet.pdf)。数字が入ると、矢印の流れと合計枠が読み取りやすい。
24. **SW2.5 キャラクターシート Ver2.0**（2020、KADOKAWA）— [PDF](https://fujimi-trpg-online.jp/img/download/sw25/cbb/CBB_Character_v20.pdf)
    - 見立て: 冒険者の肖像額＋勲章。→ 肖像の額縁に「冒険者レベル」の丸いメダルを重ね、能力値の結果列を灰色の背板で強調する。
25. **SW2.5 デモンズライン専用 Ver1.0**— [PDF](https://fujimi-trpg-online.jp/img/download/sw25/dl/DL_Character_v10.pdf)。24 の骨格に「疲労度」の段階表（チェック□×5段、灰と白の交互）を加え、状態トラックを表として持つ。
26. **SW2.5 キャラクターシート Ver3.0**（2022、GROUP SNE／KADOKAWA）— [PDF（富士見）](https://fujimi-trpg-online.jp/archives/001/202210/sw25_bm_character_v30.pdf) / [PDF（グループSNE）](https://www.groupsne.co.jp/products/sw/download/SW25_character/0.pdf)
    - 武器表の「合計命中力」「合計追加ダメージ」の列だけを、角丸の太い升を縦に連ねた**カプセルの列**にしている。魔力は大きな丸3つ。「所持金／預金／借金」は HP/MP 帯の下、威力表の上の1枠。
27. **SW2.5 泡沫世界 魔王宮殿 専用 Ver1.0**— [PDF](https://fujimi-trpg-online.jp/archives/001/202603/SW-DP_SW25CharacterS03.pdf)。26 の近似重複。
28. **SW2.5 デュオ・アドベンチャー用シート（記入例）**（富士見）— [PDF](https://fujimi-trpg-online.jp/archives/001/202209/sw25_daks_cs1_v1_1.pdf)
    - 見立て: ステータス画面のパネル群。→ †付きの黒見出しの灰色パネルを「魔物知識と先制力」「HPとMP」「回避力と防護点」などの**意味の組ごと**に並べる。
    - HP/MP は「最大HP［値］＝式（黒いピル）／現在HP（空白）」の横長の帯。回避力と防護点のパネルの下端に「合計回避力」「合計防護点」の大升。所持金欄は確認できなかった。
29. **SW2.0系 同行NPC管理シート（ps）**— [PDF](https://fujimi-trpg-online.jp/img/download/sw/ps_character-sheet.pdf)
    - 見立て: 着せ替え人形／人体図。→ 中央の人物イラストの周りに6つの黒見出しの箱を置く。下段にバトルチャート（1d表）と体調値の段階格子（瀕死・死亡の行）。サプリ名は未確認。
30. **イマワノワルツ キャラクターシート**（富士見、2026、A4縦）— [PDF](https://fujimi-trpg-online.jp/archives/001/202611/imwr_cs_v1.pdf)
    - 見立て: 心霊事件のメモ帳。縁のかすれた黒枠、ラベルテープ状の黒い札、点線の罫。→ 能力値行（肉体／意志／幸運／霊力）の直下に、行動値／**イニシアチブ**／移動力／魂撃値／昇華□□□の行を置く。**イニシアチブの札だけが灰色**で、変動する値を札の色で区別している。
    - 資源: 経験点は最下段のフッターに「獲得／使用」の斜線分割で、プレイヤー名と並ぶ（欄外扱い）。HP行に死亡□、魂行に魂壊□。武器はアイテム表の1行（素手）。防御合計はない。
31. **イマワノワルツ（死霊パネル付き）**— [PDF](https://fujimi-trpg-online.jp/archives/001/202611/imwr_csi_v1.pdf)。30 の近似重複（右下に霊種チェックのパネル）。

#### FEAR その他（作品別）
32. **エンゼルギア 天使大戦TRPG The 2nd Edition**— [PDF](https://www.fear.co.jp/ag2/pdf_f/ag2_character.pdf)
    - 見立て: 乗機の諸元表。→ 右ページのヴィークル表は機体×3→ヴィークル小計→基本値→ナビゲーター修正→その他→太罫の「合計」。その右に**「行動値（搭乗時）」の独立欄**がある。左下には黒タグ見出しと算式の下線付きで HP／行動値／戦闘移動／全力移動を縦に並べる。
    - 武装表（使用技能／装備部位／命中 修正／合計／攻撃力／対天使／射程）。消費経験点は氏名の下。
33. **エースキラージーン**（FEAR、2016、A4縦）— [PDF](https://www.fear.co.jp/akg/dlc/akg_character_sheet.pdf)
    - 見立て: 星章付きの戦闘員票。→ 中段右の列に負傷ゲージ（疲労／軽傷／重傷／致命傷／死亡）を縦に並べ、**その直下に行動値・移動値の小箱を積む**。状態トラックと行動値が同じ列にある。
    - 装備品表は武器2行＋防具1行＋**黒地の「合計」行**の1枚の表。列は攻撃力／対象／射程／防御力（切断／銃弾／衝撃／灼熱／冷却／電撃）／行動。武器行の防御セル、防具行と合計行の攻撃セルは灰色に塗る。
    - 資源: 上段で「戦力」の大箱と「累計経験点」「使用経験点」の箱が並ぶ。携帯品・所持品は個数付きの別表で、金の欄はない。
34. **エイジ・オブ・ギャラクシー（aog）**（FEAR、2014）— [PDF](https://www.fear.co.jp/aog/dlc/aog_sheet_character_1_0.pdf)
    - 見立て: 宇宙船のコンソール。見出しの角にリベット風の丸い飾り。→ 15 の戦闘値表を転置し（列=戦闘値、行=ベース→クラス→未装備→宇宙船／武装…）、最下段を黒地の帯「戦闘値 現在値（合計）」にして、**各値を縦長の角丸カプセル（計器の目盛り）**で示す。
    - 資源: 財産ポイント／ライフスタイル／キャビンは左ページ最下段の素の箱。
35. **悪役令嬢レベル99 TRPG**（FEAR、2024、A4縦）— [PDF](https://www.fear.co.jp/ar99/dlc/ar99_rb_charactersheet.pdf)
    - 見立て: お屋敷の調度。菱格子の壁紙柄の見出し。→ 最上段の身元グリッドに「属性」「FP」「使用成長点」「**行動値**」「累計成長点」を縦書きラベルの同じ形の箱で並べる。**行動値と成長点が同じ書式・同じ帯**にある。
    - 装備品表は 33 と同じ型（武器2／防具／護符／合計、防御力 物理／魔法／精神、行動）。
36. **ビーストバインド トリニティ ver2.0**（FEAR、2015）— [PDF](https://www.fear.co.jp/bbt/download/bbt_charasheet_2_0.pdf)
    - 見立て: 獣の爪痕と血しぶき（インクの飛沫・かすれ）。→ 「戦闘能力値」の箱（白兵値／射撃値／回避値／行動値 × 元値／修正値の2段）と、隣に独立した「FP」の箱。
    - 装備品表（判定値／攻撃力／ドッジ／ガード値／アーマー値／行動値／射程）。最下行「合計」は黒帯で、**合計する列（ドッジ・アーマー値・行動値）だけ白い穴を空ける**。使用経験点は氏名欄の中の黒タグ小枠。
37. **ビーストバインド トリニティ（旧版）**— [PDF](https://www.fear.co.jp/bbt/download/bbt_charasheet.pdf)。36 と同じラベル構成（装備表の位置だけ違うことを文字位置で確認、画像は未確認）。近似重複。
38. **ブレイド・オブ・アルカナ（リブート系）**（FEAR、2023）— [PDF](https://www.fear.co.jp/bladeofarcana/dlc/boa_rb_charactersheet.pdf)
    - 見立て: 古書・聖典（鎖状の縁飾り）。→ 生命力／尊厳値／行動値の3つの箱を横に並べる。見出し帯に算式を小書きし、中に角丸の結果升。武器表（攻／防／行／射／部位）。防具表（防S/P/C／回／行）の最下行は黒帯の「合計」に白升。
39. **異界戦記カオスフレア Second Chapter**（FEAR、2012）— [PDF](https://www.fear.co.jp/cfsc/download/cfsc_charactersheet2.pdf)
    - 見立て: 紋章・ゴシックの装飾。→ すべての升を八角形（角を落とした形）の白いカプセルにする。「戦闘能力値」（白兵／射撃／回避／心魂／行動値 × 元値／修正値）。**右ページの最上段に戦闘能力値の修正値だけを再掲**しており、見開きのどちら側を開いていても戦闘値が見える。
    - 装備スロット（右手／左手／胴部／その他／乗り物＋予備2）。最下行「合計」は黒帯に白いカプセル3つ（行動修正／ダメージ／HP修正）。HP/LP も元値／修正値のカプセル。使用経験点は名前欄内の黒タグ。
40. **コード:レイヤード**（FEAR／アークライト／新紀元社、2016）— [PDF](https://www.fear.co.jp/codelayerd/dlc/cl_character_sheet.pdf)
    - 見立て: データ端末（平行四辺形に傾けた見出し帯）。→ 「副能力値」の小さな帳簿: 行=コードデータ／スタイルクラス／その他／合計、列=生命力（HP）／精神力（MP）／**行動値**／解放力（ACN）。行動値を HP/MP と同じ帳簿で積み上げる。
    - 資源: 消費経験点は「備考」と並ぶ独立の箱。防具表（防 物／銃／氷／電／幻・回・行）の下に「合計」行。
41. **コード:レイヤード Ver2.0**（2018）— [PDF](https://www.fear.co.jp/codelayerd/dlc/cld_vr_cs_ver2.pdf)。近似重複（ワークス行を追加）。
42. **コード:レイヤード リベレーター・レガリア用**（2017）— [PDF](https://www.fear.co.jp/codelayerd/dlc/cld_ad_character_sheet_li_re.pdf)。近似重複。
43. **ドラゴンアームズ改 バハムートライジング**（FEAR、2013）— [PDF](https://www.fear.co.jp/dar/download/dar_charactersheet.pdf)
    - 見立て: 軍の人事記録＋騎体の諸元票。階級欄に「□MIA □KIA」のチェックがある。→ 右ページは騎体の諸元票: 出力値／反応値／索敵値／機動値／移動値／HP の各値に（ ）で修正値を併記し、防御力 S/P/I、**搭載スロット（装甲／右腕／左腕／外装／内装 の□の列＝ハードポイント）**。装甲・武装・盾は別表で、合計行はない。
44. **ドラゴンアームズ改（別版）**— [PDF](https://www.fear.co.jp/dar/download/dar_kis_charactersheet.pdf)。近似重複（所属・階級、騎体サイズを追加）。
45. **デスゲームパラダイス 極限サバイバルRPG**（FEAR／アークライト／新紀元社、2026、A4縦）— [PDF](https://www.fear.co.jp/dgp/download/dgp_rb_charactersheet_blank.pdf)
    - 見立て: 鎖と有刺鉄線（監禁）。→ 右上隅の独立した箱「経験点 消費／取得」。能力値は大きな灰色の漢字の透かし＋「＋グロウ効果」の副升。最下段に GP トラック（段階ごとの丸）。各欄に「使用チェック」□。**行動値・武器の欄はない**。
46. **フルメタル・パニック!RPG 完全版**（FEAR、2018）— [PDF](https://www.fear.co.jp/fpr/dlc/fpr_pe_sheet_character_v1_0.pdf)
    - 見立て: 軍用の印刷物（網点のかすれた見出し帯）。→ 15 の戦闘値表に AS（ロボ）の列（AS／主武器 近／副武器 近／主武器 遠／副武器 遠／オプション）と装甲値の行を追加。戦闘移動は「（AS）」と「（個人戦闘）」の2箱で、単位はマス。財産ポイント等は左ページの最下段。
47. **箱庭双世**（FEAR、2023、A4縦）— [PDF](https://www.fear.co.jp/hakoniwa/dlc/hkn_rb_sheet_character.pdf)
    - 見立て: 角丸の黒枠のカード。→ 名前欄の右にキャラクターレベル／使用経験点／累計経験点の小箱を縦に積む。「霊気」の大きな自由枠（解決シーン後に0になる旨の注記付き）。武器・戦闘値の欄はない。
48. **剣の街の異邦人TRPG**（FEAR／EXPERIENCE、2016、A4縦）— [PDF](https://www.fear.co.jp/ihoutrpg/dlc/sosc_character_sheet.pdf)
    - 見立て: 修正の対応表（ルックアップ表）。→ 下半分の「戦闘」行列: 行=命中判定／攻撃力／回避判定／物理防御力／魔法防御力／**行動値（敏捷＋感知）**／移動力、列=能力値／各種修正／スキル／その他／合計（ダイス数）。**行と列が対応する対角だけを白く残し、残りを灰色に塗る**ことで、どの修正がどの値に効くかを図で示す。
    - その下の装備品表（右手／左手／頭部／胴部／補助防具／装身具／**合計**）は同じ修正列を持ち、合計行がそのまま上の行列の修正列に流れ込む。HP/MP/生命点は右上の3連の箱。**所持金は右下の「その他所持品」の底に単位C**付き。
49. **カレコレTRPG**（FEAR／Plott、2022、A4縦）— [PDF](https://www.fear.co.jp/kar/dlc/kar_rb_sheet_character.pdf)。フローチャート（右端の縦罫から矢印で分岐）。能力値と得意技だけで、戦闘値・武器の欄はない。
50. **この素晴らしい世界に祝福を!TRPG**（FEAR、2019）— [PDF](https://www.fear.co.jp/ksb/dlc/ksb_rb_sheet_character.pdf)
    - 48 と同じ「戦闘」行列（合計列は角丸の太い升）。上端はのこぎり刃のギザギザ（コメディ調）。装備品表は左ページ下で、合計行の重量は武器と防具を斜線で分割。HP／MP／祝福（使用上限）の3連の箱。**所持金は携帯品表の右下に単位KE**。
51. **このすば 魔王軍用キャラクターシート**（2021）— [PDF](https://www.fear.co.jp/ksb/dlc/ksb_urb_sheet_character_maou.pdf)。近似重複。
52. **拳神無双 格闘アクションRPG**（FEAR、2020）— [PDF](https://www.fear.co.jp/kzm/dlc/kzm_rb_sheet_character.pdf)
    - 見立て: 炎の格闘ゲーム。→ 15 の戦闘値表を格闘向けに改造: 行=命中／防御／組手／受身／行動値／耐久力／精神力＋ダメージ修正（殴／投／極）＋ガード修正（殴／投／極／斬／弾）。**装備列に武器がなく**、防具／オプション／その他1〜3 だけ（素手が前提）。
53. **ラストレクイエム ネオゴシックRPG（RB版）**（FEAR、2021、B5縦）— [PDF](https://www.fear.co.jp/lastrequiem/dlc/lrq_rb_sheet_character_b5.pdf)
    - 見立て: ゴシックの鉄柵・百合紋。N◎VA と同じ骨格（スートの記号、能力値／制御値の斜線）。→ **能力値帯の右に「AP」箱と「先制基本値」箱（（理性＋感情＋生命）÷2＋修正 の算式副題）**。N◎VA の CS 枠と同じ位置に先制値を置いている。
    - 武器表（携／攻／射／部位）。防具表（携／防 外／内／心／部位）の最下行は黒帯の「合計」＋白升。取得経験点は名前の行の小枠。
54. **ラストレクイエム PB版**（2022）— [PDF](https://www.fear.co.jp/lastrequiem/dlc/lrq_pb_sheet_character_b5.pdf)。近似重複（使わないサードアイの升は灰で塗りつぶし）。
55. **まじしゃんず・あかでみいRPG**（FEAR／エンターブレイン、2009）— [PDF](https://www.fear.co.jp/makademi/pdf/charactersheet.pdf)。15 の戦闘値表。星とストライプ（学園ポップ）。財産ポイント等はライフパスの右の箱。
56. **マージナルヒーローズ**（FEAR、2017）— [PDF](https://www.fear.co.jp/marginalheroes/dlc/mar_rb_sheet_character.pdf)。戦闘値表の装備列が「ボディスーツ／ソウルスーツ／武器1／武器2…」。**変身スーツを装備の列として加算**する。
57. **メタリックガーディアンRPG**（FEAR、2023）— [PDF](https://www.fear.co.jp/mg/download/mg_mgc_charactersheet.pdf)。装備列が「ガーディアン（搭乗ロボ）／主武装 近・遠／副武装 近・遠…」。面取りした黒タブ（メカのプレート）。移動はマス単位。
58. **モノトーンミュージアムRPG 改訂版**（FEAR、2024）— [PDF](https://www.fear.co.jp/mono/dlc/mmr_rb_character.pdf)。道化の菱形柄。合計列に「耐久力（HP上限）」「精神力（MP上限）」と明記。**所持品の箱の見出し右に常備化ポイントの升、箱の最下行に「財産ポイント:」**（資源は持ち物箱の上下に付く）。
59. **ノーブルバウト**（FEAR、2026、A4縦）— [PDF](https://www.fear.co.jp/noblebout/download/nbt_rb_character_sheet.pdf)
    - 見立て: お嬢様学園の対戦カード。→ 最上段に GL／経験点／最大HP（上昇値の小さな角丸升付き）／WP を同じ形の箱で横一列に並べる（成長資源と HP が同格）。能力値表の右に**黒い縦の柱「攻撃値」（スピード／パワー／テクニックの角丸升）と、柱の底の「防御値」升**。戦闘値を専用の柱に集めている。
    - 装備品は名前2列＋「装備」○チェック。消耗品は別の箱。防御合計の表はない。
60. **ノーブルバウト（高レベル対応版）**— [PDF](https://www.fear.co.jp/noblebout/download/nbt_ad_character_sheet.pdf)。59 を横見開きに組み直したもの（攻撃値・防御値の柱は維持）。
61. **ナイトウィザード The 3rd Edition Ver1.1**（FEAR、2014）— [PDF](https://www.fear.co.jp/nw/dlc/nw3_sheet_character_ver1_1.pdf)
    - 右ページ上半分の「戦闘能力値」行列: 行=命中／回避／魔導／物攻／魔攻／物防／魔防／耐久力／魔法力／**行動値**／射程。列=ベース／クラス修正×2／レベル／特技・その他／未装備／武器（種別）／魔装／防具（種別）／その他（種別）／**黒見出しの「合計」**。下に装備品の一覧表。CF修正値とプラーナ（内包値）の箱は身元側。金額欄はない。
62. **ルインブレイカーズ 転生サバイバルRPG**（FEAR、2020、B5縦）— [PDF](https://www.fear.co.jp/rib/dlc/rib_rb_sheet_character_b5.pdf)。百合紋の壁紙＋レース縁（異世界令嬢）。上段の身元帯に FP／**行動値（移動距離「10m」の注記を升内に）**／使用経験点／累計経験点を同じ形の箱で並べる。装備品表は 33 と同型（合計行あり）。
63. **ルートZERO アウトロー脱出RPG**（FEAR／アークライト／新紀元社、2023）— [PDF](https://www.fear.co.jp/rze/dlc/rze_rb_sheet_character.pdf)。工事現場の黄黒の斜線縁。見出しに「経験点 消費／取得」。戦闘値・武器の欄はない（45 と同系統）。
64. **スクリームハイスクール 日常ホラーRPG**（FEAR、2019）— [PDF](https://www.fear.co.jp/shs/dlc/shs_rb_sheet_character.pdf)。血しぶき。**負傷ゲージの縦段の真下に行動値・移動値**（33 と同型）。装備品統合表＋合計行。呪縛値は○○○○□の珠のトラック。
65. **東京ダンジョン Delve Strike**（FEAR、2025）— [PDF](https://www.fear.co.jp/tdd/dlc/tdd_rb_sheet_character.pdf)
    - 見立て: 探索者ライセンス／ゲームUI（バーコード、▶▶▶▶）。→ 右ページの「戦闘値」表（命中値／詠唱値／回避値／物防値／魔防値／**行動値**／移動力 × 判定／**装備**／その他／合計（ダイス数））。隣に同型の「探索値」表。
    - 左下の装備品表（武器A／武器B／盾／主防具／補助防具／装身具／**合計**）の合計行が、戦闘値表の「装備」列へ流れる2段構成。「物理攻撃」は武器A/B の2ブロック。**所持GPは携帯品の箱の底に単位GP**。
66. **東京ダンジョン（adrb 版）**— [PDF](https://www.fear.co.jp/tdd/dlc/tdd_adrb_sheet_character2.pdf)。文字位置が 65 と一致することを確認（画像は未確認）。近似重複。
67. **トワイライトハイスクール Sci-Fi ミステリーRPG**（FEAR、2019）— [PDF](https://www.fear.co.jp/ths/dlc/ths_rb_sheet_character.pdf)。64 と同骨格。近似重複。
68. **天羅WAR**（FEAR、2007）— [PDF](https://www.fear.co.jp/tenrawar/down/trw_cha.pdf)。15 型の戦闘値表の初期の形。墨のにじみ・はね（和風戦記）。英字の副題（COMBAT MOVE 等）。財産の欄はない。
69. **トリニティ×ヴィーナスSRS**（FEAR／JIVE、2008）— [PDF](https://www.fear.co.jp/tvs/download/tvs_character.pdf)。15 型。能力値見出しは矢羽根形、星3つの飾り。
70. **ヴィジョンコネクト**（FEAR、2022）— [PDF](https://www.fear.co.jp/visionconnect/dlc/vc_rb_sheet_character.pdf)
    - 見立て: サイバー端末の HUD（同心円・照準環）。→ 右ページの「戦闘値表」: 列=命中／詠唱／回避／攻撃／意志／物防／魔防／**行動**／耐久、行=基本戦闘値／種族特性／小計／武器／頭防具／胴防具／装飾品×2／その他修正／キャラクターレベル／**合計**。**列見出しを表の下端にも再掲**している（定規の目盛りのように上下両方にある）。
    - HP（最大値）とスタミナ（最大値（半分））は左ページの箱で、最大値は小さな見出し升、下に大きな空白（現在値を書き換える場所）。名前の横に「戦果点 ___点」。
71. **風の聖痕RPG**（FEAR／富士見書房、2007）— [PDF](https://www.fear.co.jp/stigmarpg/download/sti_character.pdf)。15 型。ライフスタイル・財産ポイントはライフパスの右。

#### アリアンロッドRPG 2E（FEAR）
72. **アリアンロッドRPG 2E ブランクキャラクターシート**（2011）— [PDF](https://www.fear.co.jp/ari/dlc/pdf_blank/ara2e_character_sheet.pdf) / [配布ページ](https://www.fear.co.jp/ari/dlc.htm)
    - 48・50・65 の祖型。右ページ上の「戦闘（使用能力値）」行列は対角だけ白抜きで、合計（ダイス数）列は角丸の太枠。装備品表（右手／左手／頭部／胴部／補助防具／装身具／合計）は左ページ下にあり、**見開きの左下（装備）→右上（戦闘）**と流れる。HP／MP／フェイト（使用上限）の3連の箱。**所持金は所持品表の右下に単位G**。使用成長点は名前欄内。
73. **AR2E（コネクション版）**（2011）— [PDF](https://www.fear.co.jp/ari/dlc/pdf_blank/ara2e_character_sheet_ur.pdf)。近似重複。
74. **AR2E 改訂版**（2016）— [PDF](https://www.fear.co.jp/ari/dlc/pdf_blank/ara2ek_character_sheet.pdf)。近似重複（称号クラス、コネクション）。
75. **AR2E 改訂版（誓約欄の版）**— [PDF](https://www.fear.co.jp/ari/dlc/pdf_blank/ara2ek_character_sheet_exb.pdf)。近似重複。
76. **AR2E 改訂版 クロスステージ対応版**（2026）— [PDF](https://www.fear.co.jp/ari/dlc/pdf_blank/ara2_cls_character_sheet.pdf)。近似重複（ペルソナ欄）。
77. **AR2E 改訂版 パーフェクト・アイテムガイド版**（FEAR／KADOKAWA、2018）— [PDF](https://www.fear.co.jp/ari/dlc/pdf_blank/ara2e_pig_character_sheet.pdf)。右下を「携帯品（携帯可能重量）」「所持品その他」の2つの大表に広げ、**所持金を右下隅の独立した箱（G）**として最後尾に分けた。
78. **AR2E 改訂版 アーシアン専用**（2016）— [PDF](https://www.fear.co.jp/ari/dlc/pdf_blank/ar2e_stg_charactersheet_earthian.pdf)。近似重複。
79. **AR2E 戦闘シート**（2011）— [PDF](https://www.fear.co.jp/ari/dlc/pdf_blank/ara2e_battle_sheet.pdf)。キャラシートとは別紙の戦場マップ（エンゲージの升目）＋バッドステータス一覧の灰色パネル。戦闘中の状態はマップの側で扱う。
80. **AR2E 改訂版 戦闘シート**（2016）— [PDF](https://www.fear.co.jp/ari/dlc/pdf_blank/ara2ek_sqsheet_exb.pdf)。79 の増補版。
81. **AR2E バディシート**（2016、A4縦）— [PDF](https://www.fear.co.jp/ari/dlc/pdf_blank/ar2e_stg_buddysheet.pdf)。同行NPC用の簡易版。能力値の列と「戦闘／合計（ダイス数）」の列を角丸の升だけで並べ、HP/MP は「最大値」の小見出し＋大きな空白。報酬欄がある。

#### グループSNE（その他）
82. **トンネルズ&トロールズ 完全版**（グループSNE）— [PDF](https://www.groupsne.co.jp/products/tt/T&Tcharactersheet_ful.pdf)
    - 見立て: 古い役所書類（下線に記入する方式）。→ **所持金は年齢・髪の色と同じ身元の下線行**にある（金は身元情報の一部）。能力値は角を内側に抉った羊皮紙風のパネルに入り、**各能力の左右に「最大値」「現在値」の対の升**（能力値そのものが消耗する値）。武器は罫線だけのリスト。防御合計はない。
83. **T&T完全版 ラヴクラフト・ヴァリアント**— [PDF](https://www.groupsne.co.jp/products/tt/T&Tsheet_c.pdf)。同じ様式に精神安定度・知識点・教養点を追加。
84. **ゴブリンスレイヤーTRPG『冒険記録用紙』**（グループSNE、A4縦×3枚）— [1枚目](https://www.groupsne.co.jp/products/GS/pdf/gs_character_sheet_s_1.pdf) / [2枚目](https://www.groupsne.co.jp/products/GS/pdf/gs_character_sheet_s_2.pdf)
    - 見立て: 冒険者ギルドの記録簿（表題そのものが「冒険記録用紙」、四隅にケルトの結び目）。→ 1枚目に「戦闘ステータス」の箱（命中基準値 近接／投擲／弩弓・回避基準値・盾受け基準値／盾受け値・**装甲値／装甲値合計**・呪文行使／抵抗基準値）、「消耗」の段階表、□を40まで並べた「継戦カウンター」。**所持品の箱の上端に枠で囲んだ「◆所持金」**。
    - 2枚目は攻撃と防御の**計算書**。「技量集中＋職業レベル□＋技能など＝合計（近接／投擲／弩弓）」の式から矢印で武器表へ。武器表は「命中基準値＋命中修正＝命中基準値合計」「威力＋職業レベル＋技能など＝威力合計」と、式を列見出しに展開し、合計列を灰色にする。鎧表・盾表も同じ形（回避合計／移動力合計／盾受け＋装甲値＝合計）。
85. **アドバンスト・ファイティング・ファンタジー第2版 ヒーローシート**（グループSNE、横）— [PDF](https://www.groupsne.co.jp/products/aff/AFF2e_sheet/herosheet_blank.pdf)
    - 見立て: ゲームブックの手書きの冒険記録（かすれた手描きの枠）。→ 技術点／体力点／運点／魔法点／魔力ポイントの5箱がそれぞれ「初期値／現在値」の2行で、**能力値そのものが消耗する資源**。武器・防具の表は各行に出目1〜7+の7升（ダメージ表を行に埋め込む）。金貨／銀貨／保存食は武器・防具の下の小箱。
86. **AFF2e デーモン用シート**— [PDF](https://www.groupsne.co.jp/products/aff/AFF2e_sheet/demonsheet_blank.pdf)。85 と同じ様式。
87. **ダークブレイズ**（グループSNE）— [PDF](https://www.groupsne.co.jp/products/db/dl/charactersheet.pdf)
    - 見立て: 軍の勲功記録（「階級」と一葉〜五葉の勲章チェック）。→ HP（最大値／現在値）、BP（段階ごとの○の珠）、EXP（レベル別の必要値の表＋チェック□）。能力値は「初期＋1＋1＋1」の升を埋めていく成長格子。武装は武器（ダメージ倍率×／ガード倍率×）・盾（物理×／魔法×）・身体防具（防護点 物理／魔法）を黒帯で区切って1枠に積む。倍率制のため合計行はない。ポケットは◇形のスロットアイコンの列。
88. **ダークブレイズ Ver.AG**— [PDF](https://www.groupsne.co.jp/products/db/dl/charactersheet-ag.pdf)。近似重複。
89. **パラサイトブラッド**（グループSNE、見開き）— [PDF](https://www.groupsne.co.jp/products/dp/dl/pb_blank/character-sheet.pdf)
    - 見立て: 呪われた捜査手帳（破れた紙の縁と大理石模様、綴じ目に刺さった杭）。→ 左下に**行動値の式の帯**（通常時（機＋感＋知）＋その他の修正＋行動修正＝悪魔化時）。右ページは「戦闘に使用するデータ」の行列（命中・回避判定×能力値／技能／総計、ダメージ／防御力×戦闘修正／素手／…／総計）。その右の**縦の列に 行動値（独立の箱）→エナジー（最大値／現在値）→追加エナジー（最大値／現在値）を積み、戦闘中に動く値を右端の1列に集める**。衝動トラックは1〜30の升を段階ごとに灰の濃淡で塗る。所持金はメモ欄の隅の小書き（経済力／所持金）。
90. **パラサイトブラッド AAS用**— [PDF](https://www.groupsne.co.jp/products/dp/dl/pb_blank/AAS%20_CH-Sheet_LR.pdf)。同じ骨格（エナジー→電力、衝動→負荷）。
91. **パラサイトブラッド サイボーグ用**— [PDF](https://www.groupsne.co.jp/products/dp/dl/pb_blank/Cyborg%20_CH-Sheet_LR.pdf)。近似重複。
92. **ゴーストハンター03**（グループSNE）— [PDF](https://www.groupsne.co.jp/products/gh/dl/GH3charasheet.pdf)。下線に記入する最小限の様式。最上段で総経験点・所持経験点と HP・MP が同じ下線欄に並ぶ。幸運値は1/3/5/7の丸（段階が下がるトラック）。**財産は「特徴」欄の1行（外見／財産／名声…）**で、人物描写の一項目扱い。
93. **パグマイア 日本語版**（グループSNE）— [PDF](https://www.groupsne.co.jp/products/pugmire/pugmire_sheet_blank.pdf)
    - 見立て: 羊皮紙と紋章。→ **「ディフェンス・クラス」は盾形の枠、「イニシアチブ」「移動速度」は角丸の四角**で、形が意味を表す（防御＝盾）。スタミナ・ポイント（現在値／最大値）、死亡セーブ失敗の○3つ。攻撃表（ロール／ダメージ／タイプ・特徴）。装備は罫線のリスト（D&D 5e 系の配置）。
94. **捏造ミステリーTRPG 赤と黒**（グループSNE）— [PDF](https://www.groupsne.co.jp/products/red_black/rb_sheet_blank.pdf)。「自己証明 IDENTITY」「肖像 PORTRAIT」の英字透かし付きの市松模様のリボン見出し（身分証・調書）。HP・魔力は1行の帯。武器・行動値の欄はない。
95. **暗黒神話TRPG トレイル・オブ・クトゥルー**（グループSNE／Pelgrane Press）— [PDF](https://www.groupsne.co.jp/products/ToC/pdf/playersheet.pdf)。左の細い柱に〈安定度〉〈正気度〉〈体力〉を−12〜15の数字格子で縦積み（負の値の領域は灰色）。**消していく残量メーター**で、〈体力〉格子の下に「回避値」。

#### ログ・ホライズンTRPG（KADOKAWA／公式サイト）
96. **ログ・ホライズンTRPG キャラクターシート**（2014、横）— [PDF](https://lhrpg.com/data/Character_sheet.pdf) / [配布ページ](https://lhrpg.com/lhz/download)
    - 見立て: ゲーム画面の HUD・キャラクターバッジ。→ 中央パネル右上で、**肖像を囲む円環「BATTLE STATUS」を8分割**（武器の射程／攻撃力／魔力／回復力／魔法防御力／物理防御力／**行動力**／移動力）。**円環の外に吹き出し状の小円「初期因果力／因果力」「HP／最大HP」がぶら下がる**。動く値（HP・因果力）は円環の外の吹き出し、静的な戦闘値はリングの扇形と、形で分けている。
    - 欄の右下角に英字の縁ラベル（STATUS／FOUNDATION STATUS／ITEM 等）が付き、画面の窓枠のように見える。「装備・所持品」は手／手／防具／鞄＋スロット、補助装備1〜3、**所持金（G）が同じ格子の1セル**。左右の袖は「行動」カード6枚ずつ。防御合計の欄はない（物理／魔法防御力がリングに直接入る）。
    - （参考・番号外）サンプル記入例: [Guardian.pdf](https://lhrpg.com/data/Guardian.pdf)。数値がリング上に放射状に並ぶ状態を確認できる。
97. **ログ・ホライズン ヘイト管理シート**— [PDF](https://lhrpg.com/data/Hate_manage_sheet_1_01.pdf)。卓用の別紙。列=PC名、2行目「行動力」、以下00〜15のヘイト段。戦闘中に変わる値を、PC を横断する黒地のボードで管理する。
98. **ログ・ホライズン ログチケットシート**— [PDF](https://lhrpg.com/data/Log_ticket_1_01.pdf)。報酬（ランクアップ／アザーゲット／財宝ゲット／因果力ゲット）を点線の券にし、セッション名／日時／サイン／使用済み□を付ける。**報酬を切符として外に出す**もので、4 の CRUDE の経験点チケットと同じ発想。

#### オンラインシート（キャラクター保管所。画面は見ておらず、ページ本文のテキストから構造を読んだもの）
99. **キャラクター保管所 ダブルクロス3**— [作成フォーム](https://charasheet.vampire-blood.net/dx3_pc_making.html)。並び順: 能力値・HP → … → 戦闘・武器・防具 → 所持品 → … → 成長履歴。行動・移動・HP・侵蝕は能力値のブロックに集まり、**財産ポイントは所持品のセクション、経験点は成長履歴**と別の場所に分かれる。武器・防具は別々の表で、それぞれ「合計 pt」。
100. **キャラクター保管所 アリアンロッド2E**— [作成フォーム](https://charasheet.vampire-blood.net/ara2_pc_making.html)。HP・MP・フェイトは先頭のセクション。**行動値・移動力は「戦闘・武器・防具」セクションの合計欄**（防御力・命中・攻撃・回避と並ぶ）。所持金は「所持品・所持金」、成長点は「成長履歴」。紙版の左下→右上の流れが、上から下への順に組み替えられている。
101. **キャラクター保管所 新クトゥルフ（第7版）**— [作成フォーム](https://charasheet.vampire-blood.net/coc7_pc_making.html)。MOV・HP・MP は能力値のグループ。SAN と幸運は「現在／開始時／最大」の列を持つ別セクション。ダメージボーナスとビルドは武器表の直前。武器表は名前／成功率／ダメージ／射程／攻撃回数／装弾数／故障#。所持金は生活レベルと並ぶ。
102. **キャラクター保管所 ソードワールド2.0**— [作成フォーム](https://charasheet.vampire-blood.net/swordworld2_pc_making.html)。先制力・移動力・HP/MP は能力値ボーナス欄の下にまとめて並ぶ。経験点は技能セクション（初期・獲得／使用／現在）。防具表の下に合計（回避・防護点）。所持金は所持品のセクション、名誉点は別のセクション。

### Inferences
- 102件のうち、独立した設計は約70件。残りは同じ骨格の版違い（近似重複）である。
- FEAR は同じ骨格を作品ごとに着せ替える傾向がはっきりしている（15 型が 10 作品以上、48/72 型が 5 作品以上）。そのため「装飾（見立て）」と「骨格（欄の構造）」を分けて考えるのが、国内シートを読むうえでの実態に合っている。

### Gaps
- 冒険企画局（シノビガミ、ネクロニカ、サタスペ、インセイン、マギカロギア、迷宮キングダム等）は、公式ページ（bouken.jp）が自動取得を拒否し（403）、検索でも公式シートの画像が見つからなかった。未調査。
- 真・女神転生TRPG、天羅万象、ナイトウィザード 2nd、トーキョーN◎VA の旧版（Revolution / D 等）の紙シートは、公式配布を見つけられなかった。
- KADOKAWA のクトゥルフ神話TRPG（6版・7版）の公式な紙シートの配布ページは見つからなかった（オンラインシートの構造だけを 101 に記録）。
- いあきゃら（JavaScript アプリ）と ゆとシートⅡ（構造がページ本文に出ない）は内容を確認できなかった。
- オンラインシートの 99〜102 は画面を見ていないため、視覚的な区別（線の種類・色・形）は記録できていない。

---

## 問2: 戦闘中に変わる値（行動値・CS・先制など）を、資源（経験点・所持金等）とどう見分けさせているか

### Takeaway
資源と戦闘値を分ける最も一般的な方法は、**置き場所を分けること**（資源は身元欄・欄外・所持品の箱の底、戦闘値は能力値の隣か戦闘値表の中）である。そのうえで、少数のシートが**枠の形**（式＋結果の括弧／素の枠、盾形／四角、円環の内／外の吹き出し、札の色）でも区別している。逆に、資源と行動値を同じ形の箱で一列に並べるシートも一定数あり、これは区別していない例として扱える。

### Cited Findings
- **枠の形で区別する例**:
  - DX3 は同じ2×3のグリッドの中で、行動値・戦闘移動・HP には「式の升＋太い括弧の結果升」、財産ポイントには素の枠を使う — [DX3](https://www.fear.co.jp/dbx3rd/download/dc3_charasheet.pdf)
  - ログ・ホライズンは、静的な戦闘値（行動力含む）をリングの扇形に、HP・因果力をリング外の吹き出しの円に入れる — [LH](https://lhrpg.com/data/Character_sheet.pdf)
  - パグマイアは、防御を盾形、イニシアチブと移動速度を角丸の四角にする — [Pugmire](https://www.groupsne.co.jp/products/pugmire/pugmire_sheet_blank.pdf)
  - イマワノワルツは、イニシアチブの札だけを灰色にする — [imwr](https://fujimi-trpg-online.jp/archives/001/202611/imwr_cs_v1.pdf)
  - SW2.5 は、結果を角丸の太枠、所持金を単位付きの細線にする — [SW2.5](https://fujimi-trpg-online.jp/img/download/sw25/character.pdf)
- **専用の場所（柱・列・独立した箱）を与える例**:
  - N◎VA系は、CS を能力値の右に独立した箱として置き、算式を副題にする — [N◎VA X](https://www.fear.co.jp/novax/download/nx_profile_sheet.pdf)、[トーキョー・ナイトメア](https://www.fear.co.jp/tnm/dlc/tnm_tnm2_charactersheet_opb.pdf)
  - ラストレクイエムは、同じ位置に「先制基本値」を置く — [LRQ](https://www.fear.co.jp/lastrequiem/dlc/lrq_rb_sheet_character_b5.pdf)
  - ノーブルバウトは「攻撃値」の黒い縦の柱を立てる — [NB](https://www.fear.co.jp/noblebout/download/nbt_rb_character_sheet.pdf)
  - パラサイトブラッドは、行動値とエナジー（最大値／現在値）を右端の1列に集める — [PB](https://www.groupsne.co.jp/products/dp/dl/pb_blank/character-sheet.pdf)
  - エンゼルギアは「行動値（搭乗時）」を独立欄にする — [AG2](https://www.fear.co.jp/ag2/pdf_f/ag2_character.pdf)
- **戦闘値表・戦闘行列の1行として扱う例**（行動値が他の戦闘値と同じ書式になる）:
  - アルシャード系 — [AL2](https://www.fear.co.jp/alshard/download/al2_character_sheet25.pdf)
  - アリアンロッド2E系 — [AR2E](https://www.fear.co.jp/ari/dlc/pdf_blank/ara2e_character_sheet.pdf)
  - ナイトウィザード3rd — [NW3](https://www.fear.co.jp/nw/dlc/nw3_sheet_character_ver1_1.pdf)
  - 東京ダンジョン — [TDD](https://www.fear.co.jp/tdd/dlc/tdd_rb_sheet_character.pdf)
  - ヴィジョンコネクト — [VC](https://www.fear.co.jp/visionconnect/dlc/vc_rb_sheet_character.pdf)
  - コード:レイヤードは、行動値を HP/MP と同じ帳簿の列に置く — [CL](https://www.fear.co.jp/codelayerd/dlc/cl_character_sheet.pdf)
- **資源と行動値を同じ形の箱で並べる（区別していない）例**:
  - 悪役令嬢レベル99は、身元の帯に FP／使用成長点／行動値／累計成長点を同じ形で並べる — [AR99](https://www.fear.co.jp/ar99/dlc/ar99_rb_charactersheet.pdf)
  - ルインブレイカーズも同様 — [RIB](https://www.fear.co.jp/rib/dlc/rib_rb_sheet_character_b5.pdf)
  - サイキックハーツ系は、Fジェム総量と行動値を同じ形の黒見出しの箱で並べる — [ph2](https://www.fear.co.jp/ph2/dlc/ph2_rb_character_sheet.pdf)
  - ノーブルバウトは、経験点と最大HP を同じ形の箱で並べる — [NB](https://www.fear.co.jp/noblebout/download/nbt_rb_character_sheet.pdf)
- **資源の置き場所の典型**:
  - 経験点は名前・プレイヤー名の欄の中の小枠。ほぼすべての FEAR シートがそうで、例として [CFSC](https://www.fear.co.jp/cfsc/download/cfsc_charactersheet2.pdf)、[BBT](https://www.fear.co.jp/bbt/download/bbt_charasheet_2_0.pdf)。
  - 所持金は所持品・携帯品の箱の右下に単位付き。例: [AR2E（G）](https://www.fear.co.jp/ari/dlc/pdf_blank/ara2e_character_sheet.pdf)、[このすば（KE）](https://www.fear.co.jp/ksb/dlc/ksb_rb_sheet_character.pdf)、[剣の街（C）](https://www.fear.co.jp/ihoutrpg/dlc/sosc_character_sheet.pdf)、[東京ダンジョン（GP）](https://www.fear.co.jp/tdd/dlc/tdd_rb_sheet_character.pdf)。
  - 財産ポイントは、戦闘値表の外にある素の箱（算式なし）。例: [AL2](https://www.fear.co.jp/alshard/download/al2_character_sheet25.pdf)、[FPR](https://www.fear.co.jp/fpr/dlc/fpr_pe_sheet_character_v1_0.pdf)。
  - 欄外のフッター: [イマワノワルツ](https://fujimi-trpg-online.jp/archives/001/202611/imwr_cs_v1.pdf)。
  - 身元の一項目: [T&T](https://www.groupsne.co.jp/products/tt/T&Tcharactersheet_ful.pdf)、[GH03](https://www.groupsne.co.jp/products/gh/dl/GH3charasheet.pdf)。
- **変動値をシートの外に出す例**: N◎VA X の CSシート（CSカレントの升目盤）— [PDF](https://www.fear.co.jp/novax/download/nx_cs_sheet.pdf)。LH のヘイト管理シート（行動力の行＋ヘイト段）— [PDF](https://lhrpg.com/data/Hate_manage_sheet_1_01.pdf)。AR2E の戦闘シート（エンゲージのマップ）— [PDF](https://www.fear.co.jp/ari/dlc/pdf_blank/ara2e_battle_sheet.pdf)。
- **報酬（資源）をシートの外に出す例**: N◎VA CRUDE の経験点チケット — [PDF](https://www.fear.co.jp/novax/download/cm_profile_sheet_003.pdf)。LH のログチケット — [PDF](https://lhrpg.com/data/Log_ticket_1_01.pdf)。

### Inferences
- **トーキョーN◎VA の公式シートは、CS（戦闘中に変動する値）を能力値の横の独立した箱に、経験点を身元欄に置き、所持金欄を持たない**。そのうえで、CS の現在値は CSシートという別紙の盤面で管理する前提で作られている。つまり、紙の上では「CS の基準値はキャラクターシート、現在値は卓の盤面」と分担している。
- 「同じ形の箱で資源と戦闘値を並べる」シートは、どれも欄の少ない軽量級の作品（A4/B5縦1枚）だった。欄を省いて紙面を節約することと引き換えに、区別を捨てている、と読める。
- 区別の強さは「場所 < 書式（式／結果の升） < 形（盾・リング・吹き出し） < 物理的な分離（別紙・切り取り券）」の順に上がる。形や物理的な分離まで踏み込んだ例は少数（DX3、LH、パグマイア、N◎VA X の CSシート、CRUDE）。

### Gaps
- 「AR（アクションランク）」に相当する欄は、今回見た国内シートには見当たらなかった。N◎VA X のプロファイルシートにも CS はあるが AR の欄はない（AR は CSシートの最下段の帯名にだけ出てくる）。
- 戦闘中の「現在値」と「基準値」を別欄に分けているのは、HP/MP（SW2.5、VC、PB、AR2E バディ）とエナジー（PB）くらいだった。行動値の現在値の欄を持つシートは見つからなかった。

---

## 問3: 装備武器（攻撃用・受け／防御用）と防御合計の表示

### Takeaway
国内のシートは、防御合計を「**表の最下行の黒帯の合計行**」として持つものが主流である。合計しない列は斜線か灰色で潰すか、黒帯のまま残し、合計する列だけ白く抜く。武器の側に合計行がない作品（N◎VA系、ラストレクイエム等）でも、防具には合計行がある。これは「武器は1本ずつ選んで使い、防具は重ねて着る」というルール上の構造が、そのまま表の形に出ているものと考えられる。

### Cited Findings
- **防具だけに黒帯の合計行**（武器は行ごとに独立）:
  - [N◎VA X](https://www.fear.co.jp/novax/download/nx_profile_sheet.pdf)（防S/P/I と制）
  - [トーキョー・ナイトメア](https://www.fear.co.jp/tnm/dlc/tnm_tnm1_charactersheet.pdf)
  - [ラストレクイエム](https://www.fear.co.jp/lastrequiem/dlc/lrq_rb_sheet_character_b5.pdf)（防 外／内／心）
  - [ブレイド・オブ・アルカナ](https://www.fear.co.jp/bladeofarcana/dlc/boa_rb_charactersheet.pdf)
  - [コード:レイヤード](https://www.fear.co.jp/codelayerd/dlc/cl_character_sheet.pdf)
- **武器と防具の両方に合計行**: [DX3](https://www.fear.co.jp/dbx3rd/download/dc3_charasheet.pdf)（武器表の合計行は、合計しない列を斜線で潰す）
- **武器・防具を1つの表にまとめ、最下行が合計**（武器行の防御セルと防具行の攻撃セルを灰色に塗る）:
  - [エースキラージーン](https://www.fear.co.jp/akg/dlc/akg_character_sheet.pdf)
  - [悪役令嬢Lv99](https://www.fear.co.jp/ar99/dlc/ar99_rb_charactersheet.pdf)
  - [ルインブレイカーズ](https://www.fear.co.jp/rib/dlc/rib_rb_sheet_character_b5.pdf)
  - [スクリームハイスクール](https://www.fear.co.jp/shs/dlc/shs_rb_sheet_character.pdf)
- **部位行（右手／左手／頭部／胴部…）の装備表＋合計行が、戦闘行列の修正列へ流れ込む2段構成**:
  - [AR2E](https://www.fear.co.jp/ari/dlc/pdf_blank/ara2e_character_sheet.pdf)
  - [剣の街の異邦人](https://www.fear.co.jp/ihoutrpg/dlc/sosc_character_sheet.pdf)
  - [このすば](https://www.fear.co.jp/ksb/dlc/ksb_rb_sheet_character.pdf)
  - [東京ダンジョン](https://www.fear.co.jp/tdd/dlc/tdd_rb_sheet_character.pdf)
  - [カオスフレアSC](https://www.fear.co.jp/cfsc/download/cfsc_charactersheet2.pdf)（合計行は黒帯に白いカプセル3つ）
- **装備を戦闘値表の「列」として加算し、右端の太い列が現在値（合計）**:
  - [アルシャードセイヴァー](https://www.fear.co.jp/alshard/download/al2_character_sheet25.pdf)
  - [ナイトウィザード3rd](https://www.fear.co.jp/nw/dlc/nw3_sheet_character_ver1_1.pdf)
  - [ガンメタル・ブレイズ](https://www.fear.co.jp/gmb/pdff/character.pdf)（最下段が黒帯の「最終値（合計）」）
  - [ヴィジョンコネクト](https://www.fear.co.jp/visionconnect/dlc/vc_rb_sheet_character.pdf)（装備を「行」として積み、最下行が合計）
  - 装備列の名前は作品の世界観に合わせて差し替えられる: AS／スーツ／ガーディアン／宇宙船 — [FPR](https://www.fear.co.jp/fpr/dlc/fpr_pe_sheet_character_v1_0.pdf)、[MAR](https://www.fear.co.jp/marginalheroes/dlc/mar_rb_sheet_character.pdf)、[MG](https://www.fear.co.jp/mg/download/mg_mgc_charactersheet.pdf)、[AOG](https://www.fear.co.jp/aog/dlc/aog_sheet_character_1_0.pdf)
- **式と矢印で合計の太枠へ流す計算書型**:
  - SW2.0／2.5: 鎧＋盾＋その他→「合計回避力」「合計防護点」の太枠。武器は「合計命中力」「合計追加ダメージ」の列だけを太いカプセルにする — [SW2.0](https://fujimi-trpg-online.jp/img/download/sw/ib_charasheet.pdf)、[SW2.5 Ver3.0](https://www.groupsne.co.jp/products/sw/download/SW25_character/0.pdf)
  - ゴブリンスレイヤーTRPG: 式を列見出しに展開し、合計列を灰色にする。盾は「盾受け＋装甲値＝合計」— [GS 2枚目](https://www.groupsne.co.jp/products/GS/pdf/gs_character_sheet_s_2.pdf)
- **合計を持たない例**:
  - 部位ごとに装甲を持つ: [メタルヘッドエクストリーム](https://www.fear.co.jp/mhe/pdf/character.pdf)
  - 倍率制: [ダークブレイズ](https://www.groupsne.co.jp/products/db/dl/charactersheet.pdf)
  - ダメージ表を武器の行に埋め込む: [AFF2e](https://www.groupsne.co.jp/products/aff/AFF2e_sheet/herosheet_blank.pdf)
  - 防御力をステータスのリングに直接置く: [LH](https://lhrpg.com/data/Character_sheet.pdf)
  - 機体の諸元に防御力 S/P/I を直接置く: [ドラゴンアームズ改](https://www.fear.co.jp/dar/download/dar_charactersheet.pdf)
- **攻撃用と受け用を同じ武器の行で持つ例**:
  - N◎VA系の武器表は「攻」「受」の列を並べる — [N◎VA X](https://www.fear.co.jp/novax/download/nx_profile_sheet.pdf)、[TNM](https://www.fear.co.jp/tnm/dlc/tnm_tnm2_charactersheet_opb.pdf)
  - DX3 は「攻撃力」「ガード値」の列 — [DX3](https://www.fear.co.jp/dbx3rd/download/dc3_charasheet.pdf)
  - BBT は「攻撃力」「ガード値」の列 — [BBT](https://www.fear.co.jp/bbt/download/bbt_charasheet_2_0.pdf)
  - 受けを別の表に分けるのは SW（盾は防具表の行）と GS（盾表を独立）— [GS](https://www.groupsne.co.jp/products/GS/pdf/gs_character_sheet_s_2.pdf)

### Inferences
- **「合計」の行・列を視覚的に強調する手段**は、黒帯（FEAR の大半）、右端の黒見出し列（アルシャード系）、角丸の太枠（SW・AR2E系の結果升）、灰色の合計列（GS）、白抜きの穴（BBT・CFSC）の5通りに整理できる。
- N◎VA系（TNX の直系）の紙版の慣習では、**防御の合計は防具表の最下行に置き、武器表には合計を置かず「攻」「受」を行ごとに見る**。

### Gaps
- 「使用中の武器」をシートの上で指定する欄（○チェックなど）を持つのはノーブルバウト（装備○）だけだった。他は記入したら装備している扱いで、切り替えの印はない。
- 装甲の現在値（損耗）を記録する欄は、どのシートにも見当たらなかった。

---

## 問4: シート全体の見立てと、そこから導かれる戦闘値・装備欄

### Takeaway
見立ては大きく「書類・記録簿」「計器・端末・HUD」「帳簿・計算書」「乗機の諸元表」「物語のカード」の5系統に分かれる。どの見立てを選ぶかで、戦闘値の欄の形が決まっている。**書類の見立てでは戦闘値は独立した箱**、**計器・HUD の見立てでは戦闘値はゲージやリング**、**帳簿の見立てでは戦闘値は表の行、装備は表の列**、**諸元表の見立てでは装備はスロット（ハードポイント）**、**物語カードの見立てでは戦闘値の欄自体がない**。

### Cited Findings
- **書類・記録簿**:
  - N◎VA X「プロファイル」（身上書）: CS は独立した箱、装備は所持品台帳の表 — [PDF](https://www.fear.co.jp/novax/download/nx_profile_sheet.pdf)
  - ゴブリンスレイヤー「冒険記録用紙」（ギルドの記録簿）: 戦闘ステータスの箱と計算書 — [PDF](https://www.groupsne.co.jp/products/GS/pdf/gs_character_sheet_s_1.pdf)
  - ドラゴンアームズ改（MIA/KIA、人事記録）— [PDF](https://www.fear.co.jp/dar/download/dar_charactersheet.pdf)
  - ダークブレイズ（勲功記録）— [PDF](https://www.groupsne.co.jp/products/db/dl/charactersheet.pdf)
  - 赤と黒（自己証明＝身分証）— [PDF](https://www.groupsne.co.jp/products/red_black/rb_sheet_blank.pdf)
  - T&T（役所書類、金は身元の行）— [PDF](https://www.groupsne.co.jp/products/tt/T&Tcharactersheet_ful.pdf)
  - イマワノワルツ（心霊事件のメモ帳）— [PDF](https://fujimi-trpg-online.jp/archives/001/202611/imwr_cs_v1.pdf)
  - パラサイトブラッド（呪われた捜査手帳）— [PDF](https://www.groupsne.co.jp/products/dp/dl/pb_blank/character-sheet.pdf)
- **計器・端末・HUD**:
  - ログ・ホライズン（円環の BATTLE STATUS＋吹き出し）— [PDF](https://lhrpg.com/data/Character_sheet.pdf)
  - ヴィジョンコネクト（照準環の HUD、目盛りのように上下に置いた列見出し）— [PDF](https://www.fear.co.jp/visionconnect/dlc/vc_rb_sheet_character.pdf)
  - エイジ・オブ・ギャラクシー（リベットとカプセル型の目盛り）— [PDF](https://www.fear.co.jp/aog/dlc/aog_sheet_character_1_0.pdf)
  - ガンメタル・ブレイズ（金属パネル＋気力ゲージ）— [PDF](https://www.fear.co.jp/gmb/pdff/character.pdf)
  - トーキョー・ナイトメア（六角3連のランプと英字ラベル）— [PDF](https://www.fear.co.jp/tnm/dlc/tnm_tnm2_charactersheet_opb.pdf)
  - 東京ダンジョン（バーコード、ゲームUI）— [PDF](https://www.fear.co.jp/tdd/dlc/tdd_rb_sheet_character.pdf)
- **帳簿・計算書**:
  - アルシャード系の戦闘値表 — [PDF](https://www.fear.co.jp/alshard/download/al2_character_sheet25.pdf)
  - SW2.0/2.5 の計算フロー — [PDF](https://fujimi-trpg-online.jp/img/download/sw25/character.pdf)
  - GS の2枚目 — [PDF](https://www.groupsne.co.jp/products/GS/pdf/gs_character_sheet_s_2.pdf)
  - 剣の街／AR2E の対角白抜きの行列 — [PDF](https://www.fear.co.jp/ihoutrpg/dlc/sosc_character_sheet.pdf)
  - DX3 の版下（式と括弧の升）— [PDF](https://www.fear.co.jp/dbx3rd/download/dc3_charasheet.pdf)
- **乗機の諸元表**:
  - エンゼルギア（ヴィークル合計＋搭乗時の行動値）— [PDF](https://www.fear.co.jp/ag2/pdf_f/ag2_character.pdf)
  - ドラゴンアームズ改（搭載スロット）— [PDF](https://www.fear.co.jp/dar/download/dar_charactersheet.pdf)
  - FPR・メタリックガーディアン（AS／ガーディアンの列）— [FPR](https://www.fear.co.jp/fpr/dlc/fpr_pe_sheet_character_v1_0.pdf)、[MG](https://www.fear.co.jp/mg/download/mg_mgc_charactersheet.pdf)
  - メタルヘッドエクストリーム（身体の部位別の整備票）— [PDF](https://www.fear.co.jp/mhe/pdf/character.pdf)
- **物語カード（戦闘値の欄なし）**:
  - デスゲームパラダイス — [PDF](https://www.fear.co.jp/dgp/download/dgp_rb_charactersheet_blank.pdf)
  - ルートZERO — [PDF](https://www.fear.co.jp/rze/dlc/rze_rb_sheet_character.pdf)
  - カレコレ — [PDF](https://www.fear.co.jp/kar/dlc/kar_rb_sheet_character.pdf)
  - 箱庭双世 — [PDF](https://www.fear.co.jp/hakoniwa/dlc/hkn_rb_sheet_character.pdf)
  - N◎VA CRUDE — [PDF](https://www.fear.co.jp/novax/download/nx_tnc_profile_sheet41.pdf)
- **装飾だけの見立て**（骨格は共通で、表面だけ作品調）: 天羅WAR（墨）、まじあか（星）、モノトーンミュージアム（道化の菱形）、カオスフレア（八角形のカプセル）、ビーストバインド（爪痕）、スクリームハイスクール（血しぶき）など — [TRW](https://www.fear.co.jp/tenrawar/down/trw_cha.pdf)、[MMR](https://www.fear.co.jp/mono/dlc/mmr_rb_character.pdf)、[CFSC](https://www.fear.co.jp/cfsc/download/cfsc_charactersheet2.pdf)

### Inferences
- 見立てが**構造にまで及ぶ**例（LH のリング、DAR の搭載スロット、CRUDE や LH のチケット、N◎VA X の CSシート盤面、GS の記録用紙の計算書）は、戦闘値・資源の区別もはっきりしている。見立てが**装飾にとどまる**例（FEAR の骨格を着せ替えたもの）では、区別は骨格が決めており、見立ては関与しない。
- トーキョーN◎VA 本家の見立ては「人物ファイル（身上書）＋卓上の CS 盤面」であり、「計器・HUD」ではない。TNX の Foundry シートで「サイバーな端末」を見立てにする場合、その根拠は本家の紙面にはなく、姉妹作のトーキョー・ナイトメアの装飾（六角ランプと英字ラベル）が最も近い先例になる。

### Gaps
- 見立てが意図的なものかは、作り手のコメントで確認していない（紙面からの読み取りだけ）。
- トーキョーN◎VA の旧版（Revolution / D）の公式シートを入手できず、版をまたいだ見立ての変遷は追えなかった。
