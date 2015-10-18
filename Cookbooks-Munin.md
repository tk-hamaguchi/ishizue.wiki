| `rails g ishizue:install`で生成されるcookbook |
|:---------------------------------------------|
| [misc/itamae/cookbooks/munin/default.rb](https://github.com/tk-hamaguchi/ishizue_sample/blob/master/misc/itamae/cookbooks/munin/default.rb)        |

リソース監視のためにmunin-nodeをインストールし、設定を行うCookbookです。

監視対象のリソースは下記の通りです。
* disk
* mysql2
* network
* nginx
* postfix
* processes
* redis
* system
* time
