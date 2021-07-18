# 概要
[heroku](https://jp.heroku.com/home)はSalesforce.comが運営するPlatform as a Service。

AWSと比較してサービスの種類は少ないが、Webアプリケーションサーバ、データベースサーバの構築が行える。

- 料金  
  プランは無料・有償で様々なものがある。  
  https://jp.heroku.com/pricing  
  無料プランは制限がつくものの、Webアプリケーション・データベースともに使用できる。

- 用語  
  herokuではアプリケーションをデプロイするコンテナのことを`dyno`と呼ぶ。  
  データストア（データベース）や監視サーバなど、アプリケーション以外のサーバはadd-onで追加可能で、それらにも無料・有償のものがある。

- add-on  
  本プロジェクトで使用しているadd-onは以下。
  - [JawsDB MySQL](https://elements.heroku.com/addons/jawsdb)
  - [Heroku Redis](https://jp.heroku.com/redis)

# 開発手順

- #### 公式ドキュメント  
  https://devcenter.heroku.com/ja

- #### 管理画面
  各タブに関しては以下。
  - Overview  
    アプリケーションの概要、状態を見ることができる
  - Resources  
    使用しているdyno、add-onの確認・設定が行える
  - Deploy  
    アプリケーションのデプロイが行える
  - Metrics  
    アプリケーションの監視設定が行える
  - Activity  
    アプリケーションに対して行った変更の履歴が見れる
  - Access  
    アプリケーション開発にアクセスできるユーザの管理が行える
  - Settings  
    アプリケーションの設定の変更が行える

- #### Heroku CLI
  HerokuはWebの管理画面での操作の他に、PCにCLIをインストールして操作が可能。

  - #### インストール
    以下よりダウンロードしてインストールを行う。  
    https://devcenter.heroku.com/ja/articles/heroku-cli

  - #### バージョン確認
    ```
    heroku --version
    ```

  - #### herokuへのログイン
    herokuをCLIから操作を行う際にログインをまず行う。
    ```
    heroku login
    ```
- #### dynoへアプリケーションをデプロイする
  デプロイ方法は以下の3通りの方法がある。
  - #### Heroku Git  
    heroku側でアプリケーションごとに管理されたgitリポジトリへアプリケーションをpushすることによりデプロイする
  - #### GitHub  
    Githubと連携を行い。Github側にpushされたアプリケーションを自動的にデプロイする
  - #### Container Registry  
    heroku側で管理するDocker Container Registoryにアプリケーションを含んだコンテナをpushすることによりデプロイする

  本プロジェクトでは初回のデプロイ（herokuで動作するためのDB接続設定変更やDockerfileの修正）はHeroku Gitで行い。  
  それ以降はGitHub連携で行う予定。

- #### herokuは.NET Coreアプリケーションを直接はサポートしていない

  [公式ドキュメント](https://devcenter.heroku.com/ja)には.NETがいない
  ![スクリーンショット 2021-07-17 195130](https://user-images.githubusercontent.com/15532048/126034699-63dabe73-a1ab-4cf7-ac24-73701300d599.png)
  
  herokuのdyno上では.NETアプリはサポートされていない。  
  ただし、herokuのdyno上にDockerコンテナを立てて、その中で動かすことはできる模様。

  dyno上にDockerコンテナを立ててアプリケーションを動かすためには、以下を行う必要がある。
  - アプリケーションにDockrfileを用意する
  - heroku.ymlを用意する
  heroku.ymlを用意することによって、Heroku Gitにpushしたタイミングで、  
  heroku.ymlに指定されたDockerfileを使用して、コンテナを立ち上げ、それをアプリケーションとしてデプロイしてくれる。

  参考サイト  
  https://eiken7.hatenablog.com/entry/2020/08/05/223523

- #### 環境変数
  アプリケーションサーバの環境変数を確認するには以下のコマンドで確認する。
  ```
  heroku config
  ```
- JawsDBとheroku-redisへの接続  
  それぞれ環境変数に接続先情報を用意されているが、.NETアプリから接続する際の接続文字列のフォーマットとは異なるので、  
  以下のフォーマットに変更して設定する必要がある。
  - JAWSDB_URL
    ```
    server=（URL）;port=（ポート番号）;database=（DB名）;userid=（ユーザID）;pwd=（パスワード）;sslmode=Required;
    ```
  - REDIS_URL
    ```
    （URL）:（ポート番号）,password=（パスワード）
    ```
  ※ heroku-redisの環境変数は勝手に更新される  
     heroku-redisから提供される`REDIS_URL`、`REDIS_TLS_URL`を使用していると勝手に更新されてアプリが動かくなった。（別の環境変数を作成して設定したほうが良いかも）

  参考サイト  
  https://stackexchange.github.io/StackExchange.Redis/Configuration.html