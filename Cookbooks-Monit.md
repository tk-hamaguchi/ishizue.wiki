| `rails g ishizue:install`で生成されるcookbook |
|:---------------------------------------------|
| [misc/itamae/cookbooks/monit/default.rb](https://github.com/tk-hamaguchi/ishizue_sample/blob/master/misc/itamae/cookbooks/monit/default.rb) |

プロセス監視及びアラート発呼のためにmonitをインストールし、設定を行うCookbookです。
開始後は8181ポートで待ち受けを開始します。

監視対象のリソースは下記の通りです。

* System 'localhost'
* Process 'sshd'
* Process 'YOUR_RAILS_APP'
* Process 'YOUR_RAILS_APP_sidekiq'
* Process 'nginx'
* Process 'munin-node'

