# For Developers

## Directory Tree

```
mtsBattler
├── README.md
├── docker/
│   ├── docker-compose.yml
│   ├── bottle/
│   │   └── Dockerfile
│   └── nginx/
│       └── Dockerfile
├── src/
│   ├── app.py              // ルーティング
│   ├── bottle.py           // フレームワーク本体
│   ├── uwsgi.ini
│   ├── controllers/        // コントローラー郡
│   ├── models/             // モデル郡
│   ├── static/             // 静的なファイル郡
│   │   ├── css/
│   │   └── js/
│   ├── test/               // テストコード郡
│   ├── utils/              // 共通処理
│   └── views/              // テンプレート郡
└── vagrant/
    ├── Vagrantfile
    └── provision_init.sh
```

## Development Environment

### For Windows

Windows で Hyper-v を有効にしない場合は vagrant 上に Docker を入れて開発する。

1. vagrant をインストール。

2. 任意のディレクトリに vagrant/ 配下のファイルを持ってくる。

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

### For Linux/Mac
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

## Etc.

- Docker 起動
  docker-compose.ymlのあるディレクトリで実行する。
  ※[-d]でバックグラウンドで起動
  ```
  docker-compose up -d
  ```

- Docker 停止
  docker-compose.ymlのあるディレクトリで実行する。
  ```
  docker-compose down
  ```
- Docker イメージ作り直し
  docker-compose.ymlのあるディレクトリで実行する。
  1. イメージを作成
      ```
      -- 念の為キャッシュを使わない
      docker-compose build --no-cache
      ```

  2. 「docker images」で確認した前のイメージを削除する
      ```
      docker images
      docker rmi [image-id]
      ```

- 開発用アプリケーション起動
  docker-compose.ymlのあるディレクトリで実行する。
  ```
  docker-compose exec bottle python3 app.py
  ```

- テスト実行
  docker-compose.ymlのあるディレクトリで実行する。
  ※test/models/test_monster.pyを実行する想定
  ```
  docker-compose exec bottle python3 test/models/test_monster.py
  ```

- 開発用アプリケーションURL
  ```
  http://[IP]:8000/battler/
  ```

- Nginx経由のURL
  ```
  http://[IP]/battler/
  ```
