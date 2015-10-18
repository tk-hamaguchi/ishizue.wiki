| `rails g ishizue:install`で生成されるcookbook |
|:---------------------------------------------|
| [misc/itamae/cookbooks/ssh/default.rb](https://github.com/tk-hamaguchi/ishizue_sample/blob/master/misc/itamae/cookbooks/ssh/default.rb)        |

rootログインのための公開鍵設定を行います。公開鍵自体は`misc/itamae/cookbooks/ssh/files/root/.ssh/authorized_keys`がコピーされます。