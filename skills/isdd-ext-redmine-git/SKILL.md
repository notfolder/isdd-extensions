---
name: isdd-ext-redmine-git
description: >
  isdd の追加スキル（作業の決まり）。Redmine のチケットと Git で、isdd の作業をチケット 1 件に結び付け、
  チケットごとのブランチ、チケット番号つきのコミット、実装後レビューのあとの push とチケットへの記録までを決まった手順で行う。
  isdd-spec、isdd-build、isdd-reverse-engineering、isdd-setup が開始時に読む。チケットの状態は人が変える。
  isdd-operations の運用の調査では、構成変更のチケットに報告を書き、手順書（Excel）をチケットに添付して渡す。
license: MIT
metadata:
  isdd-ext: workflow
  service: redmine-git
  version: "v0.4.0"
---

# isdd-ext-redmine-git — Redmine のチケットと Git で isdd の作業を管理する（作業の決まり）

isdd の作業（要件定義から実装後レビューまで）を Redmine のチケット 1 件に結び付ける手順。isdd の規則（確認の 2 回、チェッカー、接続テスト）は変えず、手順を足すだけ。
Redmine にはプルリクエストが無いので、実装後レビューのあとはブランチを push し、チケットに結果を書き込む。チケットの状態（ステータス）は変えない。
Redmine の URL とプロジェクトは、組織の設定スキルとプロジェクトの `docs/isdd_settings.md` で決める。

## 適用条件

- 設定値 `workflow` が `redmine-git` のときに使う（Redmine は Git の接続先のホストから判定できないので、`workflow` で選ぶ）。
- Redmine の REST API を使う。API キーはプロジェクトの `.env` の `REDMINE_API_KEY` に置く（`.env` が無い、または変数が無ければ、ユーザーに「Redmine の個人設定の API アクセスキーを、プロジェクトの `.env` に `REDMINE_API_KEY=` の形で書いてください」と依頼して止まる）。エージェントは `.env` を開いて値を読まない。シェルに読み込んで、そのまま送るだけにする。
- Redmine の API を使う手順（チケットの作成、チケットへの書き込み）の直前に、次で API キーが使えるかを確かめる。ブランチ・コミット・push には要らない（`[URL]` は `redmine-git.url`）。HTTP の状態が 200 なら使える。

  ```bash
  ( set -a; . ./.env; set +a
    curl -s -o /dev/null -w '%{http_code}\n' -H "X-Redmine-API-Key: $REDMINE_API_KEY" "[URL]/users/current.json" )
  ```

## 設定値

| 設定名 | 選べる値 | 既定値 | 内容 |
|---|---|---|---|
| `redmine-git.url` | URL | なし（必須） | Redmine の URL（例: `https://redmine.example.com`） |
| `redmine-git.project` | 識別子 | なし（必須） | チケットを作る Redmine のプロジェクトの ID |
| `redmine-git.ops_tracker` | 文字列 | なし（任意） | 運用の調査（isdd-operations）で、構成変更のチケットを探すときと作るときに使うトラッカーの数値の ID。空ならトラッカーを指定しない |
| `commit.ref` | 文字列 | `refs #{番号}` | コミットメッセージに入れるチケットの書き方。Redmine の参照キーワード（既定は `refs`、`references`、`IssueID`）に合わせる |
| `pr.create` | `yes` / `no` | `no` | Redmine にはプルリクエストが無いので `no` にする |

ほかに、本体が決める作業の決まりの共通の設定（`workflow`、`issue.create`、`branch.pattern`、`commit.unit`、`pr.target`）を使う。`pr.target` は使わない。

## 作業を始めるときにすること

isdd-spec の開始の判定（フローを決めたあと）と、isdd-reverse-engineering の開始時に行う。

