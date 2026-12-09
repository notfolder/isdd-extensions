---
name: isdd-ext-github
description: >
  isdd の追加スキル（作業の決まり）。GitHub の issue とプルリクエストで、isdd の作業を issue 1 件に結び付け、
  issue ごとのブランチ、issue 番号つきのコミット、実装後レビューのあとのプルリクエストまでを決まった手順で行う。
  isdd-spec、isdd-build、isdd-reverse-engineering、isdd-setup が開始時に読む。マージは人が行う。
license: MIT
metadata:
  isdd-ext: workflow
  service: github
  version: "v0.3.0"
---

# isdd-ext-github — GitHub の issue とプルリクエストで isdd の作業を管理する（作業の決まり）

isdd の作業（要件定義から実装後レビューまで）を GitHub の issue 1 件に結び付ける手順。isdd の規則（確認の 2 回、チェッカー、接続テスト）は変えず、手順を足すだけ。
値（どの作業の決まりを使うか、issue を誰が作るか、など）は、組織の設定スキルとプロジェクトの `docs/isdd_settings.md` で決める。

## 適用条件

- 設定値 `workflow` が `github` のときに使う。
- `workflow` が空のときは、`git remote get-url origin` の接続先のホストが `github.com` なら使う（HTTPS の形と `git@github.com:…` の形の両方）。
- CLI を使う手順（issue の作成、issue への書き込み、プルリクエストの作成）の直前に、次で GitHub CLI のログインを確かめる。ブランチ・コミット・push には要らない。

  ```bash
  gh auth status
  ```

  ログインしていなければ、ユーザーに「`gh auth login` で GitHub にログインしてください」と依頼して止まる。エージェントがトークンを受け取ったり、`.env` に置いたりしない。

## 設定値

| 設定名 | 選べる値 | 既定値 | 内容 |
|---|---|---|---|
| `commit.ref` | 文字列 | `#{番号}` | コミットメッセージに入れる issue の書き方。`{番号}` を issue の番号に置き換える |

ほかに、本体が決める作業の決まりの共通の設定（`workflow`、`issue.create`、`branch.pattern`、`commit.unit`、`pr.create`、`pr.target`）を使う。

## 作業を始めるときにすること

isdd-spec の開始の判定（フローを決めたあと）と、isdd-reverse-engineering の開始時に行う。

1. issue を決める。
   - 不具合修正（isdd-spec の不具合の切り分け）では、`issue.create` の値にかかわらず、先に「この不具合の issue は既にありますか（番号）」をほかの問いと同じ応答で聞く。あれば、その番号を使う。
   - `issue.create` が `auto` のときは、依頼を 1 行にまとめた題で issue を作る。本文には「isdd で作業する」ことと依頼の要約だけを書く。

     ```bash
     gh issue create --title "[題]" --body "[本文]"
     ```

     出力の URL の末尾の数字を issue の番号として使う。
   - `issue.create` が `manual` のときは、issue の番号をほかの問いと同じ応答で聞く。
2. issue のブランチを、リモートの最新の取り込み先から作って移る。今いるブランチや手元の古い `main` から作ると、プルリクエストに関係の無い差分が混ざるため。
   1. 作業ツリーに未コミットの変更が無いことを確かめる。出力が空でなければ、変更を退避したり捨てたりせず、出力をユーザーに報告して止まる。

      ```bash
      git status --porcelain
      ```

   2. リモートの最新を取る。

      ```bash
      git fetch origin
      ```

   3. 起点を決める。`pr.target` があれば `origin/[pr.target]`。無ければリモートの既定のブランチ（次の出力。例: `origin/main`）。出力が無いときは `git remote set-head origin --auto` を実行してから、もう一度読む。

      ```bash
      git symbolic-ref --short refs/remotes/origin/HEAD
      ```

   4. `branch.pattern`（既定 `issue-{番号}-{短い名前}`）でブランチの名前を作り、起点から作って移る。`{短い名前}` は依頼を表す英小文字とハイフンの短い語にする。同じ名前のブランチが既にあれば、作り直さずにユーザーに報告して止まる。

      ```bash
      git switch --no-track -c [ブランチ名] [起点]
      ```

      `--no-track` は省かない。省くと上流が取り込み先（`origin/main` など）になり、git の設定によっては 2 回目からの `git push` が取り込み先へ送られるため。

3. `docs/active_issue` に、サービスと番号を 1 行で書く（例: `github #123`）。変更フローでは、`docs/active_change` を作るときに同じ時に作る。

## 途中から再開するときにすること

isdd-spec の途中再開と、isdd-build の開始の確認で行う。

- `docs/active_issue` があれば、その番号のブランチ（`branch.pattern` に合うもの）に移っているかを `git branch --show-current` で確かめる。違えば `git switch [ブランチ名]` で移る。ブランチが見つからなければ、推測で作り直さずにユーザーに報告して止まる。
- `docs/active_issue` が無いのに作業中の印（`docs/active_change`）があれば、issue の番号をユーザーに聞く。

## 確認を受けたときにすること

