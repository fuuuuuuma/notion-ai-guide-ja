# Notion AI 徹底解説 2026 — 進化の全体像・他AIとの違い・MCP連携・刺さるプロンプト50選

> Notion と Notion AI が「いまどこまで進化したか」を、初心者からひと通り使っている人まで一気に追えるようにまとめた、撮影・学習用のリサーチノートです。話題になった「Notion が Claude を止めた」という件の正確な中身、他AIとの違い、実用的な使い方、刺さるプロンプト50選、AIエージェントとのMCP連携までを、出典付きで整理しています。

## ⚠️ この資料の読み方（確度について）

- **作成日**: 2026-06-09 時点の情報です。Notion は更新が速いため、最終確認は必ず公式で。
- **確度マーク**: ✅ 公式で確認済み ／ 🔶 一次情報はあるが流動的・地域や時期で変わる ／ ⚠️ 未確認・推測
- 本資料は非公式のまとめです。Notion Labs, Inc. 公式とは無関係です。
- 価格・モデル名・無料トライアル期限などは「その時点のスナップショット」です。鵜呑みにせず公式ページで照合してください。

## TL;DR（3行）

- Notion は「ドキュメント・Wiki・データベース・プロジェクト管理を1つにまとめたワークスペース」で、その中の Notion AI が 2025年9月の **Notion 3.0** で「文章を手伝うAI」から「自分の代わりに複数ステップの作業をこなす **エージェント**」へ作り変わった。✅
- 話題の「Notion が Claude を止めた」は **恒久的にやめた話ではない**。2026年6月7日に Anthropic 側の一時的な障害が起きたため、Notion が約12時間だけ Claude を切り離して別モデルに自動で振り替え、同日中に戻した、というのが正確な中身。✅
- Notion AI の強みは「自分のワークスペースの文脈を持っていること」と「GPT・Claude・Gemini を使い分けるマルチモデル設計」。さらに **公式MCPサーバー**で Claude や ChatGPT などの外部AIから Notion を読み書きできるようになっている。✅

## 目次

