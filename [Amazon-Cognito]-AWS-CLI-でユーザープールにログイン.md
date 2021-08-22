## 0. 事前準備
- ユーザープールを作成
    - ユーザープールIDは `__USER_POOL_ID__` だったとする
    - 必須の属性: `email`, ユーザー名属性: `email`
    - パスワードポリシーは簡単のため今回は `要件なし`
- アプリクライアントを追加
    - アプリクライアントIDは `__APP_CLIENT_ID__` だったとする
    - 今回はクライアントシークレットなし
    - `ALLOW_ADMIN_USER_PASSWORD_AUTH` を許可
- ユーザーを追加。以下のユーザーを追加済みとする:
    - ユーザー名: `testuser1@example.com`
    - パスワード: `password1`

## 1. 初回ログイン

### リクエスト

```
aws cognito-idp admin-initiate-auth \
  --region ap-northeast-1 \
  --user-pool-id __USER_POOL_ID__ \
  --client-id __APP_CLIENT_ID__ \
  --auth-flow ADMIN_NO_SRP_AUTH \
  --auth-parameters USERNAME=testuser1@example.com,PASSWORD=password1
```

### レスポンス

```json
{
    "ChallengeName": "NEW_PASSWORD_REQUIRED",
    "Session": "__SESSION__",
    "ChallengeParameters": {
        "USER_ID_FOR_SRP": "XXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX",
        "requiredAttributes": "[]",
        "userAttributes": "{\"email\":\"testuser1@example.com\"}"
    }
}
```

## 2. 新しいパスワードが求められるので、それに対応

### リクエスト

```
aws cognito-idp admin-respond-to-auth-challenge \
  --region ap-northeast-1 \
  --user-pool-id __USER_POOL_ID__ \
  --client-id __APP_CLIENT_ID__ \
  --challenge-name NEW_PASSWORD_REQUIRED \
  --challenge-response USERNAME=testuser1@example.com,NEW_PASSWORD=password1 \
  --session "__SESSION__"
```

### レスポンス

```json
{
    "ChallengeParameters": {},
    "AuthenticationResult": {
        "AccessToken": "eyJ...",
        "ExpiresIn": 3600,
        "TokenType": "Bearer",
        "RefreshToken": "eyJ...",
        "IdToken": "eyJ..."
    }
}
```
