# 用語集 (Glossary)

**更新日**: 2026-03-25

## 凡例

- **表記**: 本書での統一表記
- **英語**: 英語表記（初出時に併記）
- **定義**: 本書における定義
- **初出**: 最初に登場する章

---

## AI/ML 基本用語

### LLM (Large Language Model、大規模言語モデル)
**定義**: 大量のテキストデータで事前学習された言語モデル。テキスト生成、質問応答、要約等の多様なタスクに対応する
**初出**: 第1章

### 推論 (Inference)
**定義**: 学習済みモデルに入力データを与え、予測や生成結果を得るプロセス
**初出**: 第1章

### 埋め込み (Embedding)
**定義**: テキストや画像をベクトル（数値の配列）に変換する処理。意味的な類似度の計算に使用する
**初出**: 第1章

### ベクトル検索 (Vector Search)
**定義**: 埋め込みベクトル間の類似度を基にデータを検索する手法
**初出**: 第3章

### RAG (Retrieval-Augmented Generation)
**定義**: 外部データソースから関連情報を検索し、生成AIの入力に付与することで回答精度を向上させる手法
**初出**: 第3章

### ファインチューニング (Fine-tuning)
**定義**: 事前学習済みモデルを特定のタスクやドメインに適応させるための追加学習。本書ではスコープ外
**初出**: 第1章

### 感情分析 (Sentiment Analysis)
**定義**: テキストに含まれる感情（ポジティブ・ネガティブ・ニュートラル）を判定する処理
**初出**: 第4章

### 固有表現認識 (Named Entity Recognition, NER)
**定義**: テキスト中の人名・地名・組織名等の固有表現を識別・分類する処理
**初出**: 第4章

### OCR (Optical Character Recognition)
**定義**: 画像やスキャン文書から文字を認識しテキストデータに変換する技術
**初出**: 第6章

### 話者分離 (Diarization)
**定義**: 音声データに含まれる複数の話者を識別・分離する処理
**初出**: 第5章

### 転移学習 (Transfer Learning)
**定義**: ある領域で学習済みのモデルの知識を別の領域のタスクに適用する手法
**初出**: 第6章

### ガードレール (Guardrails)
**定義**: 生成AIモデルの出力を安全性・適切性の観点から制御する仕組み
**初出**: 第3章

### マルチモーダル (Multimodal)
**定義**: テキスト・画像・音声など複数の入力形式を同時に扱えるモデルまたは処理
**初出**: 第3章

### ストリーミング応答 (Streaming Response)
**定義**: 生成結果を一括ではなくトークン単位で逐次返却する方式。SSE（Server-Sent Events）を使用する
**初出**: 第3章

### ツール使用 (Tool Use / Function Calling)
**定義**: LLMが外部ツールや関数を呼び出す機能。モデルがツール呼び出しの引数を生成し、実行結果をコンテキストに戻す
**初出**: 第3章

### NL2SQL (Natural Language to SQL)
**定義**: 自然言語の質問をSQL文に変換する技術
**初出**: 第9章

### PII (Personally Identifiable Information)
**定義**: 個人を特定できる情報（氏名、住所、電話番号等）
**初出**: 第4章

## OCI プラットフォーム用語

### コンパートメント (Compartment)
**定義**: OCIリソースを論理的にグループ化するための単位。アクセス制御の境界となる
**初出**: 第2章

### IAMポリシー (IAM Policy)
**定義**: OCIリソースへのアクセス権限を定義するルール。「Allow [グループ] to [操作] [リソース] in [スコープ]」の形式で記述する
**初出**: 第2章

### APIキー (API Key)
**定義**: OCI APIを呼び出す際のユーザー認証に使用するRSA鍵ペア
**初出**: 第2章

### リソースプリンシパル (Resource Principal)
**定義**: OCIリソース（インスタンス、ファンクション等）がAPIキーなしで他のOCIサービスを呼び出すための認証方式
**初出**: 第2章

### Object Storage
**定義**: OCIのオブジェクトストレージサービス。AIサービスの入出力データの格納に使用する
**初出**: 第2章

### Autonomous Database (ADB)
**定義**: OCIの自律型データベースサービス。Select AI Agent、AI Vector Searchの基盤となる
**初出**: 第2章

### OCID (Oracle Cloud Identifier)
**定義**: OCIリソースを一意に識別するID。`ocid1.<リソースタイプ>.<領域>.<一意識別子>` の形式
**初出**: 第2章

## OCI AIサービス用語

### OCI Generative AI
**定義**: OCIの生成AIサービス。チャット補完、埋め込み生成、RAG等の機能を提供する
**初出**: 第1章

### OCI Language
**定義**: OCIの自然言語処理サービス。感情分析、固有表現認識、翻訳等の機能を提供する
**初出**: 第1章

### OCI Speech
**定義**: OCIの音声処理サービス。音声認識（STT）、音声合成（TTS）、話者分離等の機能を提供する
**初出**: 第1章

### OCI Vision
**定義**: OCIの画像・動画分析サービス。画像分類、物体検出、顔検出、テキスト検出等の機能を提供する
**初出**: 第1章

