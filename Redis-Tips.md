# Redisの操作

Redisの起動
```
> docker-compose up -d
```

RedisのコンテナIDを確認
```
> docker ps
```

Redisのコンテナにアクセス
```
> docker exec -it <redisのコンテナID> /bin/bash
```

Redis-cliの起動
```
# redis-cli
```

登録されたキーの確認
```
127.0.0.1:6379> keys *
```

#### ASP.net Identity Coreのキーについて
- DataProtection-Keys ・・・ 認証情報を暗号化するためのキー情報です。
- AuthSessionStore-* ・・・ 各ユーザごとのセッション情報キー


登録されたキーに紐づく値の確認
```
127.0.0.1:6379> get <キー>
```

Redis-cliを終了する
```
127.0.0.1:6379> exit
```

Redisのコンテナから抜ける
```
# exit
```
