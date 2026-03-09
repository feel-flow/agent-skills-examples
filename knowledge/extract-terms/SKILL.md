---
name: extract-terms
description: 既存の書籍本文から用語を自動抽出し、terminology.yamlを生成するスキル。
---

# 用語自動抽出

## 手順

1. 対象の書籍本文をスキャンする
2. カタカナ語・固有名詞・略語・専門用語を抽出する
3. 出現頻度に基づいて標準表記を決定する
4. `terminology.yaml` 形式で出力する

## 出力形式

```yaml
terms:
  - correct: "プルリクエスト"
    short_form: "PR"
    avoid: ["Pull Request", "プルリク"]
    context: "初出時は「プルリクエスト（PR）」と表記し、以降はPRを使用可"
    category: "開発プロセス"

  - correct: "Claude Code"
    avoid: ["claude code", "ClaudeCode"]
    case_sensitive: true
    category: "製品名"
```

## 検出基準

- カタカナ語: 出現頻度5回以上
- 固有名詞: 出現頻度3回以上、大文字小文字の統一
- 略語: 初出の説明形式を確認
- 専門用語: 技術的に重要な用語
