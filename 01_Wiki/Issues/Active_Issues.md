# 未解消の既知課題

[Known_Issues_Detail.md](Known_Issues_Detail.md) から**現在有効**な項目のみ抽出。



（KI-040〜KI-042 は解消、KI-043 は前提の誤認により撤回、KI-044〜KI-056 は解消 → [Resolved_Issues.md](Resolved_Issues.md)）

**2026-09-11 時点でコード上未解消の KI はない。** KI-057〜KI-068 は修正と自動検証を完了、Foundry のブラウザでの実機確認は未実施（→ [Resolved_Issues.md](Resolved_Issues.md)）。

## 2026-11-24 再監査

| ID | 優先度 | 未解消事項 |
|---|---|---|
| KI-071 | 高 | GitHub Actions の請求ロックによりジョブが起動しない |

2026-11-27: KI-073〜076 は是正と検証を終え [Resolved_Issues.md](Resolved_Issues.md) へ移動（判定は Code）。KI-072 は残存事項だけに絞った。

2026-11-28: KI-072 も [Resolved_Issues.md](Resolved_Issues.md) へ移動。残していた「完全な同時操作での二重成立」はユーザー裁定で許容した挙動であり、不具合として残す理由が無かった（Code が記録上「解消扱いにしない」としていた判断の誤り・ユーザー指摘）。

根拠と受入条件は [課題詳細](Known_Issues_Detail.md)。検証結果は [CI・ルール再監査](../../02_System/CI_and_Rules_Audit_2026-11-24.md)。

## 軽微な残存 (機能的支障なし)

- Font Awesome 5/6 混在 (v13 実機未確認)

## 更新ルール

新規発見時は本ファイルに KI-NNN として起票し、[Known_Issues_Detail.md](Known_Issues_Detail.md) に詳細を追記する。解消・分割済みは [Resolved_Issues.md](Resolved_Issues.md) へ移動する（KI の正本は Issues 一箇所のみ。他所での重複管理は廃止）。


2026-11-21: KI-069・KI-070は修正と自動検証を完了し、[Resolved_Issues.md](Resolved_Issues.md)へ移動。

2026-11-24 追記: KI-072〜075 は中断後の追加修正と模擬テストを実施したが、全受入条件は未確認のため未解消のまま。詳細は [継続作業の暫定検証](../../02_System/Resource_Consistency_Recovery_2026-11-24.md)。

2026-11-25 追記: 操作契約の導入を開始し、ダメージ・派生ドローの誤完了と不正な状態遷移を補強。KI-072〜075は未解消、旧KI-076案は未適用。詳細は [操作契約の導入](../../02_System/Resource_Consistency_Contract_2026-11-25.md)。

2026-11-27 追記: 独立監査により全面計画を撤回し、縮小した是正計画を確定（RL 不在でも報酬点・用途コストを使える形にする＝ユーザー裁定）。KI-072〜075 は未解消のまま。手順・終了条件・裁定待ちは [資源整合性の是正計画](../../02_System/Resource_Consistency_Plan_2026-11-27.md)。

2026-11-27 追記（同日実施）: 是正を実装し、自動検証と隔離実機の10項目で期待どおりの動作を確認。KI-073・074・076 は解消候補、KI-072 は同時操作の残存、KI-075 は再開ボタンが裁定待ち。**解消扱い（Resolved への移動）はユーザーの確認後**。詳細は [是正計画](../../02_System/Resource_Consistency_Plan_2026-11-27.md)。
