# Sorane アカウントで Chat にログイン

`chat.sorane.ai` は Open WebUI の OIDC クライアントを使い、`auth.sorane.ai` でログイン中の Sorane アカウントで続行する。未ログインの場合は Sorane のログイン画面を表示する。Chat のユーザーは初回ログイン時に作成され、Sorane の内部ユーザー ID で紐付けられる。

Sorane-Org の `owner` は Chat の管理者、`member` と `external` は一般ユーザーになる。権限、表示名、メールアドレス、アバターはログイン時に同期する。Chat のアカウント設定にある「Soraneアカウントで編集」から画像を変更できる。変更や削除を Chat に反映するには、Chat にログインし直す。Chat と Sorane アカウントはそれぞれセッションを持つ。両方からログアウトする場合は、Chat と Sorane のアカウント管理画面でそれぞれログアウトする。

## Sorane 側

1. RSA 署名鍵を生成し、Web サーバーの実行ユーザーが読み取れるようにする。鍵の保存先には Web の公開ディレクトリ外を使う。
2. `openssl rand -hex 32` で OIDC クライアントシークレットを生成する。Sorane の `config.php` に以下の設定を追加する。

   ```php
   'chat_oidc' => [
       'client_secret' => '<生成したクライアントシークレット>',
       'signing_key_file' => '/etc/sorane/chat-oidc.pem',
   ],
   ```

   署名鍵は `openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:2048` で生成できる。既存の鍵は保全する。
3. `https://auth.sorane.ai/.well-known/openid-configuration` と `https://auth.sorane.ai/oidc/chat/jwks` が応答することを確認する。

## Chat 側

1. [環境変数のサンプル](sorane-chat.env.example)をチェックアウト外の非公開ファイルにコピーする。`OAUTH_CLIENT_SECRET` に Sorane 側と同じ値を設定し、`WEBUI_SECRET_KEY` に別途生成したランダム値を設定する。
2. このフォークからビルドしたイメージに環境変数を渡す。Docker なら `--env-file /path/to/sorane-chat.env` を使う。Chat のデータディレクトリはコンテナの永続ボリュームに置く。
3. 初回の検証では一般アカウントで先にログインし、一般ユーザーとしてチャットを開けることを確認する。Chat と Sorane の両方からログアウトして Owner でログインし、管理画面にアクセスできることを確認する。

既存の Open WebUI データを移行する場合、ローカルユーザーと Sorane アカウントの紐付けは確認のうえ個別に行う。同じメールアドレスのユーザーが紐付けなしで存在すると、初回 OIDC ログインは失敗する。