1. チケットを決める。
   - 不具合修正（isdd-spec の不具合の切り分け）では、`issue.create` の値にかかわらず、先に「この不具合のチケットは既にありますか（番号）」をほかの問いと同じ応答で聞く。あれば、その番号を使う。
   - `issue.create` が `auto` のときは、依頼を 1 行にまとめた題でチケットを作る。本文には「isdd で作業する」ことと依頼の要約だけを書く。JSON は `python3 -c 'import json,sys; …'` などで作り、手で引用符を組み立てない。

     ```bash
     ( set -a; . ./.env; set +a
       curl -s -X POST -H "Content-Type: application/json" -H "X-Redmine-API-Key: $REDMINE_API_KEY" \
         --data-binary @issue.json "[URL]/issues.json" )
     ```

     `issue.json` の形: `{"issue": {"project_id": "[redmine-git.project]", "subject": "[題]", "description": "[本文]"}}`。応答の `issue.id` をチケットの番号として使う。作った `issue.json` は送ったあと消す。
     Redmine の版や設定によっては、プロジェクトを数値の ID でしか受け付けない、トラッカー（`tracker_id`）が無いと作れない、ということがある。エラーが返ったら、推測で項目を足さず、応答の文をユーザーに報告して止まる。
   - `issue.create` が `manual` のときは、チケットの番号をほかの問いと同じ応答で聞く。
2. チケットのブランチを、リモートの最新の既定のブランチから作って移る。今いるブランチや手元の古い `main` から作ると、取り込むときに関係の無い差分が混ざるため。
   1. 作業ツリーに未コミットの変更が無いことを確かめる。出力が空でなければ、変更を退避したり捨てたりせず、出力をユーザーに報告して止まる。

      ```bash
      git status --porcelain
      ```

   2. リモートの最新を取る。

      ```bash
      git fetch origin
      ```

   3. 起点を、リモートの既定のブランチ（次の出力。例: `origin/main`）にする。出力が無いときは `git remote set-head origin --auto` を実行してから、もう一度読む。

      ```bash
      git symbolic-ref --short refs/remotes/origin/HEAD
      ```

   4. `branch.pattern`（既定 `issue-{番号}-{短い名前}`）でブランチの名前を作り、起点から作って移る。`{短い名前}` は依頼を表す英小文字とハイフンの短い語にする。同じ名前のブランチが既にあれば、作り直さずにユーザーに報告して止まる。

      ```bash
      git switch --no-track -c [ブランチ名] [起点]
      ```

      `--no-track` は省かない。省くと上流が既定のブランチ（`origin/main` など）になり、git の設定によっては 2 回目からの `git push` が既定のブランチへ送られるため。

3. `docs/active_issue` に、サービスと番号を 1 行で書く（例: `redmine-git #123`）。変更フローでは、`docs/active_change` を作るときに同じ時に作る。

## 途中から再開するときにすること

isdd-spec の途中再開と、isdd-build の開始の確認で行う。

- `docs/active_issue` があれば、その番号のブランチ（`branch.pattern` に合うもの）に移っているかを `git branch --show-current` で確かめる。違えば `git switch [ブランチ名]` で移る。ブランチが見つからなければ、推測で作り直さずにユーザーに報告して止まる。
- `docs/active_issue` が無いのに作業中の印（`docs/active_change`）があれば、チケットの番号をユーザーに聞く。

## 確認を受けたときにすること

- この節と「実装のときにすること」でコミットしたら、そのたびにチケットのブランチを push する（作業が手元にしか無い状態を作らないため）。最初の push は `git push -u origin [ブランチ名]`、2 回目からは `git push`。push するのはチケットのブランチだけ。
- 確認 1 回目（要件定義書の確認）を受けたら、要件定義書（新規は `docs/requirements.md`、変更は変更要件定義書）をコミットする。コミットメッセージには `commit.ref` を入れる。続けてチケットに確認の記録を書く（チケットの更新で、注記 `notes` だけを送る）。

  ```bash
  ( set -a; . ./.env; set +a
    curl -s -X PUT -H "Content-Type: application/json" -H "X-Redmine-API-Key: $REDMINE_API_KEY" \
      --data-binary @note.json "[URL]/issues/[番号].json" )
  ```

  `note.json` の形: `{"issue": {"notes": "[記録]"}}`。記録に書くのは、確認した日時、確認した文書のパス、確認の方法（ユーザーが文書を開いてチェックを入れた、またはエージェントが全文を出して承認を受けた）、コミットの番号だけ。要件定義書の中身は写さない（チケットを見られる人の範囲が、リポジトリと違うことがあるため）。
