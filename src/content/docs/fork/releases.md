---
title: リリースノート
description: Yamisskeyのバージョン表記の読み方と変更履歴の場所
sidebar:
  order: 9
---

## バージョンの読み方

Yamisskey のバージョンは、本家 Misskey のバージョンと Yamisskey 独自のバージョンを組み合わせて表記します。

```
2026.11.1-yami-1.9.41
└───┬───┘      └─┬──┘
 追従している      Yamisskey独自の
 本家のバージョン   バージョン
```

- 本家に追従しただけのリリースでは、前半だけが上がり、後半は据え置かれます。
- Yamisskey 独自の機能追加や修正があると、後半が上がります。

## 変更履歴

| ファイル | 内容 |
|---------|------|
| [DIFFERENCE.md](https://github.com/yamisskey-dev/yamisskey/blob/master/DIFFERENCE.md) | Yamisskey 独自の変更点と、本家追従時の対応内容 |
| [CHANGELOG.md](https://github.com/yamisskey-dev/yamisskey/blob/master/CHANGELOG.md) | 本家 Misskey の変更履歴（本家のまま） |

リリースごとの要約は [GitHub Releases](https://github.com/yamisskey-dev/yamisskey/releases) でも確認できます。

:::tip
本家追従のリリースでは、DIFFERENCE.md に「運用上の注意（upstream 由来）」として、Node.js の要件変更や migration の有無がまとめられています。サーバーをアップデートする前に確認してください。
:::

## ブランチ

| ブランチ | 用途 |
|---------|------|
| `master` | 本番用。リリース済みのバージョン |
| `staging` | テスト用。リリース前の検証 |
| `develop` | 開発用 |

変更は `develop` → `staging` → `master` の一方向に流れます。サーバーを運用する場合は `master` を使ってください。