- この節と「実装のときにすること」でコミットしたら、そのたびに issue のブランチを push する（作業が手元にしか無い状態を作らず、CI を早く回すため）。最初の push は `git push -u origin [ブランチ名]`、2 回目からは `git push`。push するのは issue のブランチだけ。
- 確認 1 回目（要件定義書の確認）を受けたら、要件定義書（新規は `docs/requirements.md`、変更は変更要件定義書）をコミットする。コミットメッセージには `commit.ref` を入れる。続けて issue に確認の記録を書く。

  ```bash
  gh issue comment [番号] --body "[記録]"
  ```

  記録に書くのは、確認した日時、確認した文書のパス、確認の方法（ユーザーが文書を開いてチェックを入れた、またはエージェントが全文を出して承認を受けた）、コミットの番号だけ。要件定義書の中身は写さない（issue を見られる人の範囲が、リポジトリと違うことがあるため）。
- 確認 2 回目（設計の判断の承認）を受けたら、`design_decisions.md` をコミットし、同じ形で issue に記録を書く。
- isdd-spec の段階 4〜5 で設計書と `tasks.md` を書き終えたら、コミットする。

## 実装のときにすること

- `commit.unit` が `task` のときは、`tasks.md` の 1 件を終えるごとにコミットする。`change` のときは、実装後レビューの終わりに 1 回だけコミットする。
- コミットしたら、そのたびに `git push` する（「確認を受けたときにすること」の最初の行と同じ）。
- コミットメッセージには、必ず `commit.ref`（既定 `#{番号}`）で issue の番号を入れる。
- isdd-setup が入れた `scripts/isdd/commit-msg` フックが、issue の番号の無いコミットを拒否する。拒否されたら、メッセージに番号を足してコミットし直す。フックを外したり、`--no-verify` で飛ばしたりしない。

## 実装後レビューのあとにすること

作業の終わりに行う。isdd-build では、実装後レビューで正本への反映と未整合ゼロを確かめたあと。isdd-reverse-engineering では、対応表チェックが合格して文書をコミットしたあと（逆引きは実装後レビューを通らずに終わる）。ここで `docs/active_issue` を消さずにマージすると、既定のブランチで次に isdd を使ったとき、終わった issue の作業が続いていると読まれる。

1. `docs/active_issue` を消し、その削除もコミットする。
2. ブランチを push する（途中のコミットは既に push してあるので、ここで送るのは最後のコミット）。

   ```bash
   git push -u origin [ブランチ名]
   ```

3. `pr.create` が `yes` のときは、プルリクエストを作る。本文の先頭に `Closes #[番号]` を書く（取り込み先がリポジトリの既定のブランチのときだけ、マージで issue が閉じる）。`pr.target` があれば `--base` に渡す。無ければ省く（リポジトリの既定のブランチになる）。

   ```bash
   gh pr create --title "[題]" --body "Closes #[番号]

   [実装後レビューの結果の要約: 反映した ID、未整合ゼロ、要件ごとの実装済み判定]"
   ```

4. 作ったプルリクエストの URL を最終報告に書く。マージはしない。

## してはいけないこと

- 既定のブランチ（`main` など。`pr.target` があればそのブランチ）へ直接 push しない。push するのは issue のブランチだけ。
- CLI のログイン（または API キー）の確かめは、それを使う手順（issue の作成、issue への書き込み、プルリクエストの作成）の直前にだけ行う。`docs/active_issue`、ブランチ、コミット、push は `git` だけで行い、CLI が無いことを理由に止めない。
- 作業の決まりを使うと決まっていること（設定値 `workflow`）が、この手順の指示にあたる。issue の作成、ブランチ、コミット、push、プルリクエストの作成のたびにユーザーの許可を求めて止まらない（組織とプロジェクトが設定で決めた手順のため）。止まるのは、失敗したときと、ここに無い操作を求められたときだけ。
- プルリクエストをマージしない。issue を閉じない（マージで閉じるのに任せる）。
- `commit-msg` フックを外さない。`--no-verify` を使わない。
- 強制 push（`git push --force`）をしない。
- issue やプルリクエストに、要件定義書・設計書の中身、接続情報の値を写さない。
- `gh auth status` が失敗する、push が拒否される、issue やプルリクエストが作れない、のどれかが起きたら、別の方法で回避せず、起きたエラーの文をユーザーに報告して止まる。
- isdd の規則（確認の 2 回、チェッカー、接続テスト）を省く理由にしない。

## 出典と確認日

確認日: 2026-11-29（公式文書の検索結果で確かめた。実際の GitHub では動かしていない。最初に使うプロジェクトで確かめる）。2026-11-30 にブランチの起点とこまめな push を足した

- GitHub flow（ブランチにこまめに push する）: https://docs.github.com/en/get-started/using-github/github-flow
- `git switch -c`（起点の指定、`--no-track`）: https://git-scm.com/docs/git-switch
- `git remote set-head --auto`（`refs/remotes/origin/HEAD` を作る）: https://git-scm.com/docs/git-remote
- `gh issue create`（`--title`、`--body`）: https://cli.github.com/manual/gh_issue_create
- `gh issue comment`（`--body`）: https://cli.github.com/manual/gh_issue_comment
- `gh pr create`（`--base`、`--title`、`--body`。`--base` を省くとリポジトリの既定のブランチ）: https://cli.github.com/manual/gh_pr_create
- 閉じるキーワード（`Closes #番号`。取り込み先が既定のブランチのときだけ効く）: https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/linking-a-pull-request-to-an-issue
- 未確認: `gh issue create` の出力が issue の URL だけになるか（版による）。`gh auth status` の終了コード（ログインしていないとき 0 以外になるか）
