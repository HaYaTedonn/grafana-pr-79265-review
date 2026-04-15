# grafana/grafana#79265 レビュー課題提出物

選考課題として、grafana/grafana の以下PRをレビューした成果物です。

- 対象PR: [grafana/grafana#79265 — Anonymous: Add configurable device limit](https://github.com/grafana/grafana/pull/79265)
- レビュー日: 2026-04-15

## 提出物

| ファイル | 内容 |
|---|---|
| [`grafana_pr_79265_review.md`](./grafana_pr_79265_review.md) | レビュー本体（GitHub上で整形表示されます） |
| [`grafana_pr_79265_review.pdf`](./grafana_pr_79265_review.pdf) | 同内容のPDF版（オフライン閲覧用） |

## 要約

- **判断**: 現状のままでは **マージ非推奨**。`No.1 / No.2 / No.3` を最低限修正の上、再レビュー。
- **主要な指摘**:
  1. `CreateOrUpdateDevice()` の **TOCTOU レース** で device_limit を超過し得る
  2. `updateDevice()` の `rowsAffected == 0` 誤分類により正当な再訪まで拒否される
  3. 認証同期化 + 「拒否を localCache に保持しない」設計で上限到達時にむしろ DB 負荷が増える

詳細・修正コード例・テスト追加案は本体の Markdown を参照してください。

## レビュー手順

1. `gh pr diff 79265 -R grafana/grafana` で全diffをローカル取得
2. 変更ファイル単位で読解し、観点（並列性 / トランザクション境界 / cache 整合 / エラー意味付け / DI / テスト網羅 / 性能 / 互換性）でチェック
3. AIツール（Claude Code / ChatGPT）に観点出し・裏取りを依頼。AI出力は必ず diff 上の根拠と突き合わせて採否を判断
4. 「自分で気づいた問題」と「AIに指摘させた問題」を明示区分して記載

使用ツールの詳細・なぜそれを選んだかは本体ドキュメントの §3 に記載。
