Windows向け

前提条件
* GitBashを導入しておく
* Docker for Windowsを導入しておく
    * コマンドプロンプトで下記のコマンドを入力して、バージョンが表示されたら導入済み
> Laravel環境作成直後は権限エラーが発生する

`The stream or file "/work/storage/logs/laravel.log" could not be opened in append mode: Failed to open stream: Permission denied`

* laravel.logファイルが存在しないので、作成する

`$ touch storage/logs/laravel.log`

* 権限を変更する

` chmod 777 storage/logs/laravel.log`