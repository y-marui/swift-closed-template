---
description: "TodoList フィーチャーを例にした機能追加の手順の後半。View、Repository 実装、AppDependency への登録、RootView への追加の各ステップと、よくある間違いの対比表を示す。Domain・UseCase・ViewModel を作り終えたあと、View と依存の配線を書くときに読む"
read_when: "新しいフィーチャーの View を作る、Repository 実装を追加する、AppDependency と RootView に登録するとき"
---

# Feature Example: TodoList (Part 2)

[README.md](README.md) の Step 1〜4（Domain モデル・Repository プロトコル・UseCase・ViewModel）の続きです。

## Step 5: Define the View

`Features/TodoList/TodoListView.swift`

```swift
import SwiftUI

struct TodoListView: View {

    @State private var viewModel: TodoListViewModel
    @State private var newTitle = ""

    init(viewModel: TodoListViewModel) {
        _viewModel = State(initialValue: viewModel)
    }

    var body: some View {
        Group {
            switch viewModel.state {
            case .idle:
                Color.clear
            case .loading:
                ProgressView()
            case .loaded(let todos), .refreshing(let todos):
                List(todos) { todo in
                    Text(todo.title)
                        .strikethrough(todo.isDone)
                }
                .refreshable { await viewModel.refresh() }
            case .error(let message):
                ContentUnavailableView {
                    Label {
                        Text("common.error.title", bundle: .module)
                    } icon: {
                        Image(systemName: "exclamationmark.triangle")
                    }
                } description: {
                    Text(message)
                }
            }
        }
        .navigationTitle(Text("todo.list.title", bundle: .module))
        .toolbar {
            ToolbarItem(placement: .primaryAction) {
                Button {
                    Task { await viewModel.addTodo(title: String(localized: "todo.new.placeholder", bundle: .module)) }
                } label: {
                    Text("todo.add.button", bundle: .module)
                }
            }
        }
        .task { await viewModel.onAppear() }
    }
}
```

---

## Step 6: Add the Repository Implementation

`Infrastructure/Services/TodoRepository.swift`

```swift
import Foundation

// API ベースの場合
struct TodoAPIRepository: TodoRepositoryProtocol {

    private let apiClient: APIClientProtocol

    init(apiClient: APIClientProtocol) {
        self.apiClient = apiClient
    }

    func fetchAll() async throws -> [Todo] {
        // let dtos: [TodoDTO] = try await apiClient.get(path: "/todos")
        // return dtos.map { $0.toDomain() }
        return []
    }

    func save(_ todo: Todo) async throws {
        // try await apiClient.post(path: "/todos", body: TodoDTO(from: todo))
    }

    func delete(id: UUID) async throws {
        // try await apiClient.delete(path: "/todos/\(id)")
    }
}
```

---

## Step 7: Register with AppDependency

`App/AppDependency.swift`

```swift
// Repositories セクションに追加
let todoRepository: TodoRepositoryProtocol

// init() 内に追加
self.todoRepository = TodoAPIRepository(apiClient: apiClient)

// ViewModel Factories セクションに追加
@MainActor
func makeTodoListViewModel() -> TodoListViewModel {
    TodoListViewModel(useCase: TodoListUseCase(repository: todoRepository))
}
```

---

## Step 8: Add to RootView

```swift
NavigationStack {
    TodoListView(viewModel: dependency.makeTodoListViewModel())
}
```

---

## Common Mistakes

| ❌ やってはいけない | ✅ 正しい |
|---|---|
| `ViewModel` 内で `APIClient` を直接呼ぶ | `UseCase` 経由で呼ぶ |
| `Domain` モデルに `import SwiftData` を書く | `Infrastructure` 層でのみ使う |
| `View` 内にビジネスロジックを書く | `UseCase` に移動する |
| `@StateObject` / `ObservableObject` を使う | `@Observable` + `@State` を使う |
| `DispatchQueue` / Combine を使う | `async/await` + `.task` を使う |
