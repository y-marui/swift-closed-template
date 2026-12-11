---
description: "ファイルレベルの依存関係の記録形式と、エントリーポイント・言語設定まわりのファイルマップ。このテンプレートを使うリポジトリで、コードベースを探索したあとに追記・更新する文書で、ファイル間の依存を調べるときに読む"
---

# File Map

ファイルレベルの依存関係を記録します。
初回のコードベース探索後に追記し、変更のたびに更新してください。

## Record Format

```
ファイル: パス/から/ファイル.swift
依存先:
  - パス/先/依存ファイル.swift (理由)
被依存先（参照元）:
  - パス/参照/元ファイル.swift
```

---

## Entry Points

| ファイル | 役割 |
|---|---|
| `App/macOS/App.swift` | macOS アプリエントリーポイント・ルートビュー |
| `App/macOS/AppDependency.swift` | DI コンテナ |
| `App/macOS/AppGroup.swift` | App Group ID と共有 `UserDefaults` |
| `App/PrivacyInfo.xcprivacy` | プライバシーマニフェスト。アプリと拡張機能の全ターゲットで共有する。`UserDefaults` の使用理由を申告し、トラッキングと収集データはなし |

---

## AI Context Documents

| ファイル | 役割 |
|---|---|
| `AI_CONTEXT.md` | AI が従う規則の入口（参照順序・プロジェクト概要・アーキテクチャ規則・禁止事項・変更に承認が要る項目） |
| `docs/implementation-guide.md` | 依存追加の方針・命名規則・機能追加の手順・ビルドコマンド・言語設定・収益化の概要 |
| `docs/development-rules.md` | 初期セットアップ・テスト・ドキュメント同期・Git 運用・AI 協業の規則 |
| `docs/applied-charter-principles.md` | 憲章の適用項・開発原則・UI・ローカライズ・言語方針・収益化・セキュリティの詳細 |
| `docs/xcode-project-setup.md` | Xcode プロジェクトの作成・Bundle ID・プライバシーマニフェスト・ExampleFeature 削除の手順 |
| `docs/release-and-deploy.md` | ブランチ戦略・リリース・ホットフィックス・共通パッケージ更新・デプロイ先フォルダ |

---

## Dependency Map

> ここにプロジェクト固有のファイルマップを記録してください。
> 例: `AppDependency.swift` → `ExampleRepository.swift` → `ExampleRepositoryProtocol.swift`

### Language Setting

| ファイル | 役割 | 依存先 |
|---|---|---|
| `Packages/Core/Sources/Core/Domain/Models/AppLanguage.swift` | 言語の型・`resolvedLocale` | Foundation |
| `Packages/Core/Sources/Core/Features/Settings/SettingsView.swift` | 「言語」セクションの `Picker` | `AppLanguage.swift`、`Resources/Localizable.xcstrings` |
| `Packages/Core/Sources/Core/Shared/LocalizedViews.swift` | `bundle:` を取る `Button`・`Label`・`Picker` 等のイニシャライザ | — |
| `Packages/Core/Sources/Core/Resources/Localizable.xcstrings` | 文言カタログ（7 言語） | — |
| `App/macOS/App.swift` | `Settings` シーンと `.environment(\.locale, ...)` | `AppLanguage.swift`、`SettingsView.swift`、`AppGroup.swift` |

<!-- プロジェクト開始後に追記 -->
