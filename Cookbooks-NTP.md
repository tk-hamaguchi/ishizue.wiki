| `rails g ishizue:install`で生成されるcookbook |
|:---------------------------------------------|
| [misc/itamae/cookbooks/ntp/default.rb](https://github.com/tk-hamaguchi/ishizue_sample/blob/master/misc/itamae/cookbooks/ntp/default.rb)        |

時刻同期のためにNTPをインストールし、設定を行うCookbookです。

最初は`ntp.nict.jp`から同期を行い、その後`ntp.nict.jp`または`ntp.jst.mfeed.ad.jp`と同期を行います。


/etc/ntp.conf
--------

| `rails g ishizue:install`で生成されるテンプレート |
|:---------------------------------------------|
| [misc/itamae/cookbooks/ntp/files/etc/ntp.conf](https://github.com/tk-hamaguchi/ishizue_sample/blob/master/misc/itamae/cookbooks/ntp/files/etc/ntp.conf) |

`ntp.nict.jp`または`ntp.jst.mfeed.ad.jp`と同期を行うように設定しています。