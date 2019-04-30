credentialsとActive Storageを使うため

### ■ rubyインストール
rbenv install 2.5.1

### ■ .ruby-versionを設定
rbenv local 2.5.1

### ■ rubyのバージョンを変更したため、bundlerのインストール
gem install bundler -v 1.17.3
bundlerはバージョンアップするとエラーになるためしなかった。

### ■ パスを指定してbundle install
bundle update
bundle install -path=vendor/bundle

### ■ 新しいrailsのバージョンを適応する
rails app:update
```
rails app:update
    conflict  config/boot.rb
Overwrite /Users/shoheikawasaki/study/household_account_book/config/boot.rb? (enter "h" for help) [Ynaqdhm] y
       force  config/boot.rb
       exist  config
    conflict  config/routes.rb
Overwrite /Users/shoheikawasaki/study/household_account_book/config/routes.rb? (enter "h" for help) [Ynaqdhm] y
       force  config/routes.rb
    conflict  config/application.rb
Overwrite /Users/shoheikawasaki/study/household_account_book/config/application.rb? (enter "h" for help) [Ynaqdhm] y
       force  config/application.rb
   identical  config/environment.rb
    conflict  config/cable.yml
Overwrite /Users/shoheikawasaki/study/household_account_book/config/cable.yml? (enter "h" for help) [Ynaqdhm] y
       force  config/cable.yml
    conflict  config/puma.rb
Overwrite /Users/shoheikawasaki/study/household_account_book/config/puma.rb? (enter "h" for help) [Ynaqdhm] y
       force  config/puma.rb
    conflict  config/spring.rb
Overwrite /Users/shoheikawasaki/study/household_account_book/config/spring.rb? (enter "h" for help) [Ynaqdhm] y
       force  config/spring.rb
      create  config/storage.yml
       exist  config/environments
    conflict  config/environments/development.rb
Overwrite /Users/shoheikawasaki/study/household_account_book/config/environments/development.rb? (enter "h" for help) [Ynaqdhm] y
       force  config/environments/development.rb
    conflict  config/environments/production.rb
Overwrite /Users/shoheikawasaki/study/household_account_book/config/environments/production.rb? (enter "h" for help) [Ynaqdhm] y
       force  config/environments/production.rb
    conflict  config/environments/test.rb
Overwrite /Users/shoheikawasaki/study/household_account_book/config/environments/test.rb? (enter "h" for help) [Ynaqdhm] y
       force  config/environments/test.rb
       exist  config/initializers
   identical  config/initializers/application_controller_renderer.rb
   identical  config/initializers/assets.rb
   identical  config/initializers/backtrace_silencers.rb
      create  config/initializers/content_security_policy.rb
   identical  config/initializers/cookies_serializer.rb
      create  config/initializers/cors.rb
   identical  config/initializers/filter_parameter_logging.rb
   identical  config/initializers/inflections.rb
   identical  config/initializers/mime_types.rb
      create  config/initializers/new_framework_defaults_5_2.rb
   identical  config/initializers/wrap_parameters.rb
       exist  config/locales
   identical  config/locales/en.yml
   identical  config/storage.yml
      remove  config/initializers/cors.rb
       exist  bin
    conflict  bin/bundle
Overwrite /Users/shoheikawasaki/study/household_account_book/bin/bundle? (enter "h" for help) [Ynaqdhm] y
       force  bin/bundle
    conflict  bin/rails
Overwrite /Users/shoheikawasaki/study/household_account_book/bin/rails? (enter "h" for help) [Ynaqdhm] y
       force  bin/rails
    conflict  bin/rake
Overwrite /Users/shoheikawasaki/study/household_account_book/bin/rake? (enter "h" for help) [Ynaqdhm] y
       force  bin/rake
    conflict  bin/setup
Overwrite /Users/shoheikawasaki/study/household_account_book/bin/setup? (enter "h" for help) [Ynaqdhm] y
       force  bin/setup
    conflict  bin/update
Overwrite /Users/shoheikawasaki/study/household_account_book/bin/update? (enter "h" for help) [Ynaqdhm] y
       force  bin/update
    conflict  bin/yarn
Overwrite /Users/shoheikawasaki/study/household_account_book/bin/yarn? (enter "h" for help) [Ynaqdhm] y
       force  bin/yarn

After this, check Rails upgrade guide at http://guides.rubyonrails.org/upgrading_ruby_on_rails.html for more details about upgrading your app.
```
それぞれ上書きされてしまっている所があるから慎重に修正。

### ■ 起動確認
rails s
```
cannot load such file -- bootsnap/setup (LoadError)
```
config/boot.rbの`require 'bootsnap/setup'`を削除すると起動できた。

### ■ ソース変更
Settinglogicを消したかったので消した。
代わりに、credensials.yml.encを使うように設定。
```
EDITOR=vim bin/rails credentials:edit
```
バージョンアップするときにはないため、このコマンドで編集しようとすると`config/credentials.yml.enc`も`config/master.key`もなければ、自動的に新しく作成される


# 要注意点
わけもわからず、sudo bundle installとかしてしまっていたので、権限が変更されてしまっていた

### ■ gem install bundle でユーザー配下のディレクトリの権限がおかしくなっていた
次のようなエラーが出た
```
While executing gem ... (Gem::FilePermissionError)
    You don't have write permissions for the /Users/shoheikawasaki/.rbenv/versions/2.5.1/lib/ruby/gems/2.5.0/doc/bundler-2.0.1 directory.

```
sudoでコマンド実行していると所有者が変わってしまっため、所有者を変更
```
sudo chown -R shoheikawasaki:staff /Users/shoheikawasaki/.rbenv/versions/2.5.1/lib/ruby/gems/2.5.0/gems/
sudo chown -R shoheikawasaki:staff /Users/shoheikawasaki/.rbenv/versions/2.5.1/lib/ruby/gems/2.5.0/doc/
```

### ■ bundler のバージョン
次のようなエラー
```
can't find gem bundler (>= 0.a) with executable bundle (Gem::GemNotFoundException)
```
`gem install bundler`のようにバージョンを指定しなければ最新バージョンがインストールされてしまう。
Gemfile.lockをの一番下に`BUNDLED WIDH`にバージョンが書かれているのでそのバージョンをインストールする。
```
gem install bundler -v 1.17.3
```

### ■ gem install rails -v 5.2.2.1
```
sudo chown -R shoheikawasaki:staff /Users/shoheikawasaki/.rbenv/versions/2.5.1/lib/ruby/gems/2.5.0/extensions/x86_64-darwin-17/
```
