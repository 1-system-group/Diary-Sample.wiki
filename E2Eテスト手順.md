### 環境準備
1. [scoop](https://scoop.sh/)のインストール  
  scoopはWindowsのコマンドラインインストーラー。  
  PowerShellでアプリケーションをインストールできる。
  UACが不要のため管理者権限不要で実行でき、自動化する際に邪魔なポップアップに邪魔されることもない。スクリプトを共有すれば環境構築が統一できる。
  
    ``` powershell:powershell
    > Set-ExecutionPolicy RemoteSigned -scope CurrentUser
    > iwr -useb get.scoop.sh | iex
    ```

2. [nodejs](https://nodejs.org/ja/)のインストール  
  nodejsはインストーラがあるが、いちいちバージョンが上がるごとにアンインストール->インストールをするのは面倒なため、  
  [nvm（node version manager）](https://github.com/nvm-sh/nvm)を使って管理する。
  
    - nvmのインストール
    ```
    > scoop install nvm
    ```
    - nodejs(LTS版)のインストール
    ```
    > nvm list available
    > nvm install <LTSの最新version>
    > nvm use <LTSの最新version>
    ```
3. cypressのインストール（初回のみ。DiarySampleのリポジトリにはすでにコミット済）
    ```
    > cd <インストールしたいパス>
    > mkdir cypress
    > npm install cypress --save-dev
    ```

4. cypressの設定  
    cypressの設定は`cypress.json`で行う。
    - projectId ・・・cypressのダッシュボードと紐づけるID（ローカルでテストする場合は設定不要）
    - baseUrl ・・・テスト対象のURL（ローカルでは`https://localhost:5001`に書き換える）
    - integrationFolder ・・・テストソースフォルダの相対パスを指定
    その他の設定は[ここ](https://docs.cypress.io/guides/references/configuration.html#Folders-Files)を参照
5. cypressの起動
    ```
    # e2eフォルダの下に移動する
    > cd e2e
    # cypressを起動する
    > ./node_modules/.bin/cypress open
    ```
    ![スクリーンショット 2020-08-15 133012](https://user-images.githubusercontent.com/15532048/90305362-c2d3b280-defc-11ea-99ab-ac028893817d.png)

6. テストの実施
    - Run all specs ・・・ 全てのテストを上から順に実施する
    - 各テストをクリック ・・・ クリックしたテストのみ実施する

    テストを追加する際は`integrationFolder`にjsファイルを追加する