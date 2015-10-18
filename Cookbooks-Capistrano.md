| `rails g ishizue:install`で生成されるcookbook |
|:---------------------------------------------|
| [misc/itamae/cookbooks/YOUR_APP_NAME/default.rb](https://github.com/tk-hamaguchi/ishizue_sample/blob/master/misc/itamae/cookbooks/ishizue_sample/default.rb)        |

RailsアプリをデプロイするためのCookbookです。

1. 稼働しているMySQLにデータベースとユーザーを作成します
2. `cap staging deploy:check`を実行して関連ディレクトリを作成します
3. `/var/rails/ishizue_sample/shared/config/application.yml`に
4. `cap staging deploy`
5. Nginxのリバースプロキシ設定
6. RSyslogの設定
7. Monitの監視設定
8. firewalldの設定

