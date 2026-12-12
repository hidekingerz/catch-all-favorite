---
name: chrome-blog-catchup
description: >
  Chrome for Developers ブログ（developer.chrome.com/blog）の最新記事を取得し、フロントエンド技術情報をMarkdownファイルにまとめるスキル。
  「Chrome blog をキャッチアップして」「Chrome for Developers の最新情報をまとめて」
  「developer.chrome.com の新着記事を調べて」「Chromeの新機能をキャッチアップして」
  などと言われたら必ずこのスキルを使う。Chrome blog、Chrome for Developers、
  developer.chrome.com、Chrome 新機能、DevTools 更新、What's new in Chrome
  といったキーワードが含まれる場合も積極的に使う。定期スケジュールでの自動実行にも対応。
---

# Chrome for Developers ブログ キャッチアップスキル

Chrome for Developers ブログ（https://developer.chrome.com/blog）の新着記事を取得して、要約付きのMarkdownダイジェストとして保存する。1回の実行につき1つのダイジェストファイルを作成する。

## 共通事項

実行環境・正確性の共通ルール・重複チェックの方針・ファイル保存/push・定期実行は [`../_shared/catchup-common.md`](../_shared/catchup-common.md) にまとめてある。**実行前に必ず読んで従うこと。** 以下はこのソース固有の事項のみ記載する。

## 最重要: 記事一覧の取得方法

**ブログ一覧ページ `https://developer.chrome.com/blog` から記事一覧を取得してはいけない。** このページは記事一覧をクライアントサイド（JavaScript）でレンダリングするため、`WebFetch` が取得する静的HTMLにはナビゲーションしか含まれず、記事を取得できない。一覧ページから記事を拾おうとすると時間を浪費する。

**記事一覧の取得はWebSearch + バージョンURLプローブ + llms.txt 補足を主経路とする（ステップ1）。順序: (b) WebSearch → (a) バージョンプローブ → (c) llms.txt 補足 → (d) 公開日取得。**
RSSフィードはステップ2で補足確認するが、2026-10-07 以降 stale が続いており（`lastBuildDate: Wed, 07 Oct 2026` のまま 2026-12-12 時点で約10週間更新なし、代替 URL も同様）、現状は事実上不使用。フィードが回復した場合（`lastBuildDate` が2週間以内に戻った場合）はステップ2でRSSを有効活用する。

**補足: ドキュメントインデックス（`/blog/llms.txt`）**  
`https://developer.chrome.com/blog/llms.txt` はブログの全記事 slug と `.md.txt` URL の一覧（アルファベット順）。RSSに代わる安定したインデックスとして利用できる。ただし **新着 `new-in-chrome-N`（N≥155）や `chrome-N-beta`（N≥160）はインデックスに未掲載** のことがあるため、バージョン系記事はステップ1(a)のプローブが必須。llms.txt は非バージョン系の editorial 記事（CSS Wrapped・CyberAgent 事例 など）の発見に特に有効。  
各 `.md.txt` の先頭付近に `Published: <Month Day, Year>` 行があり、これで公開日を直接取得できる（HTMLパースより確実）。`curl -sL https://developer.chrome.com/blog/<slug>.md.txt | grep "^Published:"` で取得する。

- フィード内のリンクは `?hl=en` 付きで返ってくることがあるが、各記事は `?hl=ja` に差し替えると日本語版にアクセスできる。**記事に記録するURL・本文を取得するURLは `?hl=ja` に統一する。**

## 絶対に守るべきルール

共通ルール（`../_shared/catchup-common.md`）に加えて、このスキル固有のルール:

1. **一覧ページ（`/blog`）を記事取得に使わない。** 記事一覧はWebSearch + バージョンURLプローブ + llms.txt 補足（ステップ1）で取得し、ステップ2でRSSフィードを補足確認する
2. **記録するURLは `?hl=ja` に統一する**

## 実行手順

### 1. 主経路: WebSearch + バージョンURLプローブ

**記事ページ自体はサーバーサイドレンダリングされている**ため、一覧さえ見つかれば curl / WebFetch で本文・公開日を取得できる。**(b) → (a) の順で実施すること**（WebSearch が全種別の記事を広くカバーするため先行する）。

**(b) WebSearch での探索（先に実施）**: WebSearch が利用可能なら「site:developer.chrome.com/blog 直近1か月」または「developer.chrome.com/blog <直近月名> 2026」を検索し、見つかった記事URL（`developer.chrome.com/blog/` 配下のもののみ採用。他ドメインは使わない）を候補に加える。バージョン別記事だけでなくポリシー更新・機能紹介など非定型の記事もカバーできる。

