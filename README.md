# Agent Skills Examples

**『Agent Skills 実践ガイド――AIエージェントに専門知識を渡す技術』** のサンプルスキル集です。

## 使い方

### git clone でまとめて入手

```bash
git clone https://github.com/feel-flow/agent-skills-examples.git
```

必要なスキルのディレクトリを `.claude/skills/` にコピーしてください。

```bash
# 例：コードレビュースキルを導入する
cp -r agent-skills-examples/review/code-review/ \
  your-project/.claude/skills/code-review/
```

### ブラウザから個別コピペ

1. 導入したいスキルのディレクトリを開く
2. `SKILL.md` の「Raw」ボタンをクリック
3. 内容をコピーして `.claude/skills/<スキル名>/SKILL.md` に貼り付け

## スキル一覧

### レビュー系 (`review/`)

| スキル | 説明 | 対応章 |
|--------|------|--------|
| [code-review](review/code-review/) | コードレビューを実行し、問題点を重要度別に報告 | 3-1 |
| [proofread](review/proofread/) | 日本語技術書の総合校正 | 3-1, 4-6 |
| [proofread-structure](review/proofread-structure/) | 章構造・フォーマットチェック | 3-1, 4-5 |
| [proofread-facts](review/proofread-facts/) | ファクトチェック | 3-1, 4-5 |

### 執筆系 (`writing/`)

| スキル | 説明 | 対応章 |
|--------|------|--------|
| [proofread-document](writing/proofread-document/) | 文章校正を実行し、修正提案をレポート出力 | 3-2 |

### ナレッジ参照系 (`knowledge/`)

| スキル | 説明 | 対応章 |
|--------|------|--------|
| [terminology-check](knowledge/terminology-check/) | 用語集に基づく表記揺れチェック | 3-3 |
| [extract-terms](knowledge/extract-terms/) | 文書から用語集を自動生成 | 3-3 |

### タスク実行系 (`task/`)

| スキル | 説明 | 対応章 |
|--------|------|--------|
| [pre-deploy-check](task/pre-deploy-check/) | デプロイ前の必須チェックを実行 | 3-4 |
| [commit](task/commit/) | Conventional Commitsに従ったコミット | 3-4 |

### コード生成系 (`generation/`)

| スキル | 説明 | 対応章 |
|--------|------|--------|
| [generate-component](generation/generate-component/) | 規約に沿ったコンポーネント雛形を生成 | 3-5 |

## カスタマイズ

スキルはそのまま使うより、プロジェクトに合わせてカスタマイズすることを推奨します。詳しくは書籍の付録Dを参照してください。

## ライセンス

MIT License
