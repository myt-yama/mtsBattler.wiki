# Directory Tree
```
mtsBattler
├── README.md
├── docker/
│   ├── docker-compose.yml
│   ├── bottle/
│       └── Dockerfile
│   └── nginx/
│       └── Dockerfile
├── src/
│   ├── app.py              // ルーティング
│   ├── bottle.py           // フレームワーク本体
│   ├── uwsgi.ini
│   ├── static/             // 静的なファイル郡
│   │   ├── css/
│   │   └── js/
│   ├── utils/              // 共通処理
│   └── views/              // テンプレート郡
└── vagrant/
    ├── Vagrantfile
    └── provision_init.sh
```

# For Developpers
- 開発環境の構築は[こちら](https://github.com/yamauchi-takeshi/mtsBattler/wiki/Development)