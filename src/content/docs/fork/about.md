---
title: Yamisskeyについて
description: メンタルヘルスとプライバシーを重視したMisskeyフォーク「Yamisskey」の概要
sidebar:
  order: 1
---

Yamisskey は、オープンソースの分散型SNS [Misskey](https://misskey-hub.net/ja/) のフォークです。
「精神的に脆弱なユーザーのプライバシーを守る」ことを目的に、[yamisskey-dev](https://github.com/yamisskey-dev) が開発しています。

:::note[サーバーとソフトウェアの違い]
「やみすきー」は、サーバー（[yami.ski](https://yami.ski)）とソフトウェア（このフォーク）の両方を指します。
このセクションは**ソフトウェアとしての Yamisskey** の概観です。yami.ski のルールや設定値は[ガイド](/guides/about/)と[リファレンス](/reference/feature/)を参照してください。
:::

## 本家Misskeyとの違い

Yamisskey は本家 Misskey をもとに、次の3つの方向で手を加えています。

| 方向 | 内容 | 例 |
|------|------|-----|
| 秘匿化 | ログインしていない人や第三者に情報を見せない | 未ログイン閲覧の非公開、アクティビティ・ノート数の非公開 |
| 心理的安全 | 数字や反応に振り回されないための機能 | やみモード、ノートの時限消滅、リアクション数の非表示 |
| 機能追加 | 本家にない便利な機能 | ニックネーム、浮上タイムライン、コミュニティロール、LaTeX |

本家が「公開が既定で、必要なら隠す」設計なのに対し、Yamisskey は「非公開が既定で、必要なら公開する」設計です。
各機能の概要は[独自機能](/fork/features/)を参照してください。

## 本家への追従とバージョン

Yamisskey は本家 Misskey のリリースに継続的に追従しています。
バージョンは、追従している本家のバージョンと Yamisskey 独自のバージョンを組み合わせて表記します。

```
2026.11.1-yami-1.9.41
└───┬───┘      └─┬──┘
  本家の        Yamisskey独自の
  バージョン     バージョン
```

## 詳しい情報

詳細は GitHub のリポジトリにまとまっています。

| 資料 | 内容 |
|------|------|
| [リポジトリ](https://github.com/yamisskey-dev/yamisskey) | ソースコード（[AGPL-3.0](https://github.com/yamisskey-dev/yamisskey/blob/master/LICENSE)） |
| [FEATURES.md](https://github.com/yamisskey-dev/yamisskey/blob/master/FEATURES.md) | 独自機能の一覧 |
| [DIFFERENCE.md](https://github.com/yamisskey-dev/yamisskey/blob/master/DIFFERENCE.md) | 本家からの変更履歴 |
| [DEVELOPMENT.md](https://github.com/yamisskey-dev/yamisskey/blob/master/DEVELOPMENT.md) | 開発・リリースの手順 |
| [DeepWiki](https://deepwiki.com/yamisskey-dev/yamisskey) | コードについて対話的に調べる |

## 謝意

Yamisskey は [Misskey](https://github.com/misskey-dev/misskey) プロジェクトの成果の上に成り立っています。本家プロジェクトに敬意を表します。
