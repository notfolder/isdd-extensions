# isdd-extensions

[isdd](https://github.com/notfolder/isdd)（対話駆動仕様開発のスキル群）に足す追加スキル（`isdd-ext-*`）の見本です。いまは作業の決まり（`workflow`）の 3 つを置いています。

| スキル | 中身 |
|---|---|
| `isdd-ext-github` | GitHub の issue とプルリクエストで、isdd の作業を issue 1 件に結び付ける |
| `isdd-ext-gitlab` | オンプレの GitLab の issue とマージリクエストで、isdd の作業を issue 1 件に結び付ける |
| `isdd-ext-redmine-git` | Redmine のチケットと Git で、isdd の作業をチケット 1 件に結び付ける |

作業の決まりを入れると、isdd のスキル（`isdd-spec`・`isdd-build` など）が、要件定義を始めるときに issue を作るか紐付けて issue のブランチを作り、文書とコードを issue 番号つきでコミットし、実装後レビューのあとにプルリクエストを作ります。ブランチ・コミット・push・issue とプルリクエストの作成は、ユーザーの承認なしにエージェントが行います。既定のブランチへは直接 push せず、マージは人がします。

運用の調査（`isdd-operations`）では、構成変更の issue を探し（無ければ作り）、報告の要点を issue に書きます。人が実行する手順書（Excel）は、GitLab と Redmine では issue に添付し、GitHub では issue のブランチにコミットして issue からリンクします。実行済みの手順書を受け取って、次の回（検証の 2 回目、本番用）の手順書を作ります。検証環境と本番環境は変えず、手順書は実行しません。

3 つとも公式文書で書き方を確かめましたが、実際のサービスではまだ動かしていません。

## 入れ方

使うものだけを、名前を指定して入れてください。`--all` で 3 つとも入れると、isdd はプロジェクトの `git remote` の接続先から使う作業の決まりを選ぶので、GitHub のプロジェクトでは issue とプルリクエストの手順が自動で始まります。

```bash
# このマシンの全プロジェクトに効かせる（Claude Code の例）
gh skill install notfolder/isdd-extensions isdd-ext-github --agent claude-code --scope user

# 1 つのプロジェクトだけに効かせる（プロジェクトのフォルダで実行する）
gh skill install notfolder/isdd-extensions isdd-ext-github --agent claude-code
```

isdd 本体（`gh skill install notfolder/isdd --all`）も入れておいてください。どの作業の決まりを使うか、issue を誰が作るかなどの値は、isdd の `isdd-settings` で組織の設定スキルかプロジェクトの `docs/isdd_settings.md` に書きます。

## 更新

```bash
gh skill update --all
```

isdd 本体と一緒に更新されます。`gh skill install --from-local` で手元の複製から入れたものは、`gh skill update` で更新されません。

## 自分の組織の作業の決まりを作る

isdd の `isdd-extension` スキルに「社内の GitLab の手順を isdd に覚えさせて」のように頼むと、聞き取りで作ります。この見本を複製して直してもかまいません。組織に固有の値（社内の URL など）は手順に書かず、設定スキルに入れます。

組織の追加スキルを GitLab などの GitHub 以外に置く場合、`gh skill` では入れられず、更新も届きません。リポジトリを `git clone` し、そのフォルダを環境変数 `ISDD_EXT_PATH` に入れてください。isdd はそのフォルダの `isdd-ext-*` を直接読むので、更新は `git pull` だけで届きます。手順は isdd の README の「追加スキル（isdd-ext-*）と設定値」の節にあります。

## ライセンス

MIT（`LICENSE`）。
