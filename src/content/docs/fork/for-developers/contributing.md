---
title: 開発に参加する
description: Yamisskeyの開発環境の構築と、変更を取り込むまでの流れ
sidebar:
  order: 3
---

Yamisskey の開発に参加するための手引きです。
最新の手順はリポジトリの [DEVELOPMENT.md](https://github.com/yamisskey-dev/yamisskey/blob/develop/DEVELOPMENT.md) を参照してください。
コーディング規約やテストの書き方は本家と共通で、[CONTRIBUTING.md](https://github.com/yamisskey-dev/yamisskey/blob/develop/CONTRIBUTING.md) にまとまっています。

## 開発方針

- **プライバシーと心理的安全を最優先にする。** 新しい機能は「守る側」を既定値にします。
- **本家の変更は選択的に取り込む。** 本家の新機能が Yamisskey の方針と衝突する場合は、独自の挙動を維持します。
- **独自の変更は小さく保つ。** 本家への追従を続けるため、本家のコードとの差分は必要最小限にします。

## 開発環境

```sh
git clone https://github.com/yamisskey-dev/yamisskey.git
cd yamisskey
git remote add upstream https://github.com/misskey-dev/misskey.git
git submodule update --init
pnpm install
pnpm build
pnpm build-misskey-js-with-types
```

設定ファイルの用意と起動方法は本家と同じです。Dev Container にも対応しています。

## ブランチ

| ブランチ | 用途 | 環境 |
|---------|------|------|
| `develop` | 開発 | — |
| `staging` | リリース前のテスト | [beta.yami.ski](https://beta.yami.ski) |
| `master` | 本番 | [yami.ski](https://yami.ski) |

変更は `develop` → `staging` → `master` の一方向に流れます。`staging` と `master` で直接開発はしません。

## 変更を送る

1. `develop` からトピックブランチを作成します。
2. 変更をコミットします。コミットメッセージは `fix(backend): …` `feat(frontend): …` のような形式です。
3. ユーザーや運営者に影響する変更は、`DIFFERENCE.md` の `Unreleased` に追記します。
4. `develop` に向けて Pull Request を作成します。

### 気をつけること

- 文言を追加するときは `locales/ja-JP.yml` だけを編集します。他の言語ファイルは編集しません。
- API を変更したら `pnpm build-misskey-js-with-types` で misskey-js の型を再生成します。
- マージ済みの migration は編集しません。
- 新しいファイルには SPDX ライセンスヘッダーを付けます。

## テスト

テストの実行方法は本家と同じです。

Yamisskey 独自の注意点として、テスト環境（`NODE_ENV=test`）では、ロールポリシーやユーザー設定の既定値、未ログイン閲覧の非公開化が**本家と同じ挙動に戻る**ようになっています。本家から取り込んだテストをそのまま通すための措置です。
独自機能のテストを書くときは、必要な設定やポリシーをテスト内で明示的に指定してください。

## 本家への追従

本家 Misskey の新しいリリースは、タグ単位で `develop` にマージします。

```sh
git fetch upstream --tags
git switch -c chore/merge-upstream-<version> develop
git merge --no-ff <version>
```

コンフリクトを解決したら、`DIFFERENCE.md` に次の3点を記録します。

- 運用上の注意（Node.js の要件変更、migration の有無など）
- 本家の主な変更
- Yamisskey 側で行った追従対応（どの独自挙動を維持したか）

## リリース

1. `DIFFERENCE.md` の `Unreleased` に変更点をまとめます。
2. `package.json` の `version` を[バージョン表記](/fork/releases/#バージョンの読み方)に従って更新します。
3. `staging` で検証し、`master` へのリリース用 Pull Request を作成します。
4. `master` にマージされると、タグと GitHub Release が自動で作成され、Docker イメージが [Docker Hub](https://hub.docker.com/r/yamisskey/yamisskey) に公開されます。