1. [① そもそも Notion とは？](#-そもそも-notion-とは)
2. [② Notion AI とは？](#-notion-ai-とは)
3. [③「Claude を止めた理由」の正確な中身](#-claude-を止めた理由の正確な中身)
4. [④ 他AIとの比較（単体のChatGPT/Claude/Geminiとどう違う？）](#-他aiとの比較単体のchatgptclaudegeminiとどう違う)
5. [⑤ 具体的に何に使えるのか？（ベストプラクティス＆あまり知られていない使い方）](#-具体的に何に使えるのかベストプラクティスあまり知られていない使い方)
6. [⑥ Notion AI に刺さるプロンプト50選](#-notion-ai-に刺さるプロンプト50選)
7. [⑦ 業種・副業別の事例](#-業種副業別の事例)
8. [⑧ 各種AIエージェントとのMCP連携について](#-各種aiエージェントとのmcp連携について)
9. [⑨ 今後の Notion](#-今後の-notion)
10. [➓ 出典](#-出典)
11. [未確認・注意事項](#未確認注意事項)

---

## ① そもそも Notion とは？

ひとことで言うと、**「メモも、社内Wikiも、表（データベース）も、タスク管理も、全部1つの場所でやれるアプリ」** です。公式は自分たちのことを **「オールインワンのワークスペース（all-in-one workspace）」** と表現しています。✅（[notion.com/about](https://www.notion.com/about)）

これまでは「議事録はこのアプリ」「タスクは別のアプリ」「資料はまた別のクラウド」とバラバラだったものを、Notion は1か所にまとめられるのが特徴です。ページの中にページを入れられて、表は単なる表ではなく「フィルタや並べ替えができるデータベース」として動きます。

- **開発元**: Notion Labs, Inc.（本社サンフランシスコ）✅（[notion.com/about](https://www.notion.com/about)）
- **創業**: 2013年。CEO は **Ivan Zhao（イヴァン・チャオ）**。🔶（創業者の正確な人数・全氏名は公式 About に明記がなく、Simon Last らの名前や、2018年に3人目の共同創業者兼COOとして Akshay Kothari が参画した点は二次情報ベース。[Wikipedia](https://en.wikipedia.org/wiki/Notion_(productivity_software)) / [Contrary Research](https://research.contrary.com/company/notion)）
- **有名なエピソード**: 2015年に資金難とコードの作り直しで一度頓挫しかけ、**京都に拠点を移してアプリをゼロから作り直した**「京都ピボット」を経て、2018年に Notion 2.0 で「オールインワンのワークスペース」へ転換しました。🔶（二次情報。[Wikipedia](https://en.wikipedia.org/wiki/Notion_(productivity_software))）
- **利用規模**: 「ユーザー数◯◯万人」「企業価値◯◯億ドル」といった数字は広く語られますが、公式の About・製品ページでは具体的な数値を確認できませんでした。⚠️ 動画などで数字を出すときは「未確認」前提で扱うのが安全です。

> つまり Notion は「土台となる万能ワークスペース」。この土台の上にAIが乗ったものが、次に説明する Notion AI です。

---

## ② Notion AI とは？

Notion AI は、その Notion のワークスペースの中に組み込まれたAIです。公式は **「あなたの中に組み込まれた、パーソナライズされた相棒（your built-in, personalized teammate）」** と説明しています。✅（[notion.com/help/notion-ai-faqs](https://www.notion.com/help/notion-ai-faqs)）

ふつうのチャットAIと決定的に違うのは、**「あなたのワークスペースの中身（ページ・データベース・つないだ外部アプリ）を見たうえで答えてくれる」**点です。

### Notion AI の主な機能（公式に挙がっているもの）

- **Notion Agent（エージェント）**: あなたの代わりに動く。Notion・連携アプリ・Webの文脈を使い、複数ステップの作業（ページやDBの作成・更新まで）をやり切る。✅（[notion.com/product/ai](https://www.notion.com/product/ai)）
- **Enterprise Search（横断検索）**: Notion 本体＋Slack・Google Drive・GitHub などの連携ツール＋Webを、1つの質問でまたいで検索する。✅（[notion.com/product/ai](https://www.notion.com/product/ai)）
- **AI Meeting Notes（議事録・ベータ）**: 会議をその場で文字起こしし、要約とアクション項目を抽出。専用ボットを会議に呼ばなくてよい。✅（[notion.com/help/ai-meeting-notes](https://www.notion.com/help/ai-meeting-notes)）
- **Research Mode（リサーチモード）**: ワークスペース＋連携ツール＋Webを横断し、最大5分ほどバックグラウンドで多段検索して、保存・共有できるレポート（ブリーフ）を作る。✅（[notion.com/help/research-mode](https://www.notion.com/help/research-mode)）
- **AI Autofill（データベース自動入力）**: 表の各行のプロパティ（要約・要点・タグ・翻訳など）をAIが自動で埋める。✅（[notion.com/help/autofill](https://www.notion.com/help/autofill)）
- **文章まわり**: 下書き・要約・翻訳・トーン変更・文法修正など。画像生成（ベータ）も。✅（[notion.com/help/notion-ai-faqs](https://www.notion.com/help/notion-ai-faqs)）

### いつ・どう進化してきたか（タイムライン）

- **2022年11月 / 2023年2月**: Notion AI をアルファ公開 → 一般提供。最初は文章作成支援が中心。🔶（公式ブログに経緯あり。ローンチ時の正確なモデル名は公式で明言なし＝⚠️。[notion.com/blog/behind-the-scenes-notion-ai](https://www.notion.com/blog/behind-the-scenes-notion-ai)）
- **2025年9月18日 — Notion 3.0 / Notion Agent**: 「Notion AI をゼロから **エージェント** として作り直した」最大級のアップデート。エージェントは1回あたり最長20分の自律作業ができ、一度に数百ページをまたいで更新・作成できる。✅（[notion.com/blog/introducing-notion-3-0](https://www.notion.com/blog/introducing-notion-3-0)）
- **2026年1月20日 — Notion 3.2**: ユーザーが **GPT-5.2 / Claude Opus 4.5 / Gemini 3** からモデルを選べるようになり、**Auto** が自動で最適モデルを選ぶように。モデルを切り替えても文脈は保持される。✅（[notion.com/releases/2026-01-20](https://www.notion.com/releases/2026-01-20)）
- **2026年2月24日 — Notion 3.3 / Custom Agents**: スケジュールやトリガーで24時間自走する「カスタムエージェント」を実装。自然言語で説明すると、AIがエージェントを組み立ててくれる。✅（[notion.com/releases/2026-02-24](https://www.notion.com/releases/2026-02-24)）

### 料金（2026年6月・日本表示）

公式の料金ページ（[notion.com/pricing](https://www.notion.com/pricing)）を日本からアクセスすると、日本円・月額で次の通りでした。✅

| プラン | 料金（公式ページ実測・JPY月額） | AIまわり |
|---|---|---|
| Free | ¥0 | AIは限定回数のお試しのみ |
| Plus | ¥1,650 | 同じく限定トライアル |
| Business（おすすめ表示） | ¥3,150 | Notion Agent / AI議事録 / Notion AI コア込み、Enterprise Search（ベータ） |
| Enterprise | 要問い合わせ（カスタム） | 全AI機能＋ゼロデータ保持など |

- Notion AI は **別売アドオンではなく Business・Enterprise に内包**されています。Free・Plus は限定トライアル扱い。✅（[notion.com/help/notion-ai-faqs](https://www.notion.com/help/notion-ai-faqs)）
- カスタムエージェントには「1,000 Notionクレジットあたり $10」という従量課金の記載があります。✅（[notion.com/pricing](https://www.notion.com/pricing)）
- **ドル建ての金額・年払い割引の正確な数値は、今回の日本アクセスでは公式実測として取れませんでした。⚠️** 表示地域・通貨・支払い周期で変わるので、海外価格を出すときは要再確認です。

---

## ③「Claude を止めた理由」の正確な中身

ここが今回いちばん誤解されやすいところなので、最初に結論を出します。

> **「Notion が Claude（Anthropic）を恒久的に止めた」というのは誤りです。** 正確には「2026年6月7日に Anthropic 側で一時的な障害が起き、Notion が約12時間だけ Claude を切り離して別モデルに自動で振り替え、同日中に元へ戻した」という出来事です。✅

### 何が起きたのか（時系列）

- **2026年6月7日（日）早朝**、Notion の公式ステータスアカウント **@notionstatus** が障害を告知。その投稿は X で約1,200回リポストされ、注目を集めました。✅（[TechCrunch 2026-06-07](https://techcrunch.com/2026/06/07/notion-restores-access-to-anthropic-after-service-disruption/)）
- 原因は **Anthropic の Opus 4.7／4.8 モデルのパフォーマンス低下**。これにより Notion AI のリクエスト失敗率が跳ね上がりました。✅
- Notion は対応として、**モデルピッカーから Anthropic の全モデルを一時的に無効化**し、自動で他のモデルへ振り替えました。✅（[FourWeekMBA](https://fourweekmba.com/ai-anthropic-claude-outage-notion-multi-model-routing/)）
- **同日午後には復旧**。トータルでおよそ12時間の出来事でした。✅（[AI Weekly](https://aiweekly.co/alerts/notion-cuts-anthropic-access-restores-in-12-hours)）

### 当事者のコメント

- **Notion（プロダクト責任者 Max Schoening）**: これは「一時的なサービス障害」であり、モデルの品質問題ではない、という趣旨。「こういうことは起きる。Notion にも、GitHub にも、AWS にも起きる」と述べ、注目度の高さに驚いた（astonished）とコメントしています。✅（[TechCrunch](https://techcrunch.com/2026/06/07/notion-restores-access-to-anthropic-after-service-disruption/)）
- **Anthropic**: 「短時間のインフラ問題で複数の Claude モデルにエラーが増えたが、すでに解決済み」と説明。✅

### この件から学べること（むしろこっちが本題）

「止めた理由」を一言で表すなら **「Anthropic 側が一時的にコケたから、ユーザー体験を守るために切り離した」** です。重要なのは、その裏返しとして次が言えること。

- Notion は **マルチモデル設計**（GPT・Claude・Gemini を使い分け）なので、**1社のAIが落ちても、別モデルに自動で振り替えて止まらずに済んだ**。✅
- これは「特定のAIモデル1社に全部を預けるリスク」と「複数モデルをまとめて束ねる層（オーケストレーション）の価値」を示した事例として報じられています。🔶（[Windows News](https://windowsnews.ai/article/notion-ai-restores-claude-access-after-opus-errors-a-cloud-supply-chain-lesson.423650)）

> 撮影メモ: 「Claude を止めた理由」というタイトルはフックとして強いですが、本編では必ず「恒久停止ではなく12時間の一時切り離し」「原因は Anthropic 側の障害」「だから Notion は止まらなかった＝マルチモデルの強み」という訂正をセットで語らないと、ファクト面で破綻します。

---

## ④ 他AIとの比較（単体のChatGPT/Claude/Geminiとどう違う？）

「Notion AI があれば ChatGPT や Claude はいらない？」という質問はよく出ます。結論は **「役割が違うので使い分け」** です。

### まず大前提：Notion AI の“中身”は他社モデル

Notion AI は独自モデルを一から作っているわけではなく、**Notion がホストするモデルに加えて、Anthropic や OpenAI などが提供するモデルを使っている**と公式が明記しています。✅（[notion.com/help/notion-ai-security-practices](https://www.notion.com/help/notion-ai-security-practices)）現在はユーザーが GPT-5.2 / Claude Opus 4.5 / Gemini 3 から選ぶか、Auto に任せられます。✅（[notion.com/releases/2026-01-20](https://www.notion.com/releases/2026-01-20)）

### 比較表

| 観点 | Notion AI | 単体の ChatGPT / Claude / Gemini |
|---|---|---|
| 得意なこと | 自分のワークスペース（ページ・DB・つないだアプリ）の文脈で答える／作る | 自由な発想・長い推論・専門的な対話 |
| 文脈の持ち方 | 社内ドキュメントや議事録を“そのまま”材料にできる ✅ | 基本は自分で貼り付けた情報の範囲 |
| 外部連携 | Slack・Drive・GitHub などをコネクターで横断検索 ✅ | 単体ではアプリ横断は限定的（別途連携が必要） |
| モデル選択の自由 | 用意された数モデルから選ぶ（固定リスト）🔶 | 各社の最新モデルやパラメータを細かく選べる |
| 障害への強さ | マルチモデルで自動振り替え（6月の件が実証）✅ | その1社が落ちると止まる |
| 細かい制御 | プロダクトとして抽象化（生の制御は弱め）⚠️ | system prompt・温度・長文制御などが自由 |

> ⚠️ 「細かい制御が弱い／モデル選択が限定的」は、公式仕様（選べるモデルが固定リストである点）から導いた評価で、個別ベンチマークの一次出典があるわけではありません。「仕様上そうなる」レベルの理解にとどめてください。

### 使い分けのめやす

- **社内の情報をもとに、まとめる・探す・作る** → Notion AI が圧倒的にラク（文脈を持っているから）。
- **ゼロから深く考える・込み入った相談・コードのガチ開発** → 単体の ChatGPT / Claude / Gemini のほうが自由度が高い。
- **両取り** → 後述のMCP連携で「Claude や ChatGPT から Notion を読み書きさせる」と、両方のいいとこ取りができます。

---

## ⑤ 具体的に何に使えるのか？（ベストプラクティス＆あまり知られていない使い方）

> 章タイトルはご依頼の「裏技集」を、誇張を避けて「ベストプラクティス＆あまり知られていない使い方」に置き換えています。中身はすべて公式ドキュメントに載っている機能です。

### 0. まず基本（初心者がいちばん混乱するところ）

- **呼び出し方**: ページ右下の丸いAIアイコン、または **`Shift + Cmd + J`（Mac）/ `Shift + Ctrl + J`（Windows）** でどこからでも起動。✅（[notion.com/help/guides/everything-you-can-do-with-notion-ai](https://www.notion.com/help/guides/everything-you-can-do-with-notion-ai)）
- **2つの頼み方**:
  - 今ある文章を直す → 文章を**選択して「Ask AI（AIに依頼）」**。
  - ゼロから書く → 空行で**スペースキー**、または **`/AI`** でAIブロックを挿入。✅（[notion.com/help/guides/notion-ai-for-docs](https://www.notion.com/help/guides/notion-ai-for-docs)）

### A. データベースの「AI Autofill」を仕込む（効果がいちばん大きい）

表（データベース）のプロパティに、AIが毎回自動で要約・タグ付け・翻訳を入れてくれる設定です。

- **2種類ある**:
  - **Basic Autofill** … その行の中身“だけ”を使う軽量版。Web検索や他ページ参照はしない。Business/Enterprise ではクレジット消費なし。✅
  - **Custom Agent Autofill** … Web・ワークスペース横断や条件分岐（例「StatusがIn Progressのときだけ埋める」）ができる強力版。クレジット消費。✅
  （[notion.com/help/autofill](https://www.notion.com/help/autofill)）
- **設定手順（Basic）**: プロパティ名にホバー → クリック → 「AI Autofill」→ Summary / Translate / Key info / Custom から選ぶ → 実行タイミングを決めて保存。✅
- **実行タイミングが選べる**: 手動 / ページ作成時 / **編集時（編集の5分後に自動更新）** / スケジュール。「Update all pages」で全行一括更新も。✅
- **できないこと**: ページ・オートメーション・フォーム・チャート・DBテンプレの“作成”はAutofillではできない。✅

### B. テンプレートにAIブロックを埋め込む（自動化の隠れた近道）

`/summarize`（要約）と `/action items`（やることリスト抽出）のブロックを、**データベースのテンプレートに直接埋め込んでおく**と、毎回の議事録に自動で要約とアクションリストが付きます。誰もプロンプトを打たなくていいのがポイント。✅（[notion.com/help/guides/notion-ai-for-docs](https://www.notion.com/help/guides/notion-ai-for-docs)）

### C. 「@」で他ページを参照させる

`@[ページ名]` でスタイルガイドや過去資料を参照させられます。例: 「この内容をスタイルガイド @[ブランドガイド] に合わせて直して」。検索範囲は「All sources」ドロップダウンで特定のソースに絞れます。✅

### D. Research Mode の使い分け

- 競合・市場・業界ニュースを調べるなら **Web検索オン**、社内情報だけに集中したいなら **オフ**。✅
- 最大5分バックグラウンドで回るので、待つ間も別作業を進められます。✅（[notion.com/help/research-mode](https://www.notion.com/help/research-mode)）

### E. プロンプトの質を上げる4ステップ（公式ガイド準拠）

1. **ゴールを明確に** → 2. **具体的に** → 3. **文脈を渡す** → 4. **出力形式を指定**。
- 悪い例: 「Q2キャンペーンについて書いて」
- 良い例: 「役員向けの取締役会更新として、Q2マーケ目標を1段落で。トーンはプロフェッショナル、100語以内」✅
- コツ: 一発で完成を狙わず、「もっと短く」「トーンを温かく」「末尾にアクション項目を追加」と追い込む。AIは“ほぼ書き終えた下書きの仕上げ”が得意。✅

---

## ⑥ Notion AI に刺さるプロンプト50選

> 各行は「英語プロンプト → 日本語の使いどころ」。**★は公式ドキュメント掲載の実例**、無印は公式の機能・カテゴリに沿って初心者向けに具体化したテンプレート例です。`[topic]` などは自分の文脈に置き換えて使ってください。Notion AI は日本語でも動きますが、形式やトーンは指定するほど安定します。

### A. 文章作成・編集（Writing）

1. `Make this sound more professional` ★ → 文章をプロっぽいトーンに。
2. `Create a paragraph covering this content` ★ → 箇条書きメモを段落文に整える。
3. `Rewrite this for clarity using shorter sentences, but keep the meaning` → 意味を保ったまま短文化。
4. `Adjust the tone of this passage to be warm and friendly` → トーンを温かく・親しみやすく。
5. `Fix grammar and spelling without changing the meaning or formatting` → 体裁を変えず誤字脱字と文法だけ修正。
6. `Shorten this to under 150 words while keeping the key points` → 要点を残して150語以内に圧縮。
7. `Draft an internal announcement with a subject line, key message, and action items` → 件名・要点・アクション付き社内告知。
8. `Write a step-by-step SOP with numbered steps and a checklist` → 番号付き手順＋チェックリストの作業手順書。

### B. 要約（Summarizing）

9. `Summarize the content of this page in one short sentence` ★ → ページを1文で要約（DB要約に最適）。
10. `Summarize this information in a table` ★ → 情報を表形式で要約。
11. `Write a 2-sentence TL;DR, then list 5-7 key points with why each matters` → TL;DR＋重要度コメント付き要点。
12. `Turn this call transcript into formal meeting minutes organized by topic` → トランスクリプトをトピック別の正式議事録に。
13. `Compare these two sets of notes and list agreements, conflicts, and gaps` → 2つのメモを比較し一致/対立/抜けを抽出。
14. `Give me a one-paragraph executive summary for a busy manager` → 多忙な上司向けの1段落サマリー。

### C. データベース・Autofill（Database）

15. `Search this page for action items and create a bulleted list of tasks we need to do` ★ → アクション項目を箇条書き抽出。
16. `Create a numbered list of the three main takeaways from this page` ★ → 主要な学び3つを番号付きで。
17. `Search this page for any potential problems, risks, or blockers, and list them briefly` ★ → リスク・ブロッカーを簡潔抽出。
18. `Suggest some possible milestones for this project or goal` ★ → プロジェクトのマイルストーン案。
19. `Categorize this entry using only these options: [A], [B], [C]` → 指定の選択肢だけでタグ付け。
20. `Write a one-sentence SEO meta description based on this page` → SEOメタディスクリプションを自動生成。
21. `Translate this page's title into Japanese` → タイトルを翻訳プロパティに自動入力。
22. `Extract the company name and contact email from this note` → メモから会社名と連絡先を抜き出す。

### D. リサーチ（Research）

23. `Pull out the five most common themes from this data` ★ → データから頻出テーマを5つ抽出。
24. `Research current market trends for [topic] and create a saved brief with sources` → Research Modeで出典付きブリーフ。
25. `Synthesize information from these pages and flag any contradictions` → 複数ページを統合し矛盾を指摘。
26. `Find the latest decision we made about [topic] and flag anything superseded` → 最新の意思決定を特定し古い決定を警告。
27. `List 5 reputable sources I should read about [topic] with one-line summaries` → 読むべき情報源を要約付きで提案。

### E. 議事録・会議（Meetings）

28. `Generate an executive summary, key decisions, and action items with owners and due dates` → 決定事項＋担当/期日付きアクション。
29. `Extract only the action items as a checklist with an owner for each` → アクションだけを担当付きチェックリストに。
30. `List the open questions raised but not resolved in this meeting` → 未解決の論点だけを抽出。
31. `Draft a follow-up email summarizing what we agreed in this meeting` → 合意内容のフォローアップメール下書き。

### F. プロジェクト管理（Project management）

32. `Break this goal into 5-10 sequenced tasks with rough estimates and dependencies` → 目標を依存関係付きタスクに分解。
33. `Build a phased project timeline with milestones and flag schedule risks` → フェーズ別タイムライン＋リスク。
34. `Group these tasks by priority and recommend the top three to do first` → 優先度別に並べ、最初の3件を提案。
35. `Plan a sprint: recommend backlog items that fit our capacity and set a sprint goal` → キャパに合うスプリント計画。
36. `Draft a status update for stakeholders: done, in progress, blockers, next steps` → 関係者向けステータス更新。

### G. マーケティング・SNS（Marketing）

37. `Brainstorm 10 content ideas for [audience] about [topic]` → 想定読者×テーマで企画10案。
38. `Repurpose this blog post into 5 short social media posts` → 記事をSNS投稿5本に転用。
39. `Write 3 subject line variations for this email, optimized for open rate` → 開封率狙いの件名3案。
40. `Draft a campaign brief with goal, audience, channels, and KPIs` → 目的/対象/チャネル/KPI入り要件書。
41. `Analyze these survey responses for sentiment and the top recurring themes` → アンケートの感情分析と頻出テーマ。
42. `Turn this long script into a 60-second short-video outline with a strong hook` → 台本を冒頭フック付きショート構成に。

### H. コード・ドキュメント（Code & Docs）

43. `Write a Notion formula that [does X], and explain it in plain English with edge cases` → Notion数式を作り平易に解説。
44. `Outline a long-form doc with H1/H2/H3 headings and a short description per section` → 見出し階層付き長文アウトライン。
45. `Turn these rough notes into a polished page with headings and a summary` → 雑メモを整ったページに。
46. `Document this process as a step-by-step guide for a new team member` → 新人向け手順ドキュメント化。
47. `Answer this question using only our workspace pages and cite the sources` → ワークスペース限定Q&A（出典付き）。

### I. 翻訳・言語（Translation）

48. `Translate this page into Japanese, keeping formatting and leaving proper nouns untranslated` → 体裁保持＋固有名詞そのままで翻訳。
49. `Give me synonyms and a short definition for this word` ★ → 同義語と短い定義。
50. `Rewrite this in polite Japanese business style (敬語) suitable for a client email` → 取引先メール向けの敬語にリライト。

> ★（公式実例）は出典: [notion.com/help/guides/notion-ai-for-docs](https://www.notion.com/help/guides/notion-ai-for-docs) ／ [notion.com/help/guides/5-ai-prompts-to-surface-fresh-insights-from-your-databases](https://www.notion.com/help/guides/5-ai-prompts-to-surface-fresh-insights-from-your-databases)。無印は公式機能の範囲で作ったテンプレートで、固有名詞や数値は入れていません。

---

## ⑦ 業種・副業別の事例

> 出典付き＝Notion 公式の顧客事例（数値はサイト記載）。出典なし＝**一般的な活用例**（固有名詞・数値は作っていません）。

### 公式の顧客事例（出典あり）

- **Remote（HRテック）**: 社内ナレッジの調べ物を Q&A で即解決。「以前は1件最大10分」→「Q&Aなら数秒」。ある社員は「1日10〜20分の節約」と回答。✅（[notion.com/customers/remote](https://www.notion.com/customers/remote)）
- **Braintrust**: カスタムエージェントを3つ構築（競合インテリジェンス／顧客実績トラッキング／使用量ベースの営業アラート）。「Slack更新1件あたり20分以上の節約」。✅（[notion.com/customers/braintrust](https://www.notion.com/customers/braintrust)）
- **OpenAI**: レポート準備が「週1時間以上」短縮。✅（[notion.com/customers](https://www.notion.com/customers)）
- **Ramp**: 情報探しが減り「チームが約3倍速く動く」。✅（[notion.com/customers](https://www.notion.com/customers)）
- **dbt Labs**: ナレッジ集約で「ツールスタックを$35k以上節約」。✅（[notion.com/customers](https://www.notion.com/customers)）

### 役割・業種別の活用パターン（公式 use-cases 記載）

（[notion.com/product/ai/use-cases](https://www.notion.com/product/ai/use-cases)）

- **カスタマーサポート**: サポート用Slackを監視 → ヘルプセンターを検索 → スレッドに出典付きで簡潔回答。
- **プロダクトマネジメント**: 利用状況やアカウント健全性から「ケーススタディ向けの理想顧客」を特定するエージェント。
- **セキュリティ**: runbookを読み、各種ツールを横断検索し、調査サマリーをまとめてアラートをトリアージ。
- **オペレーション/HR**: 新入社員オンボーディングのワークフロー自動化。
- **マネジメント**: チーム横断の更新を優先度付きで週次自動レポート。
- **コンサル**: 会議トランスクリプトと資料からクライアントのプロジェクトスコープを起案。

### 副業・個人クリエイター向け（一般的な活用例）

> ここからは特定の出典ではなく、公式機能から構成した一般的な活用イメージです。

- **YouTuber / コンテンツ制作者**: 台本のアウトライン、ネタ出し、既存動画から X・スレッド投稿への転用、コンテンツカレンダーDBの自動入力。
- **ブロガー / note 運営**: 長文のTL;DR化、見出し構成案、トーン調整、SEOディスクリプションを Custom Autofill で量産。
- **小規模EC / 物販**: 商品DBの「商品説明」を統一フォーマットで自動生成、レビューの要約・感情分析。
- **個人開発エンジニア**: 仕様メモの整理、議事録→タスク化、数式作成補助、ドキュメントのQ&A化。
- **マーケター / フリーランス**: 企画ブレスト、競合リサーチ（Research Mode＋Web）、提案書の下書き。
- **学生 / 知識労働者**: クリップ記事の要約、研究メモの構造化、レポートのアウトライン。

---

## ⑧ 各種AIエージェントとのMCP連携について

ここは少し上級ですが、Notion の進化を語るうえで外せないテーマです。**MCP（Model Context Protocol）** は、AIエージェントと外部ツールをつなぐ共通規格のこと。Notion はこのMCPに **3つの方向** で関わっています。

### 方向1: Notion 公式 MCP サーバー（外部AI → Notion を読み書き）

Claude や ChatGPT、Cursor などの外部AIから、あなたの Notion を「あなたと同じように」読み書きさせられます。Notion が **MCPサーバーをホスト**しているので、各AIツールから接続URLを登録するだけです。✅

- **接続URL**: 推奨（Streamable HTTP）= `https://mcp.notion.com/mcp` ／ レガシー（SSE）= `https://mcp.notion.com/sse`。✅（[developers.notion.com/guides/mcp/get-started-with-mcp](https://developers.notion.com/guides/mcp/get-started-with-mcp)）
- **認証**: ユーザーごとの **OAuth**（ワンクリック認可）。あなたが普段アプリで持っている権限の範囲で動きます。無人の完全自動化には使えません。✅
- **クライアント別の例**（公式ドキュメント記載）:
  - **Claude Code**: `claude mcp add --transport http notion https://mcp.notion.com/mcp` → `/mcp` でOAuth。✅
  - **Cursor**: Settings → MCP で `{"mcpServers":{"notion":{"url":"https://mcp.notion.com/mcp"}}}` を追加。✅
  - **ChatGPT**: Connectors に同じURLを追加してOAuth。✅
  - **Claude Desktop**: Settings → Connectors で同URL（Pro/Max/Team/Enterprise プラン）。✅
- **設計の工夫**: 旧来のAPIをそのまま1:1で渡すのではなく、AIが扱いやすい「Notion風Markdown」でやり取りする方式に。Markdownのほうがトークンあたりの情報密度が高く、往復回数とコストを減らせるため、と公式が説明しています。✅（[notion.com/blog/notions-hosted-mcp-server-an-inside-look](https://www.notion.com/blog/notions-hosted-mcp-server-an-inside-look)）
- 自己ホスト版のオープンソース（[github.com/makenotion/notion-mcp-server](https://github.com/makenotion/notion-mcp-server)）もありますが、公式は「リモート版を優先しており、ローカル版は将来サンセットの可能性」と明記。🔶

### 方向2: Notion AI コネクター（Notion AI → 外部アプリを検索）

逆に、Notion AI 側から外部アプリの中身を検索・引用する機能です。✅（[notion.com/help/notion-ai-connectors](https://www.notion.com/help/notion-ai-connectors)）

- **つなげるアプリ（公式ヘルプで確認できた範囲）**: Slack、Microsoft Teams、Google Drive、Microsoft SharePoint & OneDrive、Jira、GitHub、Linear、Gmail、Microsoft Outlook、Notion Mail、Notion Calendar、Google Calendar。✅
- **プラン**: サードパーティ接続は **Business / Enterprise が必要**（Notion Mail / Notion Calendar は例外的に全プラン）。コンテンツの取り込みに最大72時間かかる場合あり。✅

### 方向3: Custom Agent が外部MCPを呼ぶ（Notion → 外部ツール）

Notion 3.3 のカスタムエージェントは、Slack・Notion Mail・Notion Calendar に加え、**MCP経由で Linear・Figma・HubSpot などのツール**と連携できます。つまり Notion 側が「MCPクライアント」として外部を叩く方向です。✅（[notion.com/releases/2026-02-24](https://www.notion.com/releases/2026-02-24)）

> まとめ: **①外部AI→Notion（サーバー）／②Notion AI→外部（コネクター）／③Notionエージェント→外部MCP（クライアント）** の3方向。Notion が「読まれる側」でも「読みに行く側」でもハブになりつつある、というのがポイントです。

---

## ⑨ 今後の Notion

公式の発表やリリースノートから読み取れる方向性です。

- **エージェント路線の深化**: Notion 3.0 で「近日提供」と予告された Custom Agents は 3.3 で実装済み。今後は「スケジュール/トリガーで24時間自走するエージェント」がより一般的なワークフローに広がっていく見込み。✅（[notion.com/blog/introducing-notion-3-0](https://www.notion.com/blog/introducing-notion-3-0) / [notion.com/releases/2026-02-24](https://www.notion.com/releases/2026-02-24)）
- **MCPエコシステムへの関与**: 公式ブログは「MCP機能を拡張し続ける」とし、**信頼できるMCPサーバー/クライアントのマーケットプレイス**や**サーバー・ディスカバリの仕組み**づくりに協力していくと表明。✅（[notion.com/blog/notions-hosted-mcp-server-an-inside-look](https://www.notion.com/blog/notions-hosted-mcp-server-an-inside-look)）
- **マルチモデルの継続**: GPT・Claude・Gemini を束ねる Auto 選択は今後も中核。6月の障害対応が示した通り、「1社が落ちても止めない」設計が強みとして打ち出されていく見込み。🔶
- **周辺プロダクトの統合**: Notion Mail（2025-04）、Notion Calendar（2024-01、買収元 Cron は2022-06）など、メール・カレンダーまで取り込み、AIで横串を通す方向。✅（[notion.com/blog/introducing-notion-mail](https://www.notion.com/blog/introducing-notion-mail) / [notion.com/blog/introducing-notion-calendar](https://www.notion.com/blog/introducing-notion-calendar)）
- **未確認の項目**: データベース行単位の権限、追加のAIコネクター、さらなるMCP連携などが「今後」として語られていますが、具体的な提供時期は二次情報中心で⚠️未確認です。

---

## ➓ 出典

### Notion 公式（一次情報）

- About / 会社概要: https://www.notion.com/about
- AI 製品ページ: https://www.notion.com/product/ai
- AI ユースケース: https://www.notion.com/product/ai/use-cases
- 料金: https://www.notion.com/pricing
- Notion AI FAQ: https://www.notion.com/help/notion-ai-faqs
- AI セキュリティ慣行（利用モデルの記載）: https://www.notion.com/help/notion-ai-security-practices
- AI Autofill: https://www.notion.com/help/autofill
- Research Mode: https://www.notion.com/help/research-mode
- AI Meeting Notes: https://www.notion.com/help/ai-meeting-notes
- できること一覧: https://www.notion.com/help/guides/everything-you-can-do-with-notion-ai
- AI for docs（プロンプト実例）: https://www.notion.com/help/guides/notion-ai-for-docs
- DB向け5プロンプト: https://www.notion.com/help/guides/5-ai-prompts-to-surface-fresh-insights-from-your-databases
- AI コネクター: https://www.notion.com/help/notion-ai-connectors
- Notion 3.0 発表ブログ: https://www.notion.com/blog/introducing-notion-3-0
- リリースノート 3.2（モデル選択）: https://www.notion.com/releases/2026-01-20
- リリースノート 3.3（Custom Agents）: https://www.notion.com/releases/2026-02-24
- Notion AI 誕生の裏側: https://www.notion.com/blog/behind-the-scenes-notion-ai
- MCP ドキュメント: https://developers.notion.com/docs/mcp
- MCP 接続ガイド: https://developers.notion.com/guides/mcp/get-started-with-mcp
- ホスト型MCPの設計解説: https://www.notion.com/blog/notions-hosted-mcp-server-an-inside-look
- 顧客事例（Remote / Braintrust / OpenAI / Ramp / dbt Labs）: https://www.notion.com/customers
- Notion Mail: https://www.notion.com/blog/introducing-notion-mail
- Notion Calendar: https://www.notion.com/blog/introducing-notion-calendar

### X（一次情報・話題の温度感）

- @NotionHQ（2026年4月の大型アップデート告知）: https://x.com/NotionHQ/status/2049924580484235461
- @NotionHQ（Plan Mode 導入）: https://x.com/NotionHQ/status/2047420542454829117
- @ivanhzhao（CEO の Custom Agents 解説）: https://x.com/ivanhzhao/status/2026347354333295105
- @NotionHQ（People directory 参照などの最新ワークフロー）: https://x.com/NotionHQ/status/2064095767724519911
- @NotionHQ（提携プロバイダとサブプロセッサ公開への言及）: https://x.com/NotionHQ/status/1955764069689929980
- フック投稿（@NotionStatus による6月7日の障害告知）: https://x.com/NotionStatus/status/2063477745796161904

### 報道・二次情報（6月のインシデント／価格補足など）

- TechCrunch（Anthropic 障害からの復旧）: https://techcrunch.com/2026/06/07/notion-restores-access-to-anthropic-after-service-disruption/
- VentureBeat（GPT-4.1 と Claude 3.7 の追加）: https://venturebeat.com/ai/notion-bets-big-on-integrated-llms-adds-gpt-4-1-and-claude-3-7-to-platform
- FourWeekMBA（マルチモデル・ルーティング解説）: https://fourweekmba.com/ai-anthropic-claude-outage-notion-multi-model-routing/
- AI Weekly（12時間で復旧）: https://aiweekly.co/alerts/notion-cuts-anthropic-access-restores-in-12-hours
- Windows News（クラウド供給網の教訓）: https://windowsnews.ai/article/notion-ai-restores-claude-access-after-opus-errors-a-cloud-supply-chain-lesson.423650
- aibase（噂の打ち消し）: https://news.aibase.com/news/28707
- TechCrunch（Notion Mail）: https://techcrunch.com/2025/04/15/notion-releases-its-ai-driven-email-inbox/
- Wikipedia（沿革・創業者）: https://en.wikipedia.org/wiki/Notion_(productivity_software)

---

## 未確認・注意事項

- ⚠️ **「Claude を恒久的に止めた」は事実ではない**。実際は2026年6月7日の約12時間の一時的な無効化（原因は Anthropic 側の障害）。タイトルで煽る場合も本編で必ず訂正すること。
- ⚠️ **Notion の総ユーザー数・企業価値**は公式一次情報で裏が取れず未確認。数字を出すなら「未確認」前提で。
- ⚠️ **Notion AI の正式提供開始日／ローンチ時の正確なモデル名**は公式で明言されておらず未確認。
- ⚠️ **ドル建ての価格・年払い割引額**は日本アクセスの公式ページでは取得できず未確認。地域・通貨・支払い周期で変動。
- 🔶 **Custom Agents の無料トライアル（〜2026年5月3日）**は本資料作成時点（6月9日）で期限後。最新の課金条件は公式で要再確認。
- 🔶 **Anthropic コネクタ利用に必要な有料プラン価格（$20/月という記載）**は二次情報で、Anthropic 公式での直接確認は未実施。
- 🔶 **AI コネクターの「coming soon」アプリ群**（Salesforce / Zendesk / Box 等）は検索結果由来で、公式ヘルプ本文では未確認。
- 🔶 モデル名・機能・価格は更新が速い領域です。撮影・公開の直前に公式ページで最終確認することを推奨します。

---

*この資料は公開用のリサーチノートです。内容の正確性には配慮していますが、最終的な判断は各公式情報をご確認ください。*
