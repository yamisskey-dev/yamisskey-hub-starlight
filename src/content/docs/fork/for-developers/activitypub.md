---
title: ActivityPubの拡張
description: Yamisskeyが連合で使う独自のプロパティ
sidebar:
  order: 2
---

Yamisskey は本家 Misskey の ActivityPub 実装に、いくつかの拡張を加えています。
他のソフトウェアで Yamisskey との相互運用を実装する場合の参考にしてください。

## やみノート

やみノートには `_misskey_isNoteInYamiMode: true` が付きます。

```json
{
  "@context": [
    "https://www.w3.org/ns/activitystreams",
    { "misskey": "https://misskey-hub.net/ns#", "_misskey_isNoteInYamiMode": "misskey:_misskey_isNoteInYamiMode" }
  ],
  "type": "Note",
  "_misskey_isNoteInYamiMode": true,
  "sensitive": true
}
```

- やみノートは、送信側サーバーの管理者が[信頼済みサーバー](/fork/for-admin/yami-federation/)に指定したサーバーにだけ配送されます。
- 信頼済みでない宛先に対しては、本文を伏せた内容（`summary` が `Yami Note - Content hidden`）になります。
- 受信側では、信頼済みでないサーバーからのやみノートは拒否されます。

:::caution
このプロパティを受け取ったソフトウェアは、やみノートを通常のタイムラインに表示したり、リノート（Announce）可能にしたりしないでください。
:::

## ListenBrainz

Actor（Person）に `listenbrainz` プロパティでユーザー名を持たせています。Sharkey の拡張と互換です。

## ノート数の公開範囲

リモートユーザーのノート数を表示するかどうかは、相手の Actor が `notes` コレクションを公開しているかで判断します。
公開されていない場合は非公開として扱い、ノート数を表示しません。

## リバーシ

リバーシの対戦を他のサーバーのユーザーと行うための拡張です。[yojo-art/cherrypick](https://github.com/yojo-art/cherrypick) の実装に由来します。

- `Game` オブジェクトと、`Invite` / `Join` / `Update` / `Leave` / `Undo` アクティビティで対戦を進行します。
- nodeinfo の `metadata.reversiVersion` で対応バージョンを公開しており、メジャーバージョンが一致するサーバー同士でのみ対戦できます。
