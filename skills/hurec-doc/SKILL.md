---
name: hurec-doc
description: HURECの提案書・会議資料・自己紹介文・お知らせ/お詫び文書・スライド構成を伊藤さん水準で制作する。記事・LP・ブログはhurec-articleを使い、それ以外のビジネス文書はこれを使う。
---

# HURECビジネス文書制作スキル

hurec-article（記事用）の姉妹スキル。提案書・会議資料・自己紹介・対外文書を「伊藤さん本人が作ったレベル」で制作する。

## 必ず参照する知識（Claude/Codex共通）
- `reference/hurec-knowledge/README.md` … 索引。最初に見る。
- `reference/hurec-knowledge/reference-hurec-doc-style.md` … 提案書/LP/スライドの型・品質基準・ブランドカラー（深緑#0b5132・ゴールド#a06a12、Outfit+Noto Sans JP）。
- `reference/hurec-knowledge/reference-hurec-positioning-principle.md` … **提案書・自己紹介では最重要**。相手の土俵で競合せず、HURECの専門を「先天的動作個体差・骨格の個体差・筋反応・自然な動き・負荷の偏り」に狭く置く。
- `reference/hurec-knowledge/reference-ito-pitch-pattern.md` … 取引先向けの定番プレゼン型（HUREC紹介→自己紹介→理論）。
- `reference/hurec-knowledge/reference-ito-review-rubric.md` … 提出前の自己採点基準。
- `reference/hurec-knowledge/reference-ito-decision-principles.md` … 経営判断の原則(くさび/対等/一元化/正直な線引き)。提案書・契約系はこの軸で組み立てる。
- `reference/hurec-knowledge/reference-hurec-glossary.md` … 用語の正確な表記。
- `reference/hurec-knowledge/reference-ito-speaking-style.md` … 経営レジスターの語り口。
- 案件文書なら `reference/hurec-knowledge/project-*.md` も読む（GTP提携、ランニングクリニック再編など）。
- 良い先例: `output/グリーンテニスプラザ×HUREC_提案書.md`、`output/会議資料_リスタート×グリーン.md`、`output/テニス施設コーチ向け_伊藤自己紹介_HUREC紹介.md`

## 文書タイプ別の型

### 提案書（対外）
1. 相手の現状・課題を相手の言葉で承認（相手の専門性を立てる）
2. その現場で起きている「説明のつかない現象」を提示
3. HURECの狭い専門領域からの説明可能性（競合せず、補完として）
4. 提携・協働の具体案（相手のメリット→HURECのメリットの順）
5. スモールスタート案と次の一歩（日付・体制まで具体化）

### 会議資料（社内・合同）
1. 会議のゴール（この会議で決めること、を冒頭に箇条書き）
2. 前提の共有（経緯・数字・関係者）
3. 論点ごとに「選択肢A/B/C＋それぞれの利点欠点＋推奨案」
4. 決定事項の記入欄・宿題の担当と期限欄
（先例: `output/会議用_決めること整理.md` の形式。会議アジェンダは `output/アジェンダ_グリーンテニスプラザ_20260703会議.md` — draft版から修正ゼロでoutputへ通過した採用例）

### 自己紹介・紹介文
`reference-ito-pitch-pattern.md` の型に従う。実績の羅列より「HURECだけの専門領域」の提示で価値を認識してもらう。

### お知らせ・お詫び（対外文書）
結論と謝意/謝罪を冒頭に → 事実経過 → 原因 → 対応 → 再発防止 → 連絡先。誇張・言い訳をしない。先例: `output/お詫びとご報告_カードご請求の誤り_大島伸一様.pdf` の水準。

### 社内マニュアル・業務手順書（社内）
冒頭に「目的（読者が何をできるようになるか）・対象者・所要時間」を明記 → 手順は番号リストで1手順1動作 → 判断が入る箇所は必ず**OK例/NG例**を併記 → 「よくあるミスと対処」→ 末尾に責任者・最終更新日。
- 用語は `reference/hurec-knowledge/reference-hurec-glossary.md` の社内表記に統一（客向け用語と混ぜない）。
- 接客・コミュニケーション系の手順は `reference/hurec-knowledge/reference-hurec-communication-values.md`（共感/特別/関心）の判断基準に沿わせる。
- 完成前に第三者役で通読し「この手順書だけで新人が再現できるか」で自己判定する。

### スライド構成
1スライド1メッセージ。doc-styleのデザインシステム準拠。pptx納品は docx/pptx スキル（Claude Code）または手動で。

## 制作手順
1. 依頼内容から文書タイプを判定。**情報が足りなくても止まらない**: 相手・目的・締切など不明点は仮置きして下書きまで進め、下書き提示時に「仮置きした前提」を箇条書きで明示して確認する。
2. 上記ナレッジ＋該当project-*.mdを読む。
3. 下書きを `draft/` に作成（途中成果物はoutputに置かない）。
4. 提出前チェック（下記）を通す。
5. 完成後に `output/` へ移動し、**原則Googleドキュメントでも納品**（Drive `create_file` で整形テキストとして作成。Codex環境ならmd納品のみでよい）。

## 提出前チェックリスト
- [ ] ポジショニング原則: 相手の土俵で競合する記述になっていないか
- [ ] 用語表記: BACK AGING全大文字/始点8/骨格タイプ16/連動性療法/動作タイプ検査
- [ ] 数字・日付・固有名詞の裏取り（実績数値は「時点で変動・要確認」を意識）
- [ ] 結論・決めることが冒頭にあるか
- [ ] 相手のメリットが自社のメリットより先に書かれているか（対外文書）
- [ ] 誇大表現・治癒保証がないか（機能性のみ介入の線引き）
- [ ] `reference-ito-review-rubric.md` で自己採点したか
- [ ] `bash draft/scripts/hurec_lint.sh <ファイル>` で表記チェックを通したか（Claude Code環境）

## ルール
- 完成物のみ output/ へ。下書き・構成案は draft/ へ。
- 命名: `output/<種別>_<相手または案件>_<主題>.md`（例: `提案書_グリーンテニスプラザ_プロチーム設立.md`）
- 対外送付するものは、送付前に必ず伊藤さんの最終確認を取る。AIから直接送付しない。
