# 統合ID管理システム (Integrated ID Management System)

## 概要
シングルサインオン（SSO）と統合ID管理機能を提供するシステムです。

## 技術スタック
- **バックエンド**: Java + Spring Boot
- **フロントエンド**: React + Next.js
- **モバイル**: Android (Java)
- **データベース**: PostgreSQL
- **インフラ**: AWS
- **ビルドツール**: Gradle

## システム構成

### 1. バックエンド (Spring Boot)
- 認証・認可サービス
- ユーザー管理API
- SSOトークン管理
- セキュリティ設定

### 2. フロントエンド (React + Next.js)
- 管理画面
- ユーザーインターフェース
- SSOログイン画面

### 3. モバイルアプリ (Android)
- Android SDK
- ネイティブ認証
- トークン管理

## セットアップ

### 前提条件
- Java 17+
- Node.js 18+
- PostgreSQL 14+
- Android Studio
- Gradle 8+

### インストール手順

1. **バックエンドのセットアップ**
```bash
cd backend
./gradlew build
./gradlew bootRun
```

2. **フロントエンドのセットアップ**
```bash
cd frontend
npm install
npm run dev
```

3. **Androidアプリのセットアップ**
```bash
cd android-app
./gradlew assembleDebug
```

## 環境変数

### バックエンド (.env)
```
DB_URL=jdbc:postgresql://localhost:5432/id_management
DB_USERNAME=postgres
DB_PASSWORD=password
JWT_SECRET=your-jwt-secret
AWS_ACCESS_KEY=your-aws-access-key
AWS_SECRET_KEY=your-aws-secret-key
```

### フロントエンド (.env.local)
```
NEXT_PUBLIC_API_URL=http://localhost:8080/api
NEXT_PUBLIC_SSO_URL=http://localhost:8080/sso
```

## API エンドポイント

### 認証関連
- `POST /api/auth/login` - ログイン
- `POST /api/auth/logout` - ログアウト
- `POST /api/auth/refresh` - トークン更新
- `GET /api/auth/me` - ユーザー情報取得

### ユーザー管理
- `GET /api/users` - ユーザー一覧
- `POST /api/users` - ユーザー作成
- `PUT /api/users/{id}` - ユーザー更新
- `DELETE /api/users/{id}` - ユーザー削除

### SSO関連
- `GET /sso/login` - SSOログイン
- `GET /sso/callback` - SSOコールバック
- `POST /sso/validate` - SSOトークン検証

## セキュリティ機能

- JWT認証
- パスワードハッシュ化
- レート制限
- CORS設定
- HTTPS強制
- SQLインジェクション対策

## デプロイ

### AWS設定
- EC2インスタンス
- RDS (PostgreSQL)
- S3 (ファイル保存)
- CloudFront (CDN)
- Route 53 (DNS)

## ライセンス
MIT License "# integrated-ID-manage" 