- 確認 2 回目（設計の判断の承認）を受けたら、`design_decisions.md` をコミットし、同じ形でチケットに記録を書く。
- isdd-spec の段階 4〜5 で設計書と `tasks.md` を書き終えたら、コミットする。

## 実装のときにすること

- `commit.unit` が `task` のときは、`tasks.md` の 1 件を終えるごとにコミットする。`change` のときは、実装後レビューの終わりに 1 回だけコミットする。
- コミットしたら、そのたびに `git push` する（「確認を受けたときにすること」の最初の行と同じ）。
- コミットメッセージには、必ず `commit.ref`（既定 `refs #{番号}`）でチケットの番号を入れる。`fixes` や `closes`（Redmine の修正キーワード）は使わない（設定によってはチケットの状態が変わるため。状態は人が変える）。
- isdd-setup が入れた `scripts/isdd/commit-msg` フックが、チケットの番号の無いコミットを拒否する。拒否されたら、メッセージに番号を足してコミットし直す。フックを外したり、`--no-verify` で飛ばしたりしない。

## 実装後レビューのあとにすること

作業の終わりに行う。isdd-build では、実装後レビューで正本への反映と未整合ゼロを確かめたあと。isdd-reverse-engineering では、対応表チェックが合格して文書をコミットしたあと（逆引きは実装後レビューを通らずに終わる）。ここで `docs/active_issue` を消さずにマージすると、既定のブランチで次に isdd を使ったとき、終わった issue の作業が続いていると読まれる。

1. `docs/active_issue` を消し、その削除もコミットする。
2. ブランチを push する（途中のコミットは既に push してあるので、ここで送るのは最後のコミット）。

   ```bash
   git push -u origin [ブランチ名]
   ```

3. チケットに、ブランチ名、コミットの一覧（`git log --oneline [取り込み先]..[ブランチ名]` の出力）、実装後レビューの結果の要約（反映した ID、未整合ゼロ、要件ごとの実装済み判定）を、上の「確認を受けたときにすること」と同じ方法で注記として書き込む。チケットの状態（`status_id`）は送らない。
4. push したブランチ名とチケットの URL（`[URL]/issues/[番号]`）を最終報告に書く。取り込み（マージ）とチケットの状態の変更は人が行う。

## 運用の調査のときにすること

isdd-operations が、調査の始め（手順 1）と、報告と手順書を作ったあと（手順 2〜4）に行う。運用の調査はコードを変えないので、`docs/active_issue` もブランチも作らない。コードの直しが要るときは isdd-operations が isdd-spec へ渡し、そちらの作業で「作業を始めるときにすること」からの手順になる。チケットを探す・作る・注記を書く、手順書を添付する操作は、ユーザーの許可を求めずに行う。どのコマンドも、ほかの節と同じく `.env` をシェルに読み込んで送る。

1. 構成変更のチケットを決める。
   - 依頼にチケットの番号があれば、それを使う。
   - 無ければ、同じ件の開いているチケットを探す。`redmine-git.ops_tracker` に値があれば、URL に `&tracker_id=[redmine-git.ops_tracker]` を足す。応答の `issues` の `id` と `subject` を読み、題名から同じ件と判断できるものが 1 件あれば、それを使い、使った番号を最初の応答に書く。候補が複数あって決められないとき、応答の `total_count` が 100 を超えて全部を読めないときは、ユーザーに番号を聞く。

     ```bash
     ( set -a; . ./.env; set +a
       curl -s -H "X-Redmine-API-Key: $REDMINE_API_KEY" \
         "[URL]/issues.json?project_id=[redmine-git.project]&status_id=open&limit=100" )
     ```

   - 見つからなければ、`issue.create` が `auto` のときは、「作業を始めるときにすること」と同じ方法（`POST [URL]/issues.json`）で作る（`manual` のときは、番号をほかの問いと同じ応答で聞く）。題（`subject`）は「[調べる対象]: [現象か依頼]」の 1 行。本文（`description`）には、きっかけ（出来事・定期・変更・依頼のどれかと、依頼の要約）、調べる対象、「isdd-operations で調べる」ことだけを書く。`redmine-git.ops_tracker` に値があれば、`issue.json` の `issue` に `"tracker_id": [redmine-git.ops_tracker]` を足す。
