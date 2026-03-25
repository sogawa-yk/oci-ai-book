# 第2章 レビュー結果

## 構成・文体レビュー (4/5)
- PAR（事前認証済みリクエスト）の説明が2.7節に欠落
- OCID未説明（glossaryで初出第2章と定義）
- 冒頭の長文（約120字）を分割
- 「Embedding」→「埋め込み」に日本語表記統一
- 読者への語りかけ表現を修正

## 技術検証レビュー
### 要修正（2件）
1. ADB作成コマンド: `--cpu-core-count`→`--compute-model ECPU --compute-count 2`、`--data-storage-size-in-tbs 1`→`--data-storage-size-in-gbs 20`
2. REST APIエンドポイント: `oraclecloud.com`→`oci.oraclecloud.com`

### 要確認（2件）
1. `aiserviceprincipal`プリンシパルタイプの汎用性
2. `DWROLE`のOLTPワークロードでの利用可否

## Mermaid構文・Quiz検証
全5ブロック構文エラーなし、配色ルール準拠。理解度チェック4問フォーマット準拠。

---

## 対応結果
- **対応日**: 2026-03-25
- **修正内容**:
  - 冒頭の長文を分割、「コンパートメント（Compartment）」初出表記追加
  - OCID説明を2.3節のconfig説明箇所に追加
  - REST APIエンドポイントURL修正（oci.oraclecloud.com）
  - ADB作成コマンド修正（ECPU/ストレージパラメータ）
  - DWROLE→DB_DEVELOPER_ROLEに変更
  - 読者への語りかけ表現を修正
  - PAR（事前認証済みリクエスト）の説明を2.7節に追加
  - 「Embedding」→「埋め込み生成」に日本語表記統一
