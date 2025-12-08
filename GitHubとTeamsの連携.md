# Microsoft Teams での GitHub 通知まとめ

このドキュメントでは、GitHubの通知を Microsoft Teams で効率的に管理する方法を簡単にまとめました。
<br><br>

## 1. PR（プルリク）と Issue の通知

PR や Issue の通知は「親カード」にまとめられ、最新の状態が表示されます。
<img width="500" alt="PRCard" src="https://github.com/user-attachments/assets/b05cb8ec-607b-4d43-81b4-e5d90066a17b" />

コメント、レビュー、クローズ、マージなどの更新は親カードの「返信」として追加されます。

<img width="500" alt="Conversation" src="https://github.com/user-attachments/assets/1927ff28-e2a9-481c-9f49-d2d07492942a" />

下書き PR は通知されません。下書きが「Ready」に変更されると通知されます。

`親カードにはタイトル、説明、担当者、レビュアー、ラベル、チェックなどの情報が表示されます。`
<br><br>


## 2. Teams から直接 Issue を作成

- GitHub通知チャネルのメッセージの右上にある3つの点（...）をクリックし、「その他の操作」リストから「Issueを作成」を選択します。これにより、Issue作成ダイアログが起動します。
<img width="500" alt="IssueCreateCard" src="https://github.com/user-attachments/assets/59e2b4c8-49f7-44e8-bc8d-069e0530af7f" />

- メッセージ内容が自動で Issue の説明に入るので、作成が簡単です。
- 最後に使用したリポジトリが自動入力されますが、変更も可能です。
- ラベル、担当者、マイルストーン(タスクの期限を示すラベル)も設定可能です。
- 作成後は確認カードが Teams に表示されます。


`@GitHub Notifications からコマンドで作成することも可能`
<br><br>


## 3. Issue と PR の管理

Teams から次の操作が可能です：

- Issue のクローズ／再オープン
- コメントの追加（Issue・PR 両方）

<img width="500" alt="IssueCommentCard" src="https://github.com/user-attachments/assets/d2e26134-693e-44af-bc82-652ba9937435" />


`ユーザーは GitHub にサインインしている必要があります。`
<br><br>



## 4. Actions ワークフロー通知(今は見なくてOK)
<img width="500" alt="Workflows" src="https://github.com/user-attachments/assets/145375e9-4a20-4075-8aaf-a05b938105f7" />

- ワークフローが実行されると通知され、承認や再実行も Teams から可能です。
- 完了時にはスレッド内で更新が確認できます。
- 失敗した場合は再実行やデバッグログも Teams 上で操作可能です。
- 個別ジョブの進行状況は 2025-03-10 以降通知されません。

### フィルター設定

- ワークフロー通知は名前、イベント、担当者、ブランチで絞り込み可能。

`@GitHub Notifications subscribe owner/repo workflows:{name:"workflow名" event:"push" branch:"main" actor:"ユーザー名"}`


- 複数条件もカンマ区切りで指定可能。
- デフォルトでは、PR がデフォルトブランチに向けて作成された場合のみ通知されます。

- 解除は以下で可能：

`@GitHub Notifications unsubscribe org/repo workflows`
<br><br>



## 5. メンション通知

- 自分が関わる PR/Issue/デプロイでメンションされます。
- 対象：
  - Issue の担当者
  - PR のレビュアー
  - PR/Issue 内で名前が言及された場合
  - デプロイのレビュアー
<img width="500" alt="PRMentions" src="https://github.com/user-attachments/assets/c798c6f7-a6c4-4348-bd47-3f2267992792" />

- メンションは GitHub アプリにサインインしている場合のみ有効。
<br><br>


## 6. コマンド

| コマンド | 内容 |
| --- | --- |
| @GitHub Notifications signin | GitHub に接続 |
| @GitHub Notifications signout | GitHub 接続解除 |

@GitHub Notificationsはbotを__メンション