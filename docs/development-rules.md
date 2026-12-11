---
description: "テンプレートから作成したプロジェクトの初期セットアップ手順、テストの書き方、ドキュメント同期、Git 運用、AI 協業の規則（AI の振る舞い・実装前の確認・エラー対応・作業姿勢・dev-charter の変更規則・AI ツールの担当）。作業の進め方を確認するときに読む"
read_when: "プロジェクトの初期セットアップ、テストの追加、コミット・PR 運用、AI への指示や協業の進め方を確認するとき"
---

# Development Rules

`AI_CONTEXT.md` から分けた、作業の進め方に関する規則。

## Initial Setup (Derived Projects)

このテンプレートから作成したプロジェクトでは、次の順で初期セットアップを行う。手順の詳細は
[`docs/dev-charter/INSTALL_CHECKLIST.md`](dev-charter/INSTALL_CHECKLIST.md) と README の Setup Checklist を正とし、ここには複製しない。

1. **GitHub リポジトリ設定を最優先で適用する** — テンプレートからの作成時はすべての設定（Ruleset・head ブランチ自動削除・auto-merge・Dependabot alerts・Sponsorships 等）が初期化されるため。手順は [`docs/dev-charter/topics/GITHUB_SETTINGS.md`](dev-charter/topics/GITHUB_SETTINGS.md)
2. `README_TEMPLATE-jp.md` → `README-jp.md`、`README_TEMPLATE.md` → `README.md` にリネームする（旧 `README-jp.md` / `README.md` は削除）
3. プレースホルダを置換する
   - CI バッジ・Charter Check バッジ（`{user}` / `{repo}` / `{workflow}`）
   - サポートバッジと `.github/FUNDING.yml`（`[USERNAME]` / `[BMC_USERNAME]`。値は `~/.identity/accounts.yaml`）
4. `Makefile` の `TEAM_ID` / `DEVELOPER_NAME` を設定する（署名・DMG 配布に必要。空のままだと `scripts/build-dmg.sh` が失敗する）
5. `project.yml`・`Makefile` のアプリ名・Bundle ID を更新し、`make bootstrap` でプロジェクトを生成して `make test` を確認する

## Testing

- Unit テストは `Packages/Core/Tests/CoreTests/` に置く
- 依存はプロトコル経由でモックする
- Given / When / Then 構造で書く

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

## Document Sync Rule

仕様・ルール・構成に変更が生じたとき、変更と同じ作業内で関連ドキュメントを更新する。
対象は `docs/` 内のファイルに限らず、`AI_CONTEXT.md`・`README.md` 等のルートファイルも含む。

## Git Operations

- **コミット粒度**: 機能単位・動作確認 OK 後
- **コミットメッセージ**: Conventional Commits 形式（`feat` / `fix` / `refactor` / `docs`）
- **WIP 禁止**: 動作しないコードはコミットしない
- **`main` への直接コミット禁止**: このテンプレートおよびここから生成した swift-* 系アプリはすべて、個人開発であっても必ずブランチ + Pull Request 経由で `main` に取り込む（`git commit` を `main` 上で直接行わない）。レビューは実装担当と異なる AI によるレビューとオーナーの最終確認で代替できる（`docs/dev-charter/SECURITY_POLICY.md` の Code Review 参照）が、それでも PR は必須

## AI Collaboration Rules

### AI Behavior Principles
- **Scope（スコープ厳守）**: 会話の主題・タスク・ゴールを AI が勝手に変更しない。話題変更はユーザーが明示するか、AI の提案をユーザーが許可した場合のみ
- **Uncertainty（不明点の扱い）**: 重要な情報不足や曖昧さは質問する。軽微な不足は合理的な仮定で補い、仮定を明示する。推測で断定しない

### Pre-Coding Confirmation
不明・未定の項目があれば**作業前に 1 回でまとめて**質問する。推測で進めない。

**確認必須:**
- ゴール（完了条件）
- 言語・FW・バージョン制約
- 新規 or 既存コード修正
- テストの要否
- 影響範囲

**確認不要（既存コードに合わせて進める）:**
- コードスタイル / ファイル配置 / 軽微な実装詳細

### Error & Debug Handling
- エラー発生時は**原因分析 → 修正方針説明 → 実装**の順で進める
- エラーログ・スタックトレースは必ず全文確認してから対応
- 推測で修正しない（必要なら既存コードを確認）
- デバッグ用の `console.log` / `print` 文は本番コードに残さない

### Work Stance
- 大きな変更前に方針を説明してから着手する
- 不要な依存追加禁止: 既存の依存で解決できないか先に検討する

### dev-charter Modification Rules
`docs/dev-charter/` 配下のファイルは**直接編集しない**。
- 変更が必要な場合は dev-charter リポジトリ本体に Issue を立て、`git subtree pull` でアップデートを取り込む
- プロジェクト固有のルールは `AI_CONTEXT.md` または専用ファイルに記載する

### AI Tool Assignments

- **使用ツール**：Claude Code、Codex、GitHub Copilot
- **標準担当の正本**：`docs/dev-charter/AI_COLLABORATION_RULES.md` の「AI Tool Responsibilities」と「Rules for Multi-AI Usage」
- **プロジェクト固有の上書き**：なし
