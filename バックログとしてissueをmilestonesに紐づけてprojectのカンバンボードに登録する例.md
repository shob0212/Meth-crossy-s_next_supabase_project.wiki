<h1>🎯 やりたいこと</h1>
<ul>
<li>
<p>「ユーザー管理機能開発」という目標（Milestone）を作る</p>
</li>
<li>
<p>その中のタスクを Issue として細分化</p>
</li>
<li>
<p>Issue を Milestone に紐づける</p>
</li>
<li>
<p>Project のカンバンボードでタスクとして扱い、進捗を管理</p>
</li>
</ul>
<br>

<h1>🧱 全体像（図解）</h1>
<pre><code>Milestone（ユーザー管理機能 v1）
 ├─ Issue #12: ログイン画面の UI 作成
 ├─ Issue #13: ログイン API を実装
 ├─ Issue #14: 新規登録画面の UI 作成
 ├─ Issue #15: 新規登録 API を実装
 ├─ Issue #16: パスワードリセット機能
 ↓
Project（カンバン）
  Backlog / ToDo / In Progress / Review / Done
</code></pre>
<br>

<h1>🪜 Step 1：Milestone を作る</h1>
<h3>設定例</h3>
<ul>
<li>
<p><strong>Title</strong>：ユーザー管理機能 v1</p>
</li>
<li>
<p><strong>Due date</strong>：2025-01-31</p>
</li>
<li>
<p><strong>Description</strong>：ログイン、新規登録、パスワードリセットまでを含む</p>
</li>
</ul>
<p>🎯 この Milestone が「ユーザー管理系タスクをまとめるフォルダ」になります。</p>
<br>

<h1>🪜 Step 2：Issue を作る（バックログを細分化）</h1>
<p>ユーザー管理を実現するための作業を洗い出す。</p>

<h2>🌱 Issue の具体例（作成例）</h2>
<h3>Issue #12</h3>
<p><strong>タイトル</strong>：ログイン画面の UI を作成する<br>
<strong>内容</strong>：Tailwind + React でログイン画面を実装。フォーム、バリデーション含む。<br>
<strong>Milestone</strong>：ユーザー管理機能 v1<br>
<strong>Project</strong>：「開発プロジェクト」→ Backlog</p>
<h3>Issue #13</h3>
<p><strong>タイトル</strong>：ログイン API を実装<br>
<strong>内容</strong>：/api/login を POST で実装。JWT を返す。<br>
<strong>Milestone</strong>：ユーザー管理機能 v1<br>
<strong>Project</strong>：Backlog</p>
<h3>Issue #14</h3>
<p><strong>タイトル</strong>：新規登録画面の UI を作成<br>
<strong>内容</strong>：名前、メール、パスワード入力欄のフォームを実装。<br>
<strong>Milestone</strong>：ユーザー管理機能 v1<br>
<strong>Project</strong>：Backlog</p>
<h3>Issue #15</h3>
<p><strong>タイトル</strong>：新規登録 API を実装<br>
<strong>内容</strong>：/api/signup の POST 実装。メール重複チェックあり。<br>
<strong>Milestone</strong>：ユーザー管理機能 v1<br>
<strong>Project</strong>：Backlog</p>
<h3>Issue #16</h3>
<p><strong>タイトル</strong>：パスワードリセット機能<br>
<strong>内容</strong>：メール送信＋トークン方式で実装する。<br>
<strong>Milestone</strong>：ユーザー管理機能 v1<br>
<strong>Project</strong>：Backlog</p>
<br>

<h1>🪜 Step 3：Issue を Milestone に紐づける方法</h1>
<h3>Issue 作成時</h3>
<p>右側の「Milestone」→ <strong>ユーザー管理機能 v1</strong> を選択</p>
<br>

<h1>🪜 Step 4：Issue を Project のカンバンに登録</h1>
<h3>Issue 作成時</h3>
<p>右側の「Projects」で<br>
<strong>「開発プロジェクト（カンバン）」</strong><br>
を選択。</p>
<p>すると、Project の <strong>Backlog カラム</strong> に自動で出現します。</p>
<br>

<h1>🪜 Step 5：カンバンで進捗を動かす</h1>
<p>Project（Board）には以下のようなカラムを作る：</p>
<ul>
<li>
<p><strong>Backlog</strong></p>
</li>
<li>
<p><strong>To do</strong></p>
</li>
<li>
<p><strong>In progress</strong></p>
</li>
<li>
<p><strong>Review</strong></p>
</li>
<li>
<p><strong>Done</strong></p>
</li>
</ul>
<p>そして…</p>
<h3>例：</h3>
<ol>
<li>
<p>開発開始 → Issue #12（ログイン画面UI）を Backlog → To do へ</p>
</li>
<li>
<p>作業開始 → To do → In progress</p>
</li>
<li>
<p>PR 出す → In progress → Review</p>
</li>
<li>
<p>マージされたら → Review → Done</p>
</li>
</ol>
<br>

<h1>🧩 実際の動作イメージ（ストーリー）</h1>
<h3>1. 全タスク（Issue）が Backlog に入っている</h3>
<ul>
<li>
<p>ログインUI (#12)</p>
</li>
<li>
<p>ログインAPI (#13)</p>
</li>
<li>
<p>新規登録UI (#14)</p>
</li>
<li>
<p>新規登録API (#15)</p>
</li>
<li>
<p>パスワードリセット (#16)</p>
</li>
</ul>
<h3>2. 今週は UI を作るので #12 と #14 を To do へ</h3>
<h3>3. デザイナーが #12 に着手 → In progress</h3>
<h3>4. 完成したのでレビューに回し、マージ → Done</h3>
<h3>5. Milestone 画面を見ると：</h3>
<pre><code>ユーザー管理機能 v1
✔ 1 Done
✗ 4 Open
→ 20% 完了
</code></pre>
<p>自動で進捗が見える！</p>
<br>

<h1>🎁 最終的にできあがるもの（イメージ）</h1>
<h2>■ Milestone（ユーザー管理機能 v1）</h2>

Issue | Status
-- | --
#12 ログイン画面の UI | Done
#13 ログイン API | Open
#14 新規登録 UI | Open
#15 新規登録 API | Open
#16 パスワードリセット | Open

