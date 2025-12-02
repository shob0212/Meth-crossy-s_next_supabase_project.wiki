# GitHub 運用ガイド (TripLink)

チーム開発を円滑かつ安全に進めるためのGitHub設定ルール。

<br>

## 1. 前提: Organizationの作成
個人アカウントのリポジトリではなく、**Organization（組織アカウント）**を作成し、その中に `triplink` リポジトリを作成する。

*   **メリット**: メンバーの入れ替わりに対応しやすく、チーム（Dev, Design等）ごとの権限管理が可能。
*   **プラン**: FreeプランでOK（Privateリポジトリも無料）。

<br>

## 2. メンバー権限の割り当て (Roles)

GitHubの「Settings > Collaborators and teams」での設定目安。

| アジャイルの役割 | GitHubの権限 (Role) | 具体的な操作権限 |
| :--- | :--- | :--- |
| **Tech Lead / Setupper** | **Admin** | リポジトリ設定変更、メンバー招待、誤ったプッシュの強制修正、リポジトリ削除。 |
| **開発メンバー (Dev)** | **Write** | コードのプッシュ、ブランチ作成、Pull Request作成・マージ、Issue管理。 |
| **PO / SM / Designer** | **Triage** または **Read** | **Triage**: Issueの作成・整理が可能（コードは見れるが触れない）。<br>**Read**: 閲覧のみ。 |

> 💡 **ポイント**:
> 基本的に開発メンバー全員に `Write` 権限を与えますが、**「mainブランチへの直接プッシュ」はシステム側で禁止**します（後述）。

<br>

## 3. ブランチ保護ルール (Branch Protection Rules) 【重要】

事故（動かないコードの混入）を防ぐため、メインのブランチを守ります。
`Settings` > `Branches` > `Add branch protection rule` から設定。

### 対象ブランチ: `main`

| 設定項目 (UI表記) | 推奨設定 | 理由 |
| :--- | :--- | :--- |
| **Require a pull request before merging** | **ON** | 必ずプルリクエスト(PR)経由でマージさせるため。 |
| └ *Require approvals* | **1名** | 最低1人のコードレビューを必須にする。自分一人でマージできないようにする。 |
| **Require status checks to pass before merging** | **ON** | Vercelのビルドテストが通らないとマージできないようにする。 |
| └ *Status check to require* | `Vercel` | (Vercel連携後に選択可能になります) |
| **Do not allow bypassing the above settings** | **ON** | 管理者(Admin)であっても、上記ルールを無視できないようにする。 |

<br>

## 4. Vercel との連携設定

Next.jsをデプロイするため、GitHubリポジトリとVercelを接続します。

1.  **Vercel** にログインし、「Add New Project」を選択。
2.  GitHub Organization の `triplink` リポジトリを選択。
3.  **Deploy** を実行。
4.  これで、「Pull Requestを作成するたびにプレビュー環境が自動生成」されるようになります。

<br>

## 5. 開発ワークフロー（ルール）

GitHub権限に基づいた、日々の開発の流れ。

1.  **Issue作成**: やるべきタスクをIssueに書く。
2.  **ブランチ作成**: `main` から新しいブランチを切る（例: `feat/login-ui`）。
3.  **コミット & プッシュ**: 作業してGitHubへプッシュ。
4.  **Pull Request (PR) 作成**: `main` に向けてPRを作成。
5.  **自動テスト**: Vercelが自動でビルドチェックを行う（失敗したらマージ不可）。
6.  **レビュー**: チームメンバー1名以上にReviewを依頼し、承認(Approve)をもらう。
7.  **マージ**: 承認され、Vercelチェックが通ったら `Merge` ボタンを押す。

<br>

## 6. (オプション) Issue/Project設定

アジャイルのカンバンボードとしてGitHub Projectsを使う場合の設定。

*   リポジトリの `Projects` タブから「Board」形式で新規作成。
*   カラム設定: `To Do`, `In Progress`, `Done`。
*   **Automation (Workflows)** をONにする:
    *   PRが作成されたら `In Progress` に移動。
    *   PRがマージされたら `Done` に移動。
    *   これにより、手動でステータスを動かす手間が省けます。