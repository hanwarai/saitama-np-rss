# CLAUDE.md

埼玉新聞の記事を Atom フィードとして配信する GitHub Pages。

**このリポジトリは配信先の Pages だけを持つ。** フィードを生成するコード・テンプレート・テスト・依存はすべて [hanwarai/rss](https://github.com/hanwarai/rss) の `sites/saitama_np/` にある。購読 URL を変えずに生成側を 1 リポジトリへ集約するための構成。

出力 URL: `https://hanwarai.github.io/saitama-np-rss/feed.xml`

**単一フィード型。** 出力は `feed.xml` 1 本だけで、index.html も `feed.csv` も無い。配信の点検は index のリンク数ではなく `feed.xml` の `<entry>` 数で見る。

## ワークフロー

**`publish-from-monorepo.yaml`** — 配信。main への push、毎日 00:00 UTC の schedule、`workflow_dispatch` で起動する。

`hanwarai/rss` を checkout（自リポジトリは checkout しない）→ `uv run python -m sites.saitama_np` → `sites/saitama_np/feeds/` を Pages にデプロイ。

- `hanwarai/rss` は public なので既定の `GITHUB_TOKEN` で checkout できる。**PAT は不要**
- 読む `resolve-uv-version.sh` も rss 側。checkout でワークスペースが rss の内容に置き換わるため
- **seed しない。** 記事 0 件なら `RuntimeError` で run ごと落ち、`upload-pages-artifact` に到達しないので前回のデプロイが残る
- scheduled run の失敗は `notify-failure` が `ci-failure` ラベルの Issue に起票する
- User-Agent はブラウザを装わず `saitama-np-rss` を名乗る。中の URL は `github.com/hanwarai/saitama-np-rss`

**`ci.yaml`** — PR ゲート。actionlint と、二重波括弧が一重に潰れた式を弾く guard だけを回す。**ジョブ名 `check` を変えると branch protection の必須チェックが報告されず、PR が永久に pending になる**。

**`dependabot-auto-merge.yaml`** — non-major の Dependabot PR に auto-merge を有効化する。`certifi` / `tzdata` は日付バージョニングで年をまたぐ更新が major に分類されるため例外。`pull_request_target` で動くので PR のコードは checkout も実行もしない。

## Gotchas

- **`hanwarai/rss` への push ではこのワークフローは起動しない**。GitHub は他リポジトリの push をイベントにしないため、生成コードの修正が配信に出るのは最大 1 日後の schedule 実行か手動 dispatch
- **`GITHUB_TOKEN` 名義でマージされたコミットも起動しない**。`github-actions[bot]` が起こしたイベントは新しい run を作らないという GitHub の仕様。人間のトークンでマージした場合は通常どおり起動する
- **`uses:` の行は各ワークフローファイルに重複させたまま**にする。dependabot の github-actions エコシステムは `.github/workflows/` とルートの `action.yml` しか走査しないため、composite action へ切り出すとバージョン追跡から外れる（dependabot-core#9788）
- `publish-from-monorepo.yaml` を変更する PR は、その変更が動くかを PR 上で検証できない。マージ後に `workflow_dispatch` で 1 回回して確認する
- **`dependabot-auto-merge.yaml` を `pull_request_target` に戻さない。** GitHub が public リポジトリでの `pull_request_target` を既定で禁止する event policy を入れ、2026-12-02 から強制している。戻すと `startup_failure` になり 1 ステップも走らない
