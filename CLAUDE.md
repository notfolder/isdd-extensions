# isdd-extensions の作業の決まり

## スキル（skills/ 配下）を直したとき

- 直したスキルの `SKILL.md` の `metadata.version` を上げる。手順が変わるなら 2 つ目の数字（`v0.2.0` → `v0.3.0`）、誤字や言い回しだけなら 3 つ目の数字（`v0.2.0` → `v0.2.1`）を上げる。
- 直したスキルごとに `python3 -I ~/.claude/skills/isdd-extension/scripts/isdd_ext_check.py --public skills/[スキル名]` を実行し、エラー 0 件を確かめる。
- main に push したら、新しい版と同じ名前のタグでリリースを作る（`gh release create [版] --target main --title [版] --notes "[直したスキルと中身]"`）。`gh skill install` と `gh skill update` は最新のリリースのタグから取るので、main に push しただけでは利用者に届かない。
- リリースを作ったら、`gh skill update --dry-run` で新しい版が見えることを確かめる。
