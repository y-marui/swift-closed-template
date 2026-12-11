---
description: "ブランチ戦略とコミット形式、リリースとホットフィックスの手順、共通パッケージ swift-app-monetization の更新、make deploy の入れ先フォルダ（DEPLOY_DIR）を定める。リリース・ホットフィックス・デプロイ・共通パッケージの更新をするときに読む"
read_when: "ブランチを切る、リリースやホットフィックスをする、make deploy の入れ先を変える、swift-app-monetization の版を上げるとき"
---

# Release and Deploy

`DEVELOPING.md` から分けた、リリース・デプロイ・共通パッケージ更新の手順。

## Branch and Release Flow

### Branch Strategy

```
feature/xxx → step0N-xxx → main → タグ付け
```

- `main`: リリース済みコード
- `step0N-xxx`: 現在の Step ブランチ（ロードマップの Step 単位）
- `feature/xxx`: 機能単位の作業ブランチ

Step ブランチを使わない場合:

```
feature/xxx → main → タグ付け
```

コミットは Conventional Commits 形式：

```
feat: 新機能の追加
fix: バグ修正
refactor: リファクタリング
docs: ドキュメント更新
```

### Release Steps

1. `main` ブランチに PR をマージ
2. CI（lint / build）がグリーンであることを確認
3. `git tag v1.x.x` でタグを打つ
4. Xcode Organizer でアーカイブ・提出

```bash
git tag -a v1.0.0 -m "Release v1.0.0"
git push origin v1.0.0
```

### Hotfix Steps

```bash
git checkout -b hotfix/issue-description main

# 修正・テスト
make test

git checkout main && git merge hotfix/issue-description
git tag -a v1.0.1 -m "Hotfix v1.0.1"
git push origin main v1.0.1
```

### Updating swift-app-monetization

共通パッケージ `swift-app-monetization` は、解決した版が `Package.resolved` とビルドキャッシュ（`build/SourcePackages`）に固定される。`branch: "main"` で依存していても、固定された版は自動では上がらず、古い課金ロジック（例: 試用が 1 か月のまま）でビルドしてしまうことがある。

- `make build`（`make ios`・`make deploy` を含む）は、実行前に `scripts/check-package-updates.sh` で新しい版を確認し、あれば警告する
- `make ios-release`・`make deploy-release` は、新しい版があるとエラーで止まる
- `make update-packages` で、`Package.resolved` の更新と、古いビルドキャッシュの削除を行う。次のビルドで最新の版を取り込む
- このパッケージに依存していない間は、どちらのスクリプトも何もしない。ネットワークに届かないときも、黙ってスキップする
- タグ（`v0.1.0` 以降）で依存するようになったら、同じチェックが、新しいタグがあると警告する（依存の要件の範囲外のこともある）

## Deploy Folder

`make deploy` と `make deploy-release` は、アプリを `/Applications` 直下ではなく `DEPLOY_DIR`（既定は `/Applications/My Swift`）に入れる。自作アプリが増えても `/Applications` 直下が散らからず、App Store 版と同名でも衝突しないため。インストールは `scripts/install-app.sh` が行い、確認は `scripts/test-install-app.sh`（一時フォルダだけを使う）で行う。

- 入れ先を変えるには、`.env`（または `make deploy DEPLOY_DIR=...`）で `DEPLOY_DIR` を指定する。`/Applications` 直下に入れたいときは `DEPLOY_DIR=/Applications` とする（このとき旧い場所の整理は行わない）
- `install-my-apps`（dotfiles）が読む DMG は、iCloud の `Build/Swift` に置く。`.env` の `DMG_DEST` を `~/Library/Mobile Documents/com~apple~CloudDocs/Build/Swift` にする。`Build` 直下に置いた DMG は、`install-my-apps` が Swift として扱うが、`make dmg` は移すよう注意を出す
- ウィジェットを持つアプリは、`Makefile` の `WIDGET_APPEX` を `$(DEPLOY_DIR)/<App>.app/Contents/PlugIns/...` で書く
- `MIGRATE_OLD`（既定 `true`）は、移行期間の措置。`/Applications` 直下に残っている旧い同じアプリを、デプロイ時に削除する。削除するのは、デプロイ先に同名のアプリがなく、App Store 版でなく、バンドル ID が同じときだけ。デプロイ先と旧い場所の両方にあるときは削除せず知らせる。全 Mac の移行が済んだら `false` にする（ロジックは残す）
