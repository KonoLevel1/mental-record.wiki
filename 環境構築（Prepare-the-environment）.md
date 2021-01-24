Windows向け

ucan-lab氏の記事を参考に
https://qiita.com/ucan-lab/items/56c9dc3cf2e6762672f4

前提条件
* GitBashを導入しておく
* Docker for Windowsを導入しておく
    * コマンドプロンプトで下記のコマンドを入力して、バージョンが表示されたら導入済み
> Laravel環境作成直後は権限エラーが発生する

`The stream or file "/work/storage/logs/laravel.log" could not be opened in append mode: Failed to open stream: Permission denied`

* アクセスが拒否されるので権限を付与する
* chmodコマンドは、権限（パーミッション）を設定するコマンド
* 777は、所有者・グループ・その他を「７（読み込み、書き込み、実行）」に設定する
* -Rは、ディレクトリ内部の全てのファイルを設定対象にしている

`$ chmod 777 storage/ -R`
