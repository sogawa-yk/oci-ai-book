# 要求内容

## 概要

本書の全課題を実行するために必要なOCI環境を構築する。Compartment設計、IAMポリシー、CLI/SDKセットアップ、ADBプロビジョニング、Object Storage準備を完了させる。

## 対象

- **章番号**: 第2章
- **対象節**: 2.1 〜 2.7
- **章仕様書**: `docs/chapter-specs/ch02-spec.md`

## 執筆内容

### 1. Compartment設計
- AI専用Compartment構成図

### 2. IAMポリシーの設定
- 全AIサービス向けポリシー一覧

### 3. OCI CLIのセットアップ
- インストール、認証設定、動作確認

### 4. Python SDKのセットアップ
- インストール、認証共有、動作確認

### 5. REST API呼び出しの準備
- 署名方式説明、3手段比較

### 6. Autonomous Databaseのプロビジョニング
- Always Free枠でADBプロビジョニング

### 7. Object Storageバケットの準備
- バケット作成、PAR発行

## 図表リスト

| 図表番号 | 内容 | 種類 |
|---------|------|------|
| 図2.1 | Compartment構成図 | Mermaid |
| 表2.1 | AIサービス別IAMポリシー一覧 | テーブル |
| 図2.2 | OCI CLI認証フロー | Mermaid |
| 図2.3 | Python SDK認証フロー | Mermaid |
| 図2.4 | OCI REST API署名フロー | Mermaid |
| 表2.2 | 3手段の比較 | テーブル |
| 図2.5 | ADBプロビジョニング手順 | Mermaid |
| 表2.3 | 章別Object Storage使用計画 | テーブル |

## 前後の章との接続

### 前の章から
- 全サービスの全体像を把握 → 実践環境構築へ

### 次の章へ
- 環境構築完了 → 最初のサービス課題（OCI Generative AI）へ

## 参照ドキュメント

- `docs/chapter-specs/ch02-spec.md`
- `docs/writing-guidelines.md`
- `docs/glossary.md`

## 過去の章からの申し送り

- 第1章: 表1.3の料金モデルを参照して各サービスのFree Tier制約を具体的に記載すること（対象: 2.2節）
- 第1章: 3手段（Python SDK / REST API / OCI CLI）の基本を確立し、以降の章で繰り返し参照できるようにすること（対象: 2.3〜2.5節）

**今回の執筆でどう反映するか**:
- 2.2節のIAMポリシー表に全8サービス分のポリシーを網羅する
- 2.5節で3手段の比較表を作成し、以降の章での参照基盤とする
