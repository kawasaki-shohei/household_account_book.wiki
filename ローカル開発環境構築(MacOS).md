1. PostgreSQLをインストール

2. Gem のインストール
```bash
$ bundle install
```

3. データベースの構築
```bash
$ rails db:create
$ rails db:migrate
```

4. テストデータの挿入
```bash
$ rails db:seeds
```

上記が上手く動かなかった場合、ファイルを指定してテストデータを挿入できます。
```bash
$ rails db:seed_from_file SEED_FILENAME='ファイル名(/db/配下からのパス付き)'
```

5. AdminLTEのインストール
```bash
$ yarn add admin-lte@2.4.5
```

6. jquery-ui-touch-punchのインストール
タッチに操作に対応させるため。
https://github.com/furf/jquery-ui-touch-punch
```bash
$ yarn add jquery-ui-touch-punch
```

7. 電卓機能にに必要なライブラリをインストール
```bash
$ yarn add decimal.js redux babel-polyfill react-redux
```

8. test環境のマスターデータを挿入
```bash
$ RAILS_ENV=test rails db:seed_from_file SEED_FILENAME='seeds/00_category_masters_seeds.rb'
```

9. Railsサーバー起動
```bash
$ rails server
```