**(a) 定番シリーズ記事のバージョン探索（WebSearch の補完として実施）**: Chrome はリリースサイクルに沿って定番記事が出る。既存のキャッチアップファイルから最後に把握した Chrome バージョン N を起点に、N〜N+4 について以下のURLを curl で確認する（HTTP 200 かつ canonical URL がそのスラッグを含むタイトルが取れれば記事が存在する）。Chrome のリリースサイクルは約 2 週間なので、30〜60 日分の範囲を探索する。**現在の起点: Chrome 160（`new-in-chrome-159` が既存キャッチアップ未収録だった恐れがあるため 160 以降を探索。2026-12-12 時点で `new-in-chrome-155`〜`new-in-chrome-162` と `chrome-160-beta`〜`chrome-164-beta` が存在確認済み）。次回以降は最後に収録したバージョンを含む範囲（例: 最終収録が 162 なら 162〜166）で探索すること（2026-12-12 更新）**:

> **DevTools 記事について**: `new-in-devtools-N`（バージョン番号スラッグ）は `/docs/devtools/release-notes` へのソフト404リダイレクトになっており、記事としては存在しない（実績: 152〜155 等）。DevTools 記事は **月名スラッグ**（例: `new-in-devtools-october-2026`、`new-in-devtools-november-2026`）で公開されており、バージョンプローブでは検出できない。これらは **ステップ1(b) の WebSearch** で `site:developer.chrome.com/blog <月名> <年>` を検索することでカバーされる。

> **WebGPU 記事について**: WebGPU の "What's New" 記事は `new-in-webgpu-N`（単一バージョン）ではなく、**2バージョンを統合した `new-in-webgpu-N-(N+1)` 形式**（例: `new-in-webgpu-153-154`）で公開される。このため下記ループに `new-in-webgpu-$v-$((v+1))` を含めており、v=N のときに `new-in-webgpu-N-(N+1)` が自動的にプローブ対象になる（2026-09-18 追加）。

```bash
for v in 160 161 162 163 164; do  # 例: 最後に収録したバージョンを起点に N〜N+4 を探索
  for slug in "new-in-chrome-$v" "chrome-$v-beta" "new-in-devtools-$v" "new-in-webgpu-$v-$((v+1))"; do
    code=$(curl -sL -o /tmp/cb-probe.html -w '%{http_code}' "https://developer.chrome.com/blog/$slug")
    # ソフト404チェック: canonical URL がこのスラッグを含まない場合はリダイレクト扱いで除外
    # 例: new-in-devtools-153/154 は /docs/devtools/release-notes にリダイレクト (HTTP 200 だが別ページ)
    canonical=$(grep -o '<link rel="canonical" href="[^"]*"' /tmp/cb-probe.html | grep -o 'href="[^"]*"' | sed 's/href="//;s/"//')
    [[ "$canonical" == *"$slug"* ]] || { [ "$code" = "200" ] && echo "ソフト404: $slug → $canonical"; continue; }
    title=$(grep -o '<title>[^<]*' /tmp/cb-probe.html | head -1 | sed 's/<title>//')
    [ "$code" = "200" ] && [ -n "$title" ] && echo "存在: $slug | $title"
  done
done
```

**(c) llms.txt による editorial 記事の補足探索**: バージョン系以外の記事（CSSWrapped・DevTools 月次・事例紹介 など）は WebSearch では見落とす場合がある。`/blog/llms.txt` からキーワード検索で補足する:

```bash
# キーワード（例: css-wrapped・devtools・cyberagent・agentic など）を含む slug を探す
curl -s "https://developer.chrome.com/blog/llms.txt" | grep -i "<キーワード>"
# slug が見つかったら .md.txt で公開日を確認する
curl -sL "https://developer.chrome.com/blog/<slug>.md.txt" | grep "^Published:"
```

**注意**: `llms.txt` には `new-in-chrome-N`（N≥155）や `chrome-N-beta`（N≥160）が未掲載のため、バージョン系はこのステップで発見できない。バージョン系はステップ1(a)で補う。

**(d) 公開日の取得**: 見つけた記事の公開日は、`.md.txt` の `Published: <Month Day, Year>` 行（`curl -sL https://developer.chrome.com/blog/<slug>.md.txt | grep "^Published:"` で取得）から得るのが確実。`.md.txt` に `Published:` がない場合は、記事ページ本文中の表記を確認する。いずれにも見つからない場合は公開日を「不明」とし、推測で書かない。

ステップ1で新着が見つからなければ「新しい記事はありませんでした」と報告する。

### 2. 補足: RSSフィード確認（フィード回復時のみ有効）

`https://developer.chrome.com/static/blog/feed.xml` を取得し、`lastBuildDate` を確認する。

- **`lastBuildDate` が2週間以内**であればフィードが回復している。フィード内の `<item>` を新しい順に処理し、ステップ1で見つからなかった記事URLを補足する。
  - フィード内のリンクは `?hl=en` 付きで返ってくることがあるが、**記事に記録するURL・本文を取得するURLは `?hl=ja` に統一する。**
- **`lastBuildDate` が2週間以上前**であればフィードは stale のため無視してステップ3へ進む（現状は常にこちら）。

> **フィード状況（2026-12-12 時点）**: 2026-10-07 以降 stale（約10週間更新なし）。`/blog/feed.xml`・`/feed.xml` も同一内容で stale のため、現状このステップはスキップしてよい。

### 3. 重複チェック（新着記事の特定）

