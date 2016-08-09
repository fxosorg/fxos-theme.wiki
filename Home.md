GitHub に push したら Hook で自動的に http://beta.fxos.org/ のテーマに反映されます。

beta.fxos.org ではいくつかの操作を行うための URL を用意しています。

* http://mz-community.naist.jp/admin/beta.fxos.org/github/pull-theme
  * fxos-theme ディレクトリで  git pull
  * WebHook にて PUSH 後に自動呼び出しされます
* http://beta.fxos.org/admin/gitreset.php
  * fxos-theme ディレクトリで git reset .
* http://beta.fxos.org/admin/taillog.php
  * 当日の apache ログ末尾を表示

正しく表示されなくなったりした場合はログを確認してください。テストなどのために管理画面上でテーマファイルを編集した場合、git pull ではサーバに反映できなくなりますが、必要な変更をこのリポジトリに push したうえで git reset と git pull すれば大丈夫です。