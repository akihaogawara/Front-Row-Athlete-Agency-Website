# Front Row Athlete Agency ウェブサイト — 作業ルール

このフォルダは Front Row Athlete Agency の公式サイトです（GitHub: akihaogawara/Front-Row-Athlete-Agency-Website、公開: Cloudflare）。
**main ブランチに push すると、本番サイトに自動で公開されます。** 以下のルールを必ず守ってください。

## 絶対にしないこと（オーナーの明示的なOKがない限り）
- main ブランチへの commit・push・merge
- `wrangler deploy`（`--env staging` なし ＝ 本番への公開）
- `git push --force`、履歴の書き換え（rebase・reset --hard など）、リモートのブランチ削除
- ファイルの削除（必要なときは理由を説明して確認を取る）

「本番に公開して」「main に入れて」とオーナーがこの会話の中で言ったときだけ、本番に関わる操作をしてよい。

## 作業の流れ
1. **始める前**：`git status` で未保存の変更がないか確認し、あれば内容をオーナーに伝える。`git pull origin main` で最新にする。
2. **確認用ブランチに切り替える**：作業ブランチは **`preview` の1本だけ** を使う（確認用URLを1つに固定するため）。新しいブランチは作らない。
   - `preview` がまだない場合：`git switch -c preview` → 初回 push 時に `git push -u origin preview`
   - ある場合：`git switch preview` → `git pull origin preview` → `git merge origin/main`（main の最新を取り込む）
   - main の上で直接作業しない。
3. **編集する**。
4. **手元で確認してもらう**：`python3 -m http.server 8000` を起動し、`http://localhost:8000/` と、変更したページのURL（例：`http://localhost:8000/house/`）を伝える。オーナーのOKを待つ。
5. **preview ブランチに commit・push**：`git add` は変更したファイルを指定して行い、`.DS_Store` などは含めない。commit メッセージは日本語でよい。`git push origin preview`。
6. **確認用URLで見てもらう**：確認用URLはいつも同じ **https://preview-front-row-athlete-agency-website.akingbanana.workers.dev/** （push のたびに最新の内容に更新される）。反映には1〜2分かかるので、Cloudflare のビルドが終わってからこのURLと変更したページのURLを伝える。コミットごとの個別URLも自動で作られるが、オーナーには案内しない。
7. **本番に出す**：オーナーが「本番に公開して」と言ったら、`git diff --stat origin/main...preview` で変更ファイルの一覧を見せてから、main に merge して push する（`git switch main` → `git pull origin main` → `git merge preview` → `git push origin main`）。終わったら `git switch preview` に戻しておく。公開後、本番URLで表示を確認して報告する。

## サイトの構成メモ
- トップ：`index.html`。共通の CSS / JS：`css/`、`js/`。画像：`images/`。
- FRONT ROW HOUSE（スポーツマーケティング事業）：`house/index.html`、画像は `house/images/`。画像パスは相対パス（`images/...`）にしている。
- 全ページのヘッダーに「House」リンクがある（About と Company の間）。ページを追加するときはメニューにも同じリンクを入れる。
- For Brands：`sponsors.html`。ヒーローの直下に House バナーがある。
- お問い合わせ：`contact.html`（Formspree）。`?from=house` で来た場合は問い合わせ元が FRONT ROW HOUSE になる。
- 公開しないファイルは `.assetsignore` に書く（下書きの `_design-*.html`、設定ファイル、このファイルなど）。新しく公開したくないファイルを作ったら追記する。
- `netlify.toml` は使っていない（公開は Cloudflare）。
