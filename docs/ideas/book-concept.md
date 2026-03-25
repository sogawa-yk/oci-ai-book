# OCI AIサービス実践課題集 — 設計書

## 書籍コンセプト

OCI が提供するすべての AI 系サービスについて、公開ドキュメントレベルの情報を体系的に把握するための課題集。
各サービスの概要・他社比較・機能カバレッジ表を提示した上で、用意されている機能を網羅する課題群を通じて全機能に触れる。

---

## 対象読者

- OCI 利用中のエンジニア・アーキテクト
- OCI の AI サービスを体系的に学びたい人
- 他社クラウド（AWS/Azure/GCP）経験があり、OCI の AI サービスの位置づけを理解したい人

---

## 書籍の言語

- 解説・課題文: 日本語
- コード・コマンド: 日本語コメント付き

---

## 実装手段

全課題で以下の3手段を使用する:
- Python SDK
- REST API
- OCI CLI

---

## スコープ

### 含めるサービス

| サービス | 主要カテゴリ |
|---------|------------|
| OCI Generative AI | モデル推論・Embedding・RAG（ファインチューニング除外） |
| OCI Language | テキスト分析・翻訳・カスタムモデル |
| OCI Speech | 音声認識(STT)・音声合成(TTS)・話者分離 |
| OCI Vision | 画像分類・物体検出・顔検出・動画分析 |
| OCI Document Understanding | テキスト/テーブル/キーバリュー抽出・分類 |
| OCI Data Science | ノートブック・モデルデプロイ・パイプライン |
| Select AI Agent | NL2SQL・RAG・エージェントツール（ADB上） |
| Private Agent Factory | ノーコードエージェント開発・MCP連携 |

### 除外するサービス（理由付き）

| サービス | 除外理由 |
|---------|---------|
| Agent Hub | 未GA |
| AI Data Platform Agent Flow | 触れる環境がない |
| Oracle Digital Assistant | スコープ外 |
| OCI Data Labeling | EOS (End of Service) |
| OCI Forecasting | スコープ外 |
| GPU インフラ / HPC / Superclusters | AI サービス API 層に集中するため除外 |
| ファインチューニング (GenAI) | 高コスト（Dedicated Cluster 必須） |

### ハンズオン環境

- Autonomous Database: Always Free 含む
- OCI Free Tier + US$300 無料クレジットで実行可能な範囲に限定
- 高コストな操作は課題から除外

---

## 全体構成

### Part 0: 環境構築と全体像（2章）

**第1章 OCI AI サービスの全体像**
- サービスカタログ（全 AI サービスの一覧と位置づけ）
- サービス間の関係性マップ
- AWS / Azure / GCP との対応表（サービスレベル俯瞰）
- 料金モデルの考え方

**第2章 ハンズオン環境の構築**
- Compartment 設計
- AI サービス用 IAM ポリシー一式
- OCI CLI / Python SDK セットアップ
- Autonomous Database Always Free プロビジョニング
- API キーとリソースプリンシパルの使い分け
- Object Storage バケット準備

### Part 1: サービス個別課題（8章）

**第3章 OCI Generative AI**
**第4章 OCI Language**
**第5章 OCI Speech**
**第6章 OCI Vision**
**第7章 OCI Document Understanding**
**第8章 OCI Data Science**
**第9章 Select AI Agent**
**第10章 Private Agent Factory**

### Part 2: 横断ユースケースシナリオ（2-3章）

**第11章 社内文書インテリジェント検索**
- Document Understanding + Generative AI RAG + Select AI Agent
- PDF からテキスト抽出 → ベクトル化 → 自然言語検索エージェント

**第12章 マルチモーダル業務分析**
- Vision + Speech + Language
- 会議音声の文字起こし → 感情分析 → 画像テキスト抽出 → 要約レポート

**第13章 データベース中心エージェント**
- Private Agent Factory + Select AI + Generative AI
- 業務データに対する自然言語質問応答エージェント
- MCP 経由の外部ツール連携

