---
name: pre-deploy-check
description: デプロイ前の必須チェックを実行する。ブランチ確認、テスト実行、ビルド確認を行う。
allowed-tools: Bash
---

# デプロイ前チェック

## 実行手順

1. 現在のブランチが `main` または `production` であることを確認する
2. 未コミットの変更がないことを確認する
3. テストがすべて通過することを確認する
4. ビルドが成功することを確認する

## チェックリスト

- [ ] ブランチは正しいか
- [ ] 未コミット変更はないか
- [ ] 全テスト成功か
- [ ] ビルド成功か

## 中断条件

以下のいずれかに該当する場合、デプロイを中断して報告する：

- ブランチが `main` でない
- 未コミット変更がある
- テストが失敗している
- ビルドエラーが発生している

## 出力形式

```json
{
  "status": "success|failure",
  "checks": {
    "branch": true,
    "uncommitted_changes": false,
    "tests_passed": true,
    "build_success": true
  },
  "message": "チェック結果のサマリー"
}
```