`content/catchup/chrome-blog/` ディレクトリ内の既存ファイルを確認し、すでに記録済みの記事URLを把握する。

```bash
ls content/catchup/chrome-blog/*.md 2>/dev/null
```

ステップ1（と2）で見つかった記事のうち、既存ファイルにまだ含まれていない記事（URLが未掲載のもの）を「新着記事」とする。

- 新着記事が1件もない場合は、ファイルを作成せず「新しい記事はありませんでした」と報告して終了する
- 既存ファイルが1つもない場合（初回）は、見つかった記事をすべて新着として扱う

### 4. 各記事の要約作成

新着記事それぞれについて、`?hl=ja` 付きの記事URLを取得し、本文に基づいて日本語で2〜3行の要約を作成する。

- フィードの説明文だけでは要約として不十分な場合があるため、記事本文を取得して要約する
- 記事本文が取得できなかった場合は、フィードの説明文をもとに要約する（推測で内容を作らない）
- 読んだ人が「自分のプロジェクトに影響があるか」を判断できるように、背景や影響度を簡潔に添える

### 5. Markdownダイジェストの作成

新着記事を以下のフォーマットで **1つのファイル** にまとめる。

**ファイル名**: `YYYYMMDD.md`（YYYYMMDD は実行日）
**保存先**: リポジトリの `content/catchup/chrome-blog/`

**テンプレート**:

```markdown
---
title: "Chrome for Developers キャッチアップ: YYYY-MM-DD"
---

> 取得日: YYYY-MM-DD
> ソース: [Chrome for Developers Blog](https://developer.chrome.com/blog?hl=ja)

## 今回の注目ポイント

[新着記事のうち特に重要なトピックを3〜5行でまとめる]

---

## 記事一覧

### [記事タイトル]
- **URL**: [記事の hl=ja URL]
- **公開日**: YYYY-MM-DD
- **要約**: [2〜3行で日本語要約]

（新着記事ごとに上記ブロックを繰り返す。公開日の新しい順に並べる）
```

新着記事をすべて漏れなく含める。記事タイトルは元記事のものをそのまま使う（英語タイトルのままでよい）。

### 6. 定期実行について

Chrome for Developers ブログは不定期更新（概ね週数本）なので、週1回のスケジュールが適切。

## よくある失敗と対処

| 失敗 | 対処 |
|------|------|
| `/blog` 一覧ページを取得して記事が取れない | 一覧ページはJSレンダリング。WebSearch + プローブ（ステップ1）を使う |
| **RSSフィードが古いまま「新着なし」と判定** | ステップ1（WebSearch + プローブ + llms.txt）が主経路。フィードはステップ2で補足確認するが、2026-10-07 以降 stale（2026-12-12 時点で約10週間更新なし）のため現状はスキップしてよい |
| フィードURLを推測して404 | `https://developer.chrome.com/static/blog/feed.xml` を使う。推測しない |
| 記事URLが `?hl=en` のまま | `?hl=ja` に差し替えて統一する |
| **代替フィード URL を試す** | `/blog/feed.xml`・`/feed.xml` も存在するが、いずれも `feed.xml` と同一内容で stale（2026-12-12 確認）。代替 URL の探索は不要 |
| **`chrome-N-beta` 記録済みでもそのバージョンの安定版記事（`new-in-chrome-N`・`new-in-devtools-N`）を見逃す** | beta 記事と安定版記事は別スラッグ。beta が記録済みであっても安定版のプローブ範囲に N を含めること |
| **`llms.txt` に `new-in-chrome-N`（N≥155）が載っていない** | `llms.txt` のインデックスは最新バージョン記事の掲載に遅延がある。バージョン系記事はステップ1(a)のプローブで発見する必要がある。llms.txt は editorial 記事（CSS Wrapped・DevTools 月次 など）の発見に使う |
| **記事の公開日を HTML パースで取得できない** | 記事ページは JS レンダリングのため HTML から日付を取れないことがある。代わりに `curl -sL https://developer.chrome.com/blog/<slug>.md.txt | grep "^Published:"` で `.md.txt` から取得する（ステップ1(d)） |
| **`new-in-devtools-N` が HTTP 200 でも記事なし** | `/docs/devtools/release-notes` へのソフト404リダイレクト（実績: 152〜155）。canonical URL がスラッグを含まなければ除外する（プローブの canonical チェック参照）。DevTools 記事は月名スラッグ（`new-in-devtools-october-2026` 等）で公開されるため、WebSearch ステップ(b) で探索する |
| sitemap から記事を探そうとして失敗 | `sitemap_*_of_*.xml` は 500 を返すことがある。ステップ1の方法を使う |
| **WebGPU 記事が `new-in-webgpu-N` では 404 になる** | WebGPU 記事は2バージョン統合slug（`new-in-webgpu-N-(N+1)`）で公開される（例: `new-in-webgpu-153-154`）。プローブループに `new-in-webgpu-$v-$((v+1))` を含めること（2026-09-18 追加） |

共通の失敗（記憶での補完・重複・空ファイル等）は `../_shared/catchup-common.md` を参照。
