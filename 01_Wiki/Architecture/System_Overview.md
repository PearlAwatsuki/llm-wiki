# システム概要

## プロジェクト

**トーキョーN◎VA THE AXLERATION (TNX)** 第5版の Foundry VTT システム実装。

### ゲームシステム上の特性

- **判定**: カード (Foundry Cards API) ベース。`Roll` クラス・ダイスロールは未使用
- **進行**: 1アクト = シーンの連なり (シーン制)
- **神業 (miracle)**: ゲーム進行を書き換える強力な効果。数値計算だけでは表現困難
- **経験点**: キャストではなく**プレイヤー**に付与 (FEAR 系)。User flag に保持する

## エントリポイント

| ファイル | 役割 |
|---|---|
| `system.json` | システム定義・`documentTypes`・互換性・Compendium |
| `scripts/tnx.mjs` | 初期化・フック登録・シート登録・設定 UI |
| `lang/ja.json` | 日本語ローカライズ |
| `css/01-base.css`〜`css/09-apps.css` | 全 UI スタイル（役割ごとに分割。読み込み順に意味があるので、system.json の `styles` も同じ順に並べる） |

## ディレクトリ構成

```
scripts/
  tnx.mjs                 # メインエントリ
  constants.mjs           # 共通定数
  data/
    abstract.mjs          # SystemDataModel + mixin()
    helpers.mjs           # Actor 側フィールドヘルパー
    actor/                # Actor DataModel (cast/guest/troop/extra/vehicle + common/)
    item/                 # Item DataModel (+ common/)
    card/                 # Card DataModel (+ common/)
  core/                   # 登録(設定・フック・シート)・移行・ソケット・Document クラス
  rules/                  # ルール判断の純ロジック(Foundry 非依存。eslint で強制)
  flow/                   # 判定・攻撃・ダメージ・用途などの処理の流れ
  session/                # アクト・シーン・登場・ハンドアウトの状態
  combat/                 # カット進行(コンバットトラッカー)・エリア戦闘
  focus-system/           # FS判定
  cards/                  # 山札・ニューロカード・アクセスカード
  chat/                   # チャットカード
  dictionary/             # 辞典ブラウザのデータ
  actor/                  # Actor シート (ApplicationV2)
  item/                   # Item シート (ApplicationV2)
  journal/                # アクトシート・FS シート (DocumentSheetV2)
  app/                    # HUD・パネル・ダイアログ等のアプリケーション
  ui/                     # シート・ダイアログの共通部品
  util/                   # 互換ヘルパー
templates/                # Handlebars テンプレート
tests/                    # Vitest ユニットテスト
```

## 技術スタック

| 項目 | 現状 |
|---|---|
| FVTT | `system.json` の `compatibility` が正本 |
| モジュール | ESM (`.mjs`) |
| シート API | **ApplicationV2**（HUD・ダイアログ含む全シート V2） |
| データ | **TypeDataModel**（型構成は `scripts/data`・`system.json` を正とする）。`template.json` は使わない |
| テスト | Vitest |
| リント | ESLint |
| CI | GitHub Actions |

## 派生値の計算方式

**`CastDataModel.prepareDerivedData`**（`scripts/data/actor/cast.mjs`）が、能力値・制御値の実効値を `system.<key>.total` / `.totalControl` に一本化する。ActiveEffect は適用パス `_applyEffectBuffs` で total へ直接適用、最後に 0clamp する（→ [Active_Effects.md](../Game_Mechanics/Active_Effects.md)）。outfitMod / appearanceModifier も prepareDerivedData で都度算出（`computeOutfitAggregates`）。

- **シート表示**: `TokyoNovaCastSheet._prepareContext()`（ApplicationV2）→ `_getAbilitiesData()` が集約済み total を読む
- **EXP**: フック駆動の `recalcActorExp()`（CRUD 連動・cast↔User 同期）。EXP は派生化せず User flag が権威
- **手札上限**: `resolveEffectiveHandMaxSize(user)` — ①既定 ②User flag ③所有 cast の AE 合算（`handMaxSizeMod`）を 0clamp で解決

## Compendium Packs

`system.json` で 11 パック定義（最新は system.json を正とする）。Item パック（styles / miracles / general-skills / style-skills / works-skills / outfits / works-outfits / housing-areas / life-paths）に加え、`npc`（Actor）・`draw-tables`（RollTable）を含む。

デフォルト所有権: PLAYER=OBSERVER, ASSISTANT=OWNER

## ソケット

`system.json` で `"socket": true` を宣言し、**`TnxSocketHandler` で集約する**（`scripts/core/tnx-socket-handler.mjs`）。`ready` フックで `game.socket.on("system.tokyo-nova-axleration", TnxSocketHandler.onMessage)` を登録し、RL 要求判定の結果反映・アクセスカード提示などで稼働。`game.tnx.refreshSheets()` は自クライアントの再描画。
