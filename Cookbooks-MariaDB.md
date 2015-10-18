| `rails g ishizue:install`で生成されるcookbook |
|:---------------------------------------------|
| [misc/itamae/cookbooks/mariadb10.1/default.rb](https://github.com/tk-hamaguchi/ishizue_sample/blob/master/misc/itamae/cookbooks/mariadb10.1/default.rb)        |

データベースとしてMariaDBをインストールし、設定を行うCookbookです。現行は10.1用、10.0用と、epelから入れる5.5用がcookbookとして存在していますが、解説は10.1用をベースに行います。

Yumが利用可能な場合、[MariaDBの公式Yumリポジトリ](https://mariadb.com/kb/en/mariadb/yum/)からインストールを行います。

/etc/my.cnf.d/server.cnf
--------
| `rails g ishizue:install`で生成されるテンプレート |
|:---------------------------------------------|
| [misc/itamae/cookbooks/mariadb10.1/templates/etc/my.cnf.d/server.cnf.erb](https://github.com/tk-hamaguchi/ishizue_sample/blob/master/misc/itamae/cookbooks/mariadb10.1/templates/etc/my.cnf.d/server.cnf.erb) |

MariaDBのrpmが作る設定ファイルをベースに`thread_concurrency`と`innodb_buffer_pool_size`、`innodb_log_file_size`、`innodb_file_per_table`をチューニングしてあります。

また、起動後にtestデータベースの削除、`root@localhost`、`root@127.0.0.1`以外のユーザー削除を実施します。