# エリア戦闘盤面

Scene をグリッドなしにし、システム独自の大きな矩形のエリア枠を重ねる。コマは枠の中で自由に置き、移動はエリアの境界を越えた数を段階として数える。表示位置は自由な座標、移動の単位はエリア。

| ファイル | 役割 |
|---|---|
| `scripts/rules/area-combat.mjs` | 盤面設定の検証・所属エリア・経路の段階計算（Foundry 非依存の純関数） |
| `scripts/combat/area-combat.mjs` | 枠と強調表示の描画、フックの登録（`registerAreaCombat`） |
| `scripts/combat/tnx-token-ruler.mjs` | `TnxTokenRuler`。移動中のルーラーに段階数を表示する |
| `scripts/app/tnx-scene-config.mjs` | `TnxSceneConfig`。Scene 設定に「エリア戦闘」欄を足す |
| `templates/app/area-combat-config.hbs` | 「エリア戦闘」欄のテンプレート |

## ルール

- 大きな正方形または長方形の1マスを1エリアとする。
- 同じエリア内の移動は、移動量にかかわらず0段階。
- 隣のエリアへの移動は1段階、2エリア先への移動は2段階。わずかな距離でも境界を越えれば段階移動になる。
- 斜め隣への移動は2段階。A→B→A の往復も2段階。
- 距離区分は、同一エンゲージ＝至近、1つ隣＝近、2つ隣＝中、3つ隣＝遠、4つ以上隣＝超遠。盤面上の同じエリアを同一エンゲージとして扱う。
- 移動段階と距離区分は別に扱う。6エリア分進む経路は、距離区分が超遠でも6段階。A→B→A は移動2段階だが、到着時の A 内の相手との距離は至近。

通常ムーブ1段階・ヴィークル搭乗時の SF・判定による移動段階のルールは [Combat_Flow.md](../01_Wiki/Game_Rules/Combat_Flow.md) にある。

## 盤面の設定 UI

- Scene 設定の「グリッド」タブの末尾に、fieldset の「エリア戦闘」欄を足す。RL にだけ表示する。項目は、有効／無効、1エリアの幅・高さ（px）、列数・行数、原点 X・Y（px）、枠の色、枠の不透明度。
- `TnxSceneConfig` はコアの `SceneConfig` を継承し、コアが描いたグリッドタブの本文に欄を追加する。タブ見出しは変えない。専用のウィンドウや起動ボタンはない。
- 保存はコアの「変更を保存」で、他の Scene 設定と同じフォームデータとして行う。
- 有効にしている間、グリッド種別を「グリッドなし」に固定して選択を無効にし、標準グリッドの調整ボタンも無効にする。保存時にも `grid.type` をグリッドなしにする。無効にすれば種別を選び直せる。
- 入力中は盤面にプレビューする（`tnxAreaBoardPreview` フック）。プレビューは自分の画面だけで、閉じれば保存済みの状態へ戻る。入力の誤りは欄の中に表示する。
- まだ設定のない Scene では、盤面の矩形を5列×3行に割った寸法を初期値として出す。初期状態は無効。

幅・高さは実距離ではなく、同じエリアに複数のコマを並べるための表示寸法。例: コマの基準寸法 100px に対して、エリア 600×400px・5列×3行。

## 盤面の表示

- 枠は全エリアの縦横の線で描く。クリックを遮らない（`eventMode = "none"`）。
- 1体だけ選択しているとき、その所属エリアを薄く塗り、コマの中心点に小さな点を描く。中心が境界を越える瞬間を目で確かめるため。
- ホバー中のコマ、またはターゲット中のコマの所属エリアを別の色で塗る。
- 移動中のルーラーは、コアの経路・秘匿・物理計測をそのまま使い、ラベルだけをエリアの段階に置き換える。

| ルーラーのラベル | 条件 |
|---|---|
| `エリア内移動` | 境界を越えない |
| `N 段階` | 境界を N 回越える |
| `盤面外／計測対象外` | 経路の点が盤面の外にある |
| `配置・特殊移動` | 経路にテレポート・押し出し（`teleport` / `displace`）を含む |

- ラベルの計測は、同じ移動 ID・同じ段の経由点までさかのぼった経路で行う。経路に非公開の区間があれば、合計から漏らさないようコアのラベルのままにする。高度の表示は元の物理単位のまま。
- 予定経路が通るエリアを薄く塗る。
- 移動履歴・距離・通常ムーブ／SF を並べる独立した情報表示は置かない。チャットにも移動ごとの投稿はしない。
- 上限の強制はしない。移動は計測と表示だけで、AR・CS・手番を変えない。エリア内の移動は、残り移動量・手番・アクター種別では止めず、Foundry の操作権と壁の制約に従う。

## 段階の数え方

盤面は Scene のキャンバス座標で定義する。表示と判定で同じ原点・寸法を使う。

