# OT国試ノート(過去問アプリ + 体験談サイト)

運営者「ねこだんご」(現役OT)の、作業療法士国家試験の過去問アプリと体験談サイト。返事は日本語・やさしい言葉で短く。

## 構成
- `src/` … 過去問アプリ(React + Vite + TS)。設定は `src/config/site.ts`(リンク・アフィリエイト)、`src/logic/stats.ts`(次の試験日)
- `public/data/exams/<回>.json` … 第52〜61回の2,000問(生成物。手で直さない)
- `public/data/explanations/<回>.json` … 解説(ここに追記する)
- `public/img/` … 問題・別冊の画像(生成物)
- `ot-site/` … 体験談サイト。`ot-site/app/` と `ot-site/kakomon/` は生成物(gitignore)
- `scripts/extract/` … 厚労省PDF → データ(`npm run data`。PDFは `raw/`、普段は触らない)
- `scripts/make-pages.mjs` … 1問1ページの解説ページと回ごとの一覧を生成
- `content/rinsho/*.md` … 臨床ノート(運営者の臨床経験のブログ)。書き方は `_ひな形.md`。`scripts/make-blog.mjs` が `ot-site/rinsho/`(生成物)を作る。記事0本のあいだ一覧は noindex
- 臨床ノートは患者さん・職場が特定されないかを必ずチェックしてから公開(運営者の実体験だけ。作り話は書かない)
- `content/goukaku.json` … 合格率・合格基準(厚労省の合格発表から)。`kakomon/goukaku.html` と回ごとの一覧に出る
- `content/next-exam.json` … 次の試験の情報。データが入るまで `kakomon/<回>/` に日程ページを出す。試験後の手順は `docs/第62回の準備.md`
- アプリの問題検索: `src/logic/search.ts`(キーワード・問題番号)。`app/?search=言葉` で開ける。解説ページの検索欄もここへ飛ぶ
- `scripts/check-links.mjs` … release/ のリンク切れ検査(`npm run release` で自動)
- `docs/サイト作りの計画.md` … 書く内容とSEOの方針

## コマンド(Windows PowerShell。Python は使えない、Node のみ)
- `npm test` … ロジック + データ検査(47件)
- `npm run build:site` … アプリをビルドして ot-site/app へ、解説ページも生成
- `npm run release:check` / `npm run release` … 公開前チェック / release/ を作る
- 確認用サーバー: `node scripts/serve-static.mjs ot-site 4173`
- `npm run review` … 監修用ページ(http://127.0.0.1:4174)。OK で `reviewed: true`、「直したい」のメモは `review/notes.json`(gitignore)
- 公開の手順(独自ドメイン・DNS・GitHub Pages): `docs/公開の手順.md`。ドメインは `site.config.json` の `siteUrl` 1か所
- 書きかけの記事は `site.config.json` の `drafts` に入れると、公開版に入らずリンクも消える(`ot-site/index.html` は `<!-- 記事: パス -->…<!-- /記事 -->` で囲む)。書き終えたら drafts から外す
- git は PATH にない: `$env:LOCALAPPDATA\github-copilot-git-2.56.0-1\cmd\git.exe`(作成者名「OT国試ノート」で設定済み。GitHub にはまだ上げていない)

## 解説の書き方
- 形式: `{"60A021": {"text": "...", "choiceNotes": ["1の解説", ... 5つ], "reviewed": false}}`。ID は 回 + A(午前)/B(午後) + 3桁
- 正解は `public/data/exams/<回>.json` の `answers` に必ず合わせる(複数正解・採点除外はそのことも書く)
- 文体: やさしい日本語、です・ます。正解の選択肢は「正解。〜」、誤りを選ぶ問題は「誤り(正解)。」
- 図のある問題(`image` / `bessatsu` / `choicesFromImage`)は、画像を Read で見てから書く
- 書き方: スクラッチに JSON を書く → node で既存ファイルにマージ(キーでソート)→ `npx vitest run scripts/extract/data.test.mjs`
- `reviewed` は運営者が「監修済みにして」と言ったときだけ true にする(未監修は解説ページが noindex になる)
- 自信が低い解説は、報告で問題番号を挙げる

## 守ること
- 体験談・プロフィールを作り話で埋めない(運営者の実体験だけ)。参考書は実際に使ったものだけ(ステマ規制)。「PR」表記と Amazon 定型文は消さない
- 出典表示(厚労省、PDL1.0、加工した旨)を消さない
- 本名・勤務先・メールアドレスをファイルに書かない

## 現状(2026-11-25)
- 解説: 第52〜61回の2,000問すべてあり。監修済みは第55〜61回の1,400問(公開済み)
- **2026-11-25 に https://ot-kokushi.com を公開した**(GitHub Pages、Enforce HTTPS 済み)
- Search Console: ドメインプロパティ確認済み(Cloudflare の TXT レコード。消さない)、サイトマップ送信済み(2026-11-25)
- 検索の数字(11/24〜12/9): 表示1,790・クリック10・CTR 0.6%・平均7.6位。問題文そのままの検索が多い → 12/12 に解説ページのタイトル先頭を問題文に変えた。年末ごろに CTR を見比べる
- 運営者ページは記入済み(お問い合わせフォームは「準備中」)。体験談記事2本は drafts のまま
- push はユーザーの Terminal パネルで行う(GCM のログインが要るため)。監修したら commit → push で検索に出る

## 次にやること
方針: 試験(2027-02-21)前に検索に載せたいので「監修」を先にする
1. 監修(第54回 → 第53回 → 第52回 の順。`npm run review`、あやしい問題から)
2. お問い合わせフォーム(Google フォーム)→ about.html の「準備中」を差しかえ
3. 記事2本・臨床ノート(回答が来たら文章に整える)
4. 収入: Amazon(参考書記事)→ アドセンス(フォームと記事がそろってから)→ 就職サイト紹介。運営者に職場の副業ルールの確認をすすめた