2. `report.md` を書いたら、その要点を、「確認を受けたときにすること」と同じ方法（`PUT [URL]/issues/[番号].json` に `notes` だけを送る）でチケットの注記に書く。書くのは「分かったこと」「仮説」「次にすること」「未確認のこと」の要点と、`report.md` のパスだけ。`evidence/` の記録（ログの行、SQL の結果）は貼らない（秘密の値や個人の情報が残りうるため）。
3. 手順書を作ったら、Excel のファイルを Redmine にアップロードし、チケットに添付する。`[フォルダ]` は履歴のフォルダ（`.history/[YYYYMMDD]-ops-[概要]`）。
   1. ファイルを送る。`Content-Type` は `application/octet-stream` にする。応答の `upload.token` を次で使う。

      ```bash
      ( set -a; . ./.env; set +a
        curl -s -X POST -H "Content-Type: application/octet-stream" -H "X-Redmine-API-Key: $REDMINE_API_KEY" \
          --data-binary @[フォルダ]/runbook-staging-1.xlsx "[URL]/uploads.json?filename=runbook-staging-1.xlsx" )
      ```

   2. チケットの更新（`PUT [URL]/issues/[番号].json`）で、注記と添付を一緒に送る。注記には、どの回の手順書か（検証の 1 回目・検証の 2 回目・本番）と、人がすること（最終報告の「手順書」の 3 行）を書く。`note.json` の形:

      ```json
      {"issue": {"notes": "[注記]", "uploads": [{"token": "[upload.token]", "filename": "runbook-staging-1.xlsx",
        "content_type": "application/vnd.openxmlformats-officedocument.spreadsheetml.sheet"}]}}
      ```

      チケットの状態（`status_id`）は送らない。ファイルが大きすぎるという応答（422）が返ったら、応答の文をユーザーに報告して止まる。
4. 人が検証環境か本番環境で手順書を実行し、実行記録を書き込んだファイルをチケットに添付したと伝えられたら、受け取って次の回を作る。
   1. チケットの添付の一覧を読む。応答の `issue.attachments` から、元の手順書と同じ `filename` で `created_on` がいちばん新しいものを選び、その `content_url` を使う。

      ```bash
      ( set -a; . ./.env; set +a
        curl -s -H "X-Redmine-API-Key: $REDMINE_API_KEY" "[URL]/issues/[番号].json?include=attachments" )
      ```

   2. `content_url` のホストが `redmine-git.url` と同じことを確かめてから（違うホストに API キーを送らないため）、履歴のフォルダに、元の手順書と同じ名前で取ってくる（実行前のファイルに上書きする）。違えば、取らずにユーザーに報告して止まる。

      ```bash
      ( set -a; . ./.env; set +a
        curl -s -f -H "X-Redmine-API-Key: $REDMINE_API_KEY" -o [フォルダ]/runbook-staging-1.xlsx "[content_url]" )
      ```

      取れない、または取ったファイルを isdd-operations の `ops_runbook.py read` が読めないときは、別の方法で取らず、ユーザーに「実行済みの手順書を履歴のフォルダに置いてください」と依頼して止まる。
   3. isdd-operations の「手順書を作る」の手順で、実行済みの手順書を読み、次の回のファイル（検証の 1 回目からは `runbook-staging-2.xlsx`、検証の 2 回目からは `runbook-production.xlsx`）を作る。
   4. 作ったファイルを手順 3 と同じ方法で添付し、同じ注記に、実行済みの手順書から読んだ結果（いつ・何を実行し、結果がどうだったか）を書く。本番の実行済みの手順書を受け取ったときは、結果を注記に書くだけで、次のファイルは作らない。

チケットの状態は変えない。変えるのは人。

## してはいけないこと

