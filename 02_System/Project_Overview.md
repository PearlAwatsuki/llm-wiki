# プロジェクト概要

## 名称

**トーキョーN◎VA THE AXLERATION (TNX)** — Foundry VTT システム (`tokyo-nova-axleration`)

## ゲーム特性 (実装に影響)

| 特性 | 実装への影響 |
|---|---|
| カード判定 | Cards API 中心。Roll 未使用 |
| シーン制 | 1アクト = シーンの連なり。シーン管理・盤面はセッション進行の機能 |
| 神業 | 強力なルール書き換え。AE と全システムの上に作る |
| プレイヤー EXP | cast ではなく User に帰属（User flag） |

## 運用方針

- **完走志向**: Foundry 公式パッケージへの登録はしない（Foundry の規約で、AI を使ったコンテンツは原則受け付けられないため）
- **堅く作る**: 技術的負債を避ける

## 著作権・ライセンス

| 項目 | 内容 |
|---|---|
| コード | MIT |
| Foundry | Foundry VTT Limited License Agreement |
| TNX 原作 | 鈴吹太郎 / F.E.A.R. / KADOKAWA の著作物 (二次創作) |
| ルールテキスト | リポジトリに同梱しない。GM 手入力前提 |
| コード内データ | enum 等の構造的最小限のみ可 |

デザイン: 公式アートの模倣は禁止。一般的なサイバーパンク表現に留める。

## 現状

| 項目 | 正本 |
|---|---|
| 版・対応する Foundry の版 | `system.json` |
| 型構成 | `scripts/data/`・system.json（数値は直書きしない） |
| 次の作業 | [Roadmap.md](Roadmap.md) |

## ドキュメント体系

```
llm-wiki/
  01_Wiki/      # FVTT 開発向け Wiki (正本)
  02_System/    # 本フォルダ — 全体方針・運用 (正本)
```

## 関連

- [Development_Rules.md](Development_Rules.md)
- [Roadmap.md](Roadmap.md)
- Wiki 入口: [../01_Wiki/00_Index.md](../01_Wiki/00_Index.md)
