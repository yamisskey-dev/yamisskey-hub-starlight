---
title: APIの違い
description: 本家Misskey APIに対するYamisskeyの追加・変更点
sidebar:
  order: 1
---

Yamisskey の API は本家 Misskey の API と互換性があり、既存の Misskey クライアントやライブラリはそのまま動作します。
API の基本的な使い方は Misskey Hub の [Misskey API](https://misskey-hub.net/ja/docs/for-developers/api/) を参照してください。

このページでは、Yamisskey で追加・変更された部分を説明します。
各サーバーの正確な仕様は、そのサーバーの `/api-doc` で確認できます。

## 対応クライアントを作るときの注意

- **ほとんどの API はログインが必要です。** 本家では未認証で呼べるエンドポイントでも、Yamisskey では空の結果や認証エラーが返ることがあります。
- **やみノートを通常のノートと混ぜて表示しないでください。** ノートの `isNoteInYamiMode` が `true` のものは、やみモードが ON のユーザーにだけ、やみタイムラインやプロフィールで表示する想定です。
- **ロールポリシーを確認してください。** タイムラインの閲覧や投稿範囲は、ポリシーの既定値が「不可」です。`i` で取得できる `policies` を見て、使えない機能の UI を隠すことを推奨します。

## 追加されたエンドポイント

| エンドポイント | 説明 |
|---------------|------|
| `notes/yami-timeline` | やみタイムラインを取得します。やみモードが OFF の場合は空の配列を返します |
| `notes/floater` | [浮上タイムライン](/fork/for-users/floater-timeline/)を取得します |
| `channels/followers` | チャンネルのフォロワー一覧を取得します（チャンネルの公開設定に従います） |
| `roles/add` | コミュニティロールを作成します |
| `roles/update` | コミュニティロールを更新します |
| `roles/assign` | コミュニティロールを自分に付与します |
| `roles/unassign` | コミュニティロールを自分から外します |
| `admin/approve-user` | 承認待ちのアカウントを承認します |
| `admin/reject-user` | 承認待ちのアカウントを拒否します |

### 削除されたエンドポイント

- `drive/files/upload-from-url`

## 既存エンドポイントへの追加

### notes/create

| パラメータ | 型 | 説明 |
|-----------|-----|------|
| `isNoteInYamiMode` | boolean | やみノートとして投稿します（既定は `false`） |
| `scheduledDelete.deleteAt` | number | 時限消滅する日時（エポックミリ秒） |
| `scheduledDelete.deleteAfter` | number | 投稿から消滅までの時間（ミリ秒） |

- 時限消滅に指定できるのは、現在より後で1年以内の日時です。
- `visibility` の値は本家と同じ4種類です。投稿範囲「プライベート」は、`visibility: 'specified'` で宛先（`visibleUserIds`）を空にしたノートとして表現されます。
- リプライ先またはリノート元がやみノートの場合、既定でやみノートになります。チャンネルへの投稿は常に通常のノートになります。

追加されたエラー:

| コード | 説明 |
|--------|------|
| `CANNOT_SCHEDULE_DELETE_EARLIER_THAN_NOW` | 時限消滅の日時が過去 |
| `CANNOT_SCHEDULE_DELETE_LATER_THAN_ONE_YEAR` | 時限消滅の日時が1年より先 |
| `CANNOT_RENOTE_FEDERATED_YAMI_NOTE` | 連合ありのやみノートはリノートできない |

### タイムライン

| エンドポイント | 追加パラメータ |
|---------------|---------------|
| `notes/timeline` | `excludeBots`, `excludeChannelNotesNonFollowing` |
| `notes/hybrid-timeline` | `localOnly`, `excludeBots`, `excludeChannelNotesNonFollowing` |
| `notes/local-timeline` | `excludeBots` |
| `notes/global-timeline` | `withHashtags`, `remoteOnly`, `excludeBots` |

### i/update

| パラメータ | 説明 |
|-----------|------|
| `isInYamiMode` | やみモードの ON / OFF |
| `autoRejectFollowRequest` | フォローリクエストを自動で拒否する |
| `hideActivity` | アクティビティを非公開にする |
| `hideProfileFiles` | プロフィールのファイルを非公開にする |
| `notesVisibility` | ノート数の公開範囲 |
| `activeStatusVisibility` | アクティブ状態の公開範囲 |
| `hideNoteSearchResult` | 自分のノートを他人の検索結果から隠す |
| `hideUserSearchResult` | 自分を他人のユーザー検索結果から隠す |
| `listenbrainz` | ListenBrainz のユーザー名 |

### その他

| エンドポイント | 追加内容 |
|---------------|---------|
| `channels/create`, `channels/update` | `followersVisibility`（`public` / `followers` / `private`） |
| `notes/drafts/create`, `notes/drafts/update` | `isNoteInYamiMode`, `deleteAt` |
| `roles/list` | `communityOnly`, `communityPublicOnly`, `ownerOnly`, `assignedOnly` |
| `admin/show-users` | `state` に `pending` / `approved` / `rejected` |
| `get-online-users-count` | オンラインユーザーの一覧（各ユーザーの公開設定に従います） |

## レスポンスに追加されたフィールド

| オブジェクト | フィールド |
|-------------|-----------|
| Note | `isNoteInYamiMode`, `deleteAt` |
| User | `isInYamiMode`, `communityRoles`, `listenbrainz`, `hideActivity`, `hideProfileFiles`, `notesVisibility` |
| 自分自身（`i`） | `autoRejectFollowRequest`, `activeStatusVisibility`, `hideNoteSearchResult`, `hideUserSearchResult` |
| Role | `isCommunity`, `isOwner` |
| Channel | `followersVisibility` |
| meta | `approvalRequiredForSignup`, `emailInquiredForSignup`, `yamiNoteFederationEnabled`, `yamiNoteFederationTrustedInstances`, `reversiVersion`, `features.yamiTimeline` |

:::note
ノート数を非公開にしているユーザーの `notesCount` は `0` で返ります。
:::

通知の種類には `unfollow`（フォロー解除された）、`blocked`（ブロックされた）、`unblocked`（ブロック解除された）が追加されています。

## ストリーミング

`yamiTimeline` チャンネルが追加されています。

| パラメータ | 説明 |
|-----------|------|
| `withRenotes` | リノートを含める |
| `withFiles` | ファイル付きのノートのみ |
| `excludeBots` | bot のノートを除外する |
| `showYamiFollowingNotes` | フォロー中ユーザーのやみノートを含める |
| `showYamiNonFollowingPublicNotes` | フォロー外ユーザーのパブリックなやみノートを含める |

やみノートは `localTimeline` や `globalTimeline` などのチャンネルには流れません。

## 権限

エンドポイントで使われる権限として、次のものが追加されています。

| 権限 | 説明 |
|------|------|
| `write:community-role` | コミュニティロールの作成・付与・解除 |
| `write:admin:approve-account` | アカウント登録の承認 |
| `write:admin:reject-account` | アカウント登録の拒否 |

## misskey-js

リポジトリ内の `packages/misskey-js` には、上記の独自 API を含む型定義が生成されています。
Yamisskey 版の misskey-js は npm では配布していないため、独自 API の型が必要な場合はリポジトリ内のパッケージを参照してください。
