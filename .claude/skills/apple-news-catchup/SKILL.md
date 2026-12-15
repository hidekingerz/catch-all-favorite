---
name: apple-news-catchup
description: >
  Apple Developer News（developer.apple.com/jp/news）の最新記事を取得し、Apple プラットフォーム開発者向けの技術情報をMarkdownファイルにまとめるスキル。
  「Apple Developer News をキャッチアップして」「Apple デベロッパの最新情報をまとめて」
  「developer.apple.com の新着ニュースを調べて」「Apple の開発者向け新機能をキャッチアップして」
  などと言われたら必ずこのスキルを使う。Apple Developer News、Apple デベロッパ、
  developer.apple.com、WWDC、App Store ガイドライン更新、SDK 更新、デベロッパプログラム
  といったキーワードが含まれる場合も積極的に使う。定期スケジュールでの自動実行にも対応。
---

# Apple Developer News キャッチアップスキル

Apple Developer News（https://developer.apple.com/jp/news/）の新着記事を取得して、要約付きのMarkdownダイジェストとして保存する。1回の実行につき1つのダイジェストファイルを作成する。

## 共通事項

実行環境・正確性の共通ルール・重複チェックの方針・ファイル保存/push・定期実行は [`../_shared/catchup-common.md`](../_shared/catchup-common.md) にまとめてある。**実行前に必ず読んで従うこと。** 以下はこのソース固有の事項のみ記載する。

## 最重要: 記事一覧の取得方法

**ニュース一覧ページ `https://developer.apple.com/jp/news/` から記事一覧を取得してはいけない。** このページは記事一覧をクライアントサイド（JavaScript）でレンダリングするため、`WebFetch` が取得する静的HTMLには記事を十分に取得できないことがある。一覧ページから記事を拾おうとすると時間を浪費する。

**記事一覧の取得は以下の順で試みる:**

### Step 1a: RSSフィード（一次取得）

```
https://developer.apple.com/news/rss/news.rss
```

このフィードには各記事の **タイトル・URL・公開日（pubDate）・説明** が構造化された形（RSS）で含まれている。

- フィード内のリンクは英語版で返ってくる。記事URLには **2種類の形式** が混在する:
  - **`?id=` 形式** (`https://developer.apple.com/news/?id=XXXX`): パスに `/jp/` を挿入した日本語版 (`https://developer.apple.com/jp/news/?id=XXXX`) が存在する。**記録するURL・本文を取得するURLは `/jp/news/?id=XXXX` の日本語版に統一する。**
  - **スラッグ形式** (`https://developer.apple.com/news/<slug>`): `/jp/` を挿入した `https://developer.apple.com/jp/news/<slug>` は **404 になる**。**`/jp/` を挿入せず、RSS に記載された英語版URLをそのまま記録する。**（URLは推測しない共通ルールにも合致）
- 推測で別のフィードURLを作らない（`/jp/news/rss/...` などは存在しない場合がある）。フィードURLは英語の `https://developer.apple.com/news/rss/news.rss` を使う。

### Step 1b: 英語版一覧ページ直接取得（RSSが非200の場合のフォールバック）

RSSフィードが HTTP 500 など非200を返した場合は、**英語版ニュース一覧ページ `https://developer.apple.com/news/` を `WebFetch` で直接取得する**。このページは静的HTMLで記事一覧（タイトル・`?id=XXXX`・日付）を配信しており、WebFetch で記事リストを取得できる。

- **注意**: 日本語版 `https://developer.apple.com/jp/news/` はクライアントサイドJSレンダリングのため記事一覧を十分に取得できない場合がある。英語版 `https://developer.apple.com/news/` を使う。
- 一覧から `?id=XXXX` を含む記事URLを抽出し、記録するURLは `/jp/` を挿入した日本語版（`https://developer.apple.com/jp/news/?id=XXXX`）に統一する（Step 1b ではスラッグ形式URLは通常出現しないが、出現した場合は英語版URLをそのまま使う）。
- WebFetch の結果が記事を 0 件返した場合はStep 1c に進む。

### Step 1c: WebSearch 最終フォールバック（Step 1a・1b がいずれも失敗した場合のみ）