### OCI Document Understanding
**定義**: OCIの文書処理サービス。テキスト抽出、テーブル抽出、キーバリュー抽出、文書分類等の機能を提供する
**初出**: 第1章

### OCI Data Science
**定義**: OCIの機械学習プラットフォーム。ノートブック、モデルデプロイメント、パイプライン等の機能を提供する
**初出**: 第1章

### Select AI Agent
**定義**: Autonomous Database上で動作するAIエージェント。NL2SQL、RAG、エージェントツール定義の機能を提供する
**初出**: 第1章

### Private Agent Factory
**定義**: OCIのノーコードエージェント開発プラットフォーム。プリビルトエージェント、カスタムフロー、MCP連携の機能を提供する
**初出**: 第1章

### AIプロファイル (AI Profile)
**定義**: Select AI Agentで使用するLLMモデルとの接続設定。使用するモデル、認証情報、対象テーブルを定義する
**初出**: 第9章

### AI Vector Search
**定義**: Autonomous Databaseに統合されたベクトル検索機能。埋め込みベクトルの格納と類似度検索を実行する
**初出**: 第9章

### Knowledge Base
**定義**: OCI Generative AIのRAG機能で使用するデータソース。Object Storageのドキュメントをインデックス化する
**初出**: 第3章

### MCP (Model Context Protocol)
**定義**: LLMと外部ツール・データソースを接続するためのプロトコル。Private Agent Factoryで外部連携に使用する
**初出**: 第10章

## 実装手段関連

### OCI CLI
**定義**: OCIリソースをコマンドラインから操作するためのツール。本書では全課題でOCI CLIによる操作フローを記載する
**初出**: 第2章

### OCI Python SDK
**定義**: PythonからOCI APIを呼び出すための公式ライブラリ。本書では全課題でPython SDKによる操作フローを記載する
**初出**: 第2章

### REST API
**定義**: HTTPプロトコルを使用してOCIサービスを呼び出すインターフェース。本書では全課題でREST APIによる操作フローを記載する
**初出**: 第2章

### ADS (Accelerated Data Science) SDK
**定義**: OCI Data Scienceの高レベルPythonライブラリ。モデルのトレーニング、評価、デプロイを簡略化する
**初出**: 第8章

### LangChain
**定義**: LLMアプリケーション開発のためのフレームワーク。OCI Generative AIとの統合モジュールが提供されている
**初出**: 第3章

## 一般技術用語

### SSE (Server-Sent Events)
**定義**: サーバーからクライアントへの一方向リアルタイムデータ送信プロトコル。ストリーミング応答に使用する
**初出**: 第3章

### WebSocket
**定義**: クライアントとサーバー間の双方向通信プロトコル。OCI Speechのリアルタイム音声認識に使用する
**初出**: 第5章

### バッチ処理 (Batch Processing)
**定義**: 大量のデータを一括で処理する方式。非同期ジョブとして実行される
**初出**: 第4章

### エンドポイント (Endpoint)
**定義**: APIを呼び出すためのURLまたはネットワーク上の接続先
**初出**: 第2章

### ペイロード (Payload)
**定義**: APIリクエスト/レスポンスのボディ部分に含まれるデータ
**初出**: 第3章

---

## 索引（五十音順）

### あ行
- 埋め込み → 「埋め込み (Embedding)」

### か行
- ガードレール → 「ガードレール (Guardrails)」
- 感情分析 → 「感情分析 (Sentiment Analysis)」
- 固有表現認識 → 「固有表現認識 (Named Entity Recognition, NER)」
- コンパートメント → 「コンパートメント (Compartment)」

### さ行
- 推論 → 「推論 (Inference)」
- ストリーミング応答 → 「ストリーミング応答 (Streaming Response)」

### た行
- ツール使用 → 「ツール使用 (Tool Use / Function Calling)」
- 転移学習 → 「転移学習 (Transfer Learning)」

### な行
- なし

### は行
- バッチ処理 → 「バッチ処理 (Batch Processing)」
- 話者分離 → 「話者分離 (Diarization)」
- ファインチューニング → 「ファインチューニング (Fine-tuning)」
- ベクトル検索 → 「ベクトル検索 (Vector Search)」
- ペイロード → 「ペイロード (Payload)」

### ま行
- マルチモーダル → 「マルチモーダル (Multimodal)」

### や行
- なし

### ら行
- リソースプリンシパル → 「リソースプリンシパル (Resource Principal)」

### わ行
- なし

### A-Z
- ADS SDK → 「ADS (Accelerated Data Science) SDK」
- AI Vector Search → 「AI Vector Search」
- IAMポリシー → 「IAMポリシー (IAM Policy)」
- Knowledge Base → 「Knowledge Base」
- LangChain → 「LangChain」
- MCP → 「MCP (Model Context Protocol)」
- NL2SQL → 「NL2SQL (Natural Language to SQL)」
- OCR → 「OCR (Optical Character Recognition)」
- OCID → 「OCID (Oracle Cloud Identifier)」
- PII → 「PII (Personally Identifiable Information)」
- RAG → 「RAG (Retrieval-Augmented Generation)」
- SSE → 「SSE (Server-Sent Events)」
- WebSocket → 「WebSocket」
