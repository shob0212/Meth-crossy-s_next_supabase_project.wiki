# Supabaseで使える主要機能（前提）

まず Supabase の機能を整理する。

## Supabase の主要機能一覧

| Supabase機能 | 役割 |
|---|---|
| Auth | ユーザー認証（メール / Google など） |
| PostgreSQL (DB) | データ保存（旅行・旅程・支出など） |
| Row Level Security (RLS) | 「誰がどのデータを見れるか」を制御 |
| Storage | 画像・PDFなどのファイル保存 |
| Realtime | 複数人編集時のリアルタイム更新 |
| Edge Functions | 招待リンク処理・精算ロジックなどのサーバー処理 |
| Policies | RLSを具体的に記述するルール |
| SQL / RPC | 集計・割り勘計算などのDBロジック |

---

## 3.1 認証・ユーザー管理【最重要】

### 使用する Supabase 機能
- ✅ Supabase Auth
- ✅ PostgreSQL（profiles テーブル）
- ✅ Storage（アイコン画像）

### 要件と Supabase の対応関係

| 要件 | Supabaseでの実現 |
|---|---|
| メール/パスワードログイン | Auth（Email） |
| Googleログイン | Auth（OAuth） |
| ユーザー識別 | auth.users（自動作成） |
| ユーザー名 | profiles テーブル |
| アイコン画像 | Storage（avatars バケット） |

### 典型構成

