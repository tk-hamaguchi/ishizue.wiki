Vagrantを使った環境構築手順です。

1. `Gemfile` に下記を追記する
 ``` ruby
group :development do
      gem 'itamae-plugin-recipe-rvm', github: 'tk-hamaguchi/itamae-plugin-recipe-rvm', require: false
      gem 'ishizue', github: 'tk-hamaguchi/ishizue'
end
```

2. `bundle install` でインストールする
 ``` shell
$ bundle install
```

3. ジェネレータを使ってishizueをインストールする
 ``` shell
$ bundle exec rails g ishizue:install
```

4. サーバーに設定する公開鍵を `misc/ssh_keysフォルダ` にコピーする
 ``` sh
$ cp ~/.ssh/id_rsa.pub misc/ssh_keys
```

これでRailsアプリ側の準備は完了です。
