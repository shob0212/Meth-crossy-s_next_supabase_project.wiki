# 🚀 ユーザー管理機能：開発・会議ガイド

フロントエンドとバックエンドの認識を合わせるためのポータルです。
各見出しをクリックすると詳細が開きます。

---

## 📅 第1部：会議進行アジェンダ（会話ガイド）

打ち合わせの際、この順番で読み上げながら進めてください。

<details>
<summary><b>1. 【フロント主導】画面項目と送信データの決定</b></summary>

### 💬 会話のトス

* **フロント:** 「画面に『名前』『メール』『パスワード』『ユーザーID』があるから、これを一つの塊（JSON）にして送るね」
* **バック:** 「了解。JSONのキー名は `username`, `email`, `password`, `user_id` で統一しよう」

### 📌 決めること

* ユーザーが自由に決める `user_id` と、Supabaseが作る `auth_id` (UUID) のどちらをDBの主キーにするか。
* パスワードのバリデーション（8文字以上など）のルール。

</details>

<details>
<summary><b>2. 【フロント主導】成功・失敗時の挙動</b></summary>

### 💬 会話のトス

* **フロント:** 「登録成功したら、すぐにログインさせたいから、ユーザー情報とトークンを返してほしいな」
* **バック:** 「OK。成功時は `201 Created` でデータを返すよ」

### 📌 決めること

* **失敗パターン:** 「メール重複」や「ID重複」のとき、フロントがエラー表示しやすいようにエラーコードを分けてもらう（例：409 Conflictなど）。

</details>

<details>
<summary><b>3. 【バック主導】Supabaseとの連携ルール</b></summary>

### 💬 会話のトス

* **バック:** 「認証はSupabase Authがやるけど、追加情報の『名前』や『作成日時』はDBの `profiles` テーブルに保存するね」
* **フロント:** 「了解。プロフィール画面を表示するときは、そのテーブルからデータを取得するようにAPIを組めばいいんだね」

### 📌 決めること

* メール承認（本人確認）の前にDBにデータを書き込むか、承認後まで待つか。

</details>

## 📄 第2部：API設計定義書テンプレート

具体的な仕様が決まったら、ここを埋めてドキュメント化します。

<details>
<summary><b>📖 API設計定義書（タップで展開）</b></summary>

### A. ユーザー新規登録 (POST /api/auth/signup)

| 項目名 | 型 | 必須 | 説明 |
| --- | --- | --- | --- |
| `email` | `string` | ✅ | メールアドレス |
| `password` | `string` | ✅ | 8文字以上のパスワード |
| `display_name` | `string` | ✅ | ユーザーの表示名 |
| `user_id` | `string` | ✅ | ユーザーが自身で決めるID |

### B. レスポンス形式

* **成功 (201):** `{ "status": "success", "data": { "id": "uuid" } }`
* **失敗 (400):** `{ "status": "error", "message": "ID already exists" }`

</details>

<details>
<summary><b>💻 TypeScript 型定義サンプル</b></summary>

```typescript
// src/types/auth.ts に保存して共有
export interface SignupRequest {
  email: string;
  password?: string;
  display_name: string;
  user_id: string;
}

export interface AuthResponse {
  status: 'success' | 'error';
  userId?: string;
  message?: string;
}

```

</details>

---

## 🛠 第3部：開発環境・ツール

<details>
<summary><b>Thunder Clientの活用（Postmanの代わり）</b></summary>

* **環境:** Dev Container内でも使えるVS Code拡張機能 **「Thunder Client」** を使用します。
* **共有方法:** APIテストの設定をJSONでエクスポートし、Gitで共有することで、フロント・バック双方が同じ条件でテストできるようにします。

</details>


## 💬 会話で使える「魔法のフレーズ」

困ったらこれを言ってみましょう！

* 「この項目、型は何（文字列？数値？）で送ればいい？」
* 「バリデーションエラーの時、どんなHTTPステータスコードを返す予定？」
* 「今の型定義、WikiかSlackに貼っておいてくれる？」
