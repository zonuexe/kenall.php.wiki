# 関数マニュアル

これらの関数は `src/kenall.php` に実装されています。

## find()

```php
function find(string $postal_code): AddressResolverResponse
```

難しいことを考えずに郵便番号検索したいひと向けの関数です。

関数を呼び出す前に環境変数 `'KENALL_AUTHORIZATION_TOKEN'` をセットする必要があります。また、内部的には後述する `create_client()` の結果をキャッシュしています。

引数の `string $postal_code` は文字列型で7桁の数字である必要があります。

## create_client()

```php
function create_client(string $api_key): KenallClient
```

APIクライアントのインスタンスを取得し、オブジェクト指向的に操作したい人向けの関数です。

内部では[php-http/discovery](https://github.com/php-http/discovery)を用いてPSR-18 Http Client および、PSR-17 Http Factory の実装クラスを探索して自動検出します。
