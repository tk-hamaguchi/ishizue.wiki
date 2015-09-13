1. Itamaeを使ってインストールを実施します
 ```
$ bundle exec itamae ssh -h YOUR_SERVER_IP -u root --ohai roles/staging.rb --node-yaml=nodes/staging.yml
INFO : Starting Itamae...
root@YOUR_SERVER_IP's password:
        ${YOUR_SERVER_PASSWORD}
```
 実行に失敗する場合は何度かリトライしてみてください。 `-l debug` 付与するとデバックログが出ます。

3. 実行終了後はWebサーバーからのアクセスが可能になります。
 * Main -> http://YOUR_SERVER_IP
 * Monitoring -> http://YOUR_SERVER_IP:8282

