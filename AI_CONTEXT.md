---
description: "このリポジトリで AI が従う規則の入口。プロジェクト概要の雛形、レイヤー規則、実装パターン、禁止事項、依存方針、命名、テスト、UI、ローカライズ、収益化、セキュリティ、Git、AI 協業の規則と、判断に迷ったときの参照順を定める。作業の最初に読み、実装判断の基準にする"
---

# AI Context

このファイルを最初に読み、すべての実装判断の基準にしてください。

## Charter Lookup

憲章参照: `docs/dev-charter/CHARTER_INDEX.md` でトピックを特定してから該当ファイルのみ読む

次の変更を始める前に、該当トピックを確認する: UI・ローカライズ・CI/ワークフロー・リリース・依存関係・ライセンス・PR/ブランチ運用。

1. `docs/dev-charter/CHARTER_INDEX.md` を読み、該当トピックのファイルを特定する
2. 特定したファイル（原則 1〜2 件）のみを読む
3. 参照後にユーザーへ提案・確認を行う

## Context Priority

指示が競合する場合は以下の順で優先してください：

1. **タスクコンテキスト** — Issue / Pull Request の指示（最優先）
2. **プロジェクトコンテキスト** — このファイル（`AI_CONTEXT.md`）
3. **憲章** — `docs/dev-charter/`
4. **グローバルコンテキスト** — AI のデフォルト知識

## Reading Order

AIはタスク開始時に以下の順で参照してください：

1. **[README.md](README.md)** — 概要・セットアップ・コマンド・プロジェクト構造
2. **[DEVELOPING.md](DEVELOPING.md)** — 開発フロー・実装規約・命名規則

必要に応じて以下を参照する（順不同）:

- **[CONTRIBUTING.md](CONTRIBUTING.md)** — PR・Issue ルール・コードレビューチェックリスト
- **[docs/architecture.md](docs/architecture.md)** — モジュール・コンポーネント構造・アーキテクチャ変更履歴
- **[docs/file-map.md](docs/file-map.md)** — ファイルレベルの依存関係（情報が足りない・古い場合は適宜探索し、追記・更新する）
- **[docs/specification.md](docs/specification.md)** — 機能仕様・データフロー
- **[docs/ui-design.md](docs/ui-design.md)** — UI 設計・コンポーネント仕様
- **[docs/implementation-guide.md](docs/implementation-guide.md)** — 依存追加の方針・命名規則・機能追加の手順・ビルドコマンド・言語設定・収益化の概要（依存やファイルの追加前、機能追加時）
- **[docs/development-rules.md](docs/development-rules.md)** — 初期セットアップ・テスト・Git 運用（`main` 直接コミット禁止）・AI 協業の規則（作業開始時、コミット・PR の前）
- **[docs/applied-charter-principles.md](docs/applied-charter-principles.md)** — 憲章の適用項・開発原則・UI・ローカライズ・言語方針・収益化・セキュリティの詳細（該当する実装や判断の前）
- **[docs/xcode-project-setup.md](docs/xcode-project-setup.md)** — Xcode プロジェクトの作成・Bundle ID・プライバシーマニフェスト・ExampleFeature 削除の手順（新しいアプリを始めるとき）
- **[docs/release-and-deploy.md](docs/release-and-deploy.md)** — ブランチ戦略・リリース・ホットフィックス・共通パッケージ更新・デプロイ先フォルダ（リリースやデプロイの前）

---

## Project Overview

<!-- TODO: プロジェクト開始時にこのセクションを記入する -->

**[AppName]** — [アプリの一行説明]

対象: クローズドな Mac app + iOS app（チーム規模: 個人〜3人、将来的に外部委託の可能性あり）

| 項目 | 値 |
|---|---|
| プラットフォーム | macOS XX.0+ / iOS XX.0+ |
| 言語 | Swift 5.9+ |
| UI | SwiftUI |
| ストレージ | [UserDefaults / SwiftData / CloudKit] |
| 外部ライブラリ | なし |

### Xcode Project Settings

```
Product Name:       [AppName]
Bundle Identifiers: [bundle.id]（macOS）/ [bundle.id.ios]（iOS）
Interface:          SwiftUI
Language:           Swift
Deployment Target:  macOS XX.0 / iOS XX.0
```

### Target Structure

```
[AppName]（macOS App）    – Bundle ID: [bundle.id]
[AppName] iOS（iOS App）  – Bundle ID: [bundle.id]（macOS と同一。Universal Purchase のため）
[AppName]Tests / [AppName]UITests
```

