# カード操作

TNX の判定はすべて **Foundry Cards API** 経由。ダイスロール (`Roll`) は使わない。

## TnxActionHandler

`scripts/cards/tnx-action-handler.mjs`

| メソッド | 操作 | 処理概要 |
|---|---|---|
| `flipFromDeck()` | 山札からめくる | 山札→捨て札へ1枚を表向きで移動 + 通知（判定ではない。山札からの判定は判定ダイアログ経由） |
| `drawCard()` | ドロー | 山札→手札へ1枚 |
| `playCard()` | プレイ | 手札→捨て札 |
| `useTrump()` | 切り札使用 | 切り札置き場→シーン/RL捨て場 + チャット |
| `drawNeuroCard()` | ニューロドロー | ニューロデッキ→シーン置き場 + チャット |
| `passCardToUser()` | 受け渡し(D&D) | 手札→指定ユーザーの手札へ1枚（参加者パネルの行へのドロップから起動） |

## HUD の D&D 移動

HUD のカードは別エリアへのドラッグ&ドロップで移動できる。種類の異なる置き場へは対応する処理が無く移動しない。

| ドラッグ元 | ドロップ先 | 処理 |
|---|---|---|
| 山札 | 手札 | `drawCard()` |
| 山札 | 捨て札 | `flipFromDeck()` |
| 手札のカード | 捨て札 | `playCard()` |
| 手札のカード | 参加者パネルの行 | `passCardToUser()`（そのユーザーへ渡す） |
| 捨て札（一番上） | 山札 | `returnTopDiscardToDeck()`（**RL のみ**＝右クリックメニューと同権限） |
| 捨て札（一番上） | 手札 | `takeFromDiscard()` |
| ニューロデッキ | シーン置き場 | `drawNeuroCard()` |
| 切り札 | シーン置き場 | `useTrump()`（PL のみ） |

手札→山札の D&D は対応しない。対応するゲーム操作がどこにも無く、新しく設けるにはルール上の判断が要る。

## 手札の受け渡し

- 導線は2つ: 手札右クリック**「指定枚数を渡す」**（カード選択→相手選択）と、**参加者パネルの行へのカード D&D**（1枚・相手固定）。
- 手札の ownership は**本人+GM のみ OWNER**（`TnxCardSetupApp._makeOwnership`）のため、PL は他ユーザーの手札にカードを作成できない。相手の手札を所有していない場合は **`passHandCard` ソケットで activeGM が移動を代行**する（要求者の手札=移動元であることを検証）。移動の実体は `TnxActionHandler._passHandCards` で、D&D と「指定枚数を渡す」が共用する。

## デッキの前提状態

**アクトを開始する時点で、ニューロデッキはリセット済み（全カードが山に戻っている）であることが前提**。一部だけドローされた状態は卓の運用としては起こらない。

- リセットは RL が HUD のニューロデッキを右クリック →**「リセットする」**（`recall()`＝全カードを山札へ回収）で行う。山札（判定用のカード）側にも同じ操作がある。
- この前提の実装上の含意: アクト開始の**切り札の自動配布**（`_dealTrumpsForCasts`）は、キースタイルに対応するカードが山にあることを当てにしてよい。ドロー済みのカードを `pass` しようとするとコアが例外を投げるが、**それは前提が崩れた状態であり、ガードを設けるべき欠陥ではない**。
- 同様に、シーンカードはニューロデッキから引かれてシーンカード置き場に溜まる。アクト終了はこれを自動回収しない（回収は上記の RL 操作）。

## カード置き場 (Piles)

**`TnxCardSetupApp`**（ゲーム設定メニュー。`scripts/app/tnx-card-setup-app.mjs`）で Cards ドキュメントを設定する:

- 山札 (deck), 捨て札 (discard)
- 手札 (hand), 切り札 (trump) — **ユーザーごとに User flag で保持**
- ニューロデッキ, シーンカード置き場, RL 用切り札捨て場 (`gmTrumpDiscardId`)

`TnxActionHandler` の `getActiveDeck()` / `getActiveDiscardPile()` / `getActiveNeuroDeck()` / `getActiveScenePile()` 等が現在の置き場を解決する。

## カード生成

`scripts/cards/` 以下。

| 種類 | モジュール | 枚数 |
|---|---|---|
| 標準トランプ | `tnx-playing-cards.mjs` | 52×N + ジョーカー2 |
| ニューロ | `tnx-neuro-cards.mjs` | 31 (value: -18〜21) |
| アクセス | `tnx-access-cards.mjs` | 8 (シーン, 切り札, YES/NO 等) |

## フック連動

- `preCreateCard`: 切り札置き場上限 1枚
- `createCard` / `deleteCard`: `game.tnx.refreshSheets()` で UI 更新

## 手札上限

手札上限の権威は **User flag**（`handMaxSize`、既定 4）。実効上限は `resolveEffectiveHandMaxSize(user)`（`scripts/core/user-flag-schema.mjs`）が **①既定 ②User flag の明示設定 ③所有 cast の AE 合算（`cast.system.handMaxSizeMod`）** を 0clamp で解決する。

`handMaxSizeMod` は cast の AE の着地点。User は DataModel/AE を持てないため、所有 cast の AE から合流する。

**ゲスト → RL（GM ユーザー）への合算**: RL の手札上限はゲストの使用するスタイル技能でも修正されうる。guest も `handMaxSizeMod` を持ち、**GM ユーザーの実効上限にはワールド内全ゲストの修正（有効な AE 由来）を合算**する。ゲストは全員 RL の持ち物のため ownerUserId 相当の絞り込みは行わない。**手札上限修正は基本的に効果時間「メインプロセス中」なので重複の懸念は実質ない**。登場の概念を導入すれば「登場中のゲストのみ」へ絞り込みを差し替えられる。

## 所有モデル

手札・切り札の所有は **User flag**（`handPileId` / `trumpCardPileId`）で持つ。HUD は `game.user` の flag から手札置き場を取得する。配布・受け渡しは User 単位（`TnxCardSetupApp` / `dealTrumpFromNeuroDeck` / `passCardToUser` 等）。

## チャット

カード操作の通知は `ChatMessage.create()` で HTML を直接投稿する。

シーンカードのテンプレート: `templates/chat/scene-card.hbs`

## 判定ロジックとの関係

本ドキュメントは**物理的なカード移動**を扱う。達成値計算・技能判定ロジックは [Check_System.md](Check_System.md)、判定のデータ基盤は [Usage_System.md](Usage_System.md)。
