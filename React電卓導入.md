# React導入
### ■ インストール
rails webpacker:install
rails webpacker:install:react
実行後
```
household_account_book$ git status
On branch introduce-react
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git checkout -- <file>..." to discard changes in working directory)

	modified:   .gitignore
	modified:   Gemfile
	modified:   Gemfile.lock
	modified:   package.json
	modified:   yarn.lock

Untracked files:
  (use "git add <file>..." to include in what will be committed)

	.browserslistrc
	app/javascript/
	babel.config.js
	bin/webpack
	bin/webpack-dev-server
	config/webpack/
	config/webpacker.yml
	postcss.config.js
```
rails generate react:install
実行後
なんかwarningでてる
```
household_account_book$ rails generate react:install
warning " > @babel/preset-react@7.0.0" has unmet peer dependency "@babel/core@^7.0.0-0".
warning "@babel/preset-react > @babel/plugin-transform-react-display-name@7.2.0" has unmet peer dependency "@babel/core@^7.0.0-0".
warning "@babel/preset-react > @babel/plugin-transform-react-jsx@7.3.0" has unmet peer dependency "@babel/core@^7.0.0-0".
warning "@babel/preset-react > @babel/plugin-transform-react-jsx-self@7.2.0" has unmet peer dependency "@babel/core@^7.0.0-0".
warning "@babel/preset-react > @babel/plugin-transform-react-jsx-source@7.2.0" has unmet peer dependency "@babel/core@^7.0.0-0".
warning "@babel/preset-react > @babel/plugin-transform-react-jsx > @babel/plugin-syntax-jsx@7.2.0" has unmet peer dependency "@babel/core@^7.0.0-0".
warning " > webpack-dev-server@3.4.1" has unmet peer dependency "webpack@^4.0.0".
warning "webpack-dev-server > webpack-dev-middleware@3.7.0" has unmet peer dependency "webpack@^4.0.0".

append  app/javascript/packs/application.js
identical  app/javascript/packs/server_rendering.js
```

### ■ react-railsで必要なページで必要なreactコンポーネントを読み込む
react-railsでは、
```rb
react_component(*args, &block)
```
が使えて、任意のreactコンポーネントを任意のviewで呼び出すようにできる。  
例えば、Calculatorというコンポネートを作っているのであれば、  
```html
<%= react_component('Calculator') %>
```
で、app/javascript/components/Calculator.js  
のreactコンポーネントを使える。  

ただ、react-railsなどのREADMEの通りすると、  
app/views/layouts/application.html.erbに  
```html
<%= javascript_pack_tag('application') %>
```
を記載して、全てのページでreactを読み込むようになっている。  
そうすると、reactが必要のないページでは余計なものまで読み込むようになり遅い。  

この記事を参考にして、  
https://qiita.com/paranishian/items/6dff86054a383808d2a2  
reactが必要のないページでreactが読み込まれないように、  
view_helperにメソッドを追加する。  
app/helpers/application_helper.rb  
```rb
def render_react_component(*args, &block)
  content_for :webpacker_assets do
    assets = []
    assets << javascript_pack_tag('application')
    assets << stylesheet_pack_tag('application')
    assets.join("\n").html_safe
  end
  react_component(*args, &block)
end
```

componentが必要な時はただ、このメソッドを呼び出す。  
例えば、
app/views/fronts/index.html.erb
```html
<%= render_react_component('Calculator', {}, {id: "calculator-wrapper", "data-calculator-for": "own-expense-paid-amount"}) %>
```

### ■ reduxなど必要ライブラリインストール
参考サイト
https://medium.freecodecamp.org/how-to-create-a-rails-project-with-a-react-and-redux-front-end-8b01e17a1db
```
yarn add decimal.js redux babel-polyfill react-redux
```
```
git status
modified:   package.json
modified:   yarn.lock
```

### ■ 既存の電卓アプリをrailsアプリに導入
src/index.js を app/javascript/components/Calculator.js にして、  
パスを合わせて、
reducersやcontainersなどの諸々の既存の電卓アプリのソースをapp/javascript/calculatorに入れた。
以下のようなレンダリングするものはreact-railsがよしなにやってくれるから不要
```js
render(<App />, document.getElementById("root"));
```
```js
import React, { Component } from "react";
import { Provider } from "react-redux";
import "../calculator/style.css";

import Calculator from "../calculator/containers/Calculator";
import store from "../calculator/store";

class App extends Component {
  render() {
    return (
      <Provider store={store}>
        <Calculator />
      </Provider>
    );
  }
}

export default App
```

