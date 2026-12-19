# リリース手順

[Semantic Versioning](https://semver.org/lang/ja/) に従う。

## バージョン同期箇所

| ファイル | フィールド |
|---|---|
| `package.json` | `"version"` |
| `system.json` | `"version"` |
| git | タグ `vX.Y.Z` |

## 進行ルール

| イベント | バージョン |
|---|---|
| 機能追加 | MINOR up (例: 0.1.0 → 0.2.0) |
| バグ修正のみ | PATCH up (例: 0.2.0 → 0.2.1) |
| 公開 | 1.0.0 |

## リリースチェックリスト

PATCH は 1〜5 のみ。

### 1. テスト・リント確認

```bash
npm test    # エラー 0
npm run lint  # エラー 0
```

### 2. CHANGELOG.md 更新

- `[Unreleased]` → `[X.Y.Z] - YYYY-MM-DD` に切り出し
- 新しい空 `[Unreleased]` セクションを追加

### 3. バージョン番号更新

`package.json`, `system.json` (README があれば同様)

**`system.json` の `download` はバージョンを含む URL である**。Foundry の
パッケージ規約では、download は「**そのマニフェストが指す版**の zip」を返さねばならない
（"A public URL that provides a zip archive of the module for the manifest version which points to it"）。
したがって版を上げるコミットでは `version` と一緒に `download` の `vX.Y.Z` も書き換える。
`manifest` は常に latest を指す固定 URL なので触らない。

| フィールド | 版ごとに書き換える | 内容 |
|---|---|---|
| `version` | ○ | `X.Y.Z` |
| `download` | ○ | `.../releases/download/vX.Y.Z/…zip`（**その版の**zip） |
| `manifest` | × | `.../releases/latest/download/system.json`（固定） |

### 3b. 起動中のワールドを壊す変更の申し送り

`system.json` の `styles` / `esmodules` / `packs` に**載っているファイル名を変える**（分割・改名・
削除）と、**起動中の Foundry は必ず一度壊れる**。サーバーはマニフェストを起動時に読んで保持する
ため、ブラウザの再読み込みでは直らず、消えたファイルに対して 404 の HTML が返り
「MIME type ('text/html') is not a supported stylesheet MIME type」などのエラーになる。

**この種の変更を行ったら、その場でユーザーに「Foundry サーバーの再起動が要る」と伝えること。**

### 4. コミット

```
chore: vX.Y.Z をリリース
```

### 5. git タグ

```bash
git tag vX.Y.Z
git push origin main --tags
```

### 6. GitHub Releases (MINOR 以上)

- タグ `vX.Y.Z`
- タイトル: `vX.Y.Z - <主な変更>`
- 本文: CHANGELOG 該当部分

### 7. wiki 更新

- [Roadmap.md](Roadmap.md) の「現在地」「次に控える作業」を更新

## 関連

- [Roadmap.md](Roadmap.md)
- [CHANGELOG.md](../../CHANGELOG.md)（リリースの履歴）
