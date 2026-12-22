# 開発ルール

## 命名規約

| 対象 | 規則 | 例 |
|---|---|---|
| ファイル | kebab-case | `tnx-cast-sheet.mjs` |
| クラス | PascalCase | `TokyoNovaCastSheet` |
| DataModel | プレフィックスなし | `CastDataModel` |
| パッケージID・flag | system.json 踏襲 | — |

## 実装方針

1. **1 コミット = 1 機能** — 複数のバグ修正を混ぜない
2. **ゲームルールの解釈は推測で実装しない** — 不明な点はユーザーに確かめる
3. **新しい機能にはテストを付ける**（`tests/`）

## やってはいけないこと

| 禁止事項 | 理由 |
|---|---|
| ルールテキスト・ゲームデータの埋め込み | 著作権 |
| 動作確認なしの大規模移行 | 品質 |

## 設計指針

### usage ベースの判定

D&D 5e の考え方を踏襲する。Item の usage（actions[]）が判定・効果のデータ基盤。
「用途を起動する」共通インタフェースを上位に置く。

### 非表示になる項目は初期値へ戻す

システム全体の方針で、例外はない。値やフラグを切り替えて非表示になったパラメータは、保存時に初期値へ戻す。

- **形**: シートごとに `scripts/rules/*-hidden-fields.mjs` の表を持つ。変更後の状態を受けて
  `[{path, value?}]`(system からの相対パス)を返す。value が無い項目はスキーマの初期値へ戻し、
  その型に無い項目は飛ばす。行の配列は、行の中を戻した配列を value として返す。
- **適用**: 書き込みはすべてシートの `_update` を通し(シナリオシートは `_setFlag`)、
  `core/hidden-resets.mjs` の `withHiddenResets` で戻す値を足す。フォームの送信も同じ経路。
- **表示条件の正本はテンプレート**。表はその写しなので、`{{#if}}` を変えたら表も合わせる。
- 表: usage / outfit / skill(一般・スタイル) / miracle / actor(トループ・影武者の宿主) /
  scenario(ハンドアウト・シーン・ダメージ付与の行)。ほかに部位スロットのプリセット、
  FS 編集、RL ダメージ付与は送信処理の中で戻す。
- 表の外で戻しているもの: 付与AEの宛先(`normalizeEffectKindData`)、外した状態の効果値
  (`preUpdateActiveEffect`)、シーン登場ダイアログ(舞台を選ぶと住宅の値を使う)。
- **まだ扱っていないもの**: 型が固定で出ない項目(用途の型ごとの欄・住宅施設の危険値など)と、
  隠れた埋め込みアイテム(分身を外したトループのエキストラのスタイル等)。
- 合成元が辞典にしか無いコンバイナーは中身を同期で引けないので、合成元が欠けたときだけ戻す。

## 開発コマンド

```bash
npm install          # 依存インストール
npm test             # Vitest (1回)
npm run test:watch   # ウォッチモード
npm run lint         # ESLint
npm run lint:fix     # 自動修正
```


## コミット規約

[Conventional Commits](https://www.conventionalcommits.org/ja/) — description は日本語。

```
feat: 新機能
fix: バグ修正
docs: ドキュメント
chore: ビルド・設定
refactor: リファクタ
test: テスト
```
