# isdd-extensions のバックログ

更新: 2026-11-30

## 概要

isdd の追加スキル（作業の決まり: GitHub・GitLab・Redmine）の見本の残作業。

## 作業の決まり（GitHub・GitLab・Redmine）

概要: .history/2026-11-30-0830-作業の決まりの見直し/summary.md

- [ ] isdd 本体が「プルリクエストで指摘を受けたときにすること」の見出しと読む段階を決めたら、3 つの手順書にその節を足し、版を上げてリリースする（追加 2026-11-30、重要 高）
  - 中身: issue 番号はブランチ名から読む、指摘と CI の結果を `gh pr view --comments`・`gh pr checks`・`glab mr view --comments` で読む、設計の範囲の指摘は直して push、要件や設計が変わる指摘は isdd-spec の変更フローに戻す、スレッドの解決・承認・マージはしない。Redmine はチケットの注記で指摘を受ける形にする
- [ ] 3 つの手順書を、実際の GitHub・GitLab・Redmine のプロジェクトで最初から最後まで動かして確かめる（追加 2026-11-30、重要 高）