Step 1b でも記事一覧を取得できなかった場合に限り、`WebSearch` で記事 URL を収集する。

```
WebSearch: site:developer.apple.com/news <YYYY>
```

- `<YYYY>` は実行年（例: 2026）。
- 検索結果から `https://developer.apple.com/news/?id=XXXX` 形式の URL を抽出する（`?id=` を持たない `/news/releases/`・`/news/upcoming-requirements/` 等のインデックスページは除外）。
- **実在確認必須**: 抽出した各 URL を `/jp/news/?id=XXXX` でフェッチし、記事本文が実際に取得できたものだけを採用する。フェッチして記事内容が得られなかった URL は採用しない（WebSearch スニペットで存在しない記事が混入するリスクへの対策）。
- 各記事の公開日は `/jp/news/?id=XXXX` フェッチ時に記事ページから取得する（検索結果スニペットの日付は参考程度とし、記事本文の日付を正とする）。
- WebSearch が記事URLを 0 件返した場合、および取得した記事がすべて既掲載だった場合は「新着なし」として終了する（推測で内容を作らない）。

## 絶対に守るべきルール

共通ルール（`../_shared/catchup-common.md`）に加えて、このスキル固有のルール:

1. **日本語版一覧ページ（`/jp/news/`）を記事一覧取得に使わない。** JSレンダリングのため記事を十分に取得できない場合がある。代わりに RSSフィード（Step 1a）、英語版一覧ページ（Step 1b）、WebSearch（Step 1c）の順で試みる
2. **記録するURLはURL形式に応じて使い分ける**:
   - `?id=XXXX` 形式 → パスに `/jp/` を挿入した日本語版（`/jp/news/?id=XXXX`）を使う
   - スラッグ形式（`/news/<slug>`）→ `/jp/` 版が 404 になるため **英語版URLをそのまま記録する**
3. **Step 1b（英語版一覧ページ）と Step 1c（WebSearch）は RSS が非200の場合のみ使う**（RSSが正常なら常に RSS を優先）
4. **WebSearch（Step 1c）で取得した URL は必ず実在確認する**（各記事をフェッチして内容が取れたものだけを採用）

## 実行手順

### 1. 記事一覧の取得

まず `https://developer.apple.com/news/rss/news.rss` を取得し、掲載されている記事の **タイトル・URL・公開日（pubDate）・説明** を一覧として抽出する（Step 1a）。

RSSフィードが HTTP 500 などの非200ステータスを返した場合は、Step 1b（英語版一覧ページ直接取得）に切り替える。`https://developer.apple.com/news/` を WebFetch で取得し、`?id=XXXX` を含む記事URLとタイトルを抽出する。Step 1b でも記事が取得できなかった場合は Step 1c（WebSearch フォールバック）に進む。詳細は「最重要: 記事一覧の取得方法」を参照。

### 2. 重複チェック（新着記事の特定）

`content/catchup/apple-news/` ディレクトリ内の既存ファイルを確認し、すでに記録済みの記事URL（記事ID）を把握する。

```bash
ls content/catchup/apple-news/*.md 2>/dev/null
```

フィードの記事のうち、既存ファイルにまだ含まれていない記事を「新着記事」とする。重複チェックのキーは **記事URL全体**（正規化後のURL）を使う。`?id=` 形式なら `/jp/news/?id=XXXX` のURL、スラッグ形式なら英語版URL `https://developer.apple.com/news/<slug>` が一致するものを既掲載とみなす。

- 新着記事が1件もない場合は、ファイルを作成せず「新しい記事はありませんでした」と報告して終了する
- 既存ファイルが1つもない場合（初回）は、フィード上の記事をすべて新着として扱う

### 3. 各記事の要約作成

新着記事それぞれについて、記事URLから本文を取得し、日本語で2〜3行の要約を作成する。URLの形式によって取得先が異なる:
- **`?id=` 形式** → `/jp/news/?id=XXXX` の日本語版URLからフェッチする
- **スラッグ形式** → 英語版URL `https://developer.apple.com/news/<slug>` からフェッチする（`/jp/` 版は 404 のため使わない）

