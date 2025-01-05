# Git 管理方法および操作ガイドライン / Git Management Guidelines

## 概要 / Overview
このマニュアルは、Gitを使用してプロジェクトを管理する際のベストプラクティス、基本的な操作手順、およびチームでの運用ルールを定めたものです。Gitリポジトリを効率的に管理し、開発の混乱を最小限に抑えることを目的としています。

This manual defines best practices, basic operational procedures, and team operation rules for managing projects using Git. It aims to efficiently manage Git repositories and minimize development disruptions.

---

## 1. ブランチ戦略 / Branch Strategy

### 1.1 ブランチ構成 / Branch Structure
以下の構成でブランチを管理します：

Branches are managed with the following structure:

- **`rainfrog-1`**：Rainfrog 1.x 系の安定版（旧`main`ブランチ）。
  - Stable branch for Rainfrog 1.x (formerly `main` branch).
- **`rainfrog-2`**：Rainfrog 2.x 系の安定版。
  - Stable branch for Rainfrog 2.x.
- **`dev/*`**：特定のタスクや新しい機能の追加作業用。
  - For specific tasks or new feature additions.
- **`fix/*`**：バグ修正および緊急修正用。
  - For bug fixes and urgent patches.
- **`sandbox/*`**：実験的な機能開発用ブランチ。
  - For experimental feature development.

### 1.2 ブランチの命名規則 / Branch Naming Rules

- `dev/<タスク名>`：特定のタスクや新しい機能の追加作業用。
  - For specific tasks or new feature additions.
- `fix/<修正名>`：バグ修正および緊急修正用。
  - For bug fixes and urgent patches.
- `sandbox/<実験名>`：採用されるか未確定の実験的な機能。
  - For experimental features pending adoption.
- `ARC-<元のブランチ名>`：何らかの理由で使用されなくなったブランチをアーカイブするための命名。
  - For archiving unused branches.

例: `dev/add-auth-system`, `fix/refactor-api`, `sandbox/test-new-middleware`, `ARC-old-feature-branch`

Examples: `dev/add-auth-system`, `fix/refactor-api`, `sandbox/test-new-middleware`, `ARC-old-feature-branch`

---

## 2. タグ運用 / Tag Management

### 2.1 タグの命名規則 / Tag Naming Rules

- **`v<MAJOR>.<MINOR>.<PATCH>`**:
  - `MAJOR`：後方互換性が壊れる変更。
    - Backward-incompatible changes.
  - `MINOR`：新しい機能追加（後方互換性を維持）。
    - New feature additions (backward-compatible).
  - `PATCH`：バグ修正や小規模な改善。
    - Bug fixes or small improvements.

例: `v1.0.0`, `v2.1.3`
Examples: `v1.0.0`, `v2.1.3`

### 2.2 タグの付け方 / How to Create Tags

タグ付け手順：
Steps for tagging:

1. タグを作成：
   Create a tag:
   ```bash
   git tag -a v1.0.0 -m "Version 1.0.0"
   ```
2. タグをリモートにプッシュ：
   Push the tag to the remote:
   ```bash
   git push origin v1.0.0
   ```

---

## 3. 基本的な操作 / Basic Operations

### 3.1 ブランチの作成 / Creating a Branch

```bash
git checkout -b <branch-name>
```

### 3.2 ブランチのマージ / Merging a Branch

```bash
git checkout <target-branch>
git merge <source-branch>
```

### 3.3 コンフリクトの解消 / Resolving Conflicts

コンフリクトの解消手順：
Steps for resolving conflicts:

```bash
# コンフリクトを確認
# Check for conflicts
   git status

# 問題箇所を修正してステージング
# Resolve and stage conflicts
   git add <file>

# マージを続行
# Continue the merge
   git commit
```

### 3.5 ブランチ名の変更 / Renaming a Branch

1. 現在のブランチ名を確認：
   Check the current branch name:
   ```bash
   git branch
   ```
2. ローカルブランチ名を変更：
   Rename the local branch:
   ```bash
   git branch -m <old-branch-name> <new-branch-name>
   ```
3. リモートブランチ名を変更：
   Rename the remote branch:
   ```bash
   git push origin :<old-branch-name> <new-branch-name>
   git push origin -u <new-branch-name>
   ```

注意：リモートブランチ名を変更する際は、チームメンバーに通知してください。共有リポジトリでのリベースの使用は避けてください。
Note: Notify team members when renaming a remote branch. Avoid using rebase on shared repositories.

---

## 4. ブランチの運用ルール / Branch Management Rules

1. **`rainfrog-1`および`rainfrog-2`ブランチには直接コミットしない**。
   - 必ずプルリクエストを通じてレビューを行います。
   - Do not commit directly to `rainfrog-1` or `rainfrog-2`. Always use pull requests for review.

2. **`sandbox/*`の管理 / Managing `sandbox/*`**:
   - 必要がなくなった場合、ブランチ名に`NA-`や`ARC-`を付けて分類。
   - If no longer needed, rename the branch with `NA-` or `ARC-`.

3. **`ARC-`の利用 / Using `ARC-`**:
   - 何らかの理由で使用されなくなったブランチは削除せず、ブランチ名を`ARC-`で始める形式に変更します。
   - For branches no longer in use, rename with `ARC-` instead of deleting.
   - 例: `ARC-feature-old-login-system`
     - Example: `ARC-feature-old-login-system`

4. **定期的な整理 / Regular Cleanup**:
   - 使用していないブランチをリストアップし、削除またはアーカイブします。
   - Regularly list unused branches and either delete or archive them.

---

## 5. マージ前のチェックリスト / Pre-Merge Checklist

- **差分を確認 / Check Differences**:
  ```bash
  git diff <branch1> <branch2>
  ```
- **テストの実行 / Run Tests**:
  - 単体テスト、統合テストを実施。
  - Conduct unit and integration tests.

- **コンフリクトの解消 / Resolve Conflicts**:
  - 手動で確認し、意図しない変更がないかを再チェック。
  - Manually verify and double-check for unintended changes.