```text
column = floor((centerX - originX) / areaWidth)
row    = floor((centerY - originY) / areaHeight)
```

- 所属エリアはコマの**中心点**（`TokenDocument#getCenterPoint`）で決める。画像の端がはみ出しても、中心が越えるまでは移動にならない。画像の余白・拡縮・回転は影響しない。
- 境界上の点は右・下のエリアに属する（各エリアは左・上の辺を含み、右・下の辺を含まない）。外周の右端・下端は盤面の外。割り算の結果が整数にごく近いとき（誤差 1e-9 未満）は整数に寄せる。
- 経路は線分の列として扱う。各線分を縦横の境界との交点で区切り、区間ごとの所属エリアが変わるたびに `|Δcolumn| + |Δrow|` を足す。1回の大きなドラッグでも途中の境界を省かない。角をちょうど通っても2段階。往復も数える。
- 経路はドラッグの始点・終点と経由点（コアの `foundPath`）で、マウスの軌跡そのものは使わない。
- 経路のどこかが盤面の外なら `outside`（段階は `null`）。外を0段階として扱わない。

| 関数 | 入出力 |
|---|---|
| `validateAreaBoard(config)` | 誤りがあればメッセージ、なければ `null` |
| `getAreaAtPoint(config, point)` | `{ row, column }`。盤面外・数値でない点は `null` |
| `measureAreaPath(config, points)` | `{ status, stages, transitions }`。status は `ok` / `outside` / `invalid`。`ok` 以外の stages は `null` |

## 保存先

位置の正本は TokenDocument、盤面の定義の正本は Scene。Actor に位置を保存しない。

Scene の `flags.tokyo-nova-axleration.areaCombat`:

```json
{
  "schemaVersion": 1,
  "enabled": true,
  "revision": 1,
  "origin": { "x": 200, "y": 200 },
  "cell": { "width": 600, "height": 400 },
  "rows": 3,
  "columns": 5,
  "style": { "color": "#88ccee", "alpha": 0.65 }
}
```

- 保存時に検証する: `schemaVersion` が 1、原点・寸法が有限の数値、幅・高さが正、行・列が 1〜100 の整数で積が 2500 以内、色が `#rrggbb`、不透明度が 0〜1、盤面の端の座標が有限。保存のたびに `revision` を1つ上げる。設定を変えられるのは RL だけ。
- フラグの無い Scene、または `enabled` でない・検証を通らない設定の Scene は、エリア戦闘なしとして扱う。
- 所属エリアは座標から求め、保存しない。

## Foundry への接続

- `CONFIG.Token.rulerClass` を `TnxTokenRuler` にする。エリア戦闘が無効な Scene では、コアのルーラーと同じ表示になる。
- `canvasReady` で枠を描き、`canvasTearDown` で消す。`updateScene` で `areaCombat` フラグが変わったら描き直す。
- `controlToken`・`targetToken`・`hoverToken`・`refreshToken`・`updateActor`・`updateItem`・`deleteToken` で強調表示を更新する。
- Scene 設定のシートは `DocumentSheetConfig.registerSheet` で `TnxSceneConfig` を既定にする。

## 既存システムとの関係

| 箇所 | 関係 |
|---|---|
| `scripts/flow/tnx-token-placement.mjs` | グリッドなしではスナップしない。コアの基準寸法はエリアの寸法と別 |
| `scripts/session/subscenes.mjs` | サブシーンは背景だけを差し替え、コマは盤面に残る。エリア枠も Scene に残る |
| `scripts/session/appearance-state.mjs` | 登場・退場はコマの作成・削除と連動する。配置は移動に数えない |
| `scripts/session/vehicle-state.mjs` | 搭乗中の乗員は本人のコマを置かず、車両のコマで位置を表す（[Vehicle_Actor_Design.md](../01_Wiki/Documents/Vehicle_Actor_Design.md)） |
| `scripts/rules/vehicle-move.mjs`・`scripts/flow/vehicle-move.mjs` | 〈操縦〉判定の達成値÷10 を移動段階としてカードに出す。盤面の移動とはつながっていない |
| `scripts/flow/attack-flow.mjs` | 対決のある移動の段階数を対決カードに出す。盤面の移動とはつながっていない |

画面上のドラッグの回数とムーブの回数は同じではない。背景の差し替えや枠の寸法の変更も移動に数えない。

## 未実装・未確定

- 距離区分（至近〜超遠）の自動表示。今はターゲット・ホバーしたコマの所属エリアを塗るだけ。
- 移動上限の管理（通常ムーブ・SF・移動判定の結果から許される段階を求め、超える移動を止める）と、そのための移動記録。採るかどうかが未定。採る場合は移動要求を activeGM に集め、Token ごとに直列化する必要がある。
- 判定の結果から「この結果で移動」する操作。結果が後から覆ったときの扱い。
- 大きさの違うエリアの混在、多角形のエリア、サブシーンごとの配置。
- 射程外の攻撃の自動拒否。
