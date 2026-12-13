# システム全体像（AS-IS）

オーナー向けの一元ドキュメント。**現在の実態**だけを書く。今後の方針は [ROADMAP.md](./ROADMAP.md)（TO-BE）。
最終確認日: 2026-12-13（各リポジトリの main/default ブランチを読んで作成。実機・本番の稼働確認はしていない）

> このリポジトリ(golf-web)は public のため、GCPプロジェクトID・サービスアカウント名・エンドポイントURL・スクレイピング対象の詳細は書かない。必要な場合は各 private リポジトリを参照。

## 1. リポジトリの役割

| リポジトリ | 一言で | 技術 | 公開 |
|---|---|---|---|
| **golf-web** | スコア入力・GDOインポート・ダッシュボードのWebアプリ | Next.js 16 / Prisma / Supabase(Postgres) / Vercel | public |
| **golf-db** | スコア分析用データ基盤（DWH） | BigQuery / dbt / Cloud Run / Cloud Scheduler / Google Sheets / Go・Python | private |
| **golf-score-analytics** | 分析ナレッジとレポート置き場（AI＋人で分析） | Markdown / BigQuery MCP | private |
| **golf-course-scraper** | ゴルフ場マスタの収集バッチ | Python / GitHub Actions / GCS + Apache Iceberg | private |

## 2. データフロー（現状）

```mermaid
flowchart LR
  subgraph web["golf-web（Vercel）"]
    UI["入力画面 / GDOコピペインポート"] --> SB[("Supabase Postgres<br/>※長期停止で凍結中")]
  end
  subgraph db["golf-db（GCP）"]
    GS["Google Sheets<br/>GDOスコア＋スコアカード"] --> BQsrc["BigQuery source"] --> DBT["dbt（Cloud Run）"] --> DM[("BigQuery datamart<br/>play_score / round_summary / half_summary 等")]
    TM["Trackman通知メール<br/>→ Apps Script → Sheets"] --> ING["trackman_ingest"] --> BQsrc
  end
  subgraph an["golf-score-analytics"]
    AG["Claude＋BigQuery MCP<br/>（手動実行）"] --> RP["レポート（reports/）"]
  end
  subgraph sc["golf-course-scraper"]
    SCR["スクレイピング<br/>GitHub Actions"] --> ICE[("GCS: Iceberg<br/>ゴルフ場マスタ")]
  end
  DM --> AG
  SB -. "接続なし" .- GS
  ICE -. "未接続（golf-web/golf-db とも未実装）" .- SB
```

**ポイント: golf-web と golf-db は現状つながっていない。** golf-web が書くのは Supabase、golf-db が読むのは Google Sheets。GDO由来のスコアが Sheets に入る手順は未確認（要確認）。

## 3. ジョブ一覧（時刻は JST）

| ジョブ | 場所 | 契機 | 内容 |
|---|---|---|---|
| ゴルフ場スクレイピング | golf-course-scraper / GitHub Actions | 毎日 02:00 ＋手動 | 3サイトから取得→名寄せ→検証→GCSのIcebergへ。検証失敗でWorkflowを失敗させメール通知 |
| Trackman取り込み | golf-db / Cloud Run Job | 毎日 08:00 | 通知メール由来のシート→BigQuery rawテーブル |
| dbt `score` | golf-db / Cloud Scheduler→Cloud Run | 毎日 09:00 | スコア系モデルを更新（datamart） |
| dbt `trackman` | 同上 | 毎日 09:30 | Trackman系モデルを更新（scoreと競合するためずらしている） |
| dbtデータ品質レポート | golf-db / GitHub Actions | 毎週月曜 09:00 | Elementaryレポート生成 |
| 本番デプロイ | golf-web / GitHub Actions | main への push | `prisma migrate deploy`→Vercel Deploy Hook |
| PR用CI | golf-web / GitHub Actions | PR | typecheck / test / build |
| ラウンド分析 | golf-score-analytics | **手動**（Claude起動） | datamart を読み、分析観点でレポート作成 |

## 4. 認証・権限（要点のみ）
- golf-web: Supabase Auth。`middleware.ts` で /login 以外ログイン必須。
- 分析エージェント用の BigQuery 権限は **`datamart` のみ閲覧可**（書き込み不可）。dbt実行用は別の強い権限で、分析には使わない。
- scraper の GCS 書き込みは write-only の鍵を GitHub Secrets 経由。

## 5. 既知のギャップ・未確認
- golf-web(Supabase) → golf-db の経路がない。
- scraper の Iceberg を golf-web / golf-db が読む処理は未実装。
- Supabase は凍結中（復旧はオーナー作業）。
- Sheets へスコアが入る運用手順（GDOからの転記方法）は未確認。
- 分析は手動。スコア更新を契機にした自動実行はない。
- golf-web に lint 環境がない（Next 16 で `next lint` 廃止）。
