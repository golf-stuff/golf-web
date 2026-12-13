# ROADMAP（TO-BE）

現状の全体像は [OVERVIEW.md](./OVERVIEW.md)（AS-IS）。この文書は「今後どうしたいか」と未決事項。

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
1. **データフロー（Icebergを共通基盤にする案。要承認）**
   ```
   golf-course-scraper ─→ [Iceberg: マスタ]  ─→ golf-web が読む（Supabaseへ Upsert）※決定済み(案b)
                                              └→ golf-db(BigQuery) も外部テーブルで参照 ※決定済み
   golf-web(Supabase: スコア入力) ─→ 定期エクスポート ─→ [Iceberg: スコア] ─→ BigQuery外部テーブル ─→ dbt datamart ─→ AI分析
   ```
   - アプリDB本体（入力・更新）は OLTP のため Supabase(Postgres) のまま。IcebergはOLTPに不向き（小さな更新・即時整合性・低レイテンシが苦手）。
   - 「アプリDBもIcebergから参照できる」は、**Supabase → Iceberg への一方向エクスポート**で実現する。golf-db は Google Sheets 経由をやめ、Iceberg を唯一の入口にできる。
   - 要確認: BigQuery の Iceberg 外部テーブルは特定の metadata.json を指すため、更新のたびに参照先の差し替えが必要になり得る。scraper は「常時稼働カタログを使わない」方針なので、この差し替えの自動化方法（書き込み側が最新metadataを通知／BigQuery側で更新）が論点。
   - 旧案（Google Sheets追記・BigQuery直接書き込み）は不採用候補。
2. **マスタの取り込み経路**: **決定済み（案b）** golf-web が Iceberg を読み Supabase に Upsert。加えて golf-db(BigQuery) からも同じ Iceberg を参照できるようにする。
3. **分析エージェントの実行基盤**: 更新トリガーの検知方法（Webhook / DB変更 / dbt完了後）と、実行場所（Cloud Run / GitHub Actions / Vercel）。BigQuery読み取りは `datamart` のみ（既存SA）で足りるか。
4. **分析結果の置き場**: golf-web内に表示（PWA上）／golf-score-analytics の `reports/` に保存／両方。
5. **認証**: Supabase Auth を継続でよいか（Supabase継続なら現状維持で可）。

## Ready（着手してよい）
- [ ] golf-course-scraper の Iceberg 出力の読み取り検証（read-onlyの調査スクリプトと結果を `docs/` に。書き込みや本番認証は使わない）
- [ ] 調査: BigQuery の Iceberg 外部テーブル（BigLake）で、カタログ無し・更新追随ができる構成案を `docs/` に比較整理（無料枠・コスト含む）
- [ ] Supabase 復旧に必要な手順の整理（`docs/`）。復旧操作自体はオーナーが実施
- [ ] PWA化: manifest・アイコン・iOS向けmeta・standalone表示・モバイルでのスコア入力UI調整
- [ ] 既存ロジック（GDOパーサー、指標計算、ダッシュボード集計）の単体テスト拡充
- [ ] golf-course-scraper の Iceberg 出力スキーマと、golf-web の `MstGolfCourse` 等の項目対応表を `docs/` に作成（コード変更なし）
- [ ] golf-db の `play_score` / `round_summary` 定義と golf-web の Prisma スキーマの項目対応表を `docs/` に作成（コード変更なし）

## Ideas
-

## Done
- GDOインポート（9H/18H・上書き）、ダッシュボード、本番デプロイ自動化、PR用CI

