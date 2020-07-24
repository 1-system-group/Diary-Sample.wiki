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
3. cypressのインストール
    ```
    > cd <インストールしたいパス>
    > mkdir cypress
    > npm install cypress --save-dev
    ```

4. cypressの設定

5. cypressの起動
    ```
    > ./node_modules/.bin/cypress open
    ```