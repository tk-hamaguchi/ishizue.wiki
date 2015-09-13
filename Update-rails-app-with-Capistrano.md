Railsアプリのアップデートに追従する
Rails アプリをバージョンアップした時にはcapistranoの実行のみで対応可能です

``` shell
$ cd misc/capistrano
$ cap staging deploy
```

http://YOUR_SERVER_IP:8282 については、適宜Nginxの設定を書き直してください