# TripLink 主要機能開発における Supabase 利用機能一覧

本資料では、TripLink の DB 構造（ER図）を前提として、
各主要機能を実現するために使用する Supabase の機能を整理する。

---

## 1. Supabase の役割（全体像）

TripLink における Supabase は、以下を一括で担う中核基盤である。

- 認証（Auth）
- データベース（PostgreSQL）
- アクセス制御（RLS / Policies）
- ファイル保存（Storage）
- リアルタイム同期（Realtime）
- サーバー処理（Edge Functions）
- 集計・ロジック（SQL / RPC）

---

## 2. 認証・ユーザー管理機能

### 対応するDB構造
- auth.users（Supabase管理）
- profiles

### 使用する Supabase 機能
- ✅ Supabase Auth
- ✅ PostgreSQL
- ✅ Row Level Security (RLS)
- ✅ Storage

### Supabase 機能の使い分け

| 機能 | 使用目的 |
|---|---|
| Auth（Email / OAuth） | ユーザー登録・ログイン |
| auth.users | ユーザーID・メール管理 |
| profiles | 表示名・アイコン管理 |
| Storage | アバター画像保存 |
| RLS | 自分のプロフィールのみ編集可能にする |

---

## 3. 旅行プロジェクト管理（Trips）

### 対応するDB構造
- trips

### 使用する Supabase 機能
- ✅ PostgreSQL
- ✅ RLS
- ✅ Storage（カバー画像）
- ✅ Realtime（任意）

### Supabase の役割

| 要件 | Supabase 機能 |
|---|---|
| 旅行作成 | DB insert |
| 旅行一覧取得 | DB select |
| 編集・削除 | DB update / delete |
| オーナー判定 | owner_id + RLS |
| カバー画像 | Storage |

---

## 4. グループ共有・権限管理（Trip Members）

### 対応するDB構造
- trip_members

### 使用する Supabase 機能
- ✅ PostgreSQL
- ✅ RLS（最重要）
- ✅ Edge Functions
- ✅ Auth

### Supabase の役割

| 要件 | Supabase 機能 |
|---|---|
| メンバー管理 | trip_members |
| 権限管理 | RLS + role |
| 招待URL発行 | Edge Functions |
| 招待参加処理 | Edge Functions + Auth |

👉 RLS により「参加者以外はデータ閲覧不可」を実現する。

---

## 5. 旅程管理（Timeline / Itineraries）

### 対応するDB構造
- itineraries

### 使用する Supabase 機能
- ✅ PostgreSQL
- ✅ RLS
- ✅ Realtime（将来対応）

### Supabase の役割

| 要件 | Supabase 機能 |
|---|---|
| 予定登録 | DB insert |
| 予定表示 | DB select |
| 編集・削除 | DB update / delete |
| 日付別表示 | SQL（日付条件） |
| 同時編集反映 | Realtime |

---

## 6. チケット・予約情報管理

### 対応するDB構造
- itineraries（booking_ref / attachment_url）
- media

### 使用する Supabase 機能
- ✅ Storage
- ✅ PostgreSQL
- ✅ RLS

### Supabase の役割

| 要件 | Supabase 機能 |
|---|---|
| PDF / 画像保存 | Storage |
| 予約番号管理 | DB |
| イベント紐付け | itinerary_id |
| 閲覧制御 | RLS |

---

## 7. 支出管理・割り勘（Wallet）

### 対応するDB構造
- expenses
- expense_shares

### 使用する Supabase 機能
- ✅ PostgreSQL
- ✅ SQL（集計）
- ✅ RPC
- ✅ Edge Functions
- ✅ RLS

### Supabase の役割

| 要件 | Supabase 機能 |
|---|---|
| 支出登録 | DB insert |
| 支出一覧 | DB select |
| 合計金額集計 | SQL（SUM / GROUP BY） |
| 割り勘計算 | RPC / Edge Functions |
| 精算状態管理 | expense_shares |

---

## 8. 思い出記録（Memories）

### 対応するDB構造
- media

### 使用する Supabase 機能
- ✅ Storage
- ✅ PostgreSQL
- ✅ RLS

### Supabase の役割

| 要件 | Supabase 機能 |
|---|---|
| 写真・動画保存 | Storage |
| メディア管理 | DB |
| 投稿者管理 | uploader_id |
| 閲覧制御 | RLS |

---

## 9. リアルタイム・非機能要件対応

### 使用する Supabase 機能
- ✅ Realtime
- ✅ RLS
- ✅ HTTPS（自動）

| 要件 | Supabase |
|---|---|
| 同時編集 | Realtime |
| プライベートデータ | RLS |
| HTTPS通信 | 自動対応 |
| モバイル利用 | フロント（Next.js） |

---

## 10. 結論

TripLink における Supabase の役割は以下に集約される。

> **「認証・DB・権限管理・ストレージ・リアルタイム・サーバー処理を統合した中核基盤」**

特に以下の要件を満たす点が大きな強みである。

- ログイン必須のプライベートデータ管理
- グループ共有と権限制御
- サーバーレスでのスケーラブルな設計

以上より、TripLink の主要機能開発において  
Supabase は非常に適した技術選定である。
