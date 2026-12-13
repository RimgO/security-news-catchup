# 毎日の更新手順（量子時代のセキュリティ便り）

このリポジトリは GitHub Pages（main ブランチのルート）で一般公開される静的サイトです。毎朝、新しい号を1つ追加します。

## 手順
1. 今日の日付（Asia/Tokyo）を `YYYY-MM-DD` で決める。`issues/<今日>.json` が既にあれば何もしないで終了。
2. 直近24〜48時間のニュースをウェブ検索で調べる。優先順位:
   1. 耐量子暗号（PQC）・クリプトアジリティ・量子計算機と暗号（Quantum Agility）。毎号1本以上。
   2. 実際に悪用されている脆弱性（CISA KEV 追加など）、大きなインシデント。
   3. 日本の公的機関（内閣官房、NISC/国家サイバー統括室、総務省、金融庁、IPA、JPCERT/CC、CRYPTREC）の発表。
   記事は4〜6本。前号までに載せた話題は、新しい進展があるときだけ再掲する。
3. 必ず記事の元ページを開いて事実を確かめる。検索結果の見出しだけで書かない。出典は記事ごとに1〜3件、一次資料を優先。
4. `issues/<今日>.json` を `issues/2026-12-05.json` と同じ形式で作る:
   - `date`, `title`（例「2026年12月6日号」）, `summary`（1〜2文）, `articles[]`
   - 記事: `id`（英小文字とハイフン）, `tag`（速報/研究/解説/国内/金融/脆弱性 など）, `hot`（最重要の1本だけ true）, `date`, `title`, `levels.{hs,it,pro}`, `opinion`（解釈・見方。無ければ null）, `sources[{name,url}]`
   - 各レベル: `lead`（1文）, `body`（HTML。`<p>` か `<ul><li>`）, `fig`（`["図の見出し","hndl|lock|layer|flow"]` か null）, 任意で `table`（`{title,head,rows}`）
   - 高校生(hs): 専門用語を避け、たとえ話。図を付けられる記事には付ける。IT基礎(it): 仕組みと用語。専門家(pro): 方式名、CVE、バージョン、期限、一次情報。
   - 事実と見方を分ける。見方は `opinion` に「見方：」「見方（編集部）：」で書く。
5. `issues/index.json` の先頭に `{ "date": ..., "title": ... }` を追加する。
6. 新しい期限や用語が出たら `data/timeline.json`（year, label, row: 0=米国・国際,1=米国・NIST,2=英国）や `data/glossary.json`（level: hs|it）を更新する。行ラベルを増やす場合は index.html も直す。
7. JSON が壊れていないか `python3 -c "import json,glob;[json.load(open(f)) for f in glob.glob('**/*.json',recursive=True)]"` で確認する。
8. main に直接コミットしてプッシュする（メッセージ例: `Add issue 2026-12-06`）。GitHub Actions（`.github/workflows/daily-issue.yml`）で動いているときは、ワークフローが検証とコミットをするので、ここは行わない。

## してはいけないこと
- 出典の無い数字や、確かめていない主張を載せない。
- index.html の構造を毎日変えない。体裁の変更は依頼があったときだけ。
