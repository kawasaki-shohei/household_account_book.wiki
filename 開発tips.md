# MiddleWareバージョン
- ruby 2.5.1
- rails 5.2.2
- PostgreSQL 10.6

# ライブラリバージョン
- AdminLTE 2.4.5
- Bootstrap 3.3.7
- jquery 3.4.0
- jquery-ui 1.11.4

# adminアカウント
https://pairmoney.herokuapp.com/admin
admin@gmail.com

# ローカル開発
credentials編集
```
EDITOR=vim bin/rails credentials:edit
```
credentials確認
```
bin/rails credentials:show
```
config/master.key は，存在していなければ作られるし，存在していればそれが使われる。
master.keyはgitには絶対にあげない。

### ■ stagingとproductionでのmaster.key
herokuでは環境変数にセットしている。
```
heroku config:set RAILS_MASTER_KEY=`cat config/master.key` --remote production
heroku config:set RAILS_MASTER_KEY=`cat config/master.key` --remote staging
heroku config:set RAILS_MASTER_KEY=`cat config/master.key` --remote preview
```

# 用語
建て替え金 paid amount for both expenses
繰越清算金 rollover

### ■ シードデータ挿入
db/seeds配下を全て挿入
```
rails db:seeds
```
dbディレクトリ配下のシードファイルを指定して挿入
```
rails db:seed_from_file SEED_FILENAME='seeds/00_category_masters_seeds.rb'
rails db:seed_from_file SEED_FILENAME='seeds/01_notification_messages_seeds.rb'
rails db:seed_from_file SEED_FILENAME='seeds/02_admins_seeds.rb'
```

### ■ 新機能を追加したときのチェックリスト
- [ ] 通知しなくてもいいか
- [ ] 計算方法を記載したか
- [ ] Homeに記載したか
- [ ] READMEに記載することはあるか
- [ ] デモモードに影響ないか


# staging環境ログインアカウント
- URL  
https://stage-habfoc.herokuapp.com/

- credentialsを確認
user1@gmail.com
```
bin/rails credentials:show
```

# セッション
セッション情報は、Railsのデフォルトの設定ではクッキーに保存
4KB以上のデータは保存できない
activerecord-session_store というGemを使うとDBにセッションの中身を保存できる。
https://morizyun.github.io/ruby/rails-function-session-management.html

# 脆弱性対応
### ■ jqeuryに脆弱性があるため、jqueryを3.4.0にアップデート 2019/05/25
```
yarn add jquery@3.4.0
```

### ■ rubyのアップデート(未対応)
ruby 2.5.1 →

### ■ railsのアップデート
rails 5.1.4 → rails 5.2.2.1

# Annotateの起動コマンド
/Rakefile で設定する。
今は、以下のときに発動する。
`rails db:migrate`
`rails db:rollback`

# stylesheet適応方法
### ■ 自動で読み込まれているcss (stylesheet_link_tag 'application' で読み込んでいる)
- application.css
- font-awesome
- bootstrap/dist/css/bootstrap.min
- admin-lte/dist/css/AdminLTE.min
- common

### ■ マイページで読み込まれているcss
- overwrite_admin_lte
- header
- toggle_switch

### ■ 管理画面で読み込まれているcss
comming soon

### ■ LPとログイン、新規登録ページのcss
ログイン、新規登録ページは同じcssを使う。(login.css)
LPはゆくゆくは独自のものになるはずだから、ログインページのものを仮で使う。
ログインページがhome.cssを読み込まないように注意

### ■ 画面ごとに読み込むとき
app/assets/stylesheets 配下に新しくcssファイルを作成  
config/initializers/assets.rb に作成したcssファイルのファイル名を追記
```html
<%= content_for :other_css do %>
  <%= stylesheet_link_tag '作成したcssファイル名' %>
<% end %>
```
必ず再起動。再起動しないと読み込まれない。

# AdminLTEの適応方法
bootstrapやjqueryはgemを使わずに、
AdminLTEをyarnでインストールして、それに依存して一緒にインストールされている。
### ■ yarnでインストール
```
yarn add admin-lte@2.4.5
```
.gitignoreに`/node_modules/*`が記述されてgit管理から外れており、  
node_modulesをgit管理してサーバーにあげてみたけど、結局はapplication.cssが間違っていただけで、  
node_modulesはgit管理しなくてもいいし、assets precompileしてデプロイすれば、  
本番サーバーにnode_modulesファイルをあげなくてもいい。

