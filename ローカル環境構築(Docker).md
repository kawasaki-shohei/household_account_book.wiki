# Rubymineを使う場合
### 1. Dockerfileの以下をコメントアウトする。
```
# サーバー起動
#CMD ["rails", "server", "-b", "0.0.0.0"]
```
### 2. docker-compose.ymlのcommandを変更する
```
command: tail -f /dev/null
#command: bash -c "rm -f tmp/pids/server.pid && bundle exec rails s -p 3000 -b '0.0.0.0'"
```

### 3. シェルを実行
```bash
$ sh start_rails_container.sh
```

### 4. Rubymineから実行
実行構成を「Development:household_account_book」にして、実行。
デバッグ実行も可能。


# Rubymineを使わない場合
以下の2点を行う。
1. Dockerfileの以下をコメントアウトする。
```
# サーバー起動
#CMD ["rails", "server", "-b", "0.0.0.0"]
```
2. docker-compose.ymlのcommandを変更する
```
command: tail -f /dev/null
#command: bash -c "rm -f tmp/pids/server.pid && bundle exec rails s -p 3000 -b '0.0.0.0'"
```

以下のシェルを実行
```bash
$ sh start_rails_container.sh
```

### ■ アプリケーションのコンテナへログイン
docker exec -it household_account_book_web_1 bash
