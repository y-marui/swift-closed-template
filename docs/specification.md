---
description: "このテンプレートを使うリポジトリで、機能一覧、各機能の仕様と正常・エラーフロー、データモデル、ViewState を書く仕様書の雛形（ExampleFeature は削除対象）。機能仕様や動作を確認・更新するときに読む"
---

# Specification

機能仕様・動作定義・データフローを記録します。

---

## Feature List

> プロジェクト固有の機能一覧をここに記載してください。

| 機能名 | 概要 | 優先度 |
|---|---|---|
| ExampleFeature | サンプルフィーチャー（削除対象） | - |

---

## Feature Specification

### ExampleFeature (to be removed)

> このセクションはテンプレートです。実際の機能仕様に置き換えてください。

**概要:** サンプルアイテムの一覧取得・表示

**入力:** なし

**出力:** `[ExampleItem]` — サンプルアイテムの配列

**正常フロー:**
1. View が表示される（`onAppear`）
2. ViewModel が UseCase を呼び出す
3. UseCase が Repository 経由でデータを取得
4. ViewModel が state を更新
5. View が再描画される

**エラーフロー:**
- ネットワークエラー → エラーメッセージを表示
- データ未取得 → ローディング状態を表示

---

## Data Model

> プロジェクト固有のドメインモデルをここに記載してください。

### ExampleItem (to be removed)

```swift
struct ExampleItem: Identifiable {
    let id: UUID
    let title: String
    let createdAt: Date
}
```

---

## State Management

> 各フィーチャーの ViewState を記載してください。

```swift
enum ViewState {
    case idle
    case loading
    case loaded([Item])
    case error(String)
}
```
