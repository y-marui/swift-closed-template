---
description: "ビルド・テスト・実装規約・命名規則・トラブルシューティングなど開発者向けの日常手順。Xcode プロジェクト作成とリリース・デプロイは docs/ へのリンクで示す。開発の開始時、コマンドや規約の確認時に読む"
read_when: "ビルド・テスト・lint のコマンド、機能追加の手順、命名規則、Lint やビルドの不具合の対処を確認するとき"
---

# Developing Guide

ビルド・テスト・実装規約・命名規則など、開発者向けの情報をまとめています。

## Setup

[README-jp.md](README-jp.md) のセットアップ手順に従ってください。

### Xcode Configuration

DerivedData をプロジェクト内（`DerivedData/`）に配置することで `make clean` で一括削除できる。

初回セットアップ時に以下を実施する：

1. `~/Library/Developer/Xcode/DerivedData/` を削除（任意）
2. Xcode > Settings（⌘,）> Locations > Derived Data: **Relative** を選択

---

## Roadmap

<!-- TODO: プロジェクト開始時に Step を記入する -->

| Step | 内容 | 状態 |
|---|---|---|
| 01 | [機能名] | 未着手 |
| 02 | [機能名] | 未着手 |
| 03 | [機能名] | 未着手 |
| 04 | [機能名] | 未着手 |
| 05 | [機能名] | 未着手 |
| 06 | 収益化（購入ダイアログ・StoreKit 2） | 未着手 |
| 07 | ローカライズ | 未着手 |
| 08 | Polish + App Store 提出 | 未着手 |

---

## Daily Commands

```bash
make lint     # SwiftLint でコード品質チェック
make format   # SwiftFormat でコード整形
make test     # テスト実行
make build    # ビルド
make clean    # ビルド成果物削除
```

---

## Feature Addition Workflow

### 1. Create the Directory

```bash
mkdir -p Packages/Core/Sources/Core/Features/NewFeature/
```

### 2. Add the ViewModel

```bash
cp templates/feature/ViewModel.swift.template \
  Packages/Core/Sources/Core/Features/NewFeature/NewFeatureViewModel.swift
```

`{{FeatureName}}` を実際の名前に置き換えてください。

### 3. Add the View

```bash
cp templates/feature/View.swift.template \
  Packages/Core/Sources/Core/Features/NewFeature/NewFeatureView.swift
```

### 4. Add UseCase / Repository (If Needed)

```bash
cp templates/feature/UseCase.swift.template \
  Packages/Core/Sources/Core/Domain/UseCases/NewFeatureUseCase.swift
```

### 5. Register in AppDependency.swift

```swift
let newFeatureUseCase = NewFeatureUseCaseImpl(repository: newFeatureRepository)
let newFeatureViewModel = NewFeatureViewModel(useCase: newFeatureUseCase)
```

詳細は `examples/FeatureExample/README.md` を参照してください。

---

## Testing

テストは `Packages/Core/Tests/CoreTests/` に配置します。Given / When / Then 構造で記述してください：

```swift
func test_onAppear_loadsItems() async {
    // Given
    let mock = MockUseCase(result: .success([...]))
    let sut = MyViewModel(useCase: mock)

    // When
    await sut.onAppear()

    // Then
    XCTAssertEqual(...)
}
```

---

## Coding Conventions

詳細は [AI_CONTEXT.md](AI_CONTEXT.md) を参照してください。

### Key Points

- `@Observable` + `@MainActor` を使う（`ObservableObject` 禁止）
- `async/await` を使う（`Combine` 禁止）
- View にビジネスロジックを書かない
- `guard let` / `if let` を使う（force unwrap `!` 禁止）
- ビジネスロジックは UseCase に、UI 状態は ViewModel に

---

## Development Flow

ブランチ戦略・コミット形式・リリース・ホットフィックスの手順、共通パッケージ `swift-app-monetization` の更新、`make deploy` の入れ先フォルダ（`DEPLOY_DIR`）は [docs/release-and-deploy.md](docs/release-and-deploy.md) を参照してください。

---

## Naming Conventions

| 種別 | 規則 | 例 |
|---|---|---|
| Feature ディレクトリ | UpperCamelCase | `UserProfile/` |
| Swift ファイル | UpperCamelCase | `UserProfileView.swift` |
| テストファイル | 対象クラス名 + Tests | `UserProfileViewModelTests.swift` |
| ドキュメント | kebab-case | `architecture-evolution.md` |

## Dependency Package Management

このプロジェクトはサードパーティ依存を持たない設計です（Apple 純正 framework のみ）。追加してよい依存・いけない依存と記録先は [docs/implementation-guide.md](docs/implementation-guide.md) の「Dependency Policy」を参照してください。

---

## Changing SwiftLint Rules

`.swiftlint.yml` を変更する際の一般方針は
[`docs/dev-charter/topics/swift/SWIFT_DEV_ENV.md`](docs/dev-charter/topics/swift/SWIFT_DEV_ENV.md)
の「Changing SwiftLint Rules」を参照。このプロジェクト固有のルールは以下のとおり：

- `force_unwrapping` は原則 warning のまま維持する（`!` は使わない）

---

## Troubleshooting

### Lint Errors

```bash
make format   # 自動修正
make lint     # 再チェック
```

### Build Failures

```bash
make clean
make build    # フル出力で確認
```

### Package Resolution Issues

```bash
# Swift Package Manager
swift package resolve

# Xcode Project の場合
xcodebuild -resolvePackageDependencies -project "[AppName].xcodeproj"
```

---

## Debugging

<!-- TODO: プロジェクト固有のデバッグ手順をここに記入する -->

デバッグ用の `print` 文は本番コードに残さないでください。

---

## Xcode Project and Example Code

Xcode プロジェクトの作成、Bundle ID の規則、プライバシーマニフェスト、`ExampleFeature` の削除手順は [docs/xcode-project-setup.md](docs/xcode-project-setup.md) を参照してください。
