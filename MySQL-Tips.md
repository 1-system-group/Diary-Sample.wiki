# バージョン
MySQLの最新版は8.X.X。

バージョンの確認
```
select version()
```

# 設定

- ### 文字コード

文字コードの確認
```
show variables like "chara%";
```
MySQLの`utf8`は3バイト文字までしか扱えない。4バイト文字（絵文字・JIS X 0213の第3・4水準漢字）を扱う場合は`utf8mb4`を指定する。  
```
character-set-server=utf8mb4
```

- ### Collation
Collation（照合順序）は検索や結合、ソート順などにおける照合規則で、ひらがな・カタカナ、小文字・大文字、全角・半角、濁点・半濁音付きを区別するかを決めるルール。  

Collationの確認
```
show variables like "Collation%";
```
MySQL8.X.Xのデフォルトは以下

* 文字コードが`utf8`の場合、`utf8_general_ci`
* 文字コードが`utf8mb4`の場合、`utf8mb4_0900_ai_ci`

`utf8mb4_0900_ai_ci`では、大文字・小文字、濁点・半濁音が同じ文字の扱いになってしまい、日本語としては期待する動作をしない。  
これらをちゃんと区別して検索結果を表示するためには、`utf8mb4_bin`を指定する必要がある。
```
collation-server=utf8mb4_bin
```

参考サイト  
https://qiita.com/kazu56/items/6af85ffcf8d3954455ad  
https://am-yu.net/2018/08/19/utf8mb4_0900_ai_ci/  
https://qiita.com/tfunato/items/e48ad0a37b8244a788f6  
