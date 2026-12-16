---
title: インストール
description: Yamisskeyでサーバーを構築・アップデートする方法
sidebar:
  order: 1
---

Yamisskey の構築手順は本家 Misskey とほぼ同じです。このページでは本家の手順との違いを中心に説明します。
手順の詳細は Misskey Hub の[サーバーの作成](https://misskey-hub.net/ja/docs/for-admin/install/guides/)を参照してください。

:::danger
一度使用を始めたサーバーのドメイン・ホスト名では、データベースを作り直さないでください。
:::

## 本家との違い

| 項目 | 本家Misskey | Yamisskey |
|------|------------|-----------|
| リポジトリ | `misskey-dev/misskey` | `yamisskey-dev/yamisskey` |
| Dockerイメージ | `misskey/misskey` | [`yamisskey/yamisskey`](https://hub.docker.com/r/yamisskey/yamisskey) |
| Node.js / pnpm | — | 追従している本家のバージョンと同じ |
| PostgreSQL / Redis | — | 本家と同じ |
| 設定ファイル（`.config/`） | — | 本家と同じ |

必要な Node.js のバージョンは本家のリリースに合わせて変わります。アップデート前に[リリースノート](/fork/releases/)を確認してください。

## Docker Composeを使う

### リポジトリの取得

```sh
git clone -b master https://github.com/yamisskey-dev/yamisskey.git
cd yamisskey
```

### 設定

```sh
cp .config/docker_example.yml .config/default.yml
cp .config/docker_example.env .config/docker.env
cp ./compose_example.yml ./compose.yml
```

`default.yml` と `docker.env` をファイル内の説明に従って編集します。

### ビルド済みイメージを使う場合

Docker Hub で公開しているイメージ（amd64 / arm64）を使うと、手元でのビルドを省略できます。
`compose.yml` の `web` サービスの `build: .` を、使いたいバージョンのイメージに書き換えます。

```yaml
services:
  web:
    image: yamisskey/yamisskey:2026.11.1-yami-1.9.41
```

タグは[バージョン表記](/fork/releases/#バージョンの読み方)そのままです。公開中のタグは [Docker Hub](https://hub.docker.com/r/yamisskey/yamisskey/tags) で確認できます。

:::caution
`staging` タグはリリース前の検証用です。本番環境では使わないでください。
:::

### 自分でビルドする場合

```sh
sudo docker compose build
```

### 初期化と起動

```sh
sudo docker compose run --rm web pnpm run init
sudo docker compose up -d
```

## 手動で構築する

Node.js・PostgreSQL・Redis を用意したうえで、次の手順でビルドします。

```sh
git clone -b master https://github.com/yamisskey-dev/yamisskey.git
cd yamisskey
git submodule update --init
cp .config/example.yml .config/default.yml
# default.yml を編集
NODE_ENV=production pnpm install --frozen-lockfile
NODE_ENV=production pnpm run build
pnpm run init
NODE_ENV=production pnpm run start
```

systemd での常駐化やリバースプロキシの設定は本家と同じです。

## アップデート

:::caution
アップデートの前に必ず[リリースノート](/fork/releases/)を確認し、追加で必要な作業がないか把握してください。
:::

### Docker Compose（ビルド済みイメージ）

`compose.yml` のイメージタグを新しいバージョンに書き換えてから実行します。

```sh
sudo docker compose pull
sudo docker compose stop && sudo docker compose up -d
```

### Docker Compose（自分でビルド）

```sh
git stash
git checkout master
git pull
git submodule update --init
git stash pop
sudo docker compose build
sudo docker compose stop && sudo docker compose up -d
```

### 手動

```sh
git checkout master
git pull
git submodule update --init
NODE_ENV=production pnpm install --frozen-lockfile
NODE_ENV=production pnpm run build
pnpm run migrate
```

その後、プロセスを再起動します。

## 本家Misskeyからの乗り換えについて

:::danger
本家 Misskey で運用中のサーバーを Yamisskey に切り替える手順、およびその逆の手順は用意されていません。
:::

Yamisskey はデータベースに独自のテーブル列を追加し、いくつかの列の既定値も本家から変更しています。
そのため、Yamisskey で動かしたデータベースを本家 Misskey に戻すことは想定されていません。新しくサーバーを立てる場合に Yamisskey を選ぶことをおすすめします。

## 最初に確認する設定

Yamisskey は[既定値が本家と大きく異なります](/fork/for-admin/defaults/)。インストール直後は、一般ユーザーがローカルタイムラインの閲覧もパブリック投稿もできない状態です。
サーバーの方針に合わせて、コントロールパネルの「ロール」でベースロールを調整してください。
