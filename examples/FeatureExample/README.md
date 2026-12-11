# Feature Example: TodoList

`ExampleFeature` を参考に、実際のフィーチャーを追加する手順を示します。
ここでは「TodoList（タスク一覧）」フィーチャーを例に説明します。

## Final File Structure

```
Packages/Core/Sources/Core/
├── Domain/
│   ├── Models/
│   │   └── Todo.swift                    # Domainモデル
│   └── Repositories/
│       └── TodoRepositoryProtocol.swift  # Repositoryプロトコル
├── Features/
│   └── TodoList/
│       ├── TodoListView.swift            # View
│       ├── TodoListViewModel.swift       # ViewModel
│       └── TodoListUseCase.swift         # UseCase
└── Infrastructure/
    └── Services/
        └── TodoRepository.swift          # Repository実装
```

---

## Step 1: Define the Domain Model

`Domain/Models/Todo.swift`

```swift
import Foundation

// ✅ pure Swift struct — framework の import なし
struct Todo: Identifiable {
    let id: UUID
    var title: String
    var isDone: Bool
    let createdAt: Date
}
```

---

## Step 2: Define the Repository Protocol

`Domain/Repositories/TodoRepositoryProtocol.swift`

```swift
import Foundation

// ✅ プロトコルは Domain に置く
// ✅ 実装は Infrastructure に置く（このファイルには書かない）
@MainActor
protocol TodoRepositoryProtocol {
    func fetchAll() async throws -> [Todo]
    func save(_ todo: Todo) async throws
    func delete(id: UUID) async throws
}
```

---

## Step 3: Define the UseCase

`Features/TodoList/TodoListUseCase.swift`

```swift
import Foundation

@MainActor
protocol TodoListUseCaseProtocol {
    func fetchTodos() async throws -> [Todo]
    func addTodo(title: String) async throws
    func toggleDone(_ todo: Todo) async throws
}

@MainActor
struct TodoListUseCase: TodoListUseCaseProtocol {

    private let repository: TodoRepositoryProtocol

    init(repository: TodoRepositoryProtocol) {
        self.repository = repository
    }

    func fetchTodos() async throws -> [Todo] {
        try await repository.fetchAll()
    }

    func addTodo(title: String) async throws {
        let todo = Todo(id: UUID(), title: title, isDone: false, createdAt: Date())
        try await repository.save(todo)
    }

    func toggleDone(_ todo: Todo) async throws {
        var updated = todo
        updated.isDone.toggle()
        try await repository.save(updated)
    }
}
```

---

## Step 4: Define the ViewModel

`Features/TodoList/TodoListViewModel.swift`

```swift
import Foundation

@MainActor
@Observable
final class TodoListViewModel {

    enum ViewState {
        case idle
        case loading
        case loaded([Todo])
        case refreshing([Todo])
        case error(String)
    }

    private(set) var state: ViewState = .idle
    private let useCase: TodoListUseCaseProtocol

    init(useCase: TodoListUseCaseProtocol) {
        self.useCase = useCase
    }

    func onAppear() async {
        guard case .idle = state else { return }
        await load()
    }

    func refresh() async {
        if case .loaded(let current) = state {
            state = .refreshing(current)
        }
        await load()
    }

    func addTodo(title: String) async {
        do {
            try await useCase.addTodo(title: title)
            await refresh()
        } catch {
            state = .error(error.localizedDescription)
        }
    }

    private func load() async {
        if case .idle = state { state = .loading }
        do {
            let todos = try await useCase.fetchTodos()
            state = .loaded(todos)
        } catch {
            state = .error(error.localizedDescription)
        }
    }
}
```

---

## Next Steps

Step 5 以降（View・Repository 実装・AppDependency への登録・RootView への追加）と、よくある間違いは [PRESENTATION_AND_WIRING.md](PRESENTATION_AND_WIRING.md) に続きます。