- フィードの説明文だけでは要約として不十分な場合があるため、記事本文を取得して要約する
- **`/jp/news/?id=XXXX` が単一記事本文ではなくニュース一覧（複数記事タイトルの羅列）を返した場合は、英語版 `https://developer.apple.com/news/?id=XXXX` にフォールバックして記事本文を取得する。** これはApple Developerサイトのサーバーサイド日本語ページがWebFetchに対してJSレンダリング結果の代わりに英語indexを返す既知の問題への対処。
  - 判定方法: レスポンスに当該記事固有の本文や日付が含まれず、代わりに複数の記事タイトル群が含まれている場合はindexページと判断する
  - 英語版でも本文が取れない場合は、RSSの `title` / `description` を一次ソースとして要約を作成する
- 記事本文が取得できなかった場合は、フィードの説明文をもとに要約する（推測で内容を作らない）
- 読んだ人が「自分のアプリ・開発に影響があるか」を判断できるように、背景や影響度（App Review ガイドライン更新・規約変更・SDK / OS 提供・提出期限など）を簡潔に添える

### 4. Markdownダイジェストの作成

新着記事を以下のフォーマットで **1つのファイル** にまとめる。

**ファイル名**: `YYYYMMDD.md`（YYYYMMDD は実行日）
**保存先**: リポジトリの `content/catchup/apple-news/`

**テンプレート**:

```markdown
---
title: "Apple Developer News キャッチアップ: YYYY-MM-DD"
---

> 取得日: YYYY-MM-DD
> ソース: [Apple Developer News](https://developer.apple.com/jp/news/)

## 今回の注目ポイント

[新着記事のうち特に重要なトピック（規約・ガイドライン更新、提出期限、新SDK / OS、WWDC など）を3〜5行でまとめる]

---

## 記事一覧

### [記事タイトル]
- **URL**: [記事URL（`?id=`形式は `/jp/news/?id=XXXX`、スラッグ形式は英語版URL）]
- **公開日**: YYYY-MM-DD
- **要約**: [2〜3行で日本語要約]

（新着記事ごとに上記ブロックを繰り返す。公開日の新しい順に並べる）
```

新着記事をすべて漏れなく含める。記事タイトルは日本語版記事ページのものをそのまま使う。

### 5. 定期実行について

Apple Developer News は不定期更新（概ね週数本、WWDC 前後は集中）なので、週1回のスケジュールが適切。

## よくある失敗と対処

| 失敗 | 対処 |
|------|------|
| `/jp/news/` 日本語版一覧ページを取得して記事が取れない | 日本語版一覧ページはJSレンダリング。RSSフィード `news/rss/news.rss`（Step 1a）または英語版一覧ページ `https://developer.apple.com/news/`（Step 1b）を使う |
| フィードURLを推測して404 | `https://developer.apple.com/news/rss/news.rss` を使う。推測しない |
| `?id=` 形式の記事URLが英語版（`/news/?id=`）のまま | パスに `/jp/` を挿入して `/jp/news/?id=` に統一する |
| スラッグ形式URL（`/news/<slug>`）に `/jp/` を挿入して 404 になる | スラッグ形式は `/jp/` 版が存在しない。英語版URL `https://developer.apple.com/news/<slug>` をそのまま記録する |
| RSSフィードが HTTP 500 を返す | Apple 側 CDN 障害の可能性。英語版一覧ページ（Step 1b: `https://developer.apple.com/news/`）に切り替える。英語版一覧ページも失敗した場合のみ WebSearch（Step 1c）を使う |
| WebSearch が存在しない記事URLを返す | Step 1c では取得した URL を必ず `/jp/news/?id=XXXX` でフェッチして実在確認する。本文が取れなかった URL は採用しない |
| `/jp/news/?id=XXXX` が単一記事ではなくニュース一覧（index）を返す | Apple側がWebFetchに対して英語indexをフォールバック返却する既知問題。英語版 `https://developer.apple.com/news/?id=XXXX` に切り替えて記事本文を取得する。英語版も失敗した場合はRSSの `title`/`description` を一次ソースとして要約を作成する |

共通の失敗（記憶での補完・重複・空ファイル等）は `../_shared/catchup-common.md` を参照。
