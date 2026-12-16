---
title: Yamisskeyについて
description: メンタルヘルスとプライバシーを重視したMisskeyフォーク「Yamisskey」の概要
sidebar:
  order: 1
---

Yamisskey（やみすきー）は、オープンソースの分散型マイクロブログプラットフォーム [Misskey](https://misskey-hub.net/ja/) のフォークです。
「精神的に脆弱なユーザーのプライバシーを守る」ことを目的に、[YAMI DAO](/guides/operation/) の開発チーム [yamisskey-dev](https://github.com/yamisskey-dev) が開発しています。

:::note[サーバーとソフトウェアの違い]
「やみすきー」という名前は、サーバー（[yami.ski](https://yami.ski)）とソフトウェア（このフォーク）の両方を指します。
このセクションは**ソフトウェアとしての Yamisskey** の解説です。yami.ski というサーバーのルールや設定値は[ガイド](/guides/about/)と[リファレンス](/reference/feature/)を参照してください。
:::

## 本家Misskeyとの違い

Yamisskey は本家 Misskey の機能をそのまま備えたうえで、次の3つの方向で改変を加えています。

| 方向 | 内容 | 例 |
|------|------|-----|
| 秘匿化 | ログインしていない人や第三者に情報を見せない | 未ログイン閲覧の一律非公開、アクティビティ・ノート数の非公開 |
| 心理的安全 | 数字や反応に振り回されないための機能 | やみモード、ノートの時限消滅、リアクション数の非表示 |
| 機能追加 | 本家にない便利な機能 | ニックネーム、浮上タイムライン、コミュニティロール、LaTeX |

詳しくは[独自機能の一覧](/fork/for-users/features/)を参照してください。

### 既定値は「守る側」

本家 Misskey は「公開が既定で、必要なら隠す」設計ですが、Yamisskey は逆に「非公開が既定で、必要なら公開する」設計です。
新規アカウントは鍵アカウントで作成され、フォロー・フォロワー一覧やオンライン状態も最初から非公開になります。
本家との既定値の違いは[既定値の違い](/fork/for-admin/defaults/)にまとめています。

## 本家への追従

Yamisskey は本家 Misskey のリリースに継続的に追従しています。本家の新機能やセキュリティ修正は、独自機能との整合を取ったうえで取り込まれます。
バージョンの読み方と変更履歴は[リリースノート](/fork/releases/)を参照してください。

## 常にオープンソース

Yamisskey は本家 Misskey と同じく [AGPL-3.0](https://github.com/yamisskey-dev/yamisskey/blob/master/LICENSE) で公開されています。
ソースコードはすべて [GitHub](https://github.com/yamisskey-dev/yamisskey) で閲覧でき、誰でも利用・改変・再配布ができます。自分のサーバーを Yamisskey で立てることもできます（[インストール](/fork/for-admin/install/)）。

## 開発に参加する

- **機能の追加・バグの修正**: [開発に参加する](/fork/for-developers/contributing/)を参照してください。
- **不具合の報告・要望**: [GitHub の Issues](https://github.com/yamisskey-dev/yamisskey/issues) で受け付けています。
- **コードについて質問する**: [DeepWiki](https://deepwiki.com/yamisskey-dev/yamisskey) でリポジトリの内容を対話的に調べられます。

## 謝意

Yamisskey は [Misskey](https://github.com/misskey-dev/misskey) プロジェクトの成果の上に成り立っています。本家プロジェクトに敬意を表します。
