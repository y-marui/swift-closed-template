---
description: "ローカル LLM に docs/architecture.md の更新案を作らせるためのプロンプト集。ローカル LLM は読み取り専用で使い、主担当 AI が実ファイルと照合して確認済みの案だけを保存する。docs の更新案を作らせるときに読む"
---

# Docs Maintenance

ローカル LLM で `docs/` ファイルの更新案を作るためのプロンプト集。

> ローカル LLM は読み取り専用で使用する。主担当 AI が根拠と実ファイルを照合し、確認済みの更新案だけを保存する。

---

## Updating docs/architecture.md

```
このプロジェクトの docs/architecture.md の更新案を作ってください。

手順：
1. ディレクトリ構造を確認する（App/, Packages/Core/Sources/Core/ 以下）
2. Package.swift を読んでターゲット・依存関係を把握する
3. 既存の docs/architecture.md を読む（存在する場合）
4. 以下のフォーマットで更新案を、根拠となるファイルパスとともに出力する：

---
# Architecture

## Overview
<!-- プロジェクト全体像を3行以内で記述 -->

## Entry Points
- `パス/ファイル` — 説明

## Directory Structure
| ディレクトリ | 役割 |
|---|---|
| `App/` | アプリエントリーポイント（SwiftUI App / Scene） |
| `Packages/Core/Sources/Core/Features/` | 機能モジュール（View / ViewModel） |
| `Packages/Core/Sources/Core/Domain/` | モデル・プロトコル・UseCase |
| `Packages/Core/Sources/Core/Infrastructure/` | Network・Persistence・Services |
| `Packages/Core/Sources/Core/Shared/` | 汎用ユーティリティ・拡張 |

## Key Dependencies
| ライブラリ / モジュール | 用途 |
|---|---|
| （主要な依存のみ列挙） | |

## Architecture Change Log
| 日付 | 変更内容 | 理由 |
|---|---|---|
| （変更があった場合のみ追記） | | |
---

注意：
- Overview は3行以内に収める
- 全依存を網羅せず、主要なもののみ列挙する
- 更新案には根拠となるファイルパス・該当箇所・不確実な点を含める
```
