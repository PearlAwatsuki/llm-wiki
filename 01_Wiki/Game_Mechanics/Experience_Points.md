# 経験点 (EXP) システム

FEAR 系の特性: **経験点はプレイヤーに付与**され、キャスト (cast) は消費・計算の単位。

## データ構造

### cast.exp

| フィールド | 管理 | 説明 |
|---|---|---|
| additional | 独立 | 追加経験点 (シート直接入力) |
| total | 派生 | additional + historyTotal |
| spent | 派生 | realSpent - 170 |
| value | 派生 | (total + 170) - realSpent |

### history (オブジェクトマップ)

```javascript
{
  [randomId]: { id, date, title, exp, rl, players, origin, castUuid }
}
```

- `origin` — **誰がこの行を作ったか**（cast の UUID / User の id）。同期 OFF 時の由来分離（`separateHistoryByOrigin`）が使う。
- `castUuid` — **そのセッションに連れて行ったキャスト**の UUID（空＝紐づけ無し）。キャストシートの履歴表示の絞り込みに使う（下記）。意味が違うので `origin` とは別に持つ。

- 追加: `system.history.${newId}`
- 削除: `system.history.-=${targetId}`
- Foundry EmbeddedDocument ではなく plain object

### 権威モデル

| データ | 権威 |
|---|---|
| history | User flag |
| exp.total (履歴合計) | User flag |
| exp.spent/value (cast 側) | cast (計算結果) |

User は DataModel を持てないため、経験点・履歴は User flag に置き、キャストはそれを写す。

## 計算: updateCastExp

`TokyoNovaCastSheet.updateCastExp(actor)` — static, async（`scripts/actor/tnx-cast-sheet.mjs`）

**呼び出し元**: createItem/deleteItem/updateItem (cast 親), updateActor (cast), 履歴変更後

```
historyTotal = ownerUserId あり → User flag exp.total
             = なし           → Σ cast.system.history[*].exp

abilityExpCost = Σ (growth × 段階コスト)  // value系閾値11, control系閾値17
itemExpCost    = generalSkill/styleSkill の level × カテゴリコスト

newTotal = additional + historyTotal
newSpent = (abilityExpCost + itemExpCost) - 170
newValue = (newTotal + 170) - (abilityExpCost + itemExpCost)
```

更新時 `{ calcExp: false }` で再帰防止。

**並行呼び出しの合流**: `updateCastExp` は同一アクターへの並行呼び出しを 1 本に合流する。実行中に来た呼び出しは「完了後にもう 1 回」へ畳む。毎回の全量再計算なので、最後の 1 回が最新を反映する。計算・書き込みは `_recalcCastExp` が行う。

## 同期

`scripts/core/exp-user-sync.mjs`（GM クライアントのみ実行）、純関数は `scripts/rules/exp-sync.mjs`。

### 二フック構成

| フック | 方向 | 処理 |
|---|---|---|
| updateActor (cast) | cast → User | overflow 合計を User flag に書き込み |
| updateUser | User → cast | flag 変更を紐づく全 cast へ配布 + updateCastExp |

### 無限ループ防止

`{ syncing: true }` フラグ — 各フック先頭でガード。

### cast ↔ User 紐付け

- `cast.system.ownerUserId` — ownership の最初の非 GM User（OBSERVER 以上）を優先する。該当者がいなければ、個別に OWNER を設定された最初の GM User を記録する（GM 所有キャストも同期の対象にするため）。`default` や GM の暗黙の管理権限だけでは主体を設定しない。起動時の未記録キャストの補完も同じ選出関数を使う（`scripts/core/cast-ownership.mjs`）。
- `ownerUserId` が新しく記録されたときは、cast と User flag の履歴を双方向にマージして揃える（`performInitialHistorySync`）。同期を切ったとき（`syncWithOwner` が ON→OFF）は、cast と User flag から相手由来の行を除く（`performUnsyncSeparation`）。

## 履歴 UI

| UI | 実装 |
|---|---|
| cast シート | TnxHistoryMixin + history-list.hbs |
| レコードシート | User flag 直接編集 (ApplicationV2・`scripts/app/tnx-record-sheet.mjs`) |

