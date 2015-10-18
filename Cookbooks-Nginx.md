| `rails g ishizue:install`で生成されるcookbook |
|:---------------------------------------------|
| [misc/itamae/cookbooks/nginx/default.rb](https://github.com/tk-hamaguchi/ishizue_sample/blob/master/misc/itamae/cookbooks/nginx/default.rb)        |

フロントエンドとしてのNginxをインストールし、設定を行うCookbookです。

CentOS7の場合、[Nginxの公式Yumリポジトリ](http://nginx.org/en/linux_packages.html)からインストールを行います。

/etc/nginx/nginx.conf
--------

| `rails g ishizue:install`で生成されるテンプレート |
|:---------------------------------------------|
| [misc/itamae/cookbooks/nginx/templates/etc/nginx/nginx.conf.erb](https://github.com/tk-hamaguchi/ishizue_sample/blob/master/misc/itamae/cookbooks/nginx/templates/etc/nginx/nginx.conf.erb) |

Nginxがデフォルトでインストールする設定ファイルです。現行特に変更はしていませんが、`worker_processes`や`worker_connections`についてはそのうちチューニングを行います。

/etc/nginx/conf.d/server_status.conf
--------

| `rails g ishizue:install`で生成されるテンプレート |
|:---------------------------------------------|
| [misc/itamae/cookbooks/nginx/files/etc/nginx/conf.d/server_status.conf](https://github.com/tk-hamaguchi/ishizue_sample/blob/master/misc/itamae/cookbooks/nginx/files/etc/nginx/conf.d/server_status.conf) |

ポート8080で待ち受ける`stub_status`を有効にしたサーバー設定です。
ここで表示したNginxを状態をmuninで集計します。

取得可能情報については[Nginxのドキュメント](http://nginx.org/en/docs/http/ngx_http_stub_status_module.html)を参照してください。