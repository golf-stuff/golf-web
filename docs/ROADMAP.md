# ROADMAP

オーナーが方向性を決める唯一の場所です。Claudeは「Ready」の上から順に着手し、1項目＝1PRで提出します。
「要決定」「Ideas」には着手しません。

## ゴール
ゴルフスコア入力から分析までの一連の流れができるアプリを開発する。

## 方針（オーナー決定済み）
- データは別リポジトリ **golf-db** に接続する。
- スコア入力のマスタ情報（ゴルフ場・レイアウト等）も golf-db が管理する。マスタの元データは **golf-course-scraper**（GDO・楽天GORA・じゃらんゴルフをスクレイピング → 名寄せ・マージ → GCS上のIcebergテーブル）で作る。
- iPhone化は **A: PWA**（ホーム画面に追加。App Storeはスコープ外）。
- 分析は **AI agent**。**スコアが更新されるたびにラウンド分析を実行**する。分析観点は **golf-score-analytics** を参照する。
- **Supabase は止めない**（凍結された現状を復旧して継続利用する）。

## 関連リポジトリ（調査結果）
| リポジトリ | 実体 |
|---|---|
| golf-db | **BigQuery + dbt**。入力は Google Sheets（GDO＋スコアカード）と Trackman。dbtは Cloud Run + Scheduler で毎日実行。分析用は `datamart`（`play_score` ホール単位 / `round_summary` / `half_summary` 等）。Postgres ではない |
| golf-score-analytics | 分析ナレッジ。`knowledge/analysis-perspectives/`（ビッグナンバー・GIR・パー別・前後半・季節）、`report-format/`（固定4セクション＋比較カタログ）、`bigquery/`（スキーマ・クエリ雛形）。エージェント用SA `golf-analytics-reader` は `datamart` のみ閲覧可 |
| golf-course-scraper | GDO/楽天GORA/じゃらんを日次想定でスクレイピング（GitHub Actions cron）→ validate → GCS上のApache Iceberg。**private**（規約上グレーのため非公開）。golf-web とは Iceberg を介して疎結合、という設計。BigQuery(golf-db)からのIceberg参照は未実装（同repoの計画で「先取りしない」と明記） |
| golf-web | Next.js + Prisma + **Supabase(Postgres)**。スコア入力・GDOインポートの書き込み先は現状Supabase |

## 要決定（オーナーの判断待ち。Claudeは着手しない）
1. **データフロー**: golf-web で入力したスコアを、どうやって golf-db(BigQuery) に載せるか。
   現状 golf-db の入力は Google Sheets のみで、golf-web(Supabase) とは接続がない。
   - 案1: golf-web → Google Sheets に追記 → 既存dbtパイプライン（golf-db側は無改修）
   - 案2: Supabase → BigQuery に同期（golf-db に新規取り込みを追加）
   - 案3: golf-web が BigQuery に直接書き込み
2. **マスタの取り込み経路**（マスタ生成元はscraperで確定。残りは参照側）: scraper の設計は「golf-web が Iceberg を読み Supabase に Upsert」だが、「マスタは golf-db 管理」の方針と食い違う。
   - 案a: golf-db(BigQuery) が Iceberg を外部テーブルで参照 → golf-web は BigQuery のマスタを読む（またはSupabaseへ同期）
   - 案b: 当初設計どおり golf-web が Iceberg を直接読み Supabase に Upsert（golf-db は関与しない）
   入力画面でのゴルフ場選択は低レイテンシが欲しいため、Supabaseにキャッシュ（同期）する形が現実的。
3. **分析エージェントの実行基盤**: 更新トリガーの検知方法（Webhook / DB変更 / dbt完了後）と、実行場所（Cloud Run / GitHub Actions / Vercel）。BigQuery読み取りは `datamart` のみ（既存SA）で足りるか。
4. **分析結果の置き場**: golf-web内に表示（PWA上）／golf-score-analytics の `reports/` に保存／両方。
5. **認証**: Supabase Auth を継続でよいか（Supabase継続なら現状維持で可）。

## Ready（着手してよい）
- [ ] Supabase 復旧に必要な手順の整理（`docs/`）。復旧操作自体はオーナーが実施
- [ ] PWA化: manifest・アイコン・iOS向けmeta・standalone表示・モバイルでのスコア入力UI調整
- [ ] 既存ロジック（GDOパーサー、指標計算、ダッシュボード集計）の単体テスト拡充
- [ ] golf-course-scraper の Iceberg 出力スキーマと、golf-web の `MstGolfCourse` 等の項目対応表を `docs/` に作成（コード変更なし）
- [ ] golf-db の `play_score` / `round_summary` 定義と golf-web の Prisma スキーマの項目対応表を `docs/` に作成（コード変更なし）

## Ideas
-

## Done
- GDOインポート（9H/18H・上書き）、ダッシュボード、本番デプロイ自動化、PR用CI

