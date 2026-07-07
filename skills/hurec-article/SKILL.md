---
name: hurec-article
description: HUREC（連動性トレーナー/BACK AGING）の記事・LP・ブログを伊藤さん水準で執筆する。症状別記事・理論解説・競技別記事・連動性ラボ記事を作る時に使う。
---

# HUREC記事制作スキル

HUREC独自理論に立脚した記事を「伊藤さんが書いたレベル」で制作する。

## 必ず参照する知識（Claude/Codex共通）
- `reference/hurec-knowledge/README.md` … Claude Codeの永続メモリをCodexでも読めるようにした索引。HUREC依頼では最初に見る。
- `reference/hurec-knowledge/reference-hurec-doc-style.md` … 記事・提案書・LP・スライドの型、品質基準、デザインシステム。
- `reference/hurec-knowledge/reference-hurec-glossary.md` … 用語の正確な表記（始点8/骨格タイプ16/力点/連動性/BACK AGING全大文字 等）。
- `reference/hurec-knowledge/reference-rendousei-textbook-notes.md` … 連動性トレーナー資格者レベルの理論。
- `reference/hurec-knowledge/reference-ito-speaking-style.md` … 伊藤さんの語り口・口癖・比喩・CTA。
- `reference/hurec-knowledge/reference-hurec-positioning-principle.md` … 自己紹介・提案・資料で、相手の土俵に立たずHURECだけの専門領域を狭く置く原則。
- 必要に応じて `reference/hurec-knowledge/reference-hurec-communication-values.md`、`reference/hurec-knowledge/reference-hurec-people-org.md`、`reference/hurec-knowledge/reference-hurec-radio.md`、`reference/hurec-knowledge/feedback-*.md`、`reference/hurec-knowledge/project-*.md` も読む。
- `reference/HUREC_ナレッジパック.md` と `reference/HUREC用語集.md` … 持ち運び用の要約・用語集。急ぎの全体把握に使う。
- `draft/web-articles/text/` … 公式サイト記事テキスト。構成・専門表現・客向け用語の最優先参照。
- `draft/youtube-transcripts/basic-theory/` と `draft/youtube-transcripts/textbook-videos/` … 連動性理論の講義・資格者向け説明。
- `draft/youtube-transcripts/` と `draft/standfm-transcripts/` … 伊藤さんの語り口・比喩・事例探し。
- 公開コンテンツの正式用語は対外表記（連動性トレーニング/療法、リスタート）を使う。

Claudeメモリ名との対応: `reference-hurec-doc-style`、`reference-hurec-glossary`、`reference-rendousei-textbook-notes`、`reference-ito-speaking-style` はすべて `reference/hurec-knowledge/` 配下に同名でミラーされている。

## 記事の型（連動性ラボ/BACK AGING LAB）
1. 目次
2. 一般情報で信頼（◯◯とは：概要/原因/症状/診断/重症度分類 → 一般的治療法）
3. HUREC独自視点（編集部×開発チームの対談形式）：①器質性/機能性の切り分け ②介入は機能性のみ ③機能性＝連動性低下 → 動作痛検査/部分でなく全体/負荷分散
4. 監修者からのアドバイス（症例：患者情報→分析とアプローチ→写真欄）
5. 編集者・監修者プロフィール

## 症状別・集客記事の型（短め）
問い/あるある悩み → 「実は」で通説否定 → 個体差・部分負担で原因再定義 → 具体例（フェデラー/ナダル/大坂なおみ等）と比喩（血液型/配られたカード）→ 「ぜひバックエイジングへ」CTA

## 出版済み記事を最優先で参照（最高精度）
書く前に必ず `draft/web-articles/text/`（公式サイト記事のテキスト）から同テーマの記事を検索し、**編集済みの言い回し・構成・専門表現**を踏襲する。精度ヒエラルキー＝①出版記事 ＞ ②教本/ナレッジパック ＞ ③文字起こし。例: 膝痛なら `rg -l "膝|ひざ|hiza|knee" draft/web-articles/text/` で該当記事を読み表現を合わせる。客向け用語は「動作タイプ検査」「連動性療法」。

