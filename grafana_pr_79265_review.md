# Grafana PR #79265 レビュー

- 対象: [grafana/grafana#79265 — Anonymous: Add configurable device limit](https://github.com/grafana/grafana/pull/79265)
- レビュー日: 2026-04-15
- レビュー方法: `gh pr diff 79265 -R grafana/grafana` で全diffを取得し、変更ファイル単位で読解。AIツールに観点出しと裏取りを依頼しつつ、最終判断は実diffで検証。

---

## 結論（先出し）

**現状のままではマージ非推奨。** 以下の修正後であればマージ可。

最大の懸念は次の3点。

1. `CreateOrUpdateDevice()` の **TOCTOU レース** により、device_limit を超過した insert が起こり得る
2. `updateDevice()` の `rowsAffected == 0` を `ErrDeviceLimitReached` として返しており、**意味的に正しくないケース**（期限外の既存デバイス等）も「上限到達」として扱われる
3. 認証パスを **同期化したのは仕様上妥当**だが、「拒否結果を localCache に保存しない」設計と組み合わさり、上限到達後にむしろ DB 負荷が増える

---

## 1. 問題点の一覧

| No | 箇所 | 内容 | 重大度 | 区分 |
|---|---|---|---|---|
| 1 | `anonstore/database.go` `CreateOrUpdateDevice` | COUNT → INSERT が別クエリで TOCTOU。並列リクエストで limit を超過可能 | High | 自分 |
| 2 | `anonstore/database.go` `updateDevice` | `rowsAffected == 0` を一律 `ErrDeviceLimitReached` で返す。期限外/別ノードで削除済 等の場合も「上限到達」と誤分類 | High | 自分 |
| 3 | `anonimpl/impl.go` `TagDevice` + `client.go` | `Authenticate` を同期化したが、localCache が「拒否結果」を保持しない。上限到達後に同一/連続リクエストが毎回 DB の COUNT + UPDATE を発行し、想定と逆方向の負荷増になる | High | AI |
| 4 | `anonimpl/client.go` `Authenticate` | `ErrDeviceLimitReached` を生のまま返却。`errutil.Unauthorized(...).WithPublicMessage(...)` 等への変換が無く、UI/HTTP ステータス意味付けが弱い | Medium | AI |
| 5 | `anonstore/database.go` | `CreateOrUpdateDevice` 内 COUNT は `time.Now()` 基準だが、`updateDevice` の BETWEEN は `device.UpdatedAt` 基準。基準時刻が一貫していない | Low | 自分 |
| 6 | `anonimpl/impl.go` `ProvideAnonymousDeviceService` | 引数が `anonstore.AnonStore` から `db.DB` へ後退し、内部で具象 `ProvideAnonDBStore` を生成。テスト・差し替え容易性が下がる | Low | 自分 |
| 7 | `database.go` / `api/api.go` | `anonymousDeviceExpiration = 30 * 24 * time.Hour` が両方に重複定義 | Low | 自分 |
| 8 | テスト全般 (`database_test.go`, `impl_test.go`) | 1台limitの順次ケースのみ。**並列・cache越え・期限外update** のテストが無い | Medium | 自分 |
| 9 | `frontend_settings.go` / `config.ts` | Goは `int64`（未設定時 0）/ TS は `number \| undefined`。フロント側で `> 0` 判定が必要だが型情報からは読めない | Low | AI |

---

## 2. 各問題点の詳細と修正提案

### No.1 [High] `CreateOrUpdateDevice` の TOCTOU

#### 該当 diff
```go
// pkg/services/anonymous/anonimpl/anonstore/database.go
if s.deviceLimit > 0 {
    count, err := s.CountDevices(ctx, ...)
    if err != nil { return err }
    if count >= s.deviceLimit {
        return s.updateDevice(ctx, device)
    }
}
// ↓ ここで insert / upsert
```

#### 問題
COUNT と INSERT が **別クエリ・別 DB セッション**。limit=10 で count=9 を同時に2リクエストが読むと、両者とも insert に進み count=11 に到達する。仕様（「上限に達したら新規 anonymous device を拒否する」）を破る。

#### 修正提案
最低限、両クエリを単一トランザクションに包む。理想的には DB 側で原子的に判定する。

```go
return s.sqlStore.WithTransactionalDbSession(ctx, func(sess *sqlstore.DBSession) error {
    if s.deviceLimit > 0 {
        var count int64
        if _, err := sess.SQL(
            "SELECT COUNT(*) FROM anon_device WHERE updated_at BETWEEN ? AND ?",
            from, to,
        ).Get(&count); err != nil { return err }

        if count >= s.deviceLimit {
            return s.updateDeviceInSession(sess, device)
        }
    }
    return s.insertOrUpsertInSession(sess, device)
})
```

`SELECT ... FOR UPDATE` は SQLite で動かないため、Grafana がサポートする3DBで動く形（トランザクション内 COUNT + INSERT、または UPSERT + 件数チェック後 ROLLBACK）にする必要がある。

---

### No.2 [High] `updateDevice` の `rowsAffected == 0` 誤分類

#### 該当 diff
```go
const query = `UPDATE anon_device SET ...
WHERE device_id = ? AND updated_at BETWEEN ? AND ?`
...
if rowsAffected == 0 {
    return ErrDeviceLimitReached
}
```

#### 問題
`rowsAffected == 0` は次のいずれでも起こる:
1. 上限到達後の **本当に新規の device**（=拒否したい正当ケース）
2. **既存だが** `updated_at` が 30日 + 1分 のウィンドウ外（=長期未訪問の再訪。本来は新規扱いで insert したい）
3. 並列処理・別ノードでの delete 等で device 行が消えた
4. 別ノードが limit 緩和（cfg 変更）後に DB 内 device を整理した直後

これらすべてが「上限到達」として認証拒否される。**仕様と合わない**。実際に follow-up PR #94218 でも本論点が周辺修正対象になっている。

#### 修正提案
分岐を分ける:
```go
if rowsAffected == 0 {
    // device が「ウィンドウ内に存在」しない
    // → 上限超過なのか、単に新規/期限切れなのかを別クエリで確定
    exists, err := s.deviceExists(ctx, device.DeviceID)
    if err != nil { return err }
    if !exists {
        return ErrDeviceLimitReached  // 上限到達かつ新規
    }
    return nil // 期限切れ等は黙って通すか、insert に切替
}
```

---

### No.3 [High] 認証同期化と「拒否を覚えない localCache」の組み合わせ

#### 該当箇所
- `client.go`: 旧実装の `go func(){ ... TagDevice ... }()` を削除し、`Authenticate` 内で同期呼び出しに変更
- `impl.go` `TagDevice`: 成功パスでのみ localCache（29min TTL）にキーを置き、失敗（=拒否）は cache しない

#### 問題
同期化自体は「上限到達時にリクエストを拒否する」ために必要な変更で妥当。問題は **拒否結果がキャッシュされないこと** との組み合わせ。

- 上限到達後、同一/連続リクエストは localCache に乗っていないので毎回 DB へ
- DB 側では `CountDevices` + `updateDevice` が同期実行される
- 結果として「上限超えてる時ほど DB 負荷が増える」逆方向の挙動
- 攻撃者から見れば device_id を都度変えるだけで COUNT を回せる

#### 修正提案
拒否結果も短い TTL で cache する。

```go
if v, ok := a.localCache.Get(key); ok {
    if allowed, _ := v.(bool); !allowed {
        return anonstore.ErrDeviceLimitReached
    }
    return nil
}
err := a.anonStore.CreateOrUpdateDevice(ctx, device)
switch {
case errors.Is(err, anonstore.ErrDeviceLimitReached):
    a.localCache.Set(key, false, 30*time.Second) // denied を短時間保持
case err == nil:
    a.localCache.SetDefault(key, true)
}
return err
```

加えて、本当に重い場合は「上限チェックは軽量な count キャッシュで同期判定し、insert 自体は非同期」という分離も検討余地あり。

---

### No.4 [Medium] 認証エラーへの変換不足

#### 該当 diff
```go
if errors.Is(err, anonstore.ErrDeviceLimitReached) {
    return nil, err
}
```

#### 問題
`ErrDeviceLimitReached` をそのまま返すと、authn 層がこれを Unauthorized にマップする保証がない。HTTP ステータス・公開メッセージ・ログレベルが曖昧になり、UI 側で「Failed to load」「空白ページ」など不親切な挙動になりやすい。

#### 修正提案
```go
if errors.Is(err, anonstore.ErrDeviceLimitReached) {
    return nil, errutil.Unauthorized(
        "anonymous.device-limit-reached",
        errutil.WithPublicMessage("Anonymous device limit reached. Contact administrator."),
    ).Errorf("limit reached for anonymous devices: %w", err)
}
```

---

### No.5 [Low] BETWEEN の基準時刻が一貫していない

`CreateOrUpdateDevice` の COUNT 側は `time.Now()` 基準、`updateDevice` の BETWEEN は `device.UpdatedAt` 基準。実害は通常無いが、テストや時計差で挙動がブレる温床。基準を `time.Now().UTC()` で統一すべき。

---

### No.6 [Low] DI の後退

```go
// 旧
ProvideAnonymousDeviceService(..., anonStore anonstore.AnonStore, cfg, ...)
// 新
ProvideAnonymousDeviceService(..., sqlStore db.DB, cfg, ...)
//   内部で anonstore.ProvideAnonDBStore(sqlStore, cfg.AnonymousDeviceLimit)
```
- store のモック差し替えが不能になり、`impl_test.go` 側も具象 DB に依存させる方向に書き換わっている
- wiring 層で `ProvideAnonDBStore` を呼び、Service には `AnonStore` を渡すべき

---

### No.7 [Low] 定数重複

`anonymousDeviceExpiration = 30 * 24 * time.Hour` が `anonstore/database.go` と `anonimpl/api/api.go` の双方に存在。共通パッケージへ移動。

---

### No.8 [Medium] テスト不足

追加された `TestIntegrationBeyondDeviceLimit` は順次 2 リクエスト・limit=1 のみ。以下が未カバー:
- 並列 N リクエストで limit を厳守できるか（No.1の回帰防止）
- 上限到達後の **既存 device** の再 tag が成功するか
- localCache に乗った後でも上限到達状態に追従するか（No.5）
- `updated_at` ウィンドウ外の既存 device の挙動（No.3）

#### 修正提案（Goテスト例）
```go
func TestIntegrationDeviceLimit_Concurrent(t *testing.T) {
    store := db.InitTestDB(t)
    s := ProvideAnonDBStore(store, 5)
    var wg sync.WaitGroup
    for i := 0; i < 50; i++ {
        wg.Add(1)
        go func(i int) {
            defer wg.Done()
            _ = s.CreateOrUpdateDevice(ctx, &Device{
                DeviceID: fmt.Sprintf("d-%d", i), UpdatedAt: time.Now(),
            })
        }(i)
    }
    wg.Wait()
    n, _ := s.CountDevices(ctx, time.Now().Add(-time.Hour), time.Now().Add(time.Minute))
    require.LessOrEqual(t, n, int64(5))
}
```

---

### No.9 [Low] 型のミスマッチ（Go int64 ↔ TS `number | undefined`）

`AnonymousDeviceLimit int64` は JSON で常に number として出力（未設定時は 0）。一方 TS は `number | undefined`。フロント側で `0` を「未設定」と判定する必要があり、型情報からは読めない。`omitempty` を付けるか、`*int64` にして `null` をフロントで明示判定すべき。

---

## 3. 使用したAIツールと採用理由

| ツール | 用途 | 採用理由 |
|---|---|---|
| Claude Code (Opus 4.6) | diff 全文を読み、Go コードの制御フロー（COUNT→分岐→insert/update、cache 短絡）と認証フローの同期/非同期変化を逐行で検証 | ローカルファイル・diff・コマンド実行を一貫して扱え、`gh pr diff` 出力をそのまま読み込んで根拠提示までやらせやすい |
| ChatGPT | レビュー観点（並列性 / 認証エラー / cache / テスト不足 / 仕様妥当性）の網羅性チェックと、後続PR #94218 / issue #93755 の存在確認 | 仕様面のラフな当たりをつけるのに速い。一方コードの細部の正確性は別途検証が必要 |
| `gh` CLI | PR diff の取得 (`gh pr diff 79265 -R grafana/grafana`) | AI に正しい入力を与えるため。AI が PR 内容を「想像」しないよう、必ず一次情報を渡す運用 |

---

## 4. 「自分で気づいた問題」と「AIに指摘させた問題」

### 自分で気づいた問題（diff 読解で発見）
- No.1 TOCTOU
- No.2 `rowsAffected == 0` の意味的誤分類
- No.5 `BETWEEN` の基準時刻不一致
- No.6 DI の後退
- No.7 定数重複
- No.8 並列・境界テスト不足

### AI に最初に指摘された問題
- No.3 認証同期化と「拒否を覚えない localCache」の組み合わせ（旧 goroutine 削除の影響を AI が拾い、自分で diff 検証）
- No.4 `errutil.Unauthorized` への変換不足
- No.9 Go `int64` と TS `number \| undefined` の型ミスマッチ

いずれも AI 指摘後に自分で diff を確認し、再現条件と修正方針を確定させた。

---

## 5. マージ判断とその理由

### 判断: **このままマージ非推奨。 No.1 / No.2 / No.3 を最低限修正の上、再レビュー。**

### 理由
- このPRの価値は「**上限に達したら新規 anonymous device を確実に拒否する**」こと
- しかし現状は:
  - **No.1** で並列時に上限を破れる
  - **No.2** で「上限超過ではない正当な再訪」まで拒否される
  - **No.3** で上限到達状態が **DB 負荷を増やす方向に作用**し、運用上の安全弁にならない
- これらは「実装の細部」ではなく **機能の中核仕様** に直接かかる
- **No.4 / No.8 / No.9** は中核ではないが、UX/再発防止の観点で同時に直しておく価値が高い

設定追加・配線・フロント連携といった足回りは妥当に書けており、**修正後であれば十分マージ可能**。

---

## 6. AI出力を安定させるための工夫（任意項目）

1. **一次情報を必ず渡す**: PR URL を投げるのではなく、`gh pr diff` の生 diff を文字列で渡す。AI に「PR本文や周辺PRから推測しない、与えた diff のみを根拠にせよ」と明示
2. **段階分割プロンプト**:
   - (a) 「この diff の意図を 1 段落で要約せよ」
   - (b) 「変更ファイルごとに、追加された分岐・状態・並列性・エラーパスを列挙せよ」
   - (c) 「上の列挙から、仕様（device_limit を厳守する）に反する経路を抽出せよ」
   - (d) 「各経路に High/Medium/Low を付け、根拠 diff の行を引用せよ」
3. **"根拠 diff 行の引用" を必須化**: 「コード引用が無い指摘は破棄」と先に宣言。ハルシネーションの抑制に最も効く
4. **観点リストを与える**: 並列性 / トランザクション境界 / cache 整合 / エラー意味付け / DI / テスト網羅 / 性能（同期化） / 互換性 をチェックリストとして毎回再投入
5. **二段階検証**: 別モデル/別セッションに「上のレビュー結果を批判せよ。誤りや弱い指摘を挙げよ」と投げ、残った指摘のみ採用
6. **温度を下げる / 構造化出力**: 表形式 JSON で出させ、後段で Markdown へ整形。自由文だと粒度がぶれる