- 既定のブランチ（`main` など。`pr.target` があればそのブランチ）へ直接 push しない。push するのは issue のブランチだけ。
- CLI のログイン（または API キー）の確かめは、それを使う手順（issue の作成、issue への書き込み、プルリクエストの作成）の直前にだけ行う。`docs/active_issue`、ブランチ、コミット、push は `git` だけで行い、CLI が無いことを理由に止めない。
- 作業の決まりを使うと決まっていること（設定値 `workflow`）が、この手順の指示にあたる。issue の作成、ブランチ、コミット、push、プルリクエストの作成のたびにユーザーの許可を求めて止まらない（組織とプロジェクトが設定で決めた手順のため）。止まるのは、失敗したときと、ここに無い操作を求められたときだけ。
- ブランチを取り込み先にマージしない。チケットの状態を変えない。コミットメッセージに修正キーワード（`fixes`、`closes`）を書かない。
- `commit-msg` フックを外さない。`--no-verify` を使わない。
- 強制 push（`git push --force`）をしない。
- `.env` を開いて `REDMINE_API_KEY` の値を読んだり、会話・ファイル・チケットに書いたりしない。
- チケットに、要件定義書・設計書の中身を写さない。
- 運用の調査（isdd-operations）では、検証環境と本番環境を変えず、手順書のコマンドをどの環境でも実行しない（実行するのは人）。`evidence/` の記録をチケットに貼らない。
- API キーの確認が 200 にならない、push が拒否される、チケットが作れない・書き込めない、のどれかが起きたら、別の方法で回避せず、起きたエラーの文をユーザーに報告して止まる。TLS の検証を切って回避しない（`curl -k` を使わない）。
- isdd の規則（確認の 2 回、チェッカー、接続テスト）を省く理由にしない。

## 出典と確認日

確認日: 2026-11-29（公式文書の検索結果で確かめた。実際の Redmine では動かしていない。最初に使うプロジェクトで確かめる）。2026-11-30 にブランチの起点とこまめな push を足した

- `git switch -c`（起点の指定、`--no-track`）: https://git-scm.com/docs/git-switch
- `git remote set-head --auto`（`refs/remotes/origin/HEAD` を作る）: https://git-scm.com/docs/git-remote
- REST API の認証（`X-Redmine-API-Key` ヘッダ）と Content-Type: https://www.redmine.org/projects/redmine/wiki/rest_api 、https://www.redmine.org/projects/redmine/wiki/Rest_api_with_curl
- チケットの作成（`POST /issues.json`、`project_id`・`subject`・`description`）と更新（`PUT /issues/[番号].json`、`notes`）: https://www.redmine.org/projects/redmine/wiki/rest_issues
- プロジェクトを識別子で指定できない版がある: https://www.redmine.org/issues/23766
- コミットメッセージの参照キーワード（既定は `refs`・`references`・`IssueID`、修正キーワードは `fixes`・`closes`。管理 → 設定 → リポジトリで変えられる）: https://www.redmine.org/projects/redmine/wiki/redminesettings
- 未確認: `GET /users/current.json` で API キーを確かめる方法（検索では確かめられなかった）。チケットの作成で `tracker_id` が要るかは、組織の Redmine の設定による。組織の Redmine で参照キーワードが変えられていないか
- 2026-12-13 に「運用の調査のときにすること」を足した（公式文書を読んで確かめた。実際の Redmine では動かしていない）
  - チケットの一覧（`GET /issues.json`、`project_id`・`tracker_id`・`status_id=open`）と、添付の一覧（`GET /issues/[番号].json?include=attachments`）: https://www.redmine.org/projects/redmine/wiki/Rest_Issues
  - 一覧の `limit`（既定 25、最大 100）、ファイルのアップロード（`POST /uploads.json?filename=`、`Content-Type: application/octet-stream`、応答の `upload.token`、大きすぎると 422）、チケットへの添付（`uploads` の `token`・`filename`・`content_type`。Redmine 1.4.0 以降）: https://www.redmine.org/projects/redmine/wiki/Rest_api
  - 添付の項目（`filename`、`content_url`、`created_on`）: https://www.redmine.org/projects/redmine/wiki/Rest_Attachments
  - 未確認: 既にあるチケットへの添付を `PUT /issues/[番号].json` の `uploads` で送る形（文書は、既にあるチケットにも添付できると書くが、例は作成だけ）。`content_url` からの取り出しに `X-Redmine-API-Key` ヘッダが効くか。一覧の `project_id` に識別子を渡せるか（文書は数値の ID と書く）。題名で絞る検索の書き方は文書に無いので使っていない
