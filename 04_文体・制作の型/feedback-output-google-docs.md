---
name: feedback-output-google-docs
description: 成果物（資料・提案書・ドキュメント）は既定でGoogleドキュメントとして出力する。
metadata: 
  node_type: memory
  type: feedback
  originSessionId: 2dff74ba-33cf-49d6-8538-f0384f1f86bb
---

文書系の成果物（提案書・会議資料・商品概要など）は、**既定でGoogleドキュメントとして作成・納品する**。本人の明示要望（2026-06-23）。

**Why:** 伊藤さん（[[user-ito-ryuhei]]）はGoogle Driveで作業・共有・コメントするため、ローカルの.md/.docxよりGoogleドキュメントが使いやすい。

**ワークフロー（重要・2026-06-26）:** いきなりGoogleドキュメント化しない。**まずチャット内で文章を作り、やりとりで詰めてから、最終確定時にのみドキュメント化**する。途中の修正のたびに新規ドキュメントを作らない。

**How to apply:**
- ドキュメントを作るときは Google Drive の create_file（contentMimeType: text/plain → Googleドキュメントに変換）でDriveに作成する。配置先フォルダ parentId = `0AAYZj0mLeXPQUk9PVA`（提案書・建て付けメモと同じフォルダ）。
- 表はパイプ記法だと崩れるので、**整形済みのプレーンテキスト（ラベル＋値、箇条書き）**にしてからアップする。
- ローカルにも `output/` に.md原本を残してよいが、納品の主はGoogleドキュメント。
- LP（HTML）など非文書系はこの限りでない。