これで、ローカル環境では電卓が動くようになった。
http://localhost:3000/fronts


### ■ precompile失敗
RAILS_ENV=staging rails assets:precompile
```
Compiling…
Compilation failed:

WARNING: We noticed you're using the `useBuiltIns` option without declaring a core-js version. Currently, we assume version 2.x when no version is passed. Since this default version will likely change in future versions of Babel, we recommend explicitly setting the core-js version you are using via the `corejs` option.

You should also be sure that the version you pass to the `corejs` option matches the version specified in your `package.json`'s `dependencies` section. If it doesn't, you need to run one of the following commands:

  npm install --save core-js@2    npm install --save core-js@3
  yarn add core-js@2              yarn add core-js@3


Hash: 0322822cc3bd9efa8dd7
Version: webpack 4.32.2
Time: 13729ms
Built at: 2019-05-25 15:56:34
                                             Asset       Size  Chunks             Chunk Names
                      css/application-78e10186.css   59 bytes       0  [emitted]  application
                 css/server_rendering-78e10186.css   59 bytes       2  [emitted]  server_rendering
            js/application-b7d021f58dcbbfd7dd3c.js    201 KiB       0  [emitted]  application
         js/application-b7d021f58dcbbfd7dd3c.js.gz     65 KiB          [emitted]  
        js/application-b7d021f58dcbbfd7dd3c.js.map    722 KiB       0  [emitted]  application
     js/application-b7d021f58dcbbfd7dd3c.js.map.gz    189 KiB          [emitted]  
            js/hello_react-3de5e5f08cc112049b6c.js    118 KiB       1  [emitted]  hello_react
         js/hello_react-3de5e5f08cc112049b6c.js.gz   37.4 KiB          [emitted]  
        js/hello_react-3de5e5f08cc112049b6c.js.map    342 KiB       1  [emitted]  hello_react
     js/hello_react-3de5e5f08cc112049b6c.js.map.gz   91.2 KiB          [emitted]  
       js/server_rendering-ab295ea8fd37c3d2f805.js    201 KiB       2  [emitted]  server_rendering
    js/server_rendering-ab295ea8fd37c3d2f805.js.gz     65 KiB          [emitted]  
   js/server_rendering-ab295ea8fd37c3d2f805.js.map    722 KiB       2  [emitted]  server_rendering
js/server_rendering-ab295ea8fd37c3d2f805.js.map.gz    189 KiB          [emitted]  
                                     manifest.json   1.32 KiB          [emitted]  
                                  manifest.json.gz  293 bytes          [emitted]  
Entrypoint application = css/application-78e10186.css js/application-b7d021f58dcbbfd7dd3c.js js/application-b7d021f58dcbbfd7dd3c.js.map
Entrypoint hello_react = js/hello_react-3de5e5f08cc112049b6c.js js/hello_react-3de5e5f08cc112049b6c.js.map
Entrypoint server_rendering = css/server_rendering-78e10186.css js/server_rendering-ab295ea8fd37c3d2f805.js js/server_rendering-ab295ea8fd37c3d2f805.js.map
 [1] ./app/javascript/calculator/utils/calculateResult.js 1.1 KiB {0} {2} [built]
 [5] (webpack)/buildin/global.js 878 bytes {0} {1} {2} [built]
[14] ./app/javascript/components/Calculator.js + 37 modules 80.9 KiB {0} {2} [optional] [built]
     | ./app/javascript/calculator/containers/Calculator.js 432 bytes [built]
     | ./app/javascript/calculator/store.js 174 bytes [built]
     | ./app/javascript/calculator/actions/index.js 1020 bytes [built]
     | ./app/javascript/calculator/reducers/index.js 175 bytes [built]
     | ./app/javascript/calculator/utils/actionTypes.js 312 bytes [built]
     | ./app/javascript/calculator/reducers/calculator.js 4.96 KiB [built]
     | ./app/javascript/calculator/reducers/history.js 880 bytes [built]
     |     + 31 hidden modules
[17] ./app/javascript/components sync ^\.\/.*$ 197 bytes {0} {2} [built]
[19] (webpack)/buildin/harmony-module.js 631 bytes {0} {2} [built]
[20] ./app/javascript/calculator/style.css 39 bytes {0} {2} [built]
[32] ./app/javascript/packs/application.js 1.03 KiB {0} [built]
[33] ./app/javascript/packs/hello_react.jsx 590 bytes {1} [built]
[34] ./app/javascript/packs/server_rendering.js 292 bytes {2} [built]
    + 27 hidden modules
Child mini-css-extract-plugin node_modules/css-loader/dist/cjs.js??ref--6-1!node_modules/postcss-loader/src/index.js??ref--6-2!app/javascript/calculator/style.css:
    Entrypoint mini-css-extract-plugin = *
    [0] ./node_modules/css-loader/dist/cjs.js??ref--6-1!./node_modules/postcss-loader/src??ref--6-2!./app/javascript/calculator/style.css 465 bytes {0} [built]
        + 1 hidden module
```

