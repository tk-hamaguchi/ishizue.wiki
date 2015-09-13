指定した任意のホストにデプロイする場合は、下記の手順を踏んでください。

1. Capistranoの設定ファイルを編集する。
 ``` shell
$ vi misc/capistrano/config/deploy/staging.rb
        server 'YOUR_SERVER_IP', user: 'deploy', roles: %w{app db web}
```

2. その後Itamaeの実行時IPを変更先のIPに変更して実行する
 ``` shell
$cd misc/itamae/
$ bundle exec itamae ssh -h YOUR_SERVER_IP -u root --ohai roles/staging.rb --node-yaml=nodes/staging.yml
```