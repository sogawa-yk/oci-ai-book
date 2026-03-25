# リポジトリ構造

```
oci-ai-services-book/
├── CLAUDE.md                          # プロジェクト設定・執筆ルール
├── docs/                              # 永続的ドキュメント
│   ├── ideas/                         # アイデア・ブレインストーミング
│   │   └── book-concept.md            # 書籍コンセプト
│   ├── book-plan.md                   # 書籍企画書
│   ├── book-architecture.md           # 書籍構成・章間依存関係図
│   ├── writing-guidelines.md          # 執筆ガイドライン
│   ├── glossary.md                    # 用語集
│   ├── repository-structure.md        # リポジトリ構造（本ファイル）
│   ├── figure-list.md                 # 図表一覧（全章横断）
│   ├── chapter-specs/                 # 各章の仕様書
│   │   ├── ch01-spec.md
│   │   ├── ch02-spec.md
│   │   ├── ...
│   │   └── ch13-spec.md
│   └── feedbacks/                     # フィードバック
├── manuscript/                        # 原稿
│   ├── ch01/
│   │   ├── ch01.md                    # 第1章 本文
│   │   └── figures/                   # 第1章 図表ソース
│   ├── ch02/
│   │   ├── ch02.md
│   │   └── figures/
│   ├── ...
│   └── ch13/
│       ├── ch13.md
│       └── figures/
└── .steering/                         # 作業単位のドキュメント
    └── YYYYMMDD-chNN-xxxxx/
        ├── requirements.md            # 作業要求
        ├── design.md                  # 執筆アプローチ
        └── tasklist.md                # タスクリスト
```

## ディレクトリの役割

| ディレクトリ | 役割 | 更新頻度 |
|------------|------|---------|
| `docs/ideas/` | 書籍コンセプト・アイデアメモ | 初期のみ |
| `docs/` | 書籍全体の設計・ルール定義 | 低（安定後はまれ） |
| `docs/chapter-specs/` | 各章の仕様書 | 低 |
| `docs/feedbacks/` | 外部フィードバック | 随時 |
| `manuscript/` | 実際の原稿 | 高（執筆中） |
| `.steering/` | 作業計画・進捗管理 | 作業ごとに新規作成 |
