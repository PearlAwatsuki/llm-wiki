# 手順6の辞典設定と卓での処理

装備56件、技能3件と同種の効果がある〈ファイブカード〉。作業用辞典の設定を記載した。効果のキーでは system. を省略した。「選択」は手動で有効化する効果。「通常」は深化していなくても使える既存の用途。空欄は用途なし。「卓で処理」の7件は既存データを変更していない。

名称 | 深化効果 | 用途 | 注意点
---|---|---|---
式紙 | 卓で処理 |  | 〈随獣〉で使ったカードの譲渡と手札調整
アンセスター | damage.dealt.physical=6、damage.dealt.mental=6 |  |
グレイフェイス：ドローン | check.cybertech=2 | 通常 グレイフェイスをドローンとして準備する | 宣言したことをカードに出すだけ
アサシンヘア | 選択 damage.dealtReplaceEntry.physical.10=dead |  | 10番の任意置換。使う攻撃だけ効果を有効にして戻す。隠密条件は維持
ウィングライダー | speedFactor=1、check.dodge=2 |  |
疾黒 | damage.dealt.physical[effect.zetsuto==1]=@item.attack.value |  | 攻撃力は、アヘッドなどで変わったあとの値
ミラービースト：連動 | 用途に設定 | 深化時 ダメージ算出（生命）／通常 ミラービースト：独立に変形する |
荒咬 | 卓で処理 |  | ヴィークルの攻撃力を白兵武器に使う選択。自分の〈白兵〉の攻撃の用途の「ダメージ修正」に `@override.check.vehicleAsWeapon` と書けば行なえる（準備しているヴィークルを使う）
ギガント8 | 卓で処理 |  | 白兵武器として準備する選択と別形態の数値
雷鼠 | grant.with.confusion.onDamage[weapon.self==1;effect.agility_enhancement==1]=0 |  |
蛇言 | shikiType=independent、grant.with.poison[weapon.self==1]=6 |  |
リトルウォーバンド | cs.current=8、category.weapon.attack.value=4 | 深化時 電撃戦 | 武器の攻撃力を加算。生身・ヴィークルは卓で確認
AD：テクニカル | 選択 abilities.reason.value=3、damage.dealt[weapon.flesh==0]=6／選択 abilities.mundane.value=3、damage.dealt[weapon.flesh==0]=6 |  | 変形時に一方の効果を有効にし解除時に戻す
ラトルスネーク | check.physicalAttack[weapon.self==1;attack.fullAuto==1]=3 | 通常 リロード | リロードは元のまま。武器選択とフルオート射撃の両条件
タチミツルギ | attack.value[effect.zetsuto==1]=5 |  |
射燐火 | attack.value[effect.zetsuto==1]=2 |  | 〈絶刀：双撃〉は持続効果が残らないためその場で＋2を確認
黒同 | damage.dealt.physical[weapon.self==1;effect.true_name==1]=5 |  | 〈真名解放〉を使った時点の準備は卓で確認
玄歩 | guardValue.value=3、shikiType=defense |  |
ソードフィッシュ | check.operate_*=2、speedFactor=1 |  |
コメディアンズバット | 用途に設定 | 深化時 〈インターセプト〉を【AR】を消費せず使用する | 使用回数（1アクト1回）の消費だけ。〈インターセプト〉の用途の【AR】の消費は、使うときに外す
隼鷹 | 卓で処理 |  | 〈伏撃式〉の減少量をさらに2増やす。通常の〈貫きの矢〉は維持
AD：クルード | 選択 abilities.passion.value=3、baseAttack.value=5／選択 abilities.life.value=3、baseAttack.value=5 |  | 変形時に一方の効果を有効にし解除時に戻す。生身の式神扱いは卓で処理
アーマードドライバー | 用途に設定 | 深化時 強化形態へ変形（〈絶刀〉使用時も可） | 変形回数を消費。変形先は派生データ。準備の切替は卓で処理
影法師 | 卓で処理 |  | 他人への〈護衛する獣〉を自分にも適用する選択
プルートー | damage.dealt.physical[weapon.origin==1]=@diff | 深化時 差分値ダメージ | 持続の明記がないためメインプロセスまでと仮定
ミラービースト：独立 | 用途に設定 | 通常 ミラービースト：連動に変形する／深化時 ダメージ算出（理性） |
論理意匠 | handMaxSizeOverride=5 | 深化時 手札の上限を5枚に変更 |
エターナルチャンピオン | check.physicalAttack[effect.zetsuto==1]=4 |  |
ガーディアンエース | damage.taken.physical=-4 |  |
ベオウルフ | damage.dealt.physical[effect.zetsuto==1]=7 |  | 対象の範囲（選択）への変更は卓で処理
ゲシュペンスト | damage.dealtReplaceEntry.physical.19=dead |  |
グレイフェイス：バイク | check.dodge=2 | 通常 グレイフェイス：ウェポンに変形する |
ナイトキッド | speedFactor=2 | 深化時 SF＋2 |
酒仙 | abilities.passion.value=1、abilities.life.value=1 | 通常 マイナー | 通常の用途で追加の＋1を付ける。深化解除後も使用時の値でシーンまで
メイヘム | damage.dealt.physical[target.bs>=1]=7、damage.dealt.physical[target.bs==0;target.damage.physical\|mental\|social>=1]=7 |  |
エレクトリックシルフ | 用途に設定 | 深化時 次の判定で、カードのスートを変更する | 次の判定まで。ニューロのスタイル技能を組み合わせた判定でだけ働く。1アクト1回
熾天門 | 用途に設定 | 深化時 次のパリーの受け値に＋［この武器の受け値］する | 〈絶刀〉の使用回数を1回分消費し、次の判定まで続く。使った回数だけ重なる
天響地轟 | 卓で処理 |  | 〈鋭き鋼〉を他の同名武器にも適用
インテリジェンスアーム | damage.dealt.physical=6、guard.parry=2 |  |
オバーソウル | shikiType=independent |  | 〈神託〉4レベルの取得と使用回数は卓で管理
雷の杖 | 用途に設定 | 深化時 ダメージ判定で出したカードをジョーカーに変更する | 使用回数（1シーン1回）の消費だけ。変わった分は、ダメージの修正（手動）で足す
ポケッティアン | 用途に設定 | 通常 変形する／深化時 次の判定の達成値に＋3する | 次の判定まで。1アクト3回
マクアフティル | attack.value=5 | 深化時 マイナー |
グレイフェイス：ウェポン | check.melee=1、damage.dealt.physical=2 | 通常 グレイフェイス：バイクに変形する |
白狼 | attack.value=2、guardValue.value=2 |  |
ペンドラゴン | range.min=close、range.max=short、attack.value=3、guardValue.value=3 |  |
スピリットビサイド | range.min=close、range.max=short、attack.value=2 |  |
滅死眼 | attack.damageType=X、isLaser=true |  |
BP-OX | 卓で処理 | 通常 プロセスの終了時に［故障］ | 故障したこの武器への〈再投影〉の消費免除。通常の故障処理は維持
死蜂 | 用途に設定 | 深化時 ［BS：重圧（生命）］を与える | 通常の邪毒1を与えたときに、相手をターゲットして使う
SRAメドゥーサ | opposingDodgeMod=-3 |  |
皐月丸 | damage.dealt.physical=6 | 深化時 肉体ダメージ＋6 |
セルペンス | range.min=close、range.max=short、attack.value=4 | 深化時 形状変化（〈絶刀〉使用時も可） |
レーヴァテイン | damage.dealtNoReductionSkill[weapon.origin==1]=1 | 通常 セットアップ／深化時 ダメージ軽減技能を禁止 | 回数制限は深化側。持続はメインプロセスと仮定
ABO2スターゲイザー | bracket.attack=true、attack.damageType=X | 深化時 電磁刀身を展開 |
グリモアX | damage.dealt[style.vasara\|mayakashi==1]=@abilities.passion.value | 深化時 攻撃ダメージに感情を加算 |
超深化 | shiki.all=true | 通常 セットアップ | 判定成功時に自分へ効果を適用
式神深化 | shiki.single=true |  |
ファイブカード | handMaxSizeOverride=5 | 通常 マイナー | 同じ文言のため調整。即時補充と終了後の調整は卓で確認
覚醒深化 | shiki.limit=1 |  |
