1. #### [AWS](https://019765709173.signin.aws.amazon.com/console)にログインする
2. #### サービス > EC2 > インスタンス > インスタンスの作成
3. #### 以下のステップ1〜6を実施する
    - #### ステップ 1: Amazon マシンイメージ (AMI)  
     `Amazon Linux 2 AMI (HVM), SSD Volume Type`（無料利用枠の対象）を選択する
         <img width="1437" alt="スクリーンショット 2020-07-02 21 32 54" src="https://user-images.githubusercontent.com/15532048/86505187-9bb59b80-bdfc-11ea-970e-3c673d323054.png">
    - #### ステップ 2: インスタンスタイプの選択  
     `t2.micro`（無料利用枠の対象）を選択し、`次のステップ: インスタンスの詳細の設定`ボタンを押下
         <img width="1438" alt="スクリーンショット 2020-07-02 21 33 11" src="https://user-images.githubusercontent.com/15532048/86361480-e2957b00-bcae-11ea-99ed-b41b3629b4b6.png">
    - #### ステップ 3: インスタンスの詳細の設定  
     そのまま、`次のステップ: ストレージの追加`ボタンを押下

    - #### ステップ 4: ストレージの追加  
     そのまま、`次のステップ: タグの追加`ボタンを押下

    - #### ステップ 5: タグの追加  
     そのまま、`次のステップ: セキュリティグループの設定`ボタンを押下

    - #### ステップ 6: セキュリティグループの設定  
     `既存のセキュリティグループを選択する`を選択し、`sg-03a02b7a7baea69c9`を選択する  
　　　`確認と作成`ボタンを押下
         <img width="1440" alt="スクリーンショット 2020-07-02 21 41 00" src="https://user-images.githubusercontent.com/15532048/86505241-25fdff80-bdfd-11ea-956c-d76248b187f9.png">
    - #### ステップ 7: インスタンス作成の確認  `起動`ボタンを押下  
    - キーペアの選択  
　　　`既存のキーペアを選択`を選択し、`Diary-Sample`を選択  
　　　`インスタンスの作成`ボタンを押下  
         <img width="699" alt="スクリーンショット 2020-07-02 21 46 09" src="https://user-images.githubusercontent.com/15532048/86505246-31e9c180-bdfd-11ea-8507-ebd7b5bd9c35.png">
    - インスタンスの作成が始まり、インスタンスの状態が`runnning`になれば起動完了です  
         <img width="1188" alt="スクリーンショット 2020-07-02 21 46 51" src="https://user-images.githubusercontent.com/15532048/86505255-3c0bc000-bdfd-11ea-81b9-be932af038b3.png">

4. #### sshでインスタンスに接続する
    - #### 接続ボタンを押下する  
    <img width="877" alt="スクリーンショット 2020-07-04 15 41 35" src="https://user-images.githubusercontent.com/15532048/86506716-05d63c80-be0d-11ea-84e8-ccff4fed969c.png">
    <img width="886" alt="スクリーンショット 2020-07-02 21 51 51" src="https://user-images.githubusercontent.com/15532048/86506719-11296800-be0d-11ea-8047-b317c615b4fe.png">  

    - #### 上記説明にしたがいPCからインスタンスにssh接続を行う。

    ```
    　ssh -i "diary-sample.pem" ec2-user@<パブリックDNS>
    ```

5. #### gitとdockerをインストールする
    ```
    # パッケージをアップデートする
    　sudo yum update

    # gitをインストール
    　sudo yum install git

    # dockerをインストール
    　sudo yum install docker
    　sudo systemctl start docker
    　sudo usermod -aG docker ec2-user

    # docker-composeをインストール
    　sudo curl -L "https://github.com/docker/compose/releases/download/1.26.0/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
    　sudo chmod +x /usr/local/bin/docker-compose
    　sudo ln -s /usr/local/bin/docker-compose /usr/bin/docker-compose
    ```

6. #### アプリケーション、データベースを起動する
    ```
    # Diary-Sampleをクローンする
    　git clone https://github.com/1-system-group/Diary-Sample.git
    　cd Diary-Sample/Diary-Sample

    # MySQLとAdminerを起動する
    　docker-compose up -d

    # Diary-Sampleを起動する
    　docker build -f Dockerfile -t diary_sample_app_1  ..
    　docker run --network diary-sample_default -p 80:80 diary_sample_app_1
    ```

---

### docker buildするとimageのゴミがたまる
DiarySampleのプロジェクトをdocker buildするとテンポラリイメージがたまってしまう。  
停止したコンテナ、未使用のイメージを削除するには以下を実行すると起動中のコンテナ・イメージ以外削除できる。

```
> docker system prune
```