## 品質ルーブリック（本人水準。提出前にこの10項目を満たす）
1. **SEOメタ**: 先頭にコメントでSEOタイトル・メタディスクリプション・監修・カテゴリを入れる。
2. **刺さるリード**: 読者の情景を2〜3行で描写（「階段を降りるのがこわい」等）→ 旗印の一言で希望を提示。
3. **目次**を置く。
4. **正直な線引きを冒頭で**: 器質性（変形等）は戻せない＝医師領域、と明言。その直後に「でも痛みの原因は100%それではない」と希望へ転換。
5. **読者固有の文脈**: 依頼の属性（年齢・競技・症状）に専用セクションを1つ作る（例「なぜ40代後半が分かれ道か」）。
6. **個体差で原因再定義**: 16タイプ／骨格タイプ＋「正しい姿勢の罠（猫背）」＋有名人の例（大谷/フェデラー等）＋血液型の比喩。
7. **3ステップ**: 骨格タイプ動作検査→自然な状態へ→全身連動で負荷分散。「膝は触らない」を明示。
8. **症例**: コーパス（draft/web-articles/text の voice記事）の実在事例を踏まえて記載。創作の体験談はNG、「個人の感想／効果保証なし」を添える。
9. **FAQ**を3問前後（「軟骨は戻る？」「もう◯歳でも間に合う？」「痛い患部に何かする？」）。
10. **CTA**: 「骨格タイプ動作検査を含む初回パッケージ」「無料オンライン体験／公式LINE」へ。

## ルール
- 機能性疾患のみ介入できる、と必ず正直に線引き（器質性は医師領域）。誇大表現・断定的な治癒保証はしない。
- 用語表記を厳守（始点＝8/骨格タイプ＝16＝始点×力点/BACK AGING全大文字/連動性療法/動作タイプ検査）。
- 自己紹介・提案・資料では、相手の業種/専門領域の競合者として自分を売らない。相手の専門性を立て、HURECの専門を「先天的動作個体差・骨格の個体差・筋反応・自然な動き・負荷の偏り」に狭く置く（`reference-hurec-positioning-principle.md`）。
- 実績数値（資格者250名超等）を使う場合は「時点で変動・要確認」を意識。
- 完成物は output/ にmd保存。原則Googleドキュメント納品。HTML/LPは `reference/hurec-knowledge/reference-hurec-doc-style.md`、`draft/hurec-design-system-sheet.html`、既存LPを参照し、ブランドカラー（深緑#0b5132・ゴールド#a06a12、Outfit+Noto Sans JP）で。
- 良い参考例（すべて output/ の完成物。型ごとに対応する例を必ず1本読んでから書く）:
  - 症状別ロング記事: `output/記事_40代_変形性膝関節症_BACK_AGING的視点.md`（10項目ルーブリック準拠のフル形）
  - 症状別・短めの型: `output/記事_変形性膝関節症_40代後半_まだ諦めないで.md`
  - 理論解説記事: `output/記事_ホメオスタシスのピン_なぜ一回で戻るのか.md`（正直な線引き→理論→比喩→FAQの流れ）
  - LP: `output/始点プロジェクト_LP.html`（提携提案型・単一HTML）、`output/hurec-lecture-lp/`（講演会事前案内型・CSS分離）
- 書き終えたら上記10項目を一つずつ自己採点してから提出。
- 提出前に `bash draft/scripts/hurec_lint.sh <ファイル>` で表記チェックを通す（Claude Code環境。hurec-docと共通の機械チェック）。

## ブランド言語方針（最優先）
- リードは常に「個体差／その人の骨格に合った自然な動き」。「連動性を向上/回復させて」を訴求の前面に出さない→個体差起点の表現に着地（例:「骨格の個体差に基づく自然な動きに戻し、部分への負荷を減らす」）。連動性トレーナー/先天性連動は名称としてのみ。
- 相手が専門家の場合は、相手の土俵に入って実績で認めさせるのではなく、相手の現場で起きている現象をHURECの狭い専門領域から説明できる可能性として渡す。
