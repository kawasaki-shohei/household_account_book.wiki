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

5. node modulesのインストール
package.jsonに記載されているモジュールのインストール
```bash
$ yarn install
```

6. test環境のマスターデータを挿入
```bash
$ RAILS_ENV=test rails db:seed_from_file SEED_FILENAME='seeds/00_category_masters_seeds.rb'
```

7. Railsサーバー起動
```bash
$ rails server
```