### Main Directories

```
Packages/Core/Sources/Core/
├── Features/         – 機能別 UI・ViewModel
├── Domain/           – Model・Protocol・UseCase
├── Infrastructure/   – 永続化・ネットワーク・サービス
└── Shared/           – ユーティリティ・拡張
App/
├── macOS/            – macOS アプリエントリーポイント（常に存在）
│   ├── App.swift          – @main struct XXX: App
│   ├── AppDependency.swift
│   └── RootView.swift
├── iOS/              – iOS ターゲット追加時に作成
│   ├── App.swift          – @main struct XXX: App
│   └── RootView.swift
└── Widget/           – Widget Extension 追加時に作成
    ├── WidgetBundle.swift – @main struct XXX: WidgetBundle
    ├── WidgetView.swift
    ├── Entry.swift        – TimelineEntry
    └── Provider.swift     – TimelineProvider
```

### Scope Exclusions

<!-- TODO: スコープ外の機能を列挙 -->
- （プロジェクト開始時に記入）

---

## Architecture Rules (Strictly Enforced)

- **Feature → Domain**: ✅ Allowed
- **Feature → Infrastructure**: ❌ Forbidden — inject via protocol
- **Domain → Infrastructure**: ❌ Forbidden — Domain must stay pure

## Layer Responsibilities

| Layer | Responsibility | May depend on |
|---|---|---|
| Features | UI, ViewModel, state | Domain only |
| Domain | Models, Protocols, UseCases | Nothing |
| Infrastructure | Network, Persistence, Services | Domain protocols |
| Shared | Utilities, Extensions | Nothing |

---

## Patterns to Follow

- ViewModels use `@MainActor @Observable` (iOS 17+), NOT `ObservableObject`
- UseCase protocols and implementations are `@MainActor`
- Repository protocols and implementations are `@MainActor`
- `AppDependency` is `@MainActor` — Repository・UseCase・ViewModel を統一して生成する
- Views receive ViewModels via `init` injection, stored as `@State`
- ViewModel generation happens in `App.swift` (WindowGroup = `@MainActor`), NOT inside View `init`
- All async operations use `async/await`, NOT Combine / DispatchQueue
- Business logic lives in UseCases, NOT ViewModels
- Repository protocols are defined in Domain; implementations in Infrastructure

---

## Strictly Forbidden

以下は理由を問わず行わないでください：

| 禁止事項 | 代わりに使うもの |
|---|---|
| `ObservableObject` / `@Published` | `@MainActor @Observable` |
| `@StateObject` / `@ObservedObject` | `@State` (for `@Observable`) |
| `Combine` / `PassthroughSubject` | `async/await` |
| `DispatchQueue.main.async` | `@MainActor` / `.task` |
| `import SwiftData` in Domain layer | Infrastructure 層でのみ使う |
| `import UIKit` in Features/Domain | SwiftUI に統一 |
| `force unwrap` (`!`) | `guard let` / `if let` / `throws` |
| ViewModel 内で `APIClient` を直接呼ぶ | UseCase 経由で呼ぶ |
| View 内にビジネスロジックを書く | UseCase に移動する |
| `AnyObject` / 型消去を不必要に使う | 具体的な protocol を定義する |
| `// swiftlint:disable` / `nonisolated(unsafe)` 等の抑制コメント（プロジェクトコード内） | 違反を根本修正する（ファイル分割・メソッド分割・struct 導入等） |

---

## When You Are Unsure

判断に迷ったときは以下の順で確認してください：

1. `docs/architecture.md` — レイヤー図とデータフローを確認
2. `docs/file-map.md` — ファイルの依存関係を確認
3. `docs/specification.md` — 機能仕様・動作定義を確認
4. `examples/FeatureExample/README.md` — 具体的な実装例を確認
5. `ExampleFeature/` の既存コード — 実際のパターンを確認
6. それでも不明な場合は**実装を止めて質問する**（間違った方向に進まない）

---

## What NOT to Change Without Discussion

以下はプロジェクトオーナーの承認なく変更しないでください：

- `AI_CONTEXT.md` 自体の内容
- `docs/architecture.md` のレイヤー構造
- `AppDependency.swift` の設計方針
- `Packages/Core/Package.swift` への依存追加
- `.swiftlint.yml` の `force_unwrapping` ルール
