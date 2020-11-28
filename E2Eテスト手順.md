## Cypress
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

### テストの実施
- Run all specs ・・・ 全てのテストを上から順に実施する
- 各テストをクリック ・・・ クリックしたテストのみ実施する

テストを追加する際は`integrationFolder`にjsファイルを追加する

---

## reg-suit
### 環境準備
0. node-jsをインストールしておくこと。
※注意 [reg-publish-s3-plugin](https://github.com/reg-viz/reg-suit/tree/master/packages/reg-publish-s3-plugin/README.md)プラグインを用いて、ローカルでテストする場合はWindowsの場合、WSLを使わないと行えない。（プラグインがgrepコマンドを使っているため）その場合、WSLのほうでnode-jsのインストールが必要。  
1. [reg-suit](https://github.com/reg-viz/reg-suit)のインストール  
    ``` powershell:powershell
    > npm install -g reg-suit
    ```

2. reg-suitの初期設定  
  
    ```
    > cd e2e
    > reg-suit init
    ```
    プロンプトに従い、reg-suitの設定を行う。
    Diary-Sampleでは、
      - 作業フォルダパス（workingDir） -> `.reg`
      - テスト画像格納パス（actualDir） -> `cypress/screenshots/All Specs`
      - 差異が発生したピクセル数の比率のしきい値（thresholdRate）-> `0`（0が完全一致）
      - htmlをレポートするためのより詳細な差異情報を表示するオプション（ximgdiff） -> `デフォルト`

    #### プラグインの説明
    - [reg-keygen-git-hash-plugin](https://github.com/reg-viz/reg-suit/blob/master/packages/reg-keygen-git-hash-plugin/README.md)  
        比較結果をS3に保存する際のスナップショットのキーを生成するプラグイン。  
        gitのコミットハッシュを取得して、それをキーとする。（GithubActions向けのプラグイン）  
        コミットハッシュはコミット履歴をたどって、masterブランチにマージされたときにパスした画像を比較元としてテストしてくれるらしい。  
        `expected`が比較元、`actual`がテスト対象の画像  
        ![image](https://user-images.githubusercontent.com/15532048/100522669-058c7280-31ee-11eb-9edd-870e71984f48.png)
    - [reg-simple-keygen-plugin](https://github.com/reg-viz/reg-suit/tree/master/packages/reg-simple-keygen-plugin/README.md)
        比較結果をS3に保存する際のスナップショットのキーを生成するプラグイン。  
        設定ファイルに指定した文字列をキーとする。（GithubActions以外のCIサービス向け？のプラグイン）  
        環境変数を使って、githubのコミットハッシュを設定することもできるらしい。  
    - [reg-publish-s3-plugin](https://github.com/reg-viz/reg-suit/tree/master/packages/reg-publish-s3-plugin/README.md)
        AWS S3にテスト結果をアップロードするプラグイン。  
        使用するには、S3が操作できるロールをもつawsアカウントとそのクレデンシャルが必要。  
        S3のバケットはreg-suitの初期設定時に作成することもできるし、先に作成しておいて後から設定ファイルにバケット名を指定することもできる。  
    - [reg-publish-gcs-plugin](https://github.com/reg-viz/reg-suit/tree/master/packages/reg-publish-gcs-plugin/README.md)
        Google Cloud Storageにテスト結果をアップロードするプラグイン。  
        今回は使用しない。  
    - [reg-notify-github-plugin](https://github.com/reg-viz/reg-suit/tree/master/packages/reg-notify-github-plugin/README.md)
        テスト結果をGithubのプルリクエストに通知するプラグイン。  
        Github Appにインストールしておけば、プルリクにテスト結果をコメントに入れてくれるらしい。
        ![image](https://user-images.githubusercontent.com/15532048/100523134-6b2e2e00-31f1-11eb-97a0-2dd74e19a13c.png)
    - [reg-notify-gitlab-plugin](https://github.com/reg-viz/reg-suit/tree/master/packages/reg-notify-gitlab-plugin/README.md)
        テスト結果をGitLabのプルリクエストに通知するプラグイン。  
        今回は使用しない。 
    - [reg-notify-github-with-api-plugin](https://github.com/reg-viz/reg-suit/blob/master/packages/reg-notify-github-with-api-plugin/README.md)
        テスト結果をGithub API経由で取得できるプラグイン。（エンタープライズ版Github向け）  
        今回は使用しない。 
    - [reg-notify-slack-plugin](https://github.com/reg-viz/reg-suit/blob/master/packages/reg-notify-slack-plugin/README.md)
        テスト結果をSlackに通知するプラグイン。  
        今回は使用しない。 

### テストの実施

#### ローカル

ローカルでテストを実施する場合、S3に連携せずに行う。  
以下のコマンドを実施すると、画像の比較が実施される（初回は.regフォルダが作成される）
```
> reg-suit compare
```

`.reg`フォルダが作成された後、比較元としたい画像を、`.reg/expected`に格納、テストしたい画像を`cypress/screenshots/All Specs`に格納し、  
再度上記コマンドを実施する。  
テスト結果は`.reg/index.html`に出力される。

#### CI（GithubActions）
CIでテストを実施する場合は、テスト結果をS3に保存して、masterブランチの画面と比較を行う。
```
> reg-suit run
```

runコマンドは`reg-suit sync-expected && reg-suit compare && reg-suit publish -n`を実施するのと同じらしい。  
以下のような動きをする。  
![image](https://user-images.githubusercontent.com/15532048/100523995-e5fa4780-31f7-11eb-98b4-2bdac9d10a85.png)