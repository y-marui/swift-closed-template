---
description: "このプロジェクトに適用している開発憲章の各項と、開発原則・コメント方針・UI ガイドライン・ローカライズ・言語方針・収益化・セキュリティの詳細規則。方針の根拠や言語・UI・収益化・セキュリティのルールを確認するとき、憲章を更新したあとに内容を揃えるときに読む"
read_when: "UI・ローカライズ・収益化・セキュリティ・ドキュメント言語に関わる実装や、設計・コードスタイルの判断で根拠を確認したいとき"
---

# Applied Charter Principles and Policies

`AI_CONTEXT.md` から分けた、憲章の適用項と各方針の詳細。アーキテクチャ規則・禁止事項など常に守る内容は `AI_CONTEXT.md` に残している。

## Development Principles

### Development Philosophy (`docs/dev-charter/topics/SOFTWARE_DESIGN_PRINCIPLES.md`)
- まず小さなツールを構築する
- ローカルファーストのデザインを優先する
- インフラストラクチャを最小限に保つ

### Design (`docs/dev-charter/topics/SOFTWARE_DESIGN_PRINCIPLES.md`)
- 高速なインタラクション
- 最小限のUI

### Architecture (`docs/dev-charter/topics/SOFTWARE_DESIGN_PRINCIPLES.md`)
- 最小限の依存関係
- オフライン機能を優先

### Code Design Principles (`docs/dev-charter/PRINCIPLES.md`)
- **変更範囲は必要最小限**（Over-engineering しない）
- **YAGNI 原則**: 今必要ない機能は実装しない
- **DRY の判断**: 2 回の重複では抽象化しない、3 回目で検討
- **既存コードの再利用**: 新規実装前に類似機能がないか確認
- **TODO/FIXME を残さない**: 実装するか、issue として記録する
- **既存コードのパターンに従う**: 命名規則・アーキテクチャ・ディレクトリ構造

### Comment Policy
- コメントは「なぜそうするか」のみ書く
- コードから自明な処理には書かない

## UI Guidelines

詳細は [`docs/ui-design.md`](ui-design.md) を参照してください。

### AI UI Rules (Guardrail)

- **SF Symbols を絶対優先** (`Image(systemName: "...")`)
- **Unicode 絵文字禁止**: ボタン・ラベル・装飾等における使用は原則禁止（SF Symbols を使う）
- ライト・ダーク・システムの 3 モードに対応すること
- システムカラー・ネイティブ UI コンポーネントを優先する

## Localization

### Supported Languages
アプリ内で選択可能な言語:

1. システム設定 (System)
2. 日本語
3. 英語
4. 中国語
5. ヒンディー語
6. スペイン語
7. フランス語
8. ポルトガル語

### Language Resolution Priority
1. ユーザー設定
2. システム言語設定
3. 英語 (fallback)

## Language Policy (Document Language)

- このプロジェクトは **クローズドプロジェクト** のため、ドキュメントは **日本語を正本** とする
- `README.md` は英語（国際的な参照用）、`README-jp.md` が日本語版（正本）
- 日本語と英語の両方が存在する場合は、日本語を主として編集し英語をそれに合わせて更新する

## Applied Charter Principles

このプロジェクトに直接影響する憲章原則（`docs/dev-charter/` 配下）：

| 原則 | 参照先 |
|---|---|
| 変更設計原則（変更範囲最小化・YAGNI・DRY・TODO を残さない等） | `PRINCIPLES.md` |
| ソフトウェア設計哲学（ローカルファースト・依存最小化・オフライン優先等） | `topics/SOFTWARE_DESIGN_PRINCIPLES.md` |
| Swift/Xcode 開発環境（XcodeGen・SwiftLint・SwiftFormat・`swift test`・CI 構成等の一般方針） | `topics/swift/SWIFT_DEV_ENV.md` |
| コードコメント・スタイルガイド | `CODE_STYLE.md` |
| シークレット管理・pre-commit・gitleaks | `SECURITY_POLICY.md` |
| UI デザイン・SF Symbols・ダークモード | `UI_GUIDELINES.md` |
| 収益化・App Store・In-App Purchase | `MONETIZATION_POLICY.md` |
| ライセンス（All Rights Reserved） | `LEGAL_POLICY.md` |
| git ワークフロー・Conventional Commits | `PROJECT_LIFECYCLE.md` |
| ローカライズ方針 | `LOCALIZATION_POLICY.md` |

## Monetization Policy

- Apple App Store で配布する macOS / iOS アプリは **1 か月間の無料試用 → 月間/年間サブスクリプションまたは買い切り** を採用する
  - 試用期間中はすべての機能を利用可能にし、機能制限を設けない
  - macOS 版と iOS 版は同一購入に含め、購入権利を共有する
- 独自の課金システムは禁止（メンテナンスコスト・セキュリティリスク）
- 詳細は `MONETIZATION.md` を参照する

## Security Policy

pre-commit フック（`.pre-commit-config.yaml` + gitleaks）でシークレット漏洩・`.env` コミット等は自動ブロックされる。
AIが守るべき手動ルールのみ記載する。

- API キー・パスワード・トークンをコードに書かない（環境変数または Secret Manager を使う）
- 誤ってコミットしたシークレットは、履歴から削除した上で即座にローテーションする
- シークレットを含むファイルやコードを AI に渡さない（プロンプト・コンテキストファイル・スクリーンショット含む）
- AI が生成したコードは必ずレビューしてからコミットする（SQL インジェクション・ハードコードされた認証情報等を確認）
- AI との会話ログをリポジトリにコミットしない
