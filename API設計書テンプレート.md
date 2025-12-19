API設計をフロントエンドとバックエンドで共有するための、汎用的なMarkdownテンプレートを作成しました。これをGitHubのIssueやNotion、あるいはプロジェクト内の `docs/api_spec.md` などに貼り付けて使用してください。

---

# 📖 API設計定義書：[機能名を入力]

## 1. 概要

このAPIが解決する課題や、フロントエンド・バックエンド間の役割分担を記述します。

* **機能:** ユーザー登録、ログイン、プロフィール更新など
* **認証の要否:** あり / なし
* **Supabase連携:** Supabase Authを使用するか、DB(Profilesテーブル)のみ操作するか

## 2. エンドポイント定義

### [メソッド] /api/v1/[パス]

* **説明:** ○○を行うためのエンドポイント
* **フロントエンドの責務:** バリデーションチェック、リクエスト送信
* **バックエンドの責務:** Supabase Authへの登録、DBへの初期レコード作成

#### A. リクエスト (Request)

**Header:**

```http
Content-Type: application/json
Authorization: Bearer <Access_Token> (認証が必要な場合)

```

**Body (JSON):**
| 項目名 | 型 | 必須 | 説明 | 備考 |
| :--- | :--- | :--- | :--- | :--- |
| `email` | `string` | ✅ | ユーザーのメールアドレス | RFC形式 |
| `password` | `string` | ✅ | 8文字以上のパスワード | 半角英数字 |
| `username` | `string` | ❌ | 表示名 | デフォルトはEmail |

#### B. レスポンス (Response)

**成功時 (Success: 200 OK / 201 Created):**

```json
{
  "status": "success",
  "data": {
    "userId": "uuid-12345",
    "createdAt": "2023-10-27T10:00:00Z"
  }
}

```

**失敗時 (Error: 400 Bad Request / 401 Unauthorized):**
| ステータスコード | エラーコード | 発生条件 |
| :--- | :--- | :--- |
| `400` | `INVALID_INPUT` | 入力値に不備がある場合 |
| `409` | `EMAIL_ALREADY_EXISTS` | 既に登録済みのメールアドレスの場合 |

---

## 3. 型定義 (TypeScript用)

フロントとバックでコピー＆ペーストして使える共通の型定義です。

```typescript
/**
 * [機能名] リクエスト型
 */
export interface MyApiRequest {
  email: string;
  password?: string;
}

/**
 * [機能名] レスポンス型
 */
export interface MyApiResponse {
  status: 'success' | 'error';
  data?: {
    userId: string;
  };
  message?: string;
}

```

---

## 4. 補足事項・シーケンス

* Supabaseの `auth.users` と `public.profiles` の紐付けタイミングについて記述
* パスワードリセットのメール送信フラグの有無など

---

### 💡 運用のアドバイス

1. **「成功ケース」より先に「エラーケース」を決める:** フロントエンド側は「エラー時にどう表示するか」を設計する必要があるため、どんなエラーコードを返すかを合意しておくのがスムーズです。
2. **型定義ファイルの共有:** フォルダ構成の中に `src/types/api.ts` のようなファイルを作り、このテンプレートの型定義をそこへ書き込むようにすると、開発中に型補完が効くようになります。

次は、具体的に**「ログイン機能」に特化したパラメータ（具体的な項目名など）**を埋めたバージョンを作成しましょうか？