# 第1章 レビュー結果

## 構成・文体レビュー

**総合評価**: 4/5

### 要修正
1. 用語「エンティティ認識」→glossary.md準拠の「固有表現認識（NER）」に修正
2. 表1.1のNER初出時に正式名称を併記
3. 80字超過文2箇所を分割（1.3節マルチプロバイダの文、1.5節読み順の文）
4. glossary.mdに「LLM」の項目を追加
5. 「埋め込み（Embedding）」の初出がglossary.mdでは第3章だが原稿では第1章で使用 → 用語集の初出を更新

## 技術検証レビュー

### 要修正（3件）
1. Azure AI Agent Service → Microsoft Foundry Agent Service に改称済み
2. OCI Speech Free Tier: 「なし」→「月5時間」、課金単位「分」→「時間」
3. OCI Document Understanding 課金単位: 「ページ数」→「トランザクション数」

### 要確認（5件）
1. 「Amazon Q in RDS」は正式サービス名ではない → 注記(*)付きのため許容
2. 「Copilot for Azure SQL」→「Microsoft Copilot in Azure SQL Database」
3. OCI Language Free Tier「月5,000トランザクション」の数値要確認
4. OCI Vision Free Tier「月5,000トランザクション」の数値要確認
5. Private Agent Factory課金モデルの正確性

## 情報ソース検証

ソースが必要な主張: 5件、付与済み: 0件
- クロスクラウド対応表に各社公式ドキュメントURL脚注追加を推奨
- Free Tier具体的数値にOCI公式料金ページ脚注追加を推奨

## 理解度チェック問題フォーマット検証

**合格** — 全4問がフォーマット準拠。設計問題の追加を推奨（概論章のため必須ではない）。

## Mermaid構文検証

**全3ブロック問題なし** — 構文エラー0件、配色ルール準拠。

---

## 対応結果
- **対応日**: 2026-03-25
- **修正内容**:
  - 「エンティティ認識」→「固有表現認識（NER）」に修正（表1.1、1.2節、Q3解説）
  - 80字超過文2箇所を分割（1.3節、1.5節）
  - Azure AI Agent Service → Microsoft Foundry Agent Service に修正
  - Amazon Q in RDS → Amazon Q generative SQL に修正
  - Copilot for Azure SQL → Microsoft Copilot in Azure SQL に修正
  - OCI Speech Free Tier: 「なし」→「月5時間」、課金単位「分」→「時間」
  - Document Understanding課金単位: 「ページ数」→「トランザクション数」
  - Private Agent Factory課金: 「Marketplace経由」→「コンピュート時間、デプロイ自体は無料」
  - 脚注3件追加（GenAI公式、Bedrock公式、Free Tier公式）
  - glossary.mdにLLM追加、埋め込みの初出を第1章に更新