### 付録

- A. 公式ドキュメントナビゲーションガイド
- B. サービス制限・クォータ一覧
- C. 料金計算の考え方
- D. よくあるエラーとトラブルシューティング

---

## 各章の構成テンプレート

各サービス章（Part 1）は以下の統一構成をとる:

### セクション1: サービス概要
- What: 何をするサービスか
- Why: どういうユースケースに使うか
- When: どういう判断基準で選ぶか
- アーキテクチャ構成図

### セクション2: クロスクラウド比較表
- AWS / Azure / GCP の対応サービスとの機能比較
- OCI 固有の差別化ポイント

### セクション3: 機能カバレッジ表
- そのサービスが提供する全機能の一覧
- 各機能について:
  - 本書でカバーするか（✓ / —）
  - カバーする場合: 対応する課題番号
  - カバーしない場合: 理由（高コスト / 未GA / EOS / リージョン限定 等）
- 読者はこの表を見れば「自分がまだ触れていない機能は何か」が一目でわかる

### セクション4: 課題群
各課題は以下の5要素で構成する:

1. **概念フロー図**: サービス間・コンポーネント間のデータフロー
2. **API 呼び出しフロー図**: Python SDK / REST API / OCI CLI の3タブ切り替え式
3. **API 仕様**: 押さえるべきエンドポイント、パラメータ、レスポンスフィールド
4. **実施内容**: 何を実装・確認するかの箇条書き
5. **確認ポイント**: 理解を検証する観点

※ コードのスケルトンや解答コードは含めない（コーディングエージェントで実装する前提）

### セクション5: 章末確認
- 機能カバレッジ確認チェックリスト
- 未カバー機能の理由一覧

---

## 課題設計の原則

1. **全機能網羅**: 機能カバレッジ表の全 ✓ 項目が、いずれかの課題でカバーされる
2. **3手段横断**: 全課題で Python SDK / REST API / OCI CLI のフロー図を用意する
3. **重複許容**: 複数課題で同じ機能に触れることは OK（異なる角度から理解が深まる）
4. **コスト制約**: Always Free / 無料クレジット範囲で実行可能な課題のみ
5. **図解重視**: データフロー・アーキテクチャ・API呼び出しフローを必ず図解する
6. **コードレス**: コードの答えは不要。仕様と構造の理解が目的

---

## サービス別 機能カバレッジ（暫定）

### 第3章 OCI Generative AI

| # | 機能 | カバー | 対応課題 | 備考 |
|---|------|--------|---------|------|
| 1 | チャット補完 (Chat API) | ✓ | 課題1,2,3 | 全モデルファミリー |
| 2 | GenerateText API | — | — | 2026年6月廃止予定 |
| 3 | SummarizeText API | — | — | 2026年6月廃止予定 |
| 4 | Embedding 生成 | ✓ | 課題4 | Cohere Embed V3 / Embed 4 |
| 5 | マルチモーダル推論 (Vision) | ✓ | 課題5 | 画像+テキスト入力 |
| 6 | ストリーミング応答 | ✓ | 課題3 | SSE |
| 7 | Tool Use / Function Calling | ✓ | 課題6 | Cohere / Llama |
| 8 | Guardrails (Safety Mode) | ✓ | 課題7 | Cohere 固有 |
| 9 | Seed パラメータ | ✓ | 課題8 | 再現性確保 |
| 10 | RAG / Knowledge Base | ✓ | 課題9 | Object Storage 連携 |
| 11 | Conversation API | ✓ | 課題9 | マルチターン対話 |
| 12 | NL2SQL | ✓ | 課題10 | Select AI 連携（第9章で詳細） |
| 13 | Dedicated AI Cluster | — | — | 高コスト |
| 14 | モデルインポート | — | — | Dedicated Cluster 必須で高コスト |
| 15 | ファインチューニング | — | — | 高コスト |
| 16 | Observability / メトリクス | ✓ | 課題11 | OCI Monitoring 連携 |
| 17 | LangChain 統合 | ✓ | 課題12 | OCI GenAI LangChain Integration |

