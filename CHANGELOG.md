# Changelog

## [Unreleased]

### Added
- `make deploy` / `make deploy-release` の入れ先を `/Applications` 直下から `DEPLOY_DIR`（既定 `/Applications/My Swift`）に変更。インストールは `scripts/install-app.sh` に切り出し、`scripts/test-install-app.sh` を追加した。DMG の公開先は iCloud の `Build/Swift`（`.env.example` の `DMG_DEST`）。入れ先は `.env` の `DEPLOY_DIR`（`/Applications` 直下に戻すこともできる）で変えられる。旧い場所の同じアプリを消す `MIGRATE_OLD` は移行期間の措置で既定 `true`（デプロイ先にも同名があるとき、App Store 版、バンドル ID が違うときは消さない）
- 共通パッケージ `swift-app-monetization` の新しい版を警告するチェック（`scripts/check-package-updates.sh`、`make check-packages`）と、更新用の `make update-packages` を追加した。`make build` の前に毎回実行し、`make ios-release`・`make deploy-release` は古い版だとエラーで止まる。依存していない間は何もしない（`DEVELOPING.md`、y-marui/swift-stick-mark の 2026-10-08 の事例）
- プライバシーマニフェスト（`App/PrivacyInfo.xcprivacy`）を追加し、`project.yml` の全ターゲット（コメントアウトされた iOS・Widget の雛形を含む）で共有する。`DEVELOPING.md` に「Privacy Manifest」を追加した（y-marui/swift-stick-mark#81、y-marui/dev-charter#186）
- `bundle:` を取る `Button`・`Label`・`Section`・`Picker`・`Toggle`・`TextField`・`ProgressView` のイニシャライザ（`Shared/LocalizedViews.swift`）と、ビュー外の文言用の `AppLanguage.localizedString(_:bundle:)` を追加した。7 アプリへの展開で、`String(localized:)` が言語設定に従わない箇所が多く見つかったため（dev-charter の `topics/swift/SWIFT_LOCALIZATION.md`）
- アプリ内の言語設定の標準を追加（`AppLanguage`・App Group への保存・`Settings` シーンの言語 `Picker`・`Localizable.xcstrings` の雛形）。`Packages/Core` に `defaultLocalization: "ja"` を設定し、`AI_CONTEXT.md` の Localization と `Resources/Localization/README.md` を更新した（#41）
- Markdown 見出し言語チェック（`scripts/check-markdown-heading-language.sh`）を pre-commit に追加し、全ドキュメントの見出しを英語に統一（#24）
- Codex 用 `AGENTS.md` を追加（#24）
### Changed
- doc-lint のサイズ超過を解消した。`DEVELOPING.md` のリリース・デプロイ・共通パッケージ更新を `docs/release-and-deploy.md` に、Xcode プロジェクト作成・サンプル削除を `docs/xcode-project-setup.md` に、`examples/FeatureExample/README.md` の Step 5 以降を `PRESENTATION_AND_WIRING.md` に分けた。`README.md`・`README-jp.md` の Runbook は詳細へのリンクに置き換えた（#76）
- `AI_CONTEXT.md` を doc-lint のサイズ基準（200 行・3,000 トークン）に収めるため、詳細を `docs/implementation-guide.md`・`docs/development-rules.md`・`docs/applied-charter-principles.md` に分けた（内容は変えず移動）。`AI_CONTEXT.md` の参照順序、`docs/file-map.md`、README の Documentation に追加した（#76）
- `templates/feature/View.swift.template` と `examples/FeatureExample/README.md` の `String(localized:)` を `Text(_, bundle: .module)` に置き換え、アプリ内の言語設定が新機能の画面にも反映されるようにした。テンプレートのキーはカタログの `common.error.title`・`common.retry` に揃えた。`Resources/Localization/README.md` の文言の書き方も同様に更新した（#41）
- macOS と iOS の Bundle ID を同一にする規約に変更した（Universal Purchase で購入権限を共有するため）。`DEVELOPING.md` の「Bundle ID When Combining macOS + iOS + Widget」、`AI_CONTEXT.md`、`project.yml` のコメントアウト部を更新し、Widget の `[sdk=iphone*]` 上書きを廃止した（y-marui/swift-leaf-mark#20）
- `SWIFT_STRICT_CONCURRENCY` を `complete` に設定し、CI とローカルビルドの concurrency チェック基準を統一（#22）
- dev-charter を 2026-08-08 版に更新。マネタイズ方針を Sublime Text 方式から Apple App Store 方式（1 か月無料試用 → サブスクリプション/買い切り）に変更、AI ツール分担に Codex を追加（#24）
- dev-charter に新設された `topics/swift/SWIFT_DEV_ENV.md` を取り込み、`DEVELOPING.md` の「Changing SwiftLint Rules」の一般方針部分を同トピックへの参照に置き換え、`AI_CONTEXT.md` の Applied Charter Principles にも参照を追加（y-marui/dev-charter#134）
### Fixed
