# サイト更新・公開の手順（オーナー用メモ）

## 基本の考え方
- **main に入ったものが本番サイト。** main に push された瞬間に、Cloudflare が自動で公開する。
- 作業はいつも `preview` という1本のブランチ（下書き用のコピー）で行い、確認してから main に入れる。
- **確認用URLはいつも同じ：** https://preview-front-row-athlete-agency-website.akingbanana.workers.dev/ （ブックマークしておく）

## 更新するとき（Claude Code の画面で）
1. `new-website` フォルダを開いて、やりたい変更を頼む。
   - Code はフォルダ内の `CLAUDE.md` のルールに従って、`preview` ブランチで作業する。
2. **手元で確認**：Code が出す `http://localhost:8000/...` をブラウザで開いて見る。
   - 直したいところがあれば、そのまま伝える。
3. **確認用URLで確認**：OKなら「preview に push して」と頼む。1〜2分後に上の確認用URLを開いて、スマホでも見ておく。
4. **本番に公開**：問題なければ「本番に公開して」と頼む。Code が変更ファイルの一覧を見せてから main に入れる。
5. 公開後、本番サイトを開いて最終確認。

## 困ったとき
- 本番がおかしくなった：Cloudflare の管理画面（Workers & Pages → front-row-athlete-agency-website → Deployments）で、ひとつ前の公開バージョンに戻せる（Rollback）。
- Code が main に直接 push しようとした：止めて「ブランチで作業して」と伝える。

## Cloudflare 側で一度だけ確認する設定
Workers & Pages → front-row-athlete-agency-website → Settings → Build
- Git repository：`akihaogawara/Front-Row-Athlete-Agency-Website` が繋がっているか
- Production branch：`main` になっているか
- Non-production branch builds（本番以外のブランチのビルド）：オンになっているか ← 確認用URLを作るのに必要
