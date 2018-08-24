# バージョン
- ruby 2.3.0
- rails 5.1.4
- PostgreSQL 10.1

# staging環境ログインアカウント
- URL  
https://stage-habfoc.herokuapp.com/

- user1 (user2のパートナー)  
user1@gmail.com  
000000  

- user2 (user1のパートナー)  
user2@gmail.com  
000000  

# アセッツプリコンバイル
`bundle exec rake assets:precompile RAILS_ENV=production`  
herokuの場合はこれをしてデプロイしないとassetsが反映されない。

# staging環境デプロイ方法
1. stage-habfocのgitリポジトリを追加  
`git remote add staging HEROKU-GIT-URL`  
2. stagingブランチにマージ
3. stagingブランチをpush  
`git push staging staging:master`
4. マイグレーション  
`heroku run rails db:migrate --remote staging`  
or  
`heroku run rails db:migrate --app stage-habfoc`

# stylesheet適応方法
デフォルトなら`rails g`コマンドでassetsやhelperが自動生成されるが、  
`application.rb`で自動生成しないようにしてあるため、
scssファイルを足したいなら、`app/assets/stylesheets/`配下にファイルを作成し、  
`app/assets/stylesheets/application.scss`に`@import 'ファイル名';`を追記する。

# RDoc表示方法
ターミナルでコマンド入力  
`yardoc app/helpers/* app/models/*   app/controllers/*`  
`yard server`  
http://localhost:8808/docs/index にアクセス  

# テストデータ挿入方法
1. root直下に「.env」というファイルを作成し、以下を記載。  
`DUMMY_USERS_PASSWORD=任意のパスワード6文字以上`  
1. seedファイルを指定して挿入する方法  
    `rails db:seed_from_file SEED_FILENAME='ファイル名' RAILS_ENV=環境`   
    ファイル名はパス付き。パスはdb/からの相対パス。`db/seeds/sample_seeds.rb`なら`seeds/sample_seeds.rb`  
    e.g  
    `rails db:seed_from_file SEED_FILENAME='seeds/01_dummy_users_seeds.rb' RAILS_ENV=test`  
2. seedsディレクトリ配下の全てのseedを実行  
    `rails db:seeds RAILS_ENV=test`
