---
title: 開発者向け
description: Yamisskeyに対応したアプリを作る人、開発に参加する人のための概観
sidebar:
  order: 4
---

## APIの違い

Yamisskey の API は本家 Misskey の API をもとにしています。基本的な使い方は Misskey Hub の [Misskey API](https://misskey-hub.net/ja/docs/for-developers/api/) を参照してください。
各サーバーの正確な仕様は、そのサーバーの `/api-doc` で確認できます。

### 対応クライアントを作るときの注意

- **ほとんどの API はログインが必要です。** 本家では未認証で呼べるエンドポイントでも、Yamisskey では結果が返らないことがあります。
- **やみノートを通常のノートと混ぜて表示しないでください。** ノートの `isNoteInYamiMode` が `true` のものは、やみモードが ON のユーザーにだけ表示する想定です。
- **ロールポリシーの既定値が「不可」です。** タイムラインの閲覧や投稿範囲が制限されていることを前提にしてください。

### 主な追加

| 対象 | 内容 |
|------|------|
| `notes/yami-timeline` | やみタイムラインの取得 |
| `notes/floater` | 浮上タイムラインの取得 |
| `notes/create` | `isNoteInYamiMode`（やみノート）、`scheduledDelete`（時限消滅） |
| `i/update` | やみモードや、追加されたプライバシー設定の項目 |
| ストリーミング | `yamiTimeline` チャンネル |

投稿範囲「プライベート」は、`visibility: 'specified'` で宛先を空にしたノートとして表現されます。

一方で、URL からのドライブへのアップロード（`drive/files/upload-from-url`）のように、本家から削除・制限されている API もあります。

## ActivityPubの拡張

- **やみノート**: `_misskey_isNoteInYamiMode: true` が付きます。信頼済みサーバーのフォロワーにだけ配送されます。受信側では、信頼済みサーバーから届いたものだけをやみノートとして扱います。
- **ListenBrainz**: Actor に `listenbrainz` プロパティを持たせています。
- **リバーシ**: 他のサーバーのユーザーと対戦するための拡張です。[yojo-art/cherrypick](https://github.com/yojo-art/cherrypick) の実装に由来します。

## 開発に参加する

開発環境の構築、ブランチの運用、本家への追従、リリースの手順は、リポジトリの [DEVELOPMENT.md](https://github.com/yamisskey-dev/yamisskey/blob/develop/DEVELOPMENT.md) にまとまっています。
開発への参加を希望する場合は、まずプロジェクトの管理者に連絡してください。

| ブランチ | 用途 |
|---------|------|
| `develop` | 開発 |
| `staging` | リリース前のテスト |
| `master` | 本番 |

開発にあたっては、次の方針を大切にしています。

- プライバシーと心理的安全を最優先にし、新しい機能は「守る側」を既定値にする
- 本家の変更は、Yamisskey の方針と衝突しないか確かめたうえで取り込む

不具合の報告や要望は [GitHub の Issues](https://github.com/yamisskey-dev/yamisskey/issues) で受け付けています。
