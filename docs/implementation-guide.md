---
description: "依存追加の可否（追加してよい依存・いけない依存と記録先）、ファイルの命名規則、機能を追加するときの手順、ビルドコマンド、アプリ内の言語設定の標準実装、収益化の概要。新しい依存やファイル、機能を追加する前、ビルドや言語設定を確認するときに読む"
read_when: "依存を追加する前、新しいファイルを作る前、新機能を追加するとき、ビルドコマンドや言語設定の実装を確認するとき"
---

# Implementation Guide

`AI_CONTEXT.md` から分けた、実装時の手順と命名・依存の規則。レイヤー規則・パターン・禁止事項は `AI_CONTEXT.md` にある。

## Dependency Policy (Guardrail)

依存追加前に必ず確認してください：

**追加してよい依存:**
- Apple 純正 framework の薄いラッパー（例: KeychainAccess）
- テスト専用ライブラリ（例: Quick/Nimble）— testTarget にのみ追加

**追加してはいけない依存:**
- RxSwift / Combine ベースのライブラリ（async/await に統一）
- 巨大な UI フレームワーク（SwiftUI に統一）
- Domain 層に import が必要になるライブラリ

依存を追加する場合は `Packages/Core/Package.swift` の該当ターゲットに追記し、
`docs/architecture.md` の「アーキテクチャ変更履歴」セクションに理由を記録してください。

## File Naming

- `FeatureNameView.swift` — SwiftUI View
- `FeatureNameViewModel.swift` — `@MainActor @Observable` ViewModel
- `FeatureNameUseCase.swift` — `@MainActor` Protocol + implementation (同一ファイル)
- `FeatureNameRepositoryProtocol.swift` — `@MainActor` Repository protocol (Domain)
- `FeatureNameRepository.swift` — `@MainActor` Repository implementation (Infrastructure)

## When Adding a Feature

1. Create `Packages/Core/Sources/Core/Features/FeatureName/`
2. Add `FeatureNameView.swift`, `FeatureNameViewModel.swift`, `FeatureNameUseCase.swift`
3. Define Domain model in `Domain/Models/`
4. Define `@MainActor` Repository protocol in `Domain/Repositories/`
5. Implement `@MainActor` Repository in `Infrastructure/Services/`
6. Register in `AppDependency.swift`
7. Add unit tests (`@MainActor` test class) in `Packages/Core/Tests/CoreTests/`

具体的な実装例は `examples/FeatureExample/README.md` を参照してください。

## Project Overview Details

`AI_CONTEXT.md` の「Project Overview」から分けた、ビルドコマンド・言語設定・収益化の記述。

### Build Commands

```bash
# Swift Package
swift build
swift test

# Xcode Project を使う場合
xcodebuild -project "[AppName].xcodeproj" -scheme "[AppName]" build
```

Makefile コマンド: `make bootstrap` / `make lint` / `make format` / `make build` / `make test` / `make clean`

### Localization

アプリ内の言語設定を標準実装済み。優先順位：ユーザー設定 → システム言語 → 英語

- `AppLanguage`（`system, ja, en, zh-Hans, hi, es, fr, pt`）は `Packages/Core` の Domain に置く（Foundation のみに依存）
- 保存は App Group の `UserDefaults` の `appLanguage`。不明な値は `system` として扱う
- 反映は全シーンのルートに `.environment(\.locale, language.resolvedLocale)`（即時反映）
- 設定画面の「言語」セクションは `SettingsView`（`Picker`）
- `String(localized:)`・App Intents・AppleScript が必要なときの手順など、詳細は `Resources/Localization/README.md` を参照

### Monetization

Apple App Store 配信。初回利用から **1 か月間の無料試用**（機能制限なし）、試用終了後は月間/年間サブスクリプションまたは買い切りで継続利用。詳細は `MONETIZATION.md` を参照。