config/webpacker.yamlに以下を追加したら、プリコンパイルは成功した。  
compile: false を compile: true に変更
```rb
staging:
  <<: *default

  # Production depends on precompilation of packs prior to booting for performance.
  compile: true

  # Extract and emit a css file
  extract_css: true

  # Cache manifest.json for performance
  cache_manifest: true

production:
  <<: *default

  # Production depends on precompilation of packs prior to booting for performance.
  compile: true

  # Extract and emit a css file
  extract_css: true

  # Cache manifest.json for performance
  cache_manifest: true
```

### ■ とりあえずfrontsにアクセス
```rb
config.public_file_server.enabled = true  
```
なのにも関わらず、
/app/public/packs/manifest.json
がないというエラー
```
ActionView::Template::Error (Webpacker can't find application in /app/public/packs/manifest.json. Possible causes:
2019-05-25T07:15:35.145300+00:00 app[web.1]: 1. You want to set webpacker.yml value of compile to true for your environment
2019-05-25T07:15:35.145301+00:00 app[web.1]: unless you are using the `webpack -w` or the webpack-dev-server.
2019-05-25T07:15:35.145303+00:00 app[web.1]: 2. webpack has not yet re-run to reflect updates.
2019-05-25T07:15:35.145304+00:00 app[web.1]: 3. You have misconfigured Webpacker's config/webpacker.yml file.
2019-05-25T07:15:35.145305+00:00 app[web.1]: 4. Your webpack configuration is not creating a manifest.
2019-05-25T07:15:35.145307+00:00 app[web.1]: Your manifest contains:
2019-05-25T07:15:35.145308+00:00 app[web.1]: {
2019-05-25T07:15:35.145309+00:00 app[web.1]: }
2019-05-25T07:15:35.145310+00:00 app[web.1]: ):
2019-05-25T07:15:35.145489+00:00 app[web.1]: F, [2019-05-25T07:15:35.145394 #4] FATAL -- : [d17fb3e5-6566-4e66-8d5c-d00c2640a00d]     1: <%= render_react_component('Calculator') %>
2019-05-25T07:15:35.145578+00:00 app[web.1]: F, [2019-05-25T07:15:35.145492 #4] FATAL -- : [d17fb3e5-6566-4e66-8d5c-d00c2640a00d]
2019-05-25T07:15:35.145666+00:00 app[web.1]: F, [2019-05-25T07:15:35.145591 #4] FATAL -- : [d17fb3e5-6566-4e66-8d5c-d00c2640a00d] app/helpers/application_helper.rb:6:in `block in render_react_component'
2019-05-25T07:15:35.145668+00:00 app[web.1]: [d17fb3e5-6566-4e66-8d5c-d00c2640a00d] app/helpers/application_helper.rb:4:in `render_react_component'
2019-05-25T07:15:35.145669+00:00 app[web.1]: [d17fb3e5-6566-4e66-8d5c-d00c2640a00d] app/views/fronts/index.html.erb:1:in `_app_views_fronts_index_html_erb___2536428771270772207_70121926351740'
```
単純に .gitignore されていたので、.gitignoreから外して、  
/app/public/packs/ 配下を全てコミットして、
デプロイするとできた。

### ■ iosでstyleが変
・calculator componentを埋め込んだページだけh1のfontが明朝になっている。  
→最初のソースのコピー元の人がfontの設定してた。  

・電卓アイコンがずれている  
→position: fixed などpositionを適応しているとずれることがあるらしい。
これは今後フォームの近くで固定のボタンにするため回収しない。

・電卓のディスプレイの文字色が薄い。
inputのdisabledによって文字色もdisabled的になるらしい。以下を適用する。
```css
input {
  -webkit-text-fill-color: black;
  opacity: 1;
}
```


### ■ フォームにコピー機能
次は電卓ボタンをフォームの近くに置いて、押すた電卓で計算している内容が、そのフォームに逐一入力されている状態にしたい。