### 第4章 OCI Language

| # | 機能 | カバー | 備考 |
|---|------|--------|------|
| 1 | 言語検出 | ✓ | 100+言語 |
| 2 | 感情分析 (Sentiment) | ✓ | アスペクトベース含む |
| 3 | エンティティ認識 (NER) | ✓ | 18+タイプ |
| 4 | キーフレーズ抽出 | ✓ | |
| 5 | テキスト分類 | ✓ | 600+カテゴリ |
| 6 | PII 検出・マスキング | ✓ | |
| 7 | 翻訳 (Translation) | ✓ | バッチ翻訳 |
| 8 | ドキュメント翻訳 | ✓ | Word/PPT/HTML/JSON/Excel |
| 9 | Healthcare NLP | ✓ | 医療エンティティ |
| 10 | カスタムモデル (分類) | ✓ | |
| 11 | カスタムモデル (NER) | ✓ | |
| 12 | バッチ処理 (Job) | ✓ | 大量テキスト一括処理 |

### 第5章 OCI Speech

| # | 機能 | カバー | 備考 |
|---|------|--------|------|
| 1 | バッチ音声認識 (STT) | ✓ | Object Storage から |
| 2 | リアルタイム音声認識 | ✓ | WebSocket |
| 3 | テキスト音声合成 (TTS) | ✓ | Phoenix リージョン限定 |
| 4 | 話者分離 (Diarization) | ✓ | |
| 5 | Whisper モデル | ✓ | 50+言語 |
| 6 | SRT 字幕出力 | ✓ | |
| 7 | テキスト正規化 | ✓ | |
| 8 | 不適切語フィルタリング | ✓ | 除去/マスク/タグ |
| 9 | カスタム語彙 | ✓ | |

### 第6章 OCI Vision

| # | 機能 | カバー | 備考 |
|---|------|--------|------|
| 1 | 画像分類 (Pretrained) | ✓ | |
| 2 | 物体検出 (Pretrained) | ✓ | |
| 3 | テキスト検出 (OCR) | ✓ | |
| 4 | 顔検出 | ✓ | |
| 5 | 動画分析 | ✓ | フレーム単位 |
| 6 | ストリーム動画分析 | ✓ | RTSP/WebRTC |
| 7 | カスタム画像分類 | ✓ | 転移学習 |
| 8 | カスタム物体検出 | ✓ | |

### 第7章 OCI Document Understanding

| # | 機能 | カバー | 備考 |
|---|------|--------|------|
| 1 | テキスト抽出 (OCR) | ✓ | 印刷/手書き |
| 2 | テーブル抽出 | ✓ | |
| 3 | キーバリュー抽出 (Pretrained) | ✓ | 請求書/領収書/パスポート/免許証/保険証 |
| 4 | ドキュメント分類 (Pretrained) | ✓ | |
| 5 | カスタムキーバリュー抽出 | ✓ | |
| 6 | カスタムドキュメント分類 | ✓ | |
| 7 | バッチ処理 (ProcessorJob) | ✓ | |
| 8 | 多言語対応 | ✓ | 日本語含む12+言語 |

### 第8章 OCI Data Science

| # | 機能 | カバー | 備考 |
|---|------|--------|------|
| 1 | ノートブックセッション | ✓ | JupyterLab |
| 2 | ADS SDK | ✓ | |
| 3 | モデルカタログ | ✓ | |
| 4 | モデルデプロイメント | ✓ | REST エンドポイント化 |
| 5 | Conda 環境管理 | ✓ | Published Conda |
| 6 | ジョブ (Jobs) | ✓ | |
| 7 | パイプライン | ✓ | |
| 8 | GenAI モデル統合 | ✓ | LangChain / vLLM |
| 9 | Feature Store | ✓ | |
| 10 | GPU セッション | — | 高コスト |

### 第9章 Select AI Agent (ADB)

