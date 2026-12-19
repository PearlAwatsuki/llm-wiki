# TNX Foundry システム Wiki

トーキョーN◎VA THE AXLERATION 用 Foundry VTT システム (`tokyo-nova-axleration`) の開発向けリファレンス。

## この Wiki の目的

- FVTT システム開発時に必要な**実装情報**をトピック別に参照できるようにする
- 全体方針・ロードマップは `llm-wiki/02_System/` を参照

## クイックリファレンス

| 項目 | 値 |
|---|---|
| 対象 FVTT・版数 | `system.json` の `compatibility`・`version` が正本 |
| 判定方式 | カード (Cards API)。ダイスロールなし |
| データ定義 | DataModel。`template.json` 廃止済 |

## 目次

### Architecture — システム構造

| ファイル | 内容 |
|---|---|
| [System_Overview.md](Architecture/System_Overview.md) | エントリポイント・モジュール構成・技術スタック |
| [DataModel.md](Architecture/DataModel.md) | TypeDataModel・Mixin パターン・ファイル配置 |
| [Hooks_and_Modules.md](Architecture/Hooks_and_Modules.md) | 登録フック一覧・主要モジュール |

### Documents — ドキュメント型定義

| ファイル | 内容 |
|---|---|
| [Actor_Types.md](Documents/Actor_Types.md) | Actor 型のフィールドと役割 |
| [Item_Types.md](Documents/Item_Types.md) | Item 型・共通 template |
| [Outfit_Category_Keys.md](Documents/Outfit_Category_Keys.md) | アウトフィット大分類8種・小分類40種の保存キー、特殊値、AE指定 |
| [Card_Types.md](Documents/Card_Types.md) | Card 型・Cards API 連携 |
| [Vehicle_Actor_Design.md](Documents/Vehicle_Actor_Design.md) | ヴィークルアクター |

### UI — シートとインターフェース

| ファイル | 内容 |
|---|---|
| [Sheets.md](UI/Sheets.md) | シート一覧・ApplicationV2 状況 |
| [HUD_and_Dialogs.md](UI/HUD_and_Dialogs.md) | TnxHud・ダイアログ・レコードシート |
| [Templates.md](UI/Templates.md) | Handlebars テンプレート構成 |

### Game_Rules — ゲームルール解釈

| ファイル | 内容 |
|---|---|
| [Terminology.md](Game_Rules/Terminology.md) | 用語定義・名称表記マーカー |
| [Character_Creation.md](Game_Rules/Character_Creation.md) | キャラクター作成・技能体系・スタイル・経験点・能力値clamp |
| [Bounty_Points.md](Game_Rules/Bounty_Points.md) | 報酬点ルール |
| [Outfits.md](Game_Rules/Outfits.md) | 装備品ルール・フィールド解釈 |
| [Check_Rules.md](Game_Rules/Check_Rules.md) | 判定ルール（能力・技能・カード値・スート対応） |
| [Damage_Rules.md](Game_Rules/Damage_Rules.md) | ダメージ算出・適用（物理/精神/社会・チャート・戦闘不能・治療） |
| [Combat_Flow.md](Game_Rules/Combat_Flow.md) | カット進行（プロセス・アクション・AR・コンバットスピード） |
| [Troops.md](Game_Rules/Troops.md) | トループ・トループ級キャラクター（heads・エニグマポイント・分身・共通制約） |
| [Scenario_Progress.md](Game_Rules/Scenario_Progress.md) | アクト進行（アンダー/プレ/メイン/ポスト・シーン進行・舞台裏・経験点） |
| [Time_Management.md](Game_Rules/Time_Management.md) | 時間単位（メインプロセス/カット/シーン/アクト）・使用回数リセット・持続失効 |
| [Miracle_Rules.md](Game_Rules/Miracle_Rules.md) | 神業（構造・神業一覧・派生神業の参照対応） |
| [Miracle_Effects.md](Game_Rules/Miracle_Effects.md) | 神業の効果文（全文・神業アイテムの写し） |
| [Miracle_Data_Setup.md](Game_Rules/Miracle_Data_Setup.md) | 神業の辞典データ設定指針（31 神業→用途タイプ・宣言の効果・他の神業として使う） |
| [Appearance_Check.md](Game_Rules/Appearance_Check.md) | 登場判定（タイミング・使用技能・エリア別目標値・チーム免除・ゴースト） |
| [Purchase_and_Modification.md](Game_Rules/Purchase_and_Modification.md) | 購入判定・改造判定（信用・購入値・改造技能×製作技能・分類別改造項目） |
| [Bad_Status.md](Game_Rules/Bad_Status.md) | バッドステータス（状態異常の効果・回復・重複・強度。AE 設計の前提） |

### Game_Mechanics — ゲームロジック実装

| ファイル | 内容 |
|---|---|
| [Card_Operations.md](Game_Mechanics/Card_Operations.md) | 山札・手札・切り札・ニューロ操作 |
| [Experience_Points.md](Game_Mechanics/Experience_Points.md) | EXP 計算・同期・User 移行 |
| [Usage_System.md](Game_Mechanics/Usage_System.md) | usage テンプレート (判定基盤) |
| [Check_System.md](Game_Mechanics/Check_System.md) | 判定システム実装設計（UIフロー・データ構造） |
| [Active_Effects.md](Game_Mechanics/Active_Effects.md) | AE 適用モデル（派生値・モードA/B・棚卸し） |
| [Formula_Reference.md](Game_Mechanics/Formula_Reference.md) | 式の公開参照キー（`@abilities`／`@skill`／`@outfit`／`@item`／`@parent`／`@achievement`／`@diff`／`@card`） |
| [Focus_System_Mechanics.md](Game_Mechanics/Focus_System_Mechanics.md) | FS判定の実装設計（設定ページ・正本＝ワールド設定・パネル・進行修正・判定要求プリセット） |

### Issues — 既知課題

| ファイル | 内容 |
|---|---|
| [Active_Issues.md](Issues/Active_Issues.md) | 未解消の既知課題 |
| [Unexpressible_Dictionary_Effects.md](Issues/Unexpressible_Dictionary_Effects.md) | 辞典の効果のうち、今の仕組みで表せないもの |

## 関連

- 開発方針・ロードマップ → `../02_System/`