### ■ JSファイルの読み込み
app/assets/javascripts/application.js
```js
//= require jquery/dist/jquery.min
//= require bootstrap/dist/js/bootstrap.min
//= require admin-lte/dist/js/adminlte.min
//= require admin-lte/plugins/jQueryUI/jquery-ui.min
```

### ■ CSSファイルの読み込み
app/assets/stylesheets/application.css  
これだと本番でherokuの本番では読み込めなかった。
```css
@import 'font-awesome/css/font-awesome.min';
@import 'bootstrap/dist/css/bootstrap.min';
@import 'admin-lte/dist/css/AdminLTE.min';
@import 'admin-lte/dist/css/skins/skin-red.min';
```
以下に変更
```css
/*
*= require_self
*= require font-awesome/css/font-awesome.min
*= require bootstrap/dist/css/bootstrap.min
*= require admin-lte/dist/css/AdminLTE.min
*= require admin-lte/dist/css/skins/skin-red.min
*= require_tree .
*/
```
これでAdminLTEは反映されたが、font-awesomeが読み込まれなかったので、  
`gem font-awesome-rails`を入れて、最終的に以下にするとherokuでも読み込まれた。
```css
/*
*= require_self
*= require font-awesome
*= require bootstrap/dist/css/bootstrap.min
*= require admin-lte/dist/css/AdminLTE.min
*= require admin-lte/dist/css/skins/skin-red.min
*= require_tree .
*/
```

### ■  レイアウト app/views/layouts/application.html.erb
初期と同じように下記を埋め込むだけ
```html
<%= stylesheet_link_tag 'application' %>
<%= javascript_include_tag 'application' %>
```

### ■ AdminLTEのpluginを使う
上記の方法では、jquery-uiは読み込まれているが、AdminLTEのjquery-ui用のpluginは読み込まれていない。
何か動かないものがあれば、以下のファイルの中を確認する必要がある。
- node_modules/admin-lte/dist/js/pages/dashboard.js
- node_modules/admin-lte/dist/js/pages/dashboard2.js

2019/04/07時点ではsortableのpluginが欲しかったので、
node_modules/admin-lte/dist/js/pages/dashboard.js
のsortableに関わるところだけをコピーして、app/assets/javascripts/配下に新しくjsファイルを作成して、そこに追記した。

参考記事
- https://blog.seiyamaeda.com/12576 ← ほぼこれでできる
- https://doruby.jp/users/maya/entries/_Rails_Rails_AdminLTE_AdminLTE_


### ■ AdminLTEのテーマを変更する方法
skinの名前を変更する。  
skinはここから試して選べる。なお、右サイドバーからも試すことができる。
https://adminlte.io/docs/2.4/layout

app/views/layouts/application.html.erb
```html
<link rel="stylesheet" href="/admin_lte/dist/css/skins/skin-black.min.css">

<body class="hold-transition skin-black sidebar-mini">
```

### ■ jquery-uiのtouch対応
http://www.recipi.jp/10857
node_modules
```
git clone git@github.com:furf/jquery-ui-touch-punch.git
yarn add jquery-ui-touch-punch
```
app/assets/javascripts/application.js
```js
//= require jquery-ui-touch-punch/jquery.ui.touch-punch.min
```
app/views/layouts/application.html.erb
```html
<%= javascript_include_tag 'application' %>
```

# ■ favicon作成
### ■ 画像の作成
アイコンの色を変えて、以下のサイトで.icoに変換
https://ao-system.net/favicon/

### ■ 配置
app/assets/images/favicon.ico

### ■ 呼び出し
app/views/layouts/application.html.erb
```html
<head>
  <%= favicon_link_tag('favicon.ico') %>
</head>
```

# RDoc表示方法
ターミナルでコマンド入力  
`yardoc app/helpers/* app/models/*   app/controllers/*`  
`yard server`  
http://localhost:8808/docs/index にアクセス  

# annotateを実行
rails db:migrate
で実行される。
rails db:migrate:redoでは実行されていないため、
最終的に
rails db:migrate
を実行して、annotateしてやる必要がある。


### ■ 配色
```css
{
mushroom: #fef2e4;
onion #fd974f;
  darker1: #e68947;
  darker2: #cc7a3f;
  darker3: #ffdbb3;
redpepper: #c60000;
driftwood: #805a3b;
  darker1: #803900;
  darker2: #662e00;
  darker3: #4d2200;
}
```

### ■ 変数に入れた色を使用
```css
{
  background-color: var(--mushroom);
  background-color: var(--onion);
  background-color: var(--redpepper);
  background-color: var(--driftwood);
}
```

### ■ よく使うhtmlクラス
- box-brown
- btn-orange
- btn-brown
- text-red

