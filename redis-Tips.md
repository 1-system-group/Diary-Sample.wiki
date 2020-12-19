# redisの操作

redisの起動
```
> docker-compose up -d
```

redisのコンテナIDを確認
```
> docker ps
```

redisのコンテナにアクセス
```
> docker exec -it <redisのコンテナID> /bin/bash
```

redis-cliの起動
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

redis-cliを終了する
```
127.0.0.1:6379> exit
```

redisのコンテナから抜ける
```
# exit
```
