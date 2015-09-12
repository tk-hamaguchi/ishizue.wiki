インストール
--------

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

デプロイ
--------

次に `Vagrant` で仮想マシンを作成し、そこにデプロイしてみます。
デプロイテンプレートには `Vagrantfile` も含まれているため、それを使ってCentOS7のboxにインストールします。

1. 作業ディレクトリを `misc/itamae` に移し、仮想マシンを作成します
 ``` sh
$ cd misc/itamae/
$ vagrant up centos7
```
 仮想マシンは `Vagrantfile` の中に定義されている通り `192.168.33.10` のIPで上がってきます。
 ```
        centos7.vm.network 'private_network', ip: '192.168.33.10'
```
 上がってこなかった場合は、別ホストへのデプロイを試してください。

2. Itamaeを使ってインストールを実施します
 ```
$ bundle exec itamae ssh -h 192.168.33.10 -u root --ohai roles/staging.rb --node-yaml=nodes/staging.yml
INFO : Starting Itamae...
root@192.168.33.10's password:
```
 仮想マシンのパスワードは `vagrant` が設定されています。実行に失敗する場合は何度かリトライしてみてください。 `-l debug` 付与するとデバックログが出ます。

3. 実行終了後はWebサーバーからのアクセスが可能になります。
 * Main -> http://192.168.33.10
 * Monitoring -> http://192.168.33.10:8282

