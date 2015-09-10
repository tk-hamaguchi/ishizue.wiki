礎
========

礎(いしずえ)はRuby on Railsで開発したアプリケーションのステージング環境構築を支援します。

礎でできること
--------

下記のミドルウェアをインストールまたは設定するためのItamae cookbookテンプレートを作成します。

* フロントエンド
 * Nginx
* データベース
 * MariaDB(10.1) Server
 * Redis
* Ruby管理
 * RVM
* デプロイツール
 * Capistrano
* 監視ツール
 * Monit
 * Munin
* その他
 * NTP
 * OpenSSH Server

※デプロイ先はCentOS6/CentOS7のみ確認できています

デプロイテンプレートはItamaeとCapistranoで作成されるため、作成後に好みに応じて編集することができます。 また、MuninやMonitがモニタリングするためのWeb画面のセットアップまで行うため、稼働状況の確認までできます。 redisおよびSidekiqの監視も含めているため、ActiveJob + Sidekiq + Redisにも対応します。
