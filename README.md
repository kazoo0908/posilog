# PosiLog（ポジログ）

AIが共感と褒め言葉を返してくれるポジティブ日記アプリです。

## 機能

- 📝 **日記投稿機能**: 今日の出来事を入力すると、AIがポジティブなコメントを返してくれます
- 📋 **日記一覧表示**: 過去の日記を新しい順に一覧表示
- 🔍 **日記詳細表示**: 日記の全文とAIコメントをゆっくり読める
- 🗑️ **日記削除機能**: 不要になった日記を削除

## 技術スタック

- **Frontend/Backend**: Next.js 14 (App Router) + TypeScript
- **Styling**: Tailwind CSS
- **Database**: Supabase (PostgreSQL)
- **AI**: Gemini API (Google AI Studio)
- **Hosting**: Vercel (推奨)

## セットアップ手順

### 1. 依存関係のインストール

```bash
npm install
```

### 2. 環境変数の設定

`.env.local` ファイルを作成し、以下の環境変数を設定してください：

```env
# Supabase設定
NEXT_PUBLIC_SUPABASE_URL=your_supabase_project_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key

# Gemini API設定
GEMINI_API_KEY=your_gemini_api_key
```

#### Supabaseの設定

1. [Supabase](https://supabase.com/) でアカウントを作成
2. 新しいプロジェクトを作成
3. SQL Editorで以下のSQLを実行してテーブルを作成：

```sql
CREATE TABLE diaries (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  content TEXT NOT NULL,
  ai_comment TEXT NOT NULL,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Row Level Security (RLS) を無効化（開発用）
ALTER TABLE diaries ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Allow all operations" ON diaries
  FOR ALL
  USING (true)
  WITH CHECK (true);
```

4. Settings > API から URL と anon key を取得

#### Gemini APIの設定

1. [Google AI Studio](https://makersuite.google.com/app/apikey) でAPIキーを取得
2. `.env.local` に設定

### 3. 開発サーバーの起動

```bash
npm run dev
```

ブラウザで [http://localhost:3000](http://localhost:3000) を開いてください。

## デプロイ

### Vercelへのデプロイ

1. [Vercel](https://vercel.com/) でアカウントを作成
2. GitHubにリポジトリをプッシュ
3. Vercelでプロジェクトをインポート
4. 環境変数を設定（Settings > Environment Variables）
5. デプロイ完了！

## データベース設計

### テーブル: `diaries`

| カラム名 | データ型 | 説明 |
| --- | --- | --- |
| `id` | uuid | データのID（自動生成） |
| `content` | text | ユーザーが書いた日記本文 |
| `ai_comment` | text | AIが生成した褒め言葉 |
| `created_at` | timestamp | 作成日時（自動生成） |

## ライセンス

MIT

# posilog
