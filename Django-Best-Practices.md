### 基本
- Pythonパッケージ管理は仮想環境を使用する（Dockerを使用しない場合）
- 依存管理には[Poetry](https://python-poetry.org/)を使う
- カスタムユーザーモデルを使用する。クラスは AbstractBaseUser を継承する
- 可能なら generic class based view を使用する。可能でなければ function based view よりも class based view を使用する。ビューを関数にするかクラスにするかは人によって意見が異なる
- 秘匿性のある情報は環境変数に定義する
- 本番環境、開発環境、ローカル環境によって設定ファイルを分ける
- 全てのコードに対してテストを書く
    - [自動テストについてのまとめ](https://qiita.com/okoppe8/items/eb7c3be5b9f6be244549)

### セキュリティ
- [Pony Check](https://www.ponycheckup.com/) でセキュリティチェックを行う
- Django 最新バージョンを使用する
- SSL / HTTPS を使用する
- 管理ページのURLを `/admin/` 以外に設定する

### 外部パッケージ
	
- [django-debug-toolbar](https://github.com/jazzband/django-debug-toolbar) - ページごとのデバッグ情報を表示してくれる
- [django-extensions](https://github.com/django-extensions/django-extensions) - 便利なコマンド集
- [django-allauth](https://github.com/pennersr/django-allauth) - ユーザー認証ライブラリ
- [whitenoise](https://whitenoise.readthedocs.io/) - 静的ファイルの管理
- [sentry](https://sentry.io/welcome/) - エラーログ

### 検討事項
- Pythonパッケージをインストールする手順
- タイムゾーンは何にするか
- アプリケーションはどの単位で分割するか
- 開発環境でもRDSに接続できるようにする

### 参考
- [Django Best Practices - William Vincent](https://wsvincent.com/django-best-practices/)
- [Top 10 Django Mistakes | Toptal](https://www.toptal.com/django/django-top-10-mistakes)
- [Django Best Practices — Django Best Practices](https://django-best-practices.readthedocs.io/en/latest/)
- [Testing in Django (Part 1) – Best Practices and Examples – Real Python](https://realpython.com/testing-in-django-part-1-best-practices-and-examples/)
- [Django 公式のコーディング規約](https://docs.djangoproject.com/en/dev/internals/contributing/writing-code/coding-style/)