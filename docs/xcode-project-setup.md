---
description: "新規プロジェクトで Xcode プロジェクトを作る手順（ソース配置、Core パッケージの追加、自動生成テストターゲットの扱い、macOS・iOS・Widget の Bundle ID 規則、プライバシーマニフェスト）と、ExampleFeature を削除する手順。新しいアプリを始めるとき、サンプルコードを片付けるときに読む"
read_when: "テンプレートから新しいアプリを始めて Xcode プロジェクトを作る、Bundle ID や PrivacyInfo.xcprivacy を設定する、ExampleFeature を削除するとき"
---

# Xcode Project Setup

`DEVELOPING.md` から分けた、Xcode プロジェクトの作成とサンプルコード削除の手順。

## Steps for Creating the Xcode Project

テンプレートは `.xcodeproj` を含まない。新規プロジェクト開始時に Xcode で作成する。

### 1. Create the Project

Xcode > File > New > Project でアプリを作成する。

- **保存先**: このリポジトリのルートディレクトリ
- **Interface**: SwiftUI
- **Language**: Swift
- **Include Tests**: チェックしてもしなくても良い（後述）

### 2. Place the Source Files

Xcode が生成するアプリソース（`[AppName]App.swift` 等）を `App/` に移動する。
プラットフォームが複数の場合は `App/macOS/`・`App/iOS/` に分ける。

```
App/
├── macOS/
│   ├── [AppName]App.swift
│   ├── AppDependency.swift
│   └── RootView.swift
└── iOS/
    ├── [AppName]iOSApp.swift
    └── iOSRootView.swift
```

Xcode のプロジェクトナビゲーターでもフォルダ参照を `App/` に合わせること。

### 3. Add the Core Package

Xcode > File > Add Package Dependencies...

ローカルパッケージとして `Packages/Core` を追加し、アプリターゲットにリンクする。

### 4. Handling Auto-Generated Test Targets

Xcode が自動生成する `[AppName]Tests`・`[AppName]UITests` はユニットテストを置く場所ではない（ユニットテストは `Packages/Core/Tests/CoreTests/` に置く）。

- **削除推奨**: ロジックテストは Core 側に集約するため、不要なら削除してよい
- **残す場合**: UI テスト（XCUITest）のみに限定して使う

### 5. Check `.gitignore`

自動生成された `[AppName].xcodeproj/xcuserdata/` 等がコミットされないことを確認する。

### 6. Bundle ID When Combining macOS + iOS + Widget

`project.yml` の Widget（`type: app-extension`, `supportedDestinations: [iOS, macOS]`）を
macOS App と iOS App の**両方**に埋め込む場合、Bundle ID は以下の規則に必ず従うこと：

- macOS App: `y.marui.<AppName>`
- iOS App: `y.marui.<AppName>`（macOS と**同一**にする）
- Widget（単一ターゲット。macOS・iOS 共通）:
  ```yaml
  PRODUCT_BUNDLE_IDENTIFIER: y.marui.<AppName>.Widget
  ```
- その他の Extension: `y.marui.<AppName>.<ExtensionName>`（`.iOS` は挟まない）

**理由**: macOS 版と iOS 版を 1 つの App Store Connect レコード（Universal Purchase）にまとめ、
購入権限を共有するため（`MONETIZATION_POLICY.md` の Apple App Store Policy）。Universal Purchase は
Bundle ID の同一が要件で、別 ID のままでは購入が共有されない。また Apple の要件により、埋め込まれる
Extension の Bundle ID は親アプリの Bundle ID を接頭辞に持たなければならない（`Embedded binary's
bundle identifier is not prefixed with the parent app's bundle identifier` エラー）が、親が同一 ID
なので Widget を SDK 条件（`PRODUCT_BUNDLE_IDENTIFIER[sdk=iphone*]`）で出し分ける必要はない。

以前の規約は「macOS と iOS の Bundle ID を分け、Widget を SDK 条件で出し分ける」だったが、
2026-09-21 に上記へ変更した。既存アプリは各リポジトリの `AI_CONTEXT.md` の Bundle ID 記述に従う。

### 7. Privacy Manifest

`App/PrivacyInfo.xcprivacy` は、App Store Connect へのアップロードに必要なプライバシーマニフェスト。
`project.yml` で、アプリと拡張機能（Widget・Intents・Keyboard 等）の**全ターゲット**の `sources` に
同じファイルを含める（ターゲットごとに複製しない）。iOS・Widget のターゲットをコメントアウト
から有効にするときも、`- path: App/PrivacyInfo.xcprivacy` の行を一緒に有効にする。

- 雛形は、トラッキングなし・収集データなし、`UserDefaults` の理由 `CA92.1`（アプリ自身の設定）と
  `1C8F.1`（App Group で共有する設定）。このテンプレートの `AppGroup.swift` が `UserDefaults` を使うため
- アプリで他の「理由の申告が必要な API」（ファイル日時・起動時間・ディスク容量・アクティブな
  キーボード）を使うなら、該当するカテゴリと理由コードを追記する。使う API は、コードを検索して確認する
- サードパーティの SDK（Google サインイン等）が収集するデータは、アプリのマニフェストではなく
  App Store Connect の「アプリのプライバシー」の回答に影響する。SDK のマニフェストを確認する
- 詳細は dev-charter の `topics/swift/SWIFT_DEV_ENV.md` の「Privacy Manifest」を参照する

---

## Steps to Remove Example Code

`ExampleFeature` はテンプレートのサンプルです。
実際のプロジェクト開始後、最初の本番フィーチャーが動作したら以下を削除してください。

```bash
rm -rf Packages/Core/Sources/Core/Features/ExampleFeature/
rm Packages/Core/Sources/Core/Domain/Models/ExampleItem.swift
rm Packages/Core/Sources/Core/Domain/Repositories/ExampleRepositoryProtocol.swift
rm Packages/Core/Sources/Core/Domain/UseCases/UseCasePlaceholder.swift
rm Packages/Core/Sources/Core/Infrastructure/Network/APIClient.swift        # 独自実装に置き換えた場合
rm Packages/Core/Sources/Core/Infrastructure/Persistence/ExampleItemRecord.swift
rm Packages/Core/Sources/Core/Infrastructure/Services/ExampleRepository.swift
```

その後 `make test` が通ることを確認してください。