### ■ トグルスイッチ
https://www.seleqt.net/programming/toggle-switch-css/
`application.html.erb`で実装している。


### ■ js リクエストパラメータ
```js
arg.period => "2018-08"
arg.tab => "expenses"
arg.category => "1"
```

### ■ 便利メソッド
- current_user
- partner
- users_one?(object)
- partners_one?(object)
- Date.to_s_as_year_month  "2019-01"
- String.to_japanese_year_month "2019-01" → "2019年01月"

### ■ userとpartnerのお金の計算式をあまりDRYにしすぎない。ややこしくてわからなくなる。

### ■ 計算をするメソッドは計算して、delimitedは別にしたほうがいい。算出した値を使い回せなくなる。

### ■ flash[:notice] は section.content-headerの中、タイトルの上に表示する。
```html
<section class="content-header">
  <%= render 'shared/notice_flash_message' %>
  <h1>予算一覧</h1>
</section>
```

### ■ reactライブ更新方法
rails s
違うターミナルで
./bin/webpack-dev-server

### ■ react componentにhtml属性を付与する
react-railsを使っていれば、react_componentメソッドでreact componentを呼び出す。
その引数にhtmlのid名やdata属性を付与できる。
```rb
react_component('Calculator', {}, {id: "calculator-wrapper", "data-calculator-for": "own-expense-paid-amount"})
```

### ■ README.mdからMITライセンスを消さない。
**必須**  
これがないと`rails assets:precompile`がエラーもなく失敗する。
```md
[MIT](https://github.com/tcnksm/tool/blob/master/LICENCE)
```

### ■ session[:analyses_params]の値のキー
```rb
{"tab"=>"expenses", "period"=>"2019-06", "category"=>"3"}
```
だったりするが、キーでアクセスするために`Hash#with_indifferent_access`や`deep_symbolize_keys`を使っても、
次のアクションでは文字列に変換されてしまう。
なので取得するときは、文字列でキーを指定する。
```rb
session['analyses_params']['period'] #=> "2019-06"
```
このとき最初のセッションのキーである`analyses_params`はシンボルでも文字列でも取得できる。


# ランダムに出費をインサートする
```rb
user.insert_categories
user.insert_expenses_for_a_month(year: 2019, month: 03)
```


## scenic で RDMSのVIEWの更新
### ■ 注意点
・scenicはデフォルトでは既存のviewをdrop createする。  
・viewを更新したいときは、初めて生成した時と同じコマンドを叩くと、versionを自動でインクリメントして新しいmigrationファイルを作ってくれる。  
・schemaにはカラム名がきちんと羅列されるため、`column.*`を使ってsqlを書くほうがいいが、カラム名を変えたときは、sqlの内容は同じでいいのでviewを更新するマイグレーションを実行しなければいけない。


### ■ 更新が必要なとき
・repeat_expensesのテーブル構造の変更時  
```
rails g scenic:view latest_repeat_expenses
```

# Docker
### ■ 注意点
・OSに関わるyarnのインストールやポスグレのインストールなどは、Dockerfileに記載する。
・DBが起動していないと実行できなかったり、アプリのソースコードに影響を与えるコマンド(bundleコマンドやrailsコマンド)は、`docker-compose up -d`の時に実行される`init.sh`に記載する。
・新しいgemを加えて`bundle install`しても、gemがないとおこらえるときは、ターミナルから`docker-compose build`をしてみる。


# slack
https://qiita.com/kshibata101/items/0e13c420080a993c5d16
この記事によると旧方式で設定していることになる。

### ■ Webhook URL取得
・Webhook URLの設定画面
https://pairmoney.slack.com/apps/A0F7XDUAZ--incoming-webhook-?next_id=0
・既存のIncoming Webhook
https://pairmoney.slack.com/services/730649793861?updated=1

slack_webhook_url: https://hooks.slack.com/services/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
Rails.application.credentials.slack_webhook_url
CONFIG[:slack_webhook_url]

※webhook urlはの登録方法は新方式あるが、gem slack-notifier が旧方式しか対応していないかどうかを検証していない。
https://qiita.com/kshibata101/items/0e13c420080a993c5d16


# settingslogic のクラスをyamlを追加して、設定値を増やす時
1. config/settings/配下にyamlファイルを追加し、設定値を記載
touch config/settings/user_settings.yml
```yml
max_username_letters: 10
```

2. config/initializers/settings/配下にクラスを追加
touch config/initializers/settings/user_settings.rb
```rb
class UserSettings < Settingslogic
  source "#{Rails.root}/config/settings/user_settings.yml"
  namespace Rails.env
end
```