| # | 機能 | カバー | 備考 |
|---|------|--------|------|
| 1 | Select AI (NL2SQL) | ✓ | |
| 2 | AI プロファイル管理 | ✓ | |
| 3 | RAG (ベクトル検索) | ✓ | AI Vector Search |
| 4 | エージェントツール定義 | ✓ | SQL/REST/PL-SQL |
| 5 | 会話メモリ | ✓ | |
| 6 | APEX 連携 | ✓ | |

### 第10章 Private Agent Factory

| # | 機能 | カバー | 備考 |
|---|------|--------|------|
| 1 | プリビルトエージェント | ✓ | |
| 2 | カスタムフロー構築 | ✓ | |
| 3 | LLM プロバイダ設定 | ✓ | OCI GenAI / vLLM / Ollama |
| 4 | MCP サーバー連携 | ✓ | |
| 5 | Select AI ノード | ✓ | |
| 6 | REST エンドポイント公開 | ✓ | |
| 7 | OCI Marketplace デプロイ | ✓ | |
| 8 | ストリーミング応答 | ✓ | |
| 9 | Kubernetes スケーリング | — | ロードマップ（未GA） |
| 10 | Guardrails / メータリング | — | ロードマップ（未GA） |

---

## 利用可能モデル一覧（2026年3月時点、OCI Generative AI）

### Chat モデル

| プロバイダ | モデル | マルチモーダル | apiFormat |
|-----------|--------|--------------|-----------|
| Cohere | Command A Reasoning | No | COHERE |
| Cohere | Command A Vision | Yes | COHERE |
| Cohere | Command A | No | COHERE |
| Cohere | Command R (08-2024) | No | COHERE |
| Cohere | Command R+ (08-2024) | No | COHERE |
| Google | Gemini 2.5 Pro | Yes | GENERIC |
| Google | Gemini 2.5 Flash | Yes | GENERIC |
| Google | Gemini 2.5 Flash-Lite | Yes | GENERIC |
| Meta | Llama 4 Maverick | Yes | GENERIC |
| Meta | Llama 4 Scout | Yes | GENERIC |
| Meta | Llama 3.3 (70B) | No | GENERIC |
| Meta | Llama 3.2 90B Vision | Yes | GENERIC |
| Meta | Llama 3.2 11B Vision | Yes | GENERIC |
| Meta | Llama 3.1 (405B) | No | GENERIC |
| OpenAI | gpt-oss-120b | No | GENERIC |
| OpenAI | gpt-oss-20b | No | GENERIC |
| xAI | Grok Code Fast 1 | No | GENERIC |
| xAI | Grok 4.1 Fast | Yes | GENERIC |
| xAI | Grok 4 Fast | Yes | GENERIC |
| xAI | Grok 4 | Yes | GENERIC |
| xAI | Grok 3 | No | GENERIC |
| xAI | Grok 3 Mini | No | GENERIC |
| xAI | Grok 3 Fast | No | GENERIC |
| xAI | Grok 3 Mini Fast | No | GENERIC |

### Embedding モデル

| プロバイダ | モデル | 次元数 | マルチモーダル |
|-----------|--------|--------|--------------|
| Cohere | Embed 4 | - | Yes (テキスト+画像) |
| Cohere | Embed V3 English | 1024 | No |
| Cohere | Embed V3 Multilingual | 1024 | No |
| Cohere | Embed V3 English Light | 384 | No |
| Cohere | Embed V3 Multilingual Light | 384 | No |

---

## 次のステップ

この設計書を元に、Claude Code の書籍執筆スキルを使って各章を順次生成する。

優先順序:
1. 第2章（環境構築）— 全章の前提
2. 第3章（OCI Generative AI）— 最も関心が高い
3. 第4-8章（特化型 AI Services + Data Science）
4. 第9-10章（Agent 系）
5. 第11-13章（横断シナリオ）
6. 第1章（全体像）— 全サービスの課題が固まった後に書く
7. 付録
