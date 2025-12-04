# GitHub 運用ガイド (TripLink) - Publicリポジトリ版

チーム開発を円滑に進めるためのGitHub設定ルール。
今回は**個人アカウントのPublic（公開）リポジトリ ＋ Vercel Hobbyプラン**を使用します。

> ⚠️ **セキュリティ重要事項**:<br>
> 公開リポジトリのため、世界中の誰もがコードを閲覧できます。<br>
> **APIキー、パスワード、`.env.local` ファイルなどは絶対にコミットしないでください。**

<br>

## 1. 開発ワークフロー

システムによる保護が有効になっているため、以下のフローに従わないとエラーになります。

1.  **Issue作成**: タスクをIssueに書く。
2.  **ブランチ作成**: `main` から作業用ブランチを切る（例: `feat/login-ui`）。
3.  **コミット & プッシュ**: GitHubへプッシュ。
4.  **Pull Request (PR) 作成**: `main` に向けてPRを作成。
5.  **自動テスト**: Vercelのビルドが走ります（失敗するとマージブロックされます）。
6.  **レビュー依頼**: 右サイドバーの `Reviewers` からメンバーを指定。
7.  **マージ**:
    *   メンバーが「Files changed」タブから `Review changes` > `Approve` を実行。
    *   **承認(Approve)** と **Vercelの成功(✅)** が揃うと、`Merge pull request` ボタンが押せるようになります。

<br>

## 2. (オプション) Issue/Project設定

アジャイルのカンバンボードとしてGitHub Projectsを利用します。

*   リポジトリの `Projects` タブから「Board」形式で新規作成。
*   カラム設定: `To Do`, `In Progress`, `Done`。
*   **Automation (Workflows)** をONにする:
    *   PR作成時 → `In Progress` へ移動。
    *   PRマージ時 → `Done` へ移動。

<br>


## 3. 前提: リポジトリの作成

代表者1名の個人アカウントでリポジトリを管理します。

*   **構成**: 代表者（Owner）の個人アカウント内に `triplink` リポジトリを作成。
*   **Visibility**: **Public** (公開)。
*   **Vercel連携**: OwnerのVercelアカウント（Hobbyプラン）で連携。
*   **コスト**: 完全無料。

<br>

## 4. メンバーの招待 (Collaborators)

`Settings` > `Collaborators` > `Add people` から、開発メンバーのアカウントを招待します。

| アジャイルの役割 | GitHub上の扱い | 操作権限 |
| :--- | :--- | :--- |
| **Owner (代表者)** | **Repository Owner** | 全権限（リポジトリ設定、Vercel連携、メンバー管理）。 |
| **Dev / Designer** | **Collaborator** | コードのプッシュ、PR作成・マージ、Issue管理。 |

<br>

## 5. ブランチ保護ルール (Branch Protection Rules)

リポジトリを**Public**にしたことで、無料プランでもシステムによる制限機能が利用可能です。
事故を防ぐため、必ず設定を行ってください。

`Settings` > `Branches` > `Add branch protection rule` から設定します。

### 対象ブランチ: `main`

以下の設定にチェックを入れ、`Create` してください。

| 設定項目 (UI表記) | 設定 | 理由 |
| :--- | :--- | :--- |
| **Require a pull request before merging** | **ON** | `main` への直接プッシュをシステム的に禁止し、必ずPRを経由させる。 |
| └ *Require approvals* | **1名** | 最低1人のレビュー（承認）がないとマージボタンが押せないようにする。 |
| **Require status checks to pass before merging** | **ON** | Vercelのビルドが成功しないとマージできないようにする。 |
| └ *Status check to require* | `Vercel` | (検索窓で "Vercel" を検索して選択) |
| **Do not allow bypassing the above settings** | **ON** | 管理者(Owner)であっても、このルールを無視できないようにする。 |

<br>

## 6. Vercel との連携設定

**リポジトリのOwner**（所有者）が以下の作業を行います。

1.  **Vercel** にログインし、「Add New Project」を選択。
2.  GitHubアカウントの `triplink` リポジトリを選択。
3.  **Deploy** を実行。
    *   *※Environment Variablesの設定画面で、APIキーなどの環境変数を忘れずに設定してください（コードには書かない！）。*
4.  連携完了後、PRごとのプレビュー環境が自動生成されます。