履歴変更時: cast シート → User flag へキー変換 (`system.history.X` → `flags.TNX.history.X`)

### キャストシートは自分のセッションだけ出す

同期中のキャストには User flag の履歴が**丸ごと**配られる（`buildCastHistorySyncUpdate`）ため、cast の `system.history` は全キャスト分の合併になる。**キャストシートの表示はここから `castUuid === cast.uuid` の行だけに絞る**（`_prepareHistoryForDisplay` の第2引数）。データの配り方・権威モデルは変えない＝絞るのは表示だけ。

- 分担: レコードシート＝プレイヤーの記録全体、キャストシート＝そのキャストを連れて行ったセッション。
- **紐づけ無し（`castUuid` 空）の行はどのキャストシートにも出さない**（既存データ・レコードシートで足した行）。キャストに紐づけたい行は**キャストシートの「行を追加」**から作る（自動でそのキャストを焼く）。既存行の推測による一括割り当ては行わない。
- **同期していないキャストは絞らない**。`performUnsyncSeparation` が他キャスト由来を除いており `system.history` がそのキャスト固有のため、絞ると既存の自分の行まで消える。
- **総経験点は絞り込みの影響を受けない**（プレイヤー付与・キャストは消費の単位）。結果としてキャストシートには、合計が総経験点に一致しない履歴が並ぶ——これは仕様。

`castUuid` を焼く場所:

| 行の出どころ | castUuid |
|---|---|
| 経験点配布アプリ | `user.character`（cast 型のみ） |
| キャストシートの「行を追加」 | そのキャスト |
| レコードシートの「行を追加」 | 空（紐づけ無し） |
| RL 自身の配布分 | 空（キャストを連れて行っていない） |

記帳する日付は `awardEntryDate()`（`scripts/rules/exp-award.mjs`）＝**手元のローカル日付**。ただし **5 時より前の確定は前日**として扱う（深夜の記帳は前日から続いているアクトのもの）。

## 能力値の実効値（表示用）

実効値は `CastDataModel.prepareDerivedData` が `system.<key>.total` / `.totalControl` に算出する。シートは `_prepareContext()`（ApplicationV2）→ `_getAbilitiesData()` でこの total を読む。

```
total        = growth + Σ(styleValue × level) + mod + outfitMod
totalControl = controlGrowth + Σ(styleControl × level) + controlMod + outfitControlMod
```

値バフ（AE）は適用パス `_applyEffectBuffs` が total へ直接適用し、最後に 0clamp する（`computeAttributeFinal`、`scripts/data/helpers.mjs`）。

## 所持量を超える消費は止めない

消費は所持量（総経験点）を上限として**ブロックしない**。卓の運用では前借り・後払いが起こりうるため、システムが止める筋合いではない（可否は卓が決める、という本システムの原則に合う）。アクト限定のコネを「維持」したときにそのアクトの経験点で買う扱いになるのも、この前提で成り立つ。

代わりに、**超過に転じた瞬間だけ一度**警告を出す。判定は `_recalcCastExp`（消費が確定する唯一の場所）で行い、書き込み前の `exp.value >= 0` かつ新しい値 `< 0` を転移とみなす。

- 既に超過している状態からの追加消費では出さない（繰り返し警告しない）。
- 予算内に戻ってから再び超えたら、新たな超過として再度出す。
- 技能レベルだけでなく、能力値成長・アイテム取得・コネ維持など**全ての消費経路**が同じ判定を通る（権威点に置いたため）。
- 通知は `actor.isOwner` のクライアントのみ（再計算は全クライアントで走る）。操作した本人には必ず出る。

超過そのものはヘッダの「消費経験点 > 総経験点」で読める。専用の表示は設けない。

## 没収・減算は存在しない

RL のペナルティとして経験点を減らす仕組みは**原作に存在しない**。**経験点はそもそも没収ができるようなデータではない**（累積の記録であり、消費可能な残高ではない）。ルール上の裏づけが無いため実装しない。

## 参照

- 実装: `scripts/actor/tnx-cast-sheet.mjs`, `scripts/core/exp-user-sync.mjs`, `scripts/rules/exp-sync.mjs`, `scripts/rules/exp-award.mjs`
