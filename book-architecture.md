# 書籍構成・章間依存関係図

## 章間依存関係

```mermaid
graph TD
    ch01["第1章<br>OCI AIサービスの全体像"]
    ch02["第2章<br>ハンズオン環境の構築"]
    ch03["第3章<br>OCI Generative AI"]
    ch04["第4章<br>OCI Language"]
    ch05["第5章<br>OCI Speech"]
    ch06["第6章<br>OCI Vision"]
    ch07["第7章<br>OCI Document Understanding"]
    ch08["第8章<br>OCI Data Science"]
    ch09["第9章<br>Select AI Agent"]
    ch10["第10章<br>Private Agent Factory"]
    ch11["第11章<br>社内文書インテリジェント検索"]
    ch12["第12章<br>マルチモーダル業務分析"]
    ch13["第13章<br>データベース中心エージェント"]

    ch01 --> ch02
    ch02 --> ch03
    ch02 --> ch04
    ch02 --> ch05
    ch02 --> ch06
    ch02 --> ch07
    ch02 --> ch08
    ch02 --> ch09
    ch02 --> ch10

    ch03 --> ch09
    ch03 --> ch10
    ch09 --> ch10

    ch07 --> ch11
    ch03 --> ch11
    ch09 --> ch11

    ch06 --> ch12
    ch05 --> ch12
    ch04 --> ch12

    ch10 --> ch13
    ch09 --> ch13
    ch03 --> ch13
```

## 依存関係の説明

### Part 0: 環境構築と全体像（第1〜2章）

| 章 | 前提となる章 | 説明 |
|----|------------|------|
| 第1章 | なし | 全体の出発点。AIサービスの俯瞰 |
| 第2章 | 第1章 | 環境構築。以降の全章の前提 |

### Part 1: サービス個別課題（第3〜10章）

| 章 | 前提となる章 | 説明 |
|----|------------|------|
| 第3章 Generative AI | 第2章 | 環境構築のみ前提。Part 1の起点 |
| 第4章 Language | 第2章 | 環境構築のみ前提。独立して読める |
| 第5章 Speech | 第2章 | 環境構築のみ前提。独立して読める |
| 第6章 Vision | 第2章 | 環境構築のみ前提。独立して読める |
| 第7章 Document Understanding | 第2章 | 環境構築のみ前提。独立して読める |
| 第8章 Data Science | 第2章 | 環境構築のみ前提。独立して読める |
| 第9章 Select AI Agent | 第2章, 第3章 | Generative AIの知識を前提（AIプロファイルでGenAIモデルを使用） |
| 第10章 Private Agent Factory | 第2章, 第3章, 第9章 | GenAIモデル連携とSelect AIノードの知識を前提 |

### Part 2: 横断ユースケースシナリオ（第11〜13章）

| 章 | 前提となる章 | 説明 |
|----|------------|------|
| 第11章 社内文書インテリジェント検索 | 第3章, 第7章, 第9章 | Document Understanding + GenAI RAG + Select AI Agent |
| 第12章 マルチモーダル業務分析 | 第4章, 第5章, 第6章 | Vision + Speech + Language |
| 第13章 データベース中心エージェント | 第3章, 第9章, 第10章 | Private Agent Factory + Select AI + GenAI |

## 読み順ガイド

### 推奨順（通読）
第1章 → 第2章 → 第3章 → 第4〜8章（任意の順） → 第9章 → 第10章 → 第11〜13章

### サービス別に拾い読みする場合
- 必須: 第1章 → 第2章
- 対象サービスの章を読む
- 横断シナリオは前提章を先に読む

### Agent系を中心に学ぶ場合
第1章 → 第2章 → 第3章 → 第9章 → 第10章 → 第13章
