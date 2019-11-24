# For Windows

Windows で Hyper-v を有効にしない場合は vagrant 上に Docker を入れて開発する。

1. vagrant をインストール。

2. 任意のディレクトリに vagrant/Vagrantfile を持ってくる。

3. 2.のディレクトリに移動し`vagrant up`を実行する。
   -> Docker と Docker-Compose が入ったVM（Centos 8）が立てられる。

4. このリポジトリをクローンし、2.のディレクトリに配置する。

5. vagrant 上で docker-compose.yml があるディレクトリに移動し、下記を実行する。

   ```
   docker-compose build
   docker-compose up -d
   ```

4. 下記へアクセスし画面が表示されればOK

   ```
   http://192.168.33.25/test         // デフォルトでは192.168.25としている
   ```

5. Dockerを停止するには下記を実行

   ```
   docker-compose down
   ```

# For Linux/Mac
1. Docker と Docker-Compose をインストール

2. このリポジトリをクローン

3. docker-compose.yml があるディレクトリで下記を実行

   ```
   docker-compose build
   docker-compose up -d
   ```

4. 下記へアクセスし画面が表示されればOK

   ```
   http://localhost/test
   ```

5. Dockerを停止するには下記を実行

   ```
   docker-compose down
   ```